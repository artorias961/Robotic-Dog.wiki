# Software Architecture for a Quadruped Robot

This page defines how the robot's firmware and computer software should be structured so that they can be modified later: a layered design with one hardware interface, versioned packets and configuration files, a control rate that can be changed without code changes, monitoring that proves every board is synchronized, logging and replay, and firmware management. It builds on the language and toolchain choices on the Development Environment page and on the communication design on the Trade Study page, section 8.

**As of:** October 31, 2026

**Status:** Planning document. Threshold values marked *proposed* should be confirmed during testing.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Layered architecture](#2-layered-architecture)
3. [Designing for modification](#3-designing-for-modification)
4. [Changing the control rate](#4-changing-the-control-rate)
5. [Synchronization health monitoring](#5-synchronization-health-monitoring)
6. [Logging and replay](#6-logging-and-replay)
7. [Firmware management](#7-firmware-management)
8. [Timing instrumentation and code quality](#8-timing-instrumentation-and-code-quality)
9. [Open decisions and next steps](#9-open-decisions-and-next-steps)
10. [Sources](#10-sources)

---

## 1. Purpose and scope

Research software changes constantly: controllers are replaced, rates are tuned, sensors are added and packet formats grow. An architecture that anticipates these changes keeps each one local, whereas one that hard-codes them spreads every change across the code base. This page covers the structure of the software and the mechanisms that make it observable and changeable; the algorithms themselves are covered on the Simulation and State Estimation page.

## 2. Layered architecture

A layered architecture separates the software into parts that communicate only through defined interfaces, so that one part can be replaced without changing the others. The most important interface is the hardware interface: the estimator and controller exchange the same data structures with it whether it is connected to the simulator or to the real robot, so controllers can be developed and tested in simulation before they touch hardware. Controllers are interchangeable modules behind a common interface, so that a standing controller, a walking controller using model predictive control (MPC) and a learned policy can be swapped. A logger observes the interfaces without changing them. Fig. 1 shows the layers.

```mermaid
flowchart TB
    OP["Operator interface<br/>gamepad · telemetry"]
    PL["Planning and perception<br/>1–30 Hz"]
    CT["Controller, swappable<br/>stand · walk (MPC) · learned policy"]
    ES["State estimator<br/>0.5–1 kHz"]
    HI["Hardware interface<br/>one API for simulator and robot"]
    SIM["Simulator<br/>MuJoCo"]
    HW["Robot<br/>UDP packets to 5 Teensy boards"]
    LOG["Logger<br/>MCAP files"]
    OP --> PL --> CT
    ES --> CT
    CT --> HI
    HI --> ES
    HI --- SIM
    HI --- HW
    HI -.-> LOG
    CT -.-> LOG
    ES -.-> LOG
```

**Fig. 1:** Software layers on the central computer. Solid arrows carry data between layers; dotted arrows are read-only connections to the logger. The hardware interface connects either to the simulator or to the robot.

## 3. Designing for modification

- **Versioned packets.** The first byte of every packet already encodes the packet type and format version (Trade Study page, section 8.2). The computer should refuse to enable the motors if any board reports a version that differs from its own (Requirements page, SW-05).
- **One shared definition.** Packet structs live only in `common/` and are compiled into every build, so a change cannot reach one side only (Development Environment page, section 3).
- **Controllers as states.** A state machine selects the active controller, such as idle, damping, crouch, stand or walk, and every transition passes through defined checks; this also implements the soft stop on the Safety page, section 3.
- **Configuration files.** Rates, gains, limits, network addresses and calibration values are loaded from configuration files at start-up rather than compiled in, and the configuration used is written into every log.
- **Unit tests.** Controller mathematics, filters and packet encoding are tested on the computer with CTest (Development Environment page, section 8).

## 4. Changing the control rate

The robot should be able to change its control rate, for example from 1 kHz to 500 Hz or 2 kHz, through configuration alone (Requirements page, CTL-05). The hub's sync period should therefore be a single configuration parameter, carried in every packet, from which every loop computes its time step; no time step should be written as a constant in the code, as it is in the 1 kHz example loop on the Trade Study page, section 7.3, which adds 1,000,000 ns per cycle. Slower tasks run at fixed divisions of the base rate, such as 500, 250 or 100 Hz, so that they stay aligned with the sync ticks. A new rate changes the bus load, the latency budget and every discrete filter and controller, so each must be re-checked. Table I lists what must be re-checked.

**TABLE I: Items to re-check when the control rate changes**

| Item | Why it changes | Where it is analyzed |
| --- | --- | --- |
| Actuator bus load | Classic CAN already runs at 67–81% load at 1 kHz | Trade Study page, section 4 |
| Network round trip | A 2 kHz loop needs the whole round trip under 0.5 ms | Trade Study page, section 8.5 |
| Filter and observer coefficients | Discrete coefficients depend on the sample interval | Signal Processing page, section 5 |
| Controller gains and MPC horizon | Discrete gains and the horizon length in steps depend on the time step | Simulation and State Estimation page |
| Watchdog thresholds | Thresholds counted in packets or cycles change their meaning in time | Safety page, section 5 |
| CPU load on each processor | Work per second scales with the rate | Section 8 |
| Log volume | Data per second scales with the rate | Section 6 |

## 5. Synchronization health monitoring

Only the hub sends the sync pulse; each leg proves that it received the pulse by reporting, in every packet, the tick number and what its own timer measured. The computer then checks these reports every cycle, and the hub checks its own output. The leg packets proposed below extend the tested packet layout on the Trade Study page, section 8.2, so the change should be made together with a re-test, and slower diagnostic data, such as firmware version and error counters, can travel in a separate status packet at about 10 Hz to keep the 1 kHz packet small. With the proposed fields, a leg state packet grows from 55 to 67 bytes, still about 1% of a 100 Mbit/s link (calculated). Table II lists the proposed fields.

**TABLE II: Proposed synchronization fields in each leg packet**

| Field | Type | Meaning |
| --- | --- | --- |
| `tick` (existing) | uint32 | Number of the sync pulse the samples belong to |
| `sync_stamp` | uint32 | The leg's own timer value at the last captured sync edge |
| `sync_period` | uint32 | Timer counts between the last two sync edges; nominally 150,000 at 150 MHz and 1 kHz |
| `missed_pulses` | uint16 | Pulses missed since start-up |
| `late_cmds` | uint16 | Commands that arrived after the cycle deadline |
| `flags` (existing) | uint16 | Adds bits for synchronized or free-running, damping active, and fault |

The checks in Table III turn these fields into faults. In addition, the hub feeds a copy of its sync output into one of its own input-capture pins, so it detects immediately if the pulse stops being produced (Electronics page, section 4). On the bench, every board should toggle a spare pin at the sync edge, and a multi-channel logic analyzer should measure the skew between boards, which is expected to be tens of nanoseconds (Trade Study Table XVII).

**TABLE III: Synchronization checks and responses (thresholds proposed)**

| Check | Performed by | Threshold | Response |
| --- | --- | --- | --- |
| All five packets carry the same tick | Computer | Any mismatch | Use the newest data and count the event; soft stop after 3 consecutive cycles |
| Spread of packet arrival times within a cycle | Computer | More than 200 µs | Log a warning |
| Measured sync period against nominal | Leg, checked by the computer | Error above ±100 ppm (crystals are about ±20 ppm each) | Set a fault flag |
| Missed pulses | Leg | Any increase; no pulse for 3–5 ms | Warning; after 3–5 ms the leg runs on its own timer and damps (Trade Study page, section 8.6) |
| Leg reports free-running | Computer | Flag set | Soft stop |
| Hub loop-back of its own pulse | Hub | No edge for 2 periods | Fault; legs detect the loss independently |
| Late commands | Leg | More than 1% of cycles | Log a warning |

## 6. Logging and replay

Every run should be recorded completely enough to replay it offline and diagnose a fault after the fact (Requirements page, SW-04). The computer should log every leg and hub packet, every command, the estimator state, the controller mode, the timing statistics of section 5 and the configuration in use. MCAP is a self-contained log format that stores message schemas with the data and is not tied to ROS, and the PlotJuggler visualization tool reads it [1]. Each microcontroller should also keep a ring buffer of its last few hundred cycles in memory, which is sent to the computer after a fault, so that the moments before a fault are captured even if the network failed.

## 7. Firmware management

- **Flashing all boards.** A single VS Code task or script should flash all five boards in sequence, extending the flash tasks on the Development Environment page, section 3.
- **Version reporting.** Each firmware image should embed its version, for example the source-control commit identifier, and report it in the status packet; mismatched versions block motor enable (section 3).
- **Configuration and calibration.** The computer should hold the single copy of each board's configuration and calibration and send it when the robot is enabled, so that a replaced board needs no separate setup.

## 8. Timing instrumentation and code quality

- **Timing:** Zephyr's tracing on the microcontrollers (Trade Study page, section 6.3), `cyclictest` on Linux (Trade Study page, section 7.3), and spare-pin toggles measured with an oscilloscope (Trade Study page, section 8.5).
- **Load:** the execution time of every loop should be measured against its period on each processor.
- **Static checks:** clangd diagnostics in VS Code (Development Environment page, section 3).
- **Runtime checks:** debug builds of the computer code on Linux can use the address and thread sanitizers of GCC to catch memory and threading errors.
- **Continuous integration:** every preset should be built automatically on each change, so that a change that breaks the firmware or the Windows build is caught at once.

## 9. Open decisions and next steps

- [ ] Agree the packet changes in Table II and re-test the packet layout.
- [ ] Define the status packet and its rate.
- [ ] Write the hardware interface for the simulator first, then for the robot.
- [ ] Choose the controller states and the transitions between them.
- [ ] Implement the synchronization checks in Table III and verify them by unplugging the sync wire on the bench.
- [ ] Set up MCAP logging and the flight-recorder ring buffer.

## 10. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Sources were checked on October 31, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | PlotJuggler adds support for MCAP (Foxglove) | MCAP stores schemas with the data and is not tied to ROS; PlotJuggler reads MCAP | https://foxglove.dev/blog/plotjuggler-adds-support-for-mcap |
