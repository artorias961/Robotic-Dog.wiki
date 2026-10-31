# Electronics and Custom Circuits for a Quadruped Robot

This page defines the custom circuit boards the quadruped robot needs around its off-the-shelf parts: a carrier board for each leg's Teensy 4.1, a hub board, and a power distribution board. It also covers foot-contact sensing, electrical noise, connectors and features that make the boards easy to debug. The boards connect the components selected on the Trade Study page and implement the power architecture on the Power System page.

**As of:** October 31, 2026

**Status:** Planning document. Part numbers are to be chosen during schematic design.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Board set](#2-board-set)
3. [Leg carrier board](#3-leg-carrier-board)
4. [Hub board](#4-hub-board)
5. [Power distribution board](#5-power-distribution-board)
6. [Foot-contact sensing](#6-foot-contact-sensing)
7. [Electrical noise, grounding and connectors](#7-electrical-noise-grounding-and-connectors)
8. [Design for debugging](#8-design-for-debugging)
9. [Open decisions and next steps](#9-open-decisions-and-next-steps)
10. [Sources](#10-sources)

---

## 1. Purpose and scope

A Teensy 4.1 cannot connect directly to the actuators, the network, the sync wire or the battery: each connection needs transceivers, connectors, protection or signal conditioning. Building these as small custom printed circuit boards, rather than wiring breakout modules by hand, gives repeatable assembly, locking connectors and fewer intermittent faults on a robot that vibrates. This page lists what each board must contain; schematics and layouts will follow from it.

## 2. Board set

The robot needs three kinds of custom board, which together carry every connection between the Teensy boards, the actuators, the sensors and the battery. Table I lists them with their main functions.

**TABLE I: Custom boards**

| Board | Quantity | Main functions | Main interfaces |
| --- | --- | --- | --- |
| Leg carrier board | 4 | Holds a leg Teensy; connects it to the leg's actuators, the network, the sync wire and the foot sensor | CAN to 3 actuators, Ethernet, sync input, foot-sensor input, logic power |
| Hub board | 1 | Holds the hub Teensy, the body IMU and the sync output; monitors the battery and the emergency stop | Ethernet, SPI to the IMU, sync output to 4 legs, battery and e-stop inputs |
| Power distribution board | 1 | Pre-charge, motor contactor, fuses, DC-DC converters and current sensing | Battery input, 4 leg motor branches, logic branch, e-stop contactor control |

## 3. Leg carrier board

Each leg carrier board should provide:

- **A socket for the Teensy 4.1**, so that a failed board can be replaced without soldering.
- **CAN transceivers** for the actuator bus; the Teensy 4.1 has three CAN controllers, and with classic-CAN actuators each leg should be split across two of them to keep the bus load acceptable (Trade Study page, section 4).
- **An Ethernet jack with magnetics** for the Teensy's built-in Ethernet interface, which needs an external jack (Trade Study page, section 6.1).
- **A differential receiver for the sync wire**, such as an RS-485 transceiver, followed by an input with hysteresis, so that motor noise cannot create a false edge (Trade Study page, section 8.6); its output goes to a timer input-capture pin.
- **A protected power input**: fuse, reverse-polarity protection and transient-voltage suppression, followed by local regulation for the transceivers.
- **A foot-sensor input** with an anti-aliasing filter ahead of the analog-to-digital converter (section 6; Signal Processing page, section 2).
- **An optional leg IMU**, for which the leg state packet already has fields (Trade Study page, section 8.2).
- **Debugging features** as listed in section 8.

## 4. Hub board

The hub board should provide:

- **A Teensy 4.1 and Ethernet jack**, as on the leg boards.
- **The body IMU** (TDK ICM-42688-P on SPI), mounted rigidly near the body's center of mass (Trade Study page, section 6.2).
- **A sync output driver**: the hub's timer output drives a differential transmitter for each leg's twisted pair, and a copy of the output loops back into one of the hub's own input-capture pins so that the hub can confirm the pulse is being produced (Software Architecture page, section 5).
- **Battery monitoring inputs** for bus voltage, current and battery temperature (Power System page, section 8).
- **An emergency-stop input** that reports the contactor state to software (Safety page, section 4).
- **Status indicators**, such as LEDs for power, network, sync and fault.

## 5. Power distribution board

The power distribution board implements the architecture in Fig. 1 of the Power System page:

- Main fuse, pre-charge resistor and switch, and the motor contactor opened by the emergency stop (Power System page, section 6).
- A fuse on each leg's motor branch and on the logic branch.
- DC-DC converters for the Teensy boards, network switch, computer and sensors.
- Current sensing on the motor bus and the logic branch, and a bus-voltage output to the hub.
- Connection points for a brake resistor or regeneration clamp (Power System page, section 5).

## 6. Foot-contact sensing

Knowing when each foot touches the ground is central to legged control: the gait switches between swing and stance on contact, and the state estimator uses stance feet as stationary reference points (Simulation and State Estimation page, section 5). Contact can be inferred from the motor currents, since a foot that meets the ground loads its joints, or measured directly with a sensor in the foot. Inference needs no extra hardware but must use a high threshold to avoid false detections, which delays it. On the Solo robot, a dedicated 10 g foot sensor triggered reliably at 3 N within 3 ms of contact over a 270° range, whereas detection from motor current needed about 31 ms [1]. Table II compares these approaches.

A dedicated foot sensor should be fitted, with the motor-current estimate kept as a cross-check, because the faster detection helps both the gait and the estimator; the cost is a sensor and its wiring in each foot, which has not been priced. Motor-current inference alone is the runner-up, adequate for slow gaits and early testing.

**TABLE II: Foot-contact sensing approaches**

| Approach | Cost | Detection delay | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| Dedicated sensor in the foot | Not priced | About 3 ms at 3 N [1] | Fast and reliable; 270° sensing range on the Solo design [1] | Wiring through the leg; the foot wears and must be replaceable | ●●● |
| Inference from motor current | $0 | About 31 ms [1] | No extra hardware | Slow; a lower threshold causes false detections [1] | ●●○ |
| Sensor with a current-based cross-check | Same as the sensor | About 3 ms | Detects a failed sensor; best overall reliability | Most software and wiring | ●●● |

## 7. Electrical noise, grounding and connectors

The actuators' drivers switch high currents tens of thousands of times per second, and this switching couples noise into nearby signal wires. The following practices should be applied:

- Twisted pairs and differential signaling for CAN, the sync wire and any long sensor run (Trade Study page, section 8.6).
- A planned grounding scheme in which motor return currents do not flow through signal grounds.
- Motor power cables routed away from signal cables and crossing them at right angles where they must cross.
- Locking connectors with strain relief everywhere; latching Ethernet cables, as recommended on the Trade Study page, section 8.4.

## 8. Design for debugging

Boards should be built to make faults visible:

- Test points on every power rail and on the sync, CAN and foot-sensor signals.
- A spare GPIO pin brought to a test point on every board for timing measurements with an oscilloscope (Trade Study page, section 8.5).
- Access to the UART on pins 0 and 1, which carries Zephyr's console and log output (Development Environment page, section 3).
- A Teensy program button that remains reachable on the assembled robot, or a remote button wired in parallel, since the button must be pressed before each flash (Development Environment page, section 3).
- Labeled connectors and status LEDs.

## 9. Open decisions and next steps

- [ ] Choose the CAN transceivers, differential sync transceivers, Ethernet jacks and connectors.
- [ ] Decide whether each leg carries its own IMU.
- [ ] Choose or design the foot-contact sensor and its connector.
- [ ] Draw the schematics for the three boards and review them against this page.
- [ ] Define the grounding scheme and cable routes with the Mechanical Design page.

## 10. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Sources were checked on October 31, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | Solo electronics; foot sensor triggers at 3 N within 3 ms versus about 31 ms from motor current; belt chosen over spur gears; cable routing limits joints to about three turns; motor-side encoders; tethered power | https://arxiv.org/pdf/1910.00093 |
