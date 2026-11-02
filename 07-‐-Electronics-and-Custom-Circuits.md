# Electronics and Custom Circuits for a Quadruped Robot

This page defines the electronics the quadruped robot needs around its off-the-shelf parts for the first milestone: one carrier board design for the Teensy 4.1, built in a leg variant and a hub variant, and a power panel assembled from off-the-shelf parts. It also covers contact detection, electrical noise, connectors and features that make the boards easy to debug.

**As of:** November 1, 2026

**Status:** Planning document. Part numbers are chosen during schematic design.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Board set](#2-board-set)
3. [Carrier board](#3-carrier-board)
4. [Power panel](#4-power-panel)
5. [Contact detection](#5-contact-detection)
6. [Electrical noise, grounding and connectors](#6-electrical-noise-grounding-and-connectors)
7. [Design for debugging](#7-design-for-debugging)
8. [Sources](#8-sources)

---

## 1. Purpose and scope

A Teensy 4.1 cannot connect directly to the actuators, the network, the sync wire or the motor bus: each connection needs transceivers, connectors or protection. One small printed circuit board, used five times, gives repeatable assembly, locking connectors and fewer intermittent faults than breakout modules wired by hand. A single design halves the schematic, layout and review work of separate leg and hub boards.

## 2. Board set

**TABLE I: Electronics for the first milestone**

| Item | Quantity | Main functions | Main interfaces |
| --- | --- | --- | --- |
| Carrier board, leg variant | 4 | Holds a leg Teensy; connects it to its three actuators, the network and the sync wire | Three CAN ports, Ethernet, sync input, logic power |
| Carrier board, hub variant | 1 | Same board with the IMU, the sync drivers and the monitoring inputs fitted | Ethernet, SPI to the IMU, sync output to 4 legs, bus voltage and current, e-stop input |
| Power panel | 1 | Fuses, motor contactor, regeneration clamp, DC-DC converters and current sensing, from off-the-shelf modules | Supply input, 4 leg motor branches, logic branch, e-stop contactor control |

## 3. Carrier board

Every carrier board provides:

- **A socket for the Teensy 4.1**, so that a failed board can be replaced without soldering.
- **Three CAN transceivers**, one per actuator, because one actuator per CAN port keeps the actuator exchange within the 1 ms cycle (Trade Study page, section 4). Footprints are fitted on the hub variant but left empty.
- **An Ethernet jack with magnetics** for the Teensy's built-in Ethernet interface, which needs an external jack.
- **A sync interface**: on the leg variant, a differential receiver such as an RS-485 transceiver, followed by an input with hysteresis into a timer input-capture pin; on the hub variant, a differential driver for each leg's twisted pair (Trade Study page, section 8.5).
- **A protected power input**: fuse, reverse-polarity protection and transient-voltage suppression, followed by local regulation for the transceivers.
- **On the hub variant only:** the body IMU (TDK ICM-42688-P on SPI) mounted rigidly near the body's center of mass, inputs for the motor-bus voltage and current, and an emergency-stop input that reports the contactor state.
- **Debugging features** as listed in section 7.

## 4. Power panel

The power panel implements Fig. 1 of the Power System page from off-the-shelf parts on a mounting plate: a main fuse, the regeneration clamp and brake resistor, the motor contactor opened by the emergency stop, a fuse on each leg's motor branch and on the logic branch, DC-DC converters for the Teensy boards, switch and computer, and current sensing on the motor bus with a voltage divider to the hub. A custom power distribution board, with pre-charge for battery operation, can replace it later.

## 5. Contact detection

The gait switches between swing and stance on contact, so each leg must know when its foot touches the ground. For the first milestone, contact is estimated on the leg microcontroller from joint torque and position, which needs no extra hardware. On the Solo robot, a dedicated 10 g foot sensor triggered at 3 N within 3 ms, whereas detection from motor current needed about 31 ms to avoid false detections [1]. That delay is acceptable for a slow trot with a fixed gait timing; a dedicated foot sensor is added later if faster gaits or the state estimator need it, and the foot design leaves room for one (Mechanical Design page, section 5).

## 6. Electrical noise, grounding and connectors

The actuators' drivers switch high currents tens of thousands of times per second, and this switching couples noise into nearby signal wires. The following practices are applied:

- Twisted pairs and differential signaling for CAN and the sync wire.
- A planned grounding scheme in which motor return currents do not flow through signal grounds.
- Motor power cables routed away from signal cables and crossing them at right angles where they must cross.
- Locking connectors with strain relief everywhere, and latching Ethernet cables.
- An analog low-pass filter ahead of any analog-to-digital converter input, so that noise above half the sample rate does not fold into the measurement.

## 7. Design for debugging

- Test points on every power rail and on the sync and CAN signals.
- A spare GPIO pin brought to a test point on every board, for timing measurements with an oscilloscope (Trade Study page, section 8.4).
- Access to the UART on pins 0 and 1, which carries Zephyr's console and log output (Development Environment page, section 3).
- A Teensy program button that remains reachable on the assembled robot, or a remote button wired in parallel, since the button must be pressed before each flash.
- Labeled connectors and status LEDs for power, network, sync and fault.

## 8. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Sources were checked on November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | 10 g foot sensor triggers at 3 N within 3 ms; about 31 ms from motor current | https://arxiv.org/pdf/1910.00093 |
