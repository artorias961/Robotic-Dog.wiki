# Software Architecture for a Quadruped Robot

This page defines how the robot's firmware and computer software are structured: a layered design with one hardware interface, versioned packets and configuration files, a control period set in one place, checks that prove every board is synchronized, rules for signal processing inside the control loop, logging and replay, and firmware management. It builds on the toolchain on the Development Environment page and on the communication design on the Trade Study page, section 8.

**As of:** November 1, 2026

**Status:** Planning document. Threshold values marked *proposed* are confirmed during testing.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Layered architecture](#2-layered-architecture)
3. [Designing for modification](#3-designing-for-modification)
4. [Control period](#4-control-period)
5. [Synchronization checks](#5-synchronization-checks)
6. [Signal processing in the control loop](#6-signal-processing-in-the-control-loop)
7. [Logging and replay](#7-logging-and-replay)
8. [Firmware management](#8-firmware-management)
9. [Timing instrumentation and code quality](#9-timing-instrumentation-and-code-quality)
10. [Sources](#10-sources)

---

## 1. Purpose and scope

Research software changes constantly: controllers are replaced, rates are tuned and packet formats grow. An architecture that anticipates these changes keeps each one local. This page covers the structure of the software and the mechanisms that make it observable; the controllers and the estimator are on the Simulation and State Estimation page.

## 2. Layered architecture

A layered architecture separates the software into parts that communicate only through defined interfaces, so that one part can be replaced without changing the others. The most important interface is the hardware interface: the estimator and controller exchange the same data structures with it whether it is connected to the simulator or to the real robot, so controllers are tested in simulation before they touch hardware (Requirements page, SW-06). Controllers are interchangeable modules behind a common interface. A logger observes the interfaces without changing them. Fig. 1 shows the layers.

```mermaid
flowchart TB
    OP["Operator interface<br/>gamepad · telemetry"]
    CT["Controller, swappable<br/>idle · damp · crouch · stand · walk · trot"]
    ES["State estimator<br/>0.5–1 kHz"]
    HI["Hardware interface<br/>one API for simulator and robot"]
    SIM["Simulator<br/>MuJoCo"]
    HW["Robot<br/>UDP packets to 5 Teensy boards"]
    LOG["Logger<br/>MCAP files"]
    OP --> CT
    ES --> CT
    CT --> HI
    HI --> ES
    HI --- SIM
    HI --- HW
    HI -.-> LOG
    CT -.-> LOG
    ES -.-> LOG
```

**Fig. 1.** Software layers on the central computer. Solid arrows carry data between layers; dotted arrows are read-only connections to the logger. The hardware interface connects either to the simulator or to the robot.

## 3. Designing for modification

- **Versioned packets.** The first byte of every packet encodes the packet type and format version (Trade Study page, section 8.2). The computer refuses to enable the motors if any board reports a different version (Requirements page, SW-05).
- **One shared definition.** Packet structs live only in `common/` and are compiled into every build, so a change cannot reach one side only (Development Environment page, section 3).
- **Controllers as states.** A state machine selects the active controller (idle, damp, crouch, stand, walk or trot), and every transition passes through defined checks; this also implements the soft stop on the Safety page, section 3.
- **Configuration files.** Rates, gains, limits, network addresses and calibration values are loaded from configuration files at start-up rather than compiled in, and the configuration used is written into every log.
- **Unit tests.** Controller mathematics, filters and packet encoding are tested on the computer with CTest.

## 4. Control period

The control period is one configuration value: the hub's sync period, 1 ms for the first milestone. Every loop computes its time step from it, and no time step is written as a constant in the code (Trade Study page, section 7.3). Slower tasks run at fixed divisions of the base rate, such as 500 or 100 Hz, so that they stay aligned with the sync ticks. Changing the rate later means re-checking the actuator bus load and the latency budget (Trade Study page, sections 4 and 8.4), every discrete filter and gain, and watchdog thresholds counted in cycles.

## 5. Synchronization checks

Only the hub sends the sync pulse; each leg proves that it received it by reporting, in every packet, the tick number and its state in the `flags` field. The 55-byte packet of the Trade Study page, section 8.2, is kept unchanged for the first milestone; firmware version and error counters travel in a separate status packet at about 10 Hz. Table I lists the checks.

**TABLE I: Synchronization checks and responses (thresholds proposed)**

| Check | Performed by | Threshold | Response |
| --- | --- | --- | --- |
| All five packets carry the same tick | Computer | Any mismatch | Use the newest data and count the event; soft stop after 3 consecutive cycles |
| Missed pulses | Leg | No pulse for 3–5 ms | Run on its own timer, damp and set the free-running flag (Requirements page, CTL-07) |
| Leg reports free-running | Computer | Flag set | Soft stop |
| Late commands | Leg | More than 1% of cycles | Count in the status packet and log a warning |

On the bench, every board toggles a spare pin at the sync edge, and a logic analyzer measures the skew between boards against the 1 µs limit of CTL-03 (Test Plan page, section 3).

## 6. Signal processing in the control loop

Any filter that smooths a signal also delays it, and inside a feedback loop that delay acts like communication latency: it reduces the stability margin and can cause oscillation. The following rules apply to every filter, observer and estimate inside the 1 kHz loop.

- **Count the delay.** At low frequencies a first-order low-pass filter with cutoff f_c delays the signal by about 1/(2π f_c), a second-order Butterworth filter by about √2/(2π f_c), and a moving average of N samples by (N − 1)/2 samples. Each filter's delay is added to the latency budget (Trade Study page, section 8.4), and the cutoff is the highest that gives acceptable noise. Table II gives examples.
- **Use the driver's velocity first.** The actuator driver reports joint velocity; its delay and noise are measured on the actuator test stand (Test Plan page, stage 1) before any extra velocity filter is written.
- **Compute coefficients from the sample interval.** Filters are specified by physical parameters, such as cutoff frequency and damping, and their discrete coefficients are computed at start-up from the control period (section 4).
- **Keep the computation predictable.** Signal processing on the Teensy uses single-precision floating point with CMSIS-DSP on the hardware floating-point unit, and every buffer is allocated statically.
- **Filter before sampling.** Any analog input has an analog low-pass filter ahead of the converter (Electronics page, section 6).

**TABLE II: Approximate delay of common filters at a 1 kHz sample rate (calculated)**

| Filter | Parameter | Delay | Delay in 1 kHz cycles |
| --- | --- | --- | --- |
| First-order low-pass | f_c = 200 Hz | 0.8 ms | 0.8 |
| First-order low-pass | f_c = 100 Hz | 1.6 ms | 1.6 |
| Second-order Butterworth low-pass | f_c = 100 Hz | 2.3 ms | 2.3 |
| Moving average | N = 4 | 1.5 ms | 1.5 |

The values are continuous-time approximations. A discrete implementation can differ substantially near the sample rate: a first-order filter at 200 Hz delays 0.4–0.7 ms depending on how it is discretized (calculated), so the delay of the code actually used should be computed or measured.

## 7. Logging and replay

Every powered run is recorded completely enough to replay it offline and diagnose a fault (Requirements page, SW-04). The computer logs every leg and hub packet, every command, the estimator state, the controller mode, timing statistics and the configuration in use. MCAP is a self-contained log format that stores message schemas with the data and is not tied to ROS, and the PlotJuggler visualization tool reads it [1]. Each microcontroller should also keep a ring buffer of its last few hundred cycles, sent to the computer after a fault, so that the moments before a fault are captured even if the network failed.

## 8. Firmware management

- **Flashing all boards.** One VS Code task or script flashes all five boards in sequence, extending the flash tasks on the Development Environment page, section 3.
- **Version reporting.** Each firmware image embeds its version, such as the source-control commit identifier, and reports it in the status packet; mismatched versions block motor enable (section 3).
- **Configuration and calibration.** The computer holds the single copy of each board's configuration and calibration and sends it when the robot is enabled, so that a replaced board needs no separate setup.

## 9. Timing instrumentation and code quality

- **Timing:** Zephyr's tracing on the microcontrollers, `cyclictest` on Linux (Trade Study page, section 7.3), and spare-pin toggles measured with an oscilloscope.
- **Load:** the execution time of every loop is measured against its period on each processor.
- **Static and run-time checks:** clangd diagnostics in VS Code, and debug builds with the address and thread sanitizers of GCC.
- **Continuous integration:** the Linux and firmware presets are built automatically on each change, so that a change that breaks the firmware is caught at once.

## 10. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Sources were checked on November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | PlotJuggler adds support for MCAP (Foxglove) | MCAP stores schemas with the data and is not tied to ROS; PlotJuggler reads MCAP | https://foxglove.dev/blog/plotjuggler-adds-support-for-mcap |
