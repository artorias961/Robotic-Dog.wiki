# Requirements for a Quadruped Robot

This page lists the requirements of the first milestone: the robot stands, walks statically and trots at 0.5 m/s indoors while hanging from a gantry, with power and commands carried by a tether. Each requirement has a measurable value and a verification method, so that every design choice and test can be checked against it.

**As of:** November 1, 2026

**Status:** Planning document. Requirements marked Proposed or Open need a decision (Plan and Status page, section 3).

## Contents

1. [Purpose and conventions](#1-purpose-and-conventions)
2. [Mission and performance](#2-mission-and-performance)
3. [Physical](#3-physical)
4. [Control, timing and communication](#4-control-timing-and-communication)
5. [Sensing](#5-sensing)
6. [Power](#6-power)
7. [Safety](#7-safety)
8. [Software](#8-software)
9. [Cost](#9-cost)
10. [Deferred requirements](#10-deferred-requirements)
11. [Sources](#11-sources)

---

## 1. Purpose and conventions

A requirement states what the robot must do, how well, and how compliance will be checked, without prescribing how the design achieves it. Each requirement has an identifier, such as PERF-01, so that tests can refer to it. "Shall" marks a mandatory requirement and "should" a goal that may be traded against cost or schedule. The verification method is test (T), analysis (A), inspection (I) or demonstration (D). Status is Set when an earlier decision fixes the value, Proposed when a starting value is suggested, and Open when no value has been chosen. Design decisions, such as twelve actuators, plain C++ without ROS, Zephyr and the toolchain, are recorded on the Trade Study and Development Environment pages rather than as requirements.

## 2. Mission and performance

The values are deliberately modest for a first prototype. For comparison, Stanford Doggo trotted at 0.9 m/s [1], and MIT's Mini Cheetah reaches 8.8 km/h (2.4 m/s) and turns at 5 rad/s [2].

**TABLE I: Mission and performance requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| MIS-01 | The robot shall walk on level indoor floors. | Concrete, tile and low-pile carpet | First development environment | D | Proposed |
| MIS-04 | The robot shall be commanded by an operator. | Gamepad commands at 10–50 Hz | Link and gamepad to be chosen (Plan and Status page, question Q-4) | D | Proposed |
| PERF-01 | The robot shall trot on level ground at a minimum steady speed while on a harness. | 0.5 m/s; goal 1.0 m/s | Below the 0.9 m/s of Stanford Doggo [1] | T | Proposed |
| PERF-02 | The robot shall turn in place. | 1 rad/s | Well below the 5 rad/s of Mini Cheetah [2] | T | Proposed |

## 3. Physical

The mass limit is the most important number on this page, because it sets the torque every knee and hip must deliver (Mechanical Design page, section 3).

**TABLE II: Physical requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| PHY-01 | The total mass, including a later battery and lidar, shall not exceed a limit. | 12 kg | Knee-torque check (Mechanical Design page, section 3) | I | Proposed |
| PHY-04 | The robot shall survive a fall from standing height onto the gantry's catch without structural damage. | Repeated falls | Falls are certain during development; Mini Cheetah's frame is built for them [2] | T | Proposed |

## 4. Control, timing and communication

These values follow from the timing analysis on the Trade Study page, sections 4 and 8.

**TABLE III: Control, timing and communication requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| CTL-01 | Joint impedance control shall run on each leg microcontroller, with every actuator commanded every cycle. | 1 kHz, jitter below 50 µs | Trade Study page, section 4 | T | Set |
| CTL-02 | Each leg shall exchange one state packet and one command packet with the computer every cycle, and the actuator replies to that command shall arrive within the same cycle. | 1 kHz over 100 Mb/s Ethernet with UDP; sync edge to actuator reply within 1 ms | Trade Study page, section 8.4 (419–717 µs estimated) | T | Proposed |
| CTL-03 | The hub shall distribute a sync pulse to every leg. | 1 kHz; skew between legs below 1 µs | Trade Study page, section 8.5 (tens of nanoseconds expected) | T | Proposed |
| CTL-06 | A leg shall switch to damping when commands stop arriving. | After 3 consecutive missed packets; the last command is reused for at most 2 cycles | Trade Study page, section 8.3 | T | Proposed |
| CTL-07 | A leg shall fall back to its own timer and damp when sync pulses stop. | After 3–5 ms without a pulse | Trade Study page, section 8.5 | T | Set |

## 5. Sensing

**TABLE IV: Sensing requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| SEN-01 | A raw 6-axis body IMU shall be sampled by the hub. | 1–4 kHz | Trade Study page, section 6.2 | T | Set |
| SEN-05 | Joint positions shall be known at power-up without a homing motion. | Absolute joint angle | Avoids moving the legs before the controller is ready; depends on the actuator encoder (Plan and Status page, question Q-2) | I | Open |

## 6. Power

**TABLE V: Power requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| PWR-01 | The motor-bus voltage, including regeneration, shall stay below the actuator's maximum input. | Bench supply at or below 48 V, a later battery at or below 50.4 V when full; peaks below 56 V | GDS68 driver rated 12–56 V [3]; Power System page, section 3 | T | Proposed |
| PWR-03 | Motor power and logic power shall be on separate, individually fused branches. | Emergency stop removes motor power only | Keeps the computers logging during a stop | I | Proposed |
| PWR-04 | Regenerated energy shall not raise the bus voltage above any component rating. | Measured during hard deceleration | Power System page, section 4 | T | Proposed |

## 7. Safety

**TABLE VI: Safety requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| SAF-01 | A hardware emergency stop shall remove motor power independently of all software. | Physical and wireless buttons | Safety page, section 4 | T | Proposed |
| SAF-02 | A software soft stop shall bring the robot to a damped, crouched posture before power is removed. | Damping, then crouch | Removing power from a walking robot causes an uncontrolled fall [4] | T | Proposed |
| SAF-03 | Each leg microcontroller shall enforce joint-angle, current and temperature limits and report each actuator's temperature in every packet. | Limits stored per joint | Trade Study page, sections 8.1 and 8.2 | T | Set |
| SAF-04 | Every processor shall run a watchdog that places the legs in a safe state on a fault. | At each level | Safety page, section 5 | T | Proposed |
| SAF-05 | Until walking is validated, the robot shall be tested on a gantry or harness. | All walking tests of this milestone | Safety page, section 6 | I | Proposed |

## 8. Software

**TABLE VII: Software requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| SW-04 | Every powered run shall be logged with timestamps for replay. | All packets, commands, controller mode and configuration | Software Architecture page, section 7 | D | Proposed |
| SW-05 | Every packet shall carry a format version, and mismatched versions shall stop the motors from being enabled. | Version byte | Software Architecture page, section 3 | T | Proposed |
| SW-06 | The same controller code shall run against the simulator and the real robot. | One hardware interface | Software Architecture page, section 2 | D | Proposed |

## 9. Cost

**TABLE VIII: Cost requirement**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| COST-02 | The total cost of the first milestone, including the frame, boards, power parts and fixtures, shall stay within the project budget. | Budget to be set (Plan and Status page, section 1) | Priced hardware is $3,496.27 (Trade Study page, section 10) | A | Open |

## 10. Deferred requirements

These identifiers are kept so that numbering stays stable; their October 31 values are in the wiki history and return when the work they cover starts: MIS-02 (outdoor walking), MIS-03 (temperature range), MIS-05 (autonomous navigation), PERF-03 to PERF-08 (slope, obstacles, payload, run time, push recovery, self-righting), PHY-03 (body size), PHY-05 (tool-free battery), SEN-02 (depth camera), SEN-03 (lidar), SEN-04 (5 ms foot contact), PWR-02 (battery energy), PWR-05 (battery monitoring), SAF-06 (laser eye safety), SW-03 (Windows builds) and COST-01. PHY-02, CTL-04, CTL-05, SW-01 and SW-02 were design decisions and now live on the Trade Study, Software Architecture and Development Environment pages; SEN-06 is part of SAF-03.

## 11. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Sources were checked on November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Stanford Doggo: an open-source, quasi-direct-drive quadruped (arXiv) | 0.9 m/s steady speed | https://arxiv.org/pdf/1905.04254 |
| 2 | Mini Cheetah (Robots Guide) | 9 kg; 8.8 km/h; 5 rad/s turning; aluminum frame with plastic protectors | https://robotsguide.com/robots/minicheetah |
| 3 | SteadyWin GIM8108-8 listing (AIFITLAB) | GDS68 driver: 48 V nominal, 12–56 V | https://aifitlab.com/products/steadywin-gim8108-8-planetary-reducer-servo-motor |
| 4 | Toward certified functional safety for industrial humanoid robots: the fail-passive gap and a feasibility study (arXiv) | Removing power from a walking robot causes an uncontrolled fall; the safe state must be actively held | https://arxiv.org/pdf/2608.02809 |
