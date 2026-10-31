# Requirements for a Quadruped Robot

This page lists the requirements that the quadruped robot must meet, so that every design choice on the other pages can be checked against a measurable target. Values already fixed by earlier decisions are taken from the Trade Study and Development Environment pages; values marked *proposed* are starting targets that should be confirmed or changed before mechanical design begins.

**As of:** October 31, 2026

**Status:** Planning document. Requirements marked Proposed or Open need a decision.

## Contents

1. [Purpose and conventions](#1-purpose-and-conventions)
2. [Mission and operating environment](#2-mission-and-operating-environment)
3. [Performance](#3-performance)
4. [Physical](#4-physical)
5. [Control, timing and communication](#5-control-timing-and-communication)
6. [Sensing](#6-sensing)
7. [Power](#7-power)
8. [Safety](#8-safety)
9. [Software and development](#9-software-and-development)
10. [Cost](#10-cost)
11. [Next steps](#11-next-steps)
12. [Sources](#12-sources)

---

## 1. Purpose and conventions

A requirement states what the robot must do, how well, and how compliance will be checked, without prescribing how the design achieves it. Requirements come first because the actuators, battery and frame cannot be sized without a target mass, speed, payload and run time, and because the hardware budget on the Trade Study page excludes the battery, frame, feet, wiring and other items whose size depends on these targets. Each requirement on this page has an identifier, such as PERF-01, so that tests and design documents can refer to it. The word "shall" marks a mandatory requirement and "should" marks a goal that may be traded against cost or schedule. Each requirement also names its verification method: test (T), analysis (A), inspection (I) or demonstration (D). Its status is Set when an earlier decision already fixes it, Proposed when a starting value is suggested here, and Open when no value has been chosen.

## 2. Mission and operating environment

The mission requirements define where the robot operates and how it is commanded, which in turn sets the sensors, sealing and software it needs. Table I lists them.

**TABLE I: Mission and operating-environment requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| MIS-01 | The robot shall walk on level indoor floors. | Concrete, tile and low-pile carpet | First development environment | D | Proposed |
| MIS-02 | The robot should walk outdoors on paved paths and short grass in dry weather. | Dry conditions only | Decides whether outdoor sealing and the Livox Mid-360 are needed (Trade Study page, section 9.3) | D | Proposed |
| MIS-03 | The robot shall operate within an ambient temperature range. | 5–35 °C | Covers indoor and fair-weather outdoor use; battery charging limits apply separately | T | Proposed |
| MIS-04 | The robot shall be commanded by an operator over Wi-Fi. | Gamepad commands at 10–50 Hz | Teleoperation rate in Trade Study Table II | D | Set |
| MIS-05 | The robot should navigate autonomously in a mapped area. | Lidar localization in a saved map | Trade Study page, section 9.6 | D | Proposed |

## 3. Performance

Performance requirements state how fast, how far and how robustly the robot moves. The proposed values are deliberately modest for a first prototype; for comparison, Stanford Doggo trotted at 0.9 m/s [1] and MIT's Mini Cheetah reaches 8.8 km/h (2.4 m/s) and turns at 5 rad/s on a 120 Wh battery that lasts 30 minutes to 2 hours [2]. Table II lists the performance requirements.

**TABLE II: Performance requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| PERF-01 | The robot shall trot on level ground at a minimum steady speed. | 0.5 m/s; goal 1.0 m/s | Below the 0.9 m/s of Stanford Doggo [1] for a first prototype | T | Proposed |
| PERF-02 | The robot shall turn in place. | 1 rad/s | Well below the 5 rad/s of Mini Cheetah [2] | T | Proposed |
| PERF-03 | The robot should climb a slope. | 10° | Ramps in buildings | T | Open |
| PERF-04 | The robot should step over an obstacle. | 5 cm | Door thresholds and cables | T | Open |
| PERF-05 | The robot shall carry a payload in addition to its own sensors. | 1 kg | Allows extra sensors or a small arm later | T | Open |
| PERF-06 | The robot shall walk continuously on one battery charge. | 30 min | Lower end of Mini Cheetah's 30 min–2 h [2] | T | Proposed |
| PERF-07 | The robot should recover from a lateral push while standing. | To be set after first tests | Robustness goal | T | Open |
| PERF-08 | The robot should right itself after a fall. | Goal | Mini Cheetah operates upside down [2] | D | Open |

## 4. Physical

Physical requirements bound the robot's size, mass and construction. The mass limit is the most important number on this page, because it sets the torque that every knee and hip must deliver; the knee-torque check on the Mechanical Design page shows that 12 kg keeps the static knee torque near 80% of the rated torque of the selected actuator. Table III lists the physical requirements.

**TABLE III: Physical requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| PHY-01 | The total mass, including battery and sensors, shall not exceed a limit. | 12 kg | Knee-torque check (Mechanical Design page, section 3) | I | Proposed |
| PHY-02 | The robot shall have three actuated joints per leg. | 12 actuators | Trade Study Table I | I | Set |
| PHY-03 | The body size shall be comparable to that of Mini Cheetah. | About 48 × 27 × 30 cm [2] | Final size follows from the chosen leg length | I | Open |
| PHY-04 | The robot shall survive a fall from standing height without structural damage. | Repeated falls | Mini Cheetah's frame is built for high-impact falls [2] | T | Proposed |
| PHY-05 | The battery should be removable without tools. | Under 1 min | Fast battery changes during testing | D | Proposed |

## 5. Control, timing and communication

These requirements are largely set by the timing analysis and link selection on the Trade Study page, and they are restated here so that tests can refer to them by identifier. Table IV lists them.

**TABLE IV: Control, timing and communication requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| CTL-01 | Joint impedance control shall run on each leg microcontroller. | 1–2 kHz, jitter below 50 µs | Trade Study Table II | T | Set |
| CTL-02 | Each leg shall exchange one state packet and one command packet with the computer every cycle. | 1 kHz over 100 Mbit/s Ethernet with UDP; round trip within one cycle | Trade Study page, section 8 | T | Set |
| CTL-03 | The hub shall distribute a sync pulse to every leg. | 1 kHz, jitter below 100 ns | Trade Study Table II | T | Set |
| CTL-04 | Balance and whole-body control shall run on the computer. | 0.5–1 kHz, jitter below 100 µs | Trade Study Table II | T | Set |
| CTL-05 | The control rate shall be changeable through configuration, without code changes. | Base rate set by the sync period | Software Architecture page, section 4 | D | Proposed |
| CTL-06 | A leg shall switch to damping when commands stop arriving. | After 3 consecutive missed packets | Trade Study Table XIV | T | Proposed |
| CTL-07 | A leg shall fall back to its own timer when sync pulses stop. | After 3–5 ms without a pulse | Trade Study page, section 8.6 | T | Set |

## 6. Sensing

Sensing requirements state what the robot must measure about itself and its surroundings, at what rate and with what delay. Table V lists them.

**TABLE V: Sensing requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| SEN-01 | A raw 6-axis body IMU shall be sampled by the hub. | 1–4 kHz | Trade Study page, section 6.2 | T | Set |
| SEN-02 | A depth camera shall view the ground ahead for foot placement. | 0.3–2 m ahead | Trade Study page, section 9.4 | T | Set |
| SEN-03 | A 3D lidar with a built-in IMU shall support localization. | Meets the requirements in Trade Study Table XXII | Trade Study page, sections 9.2–9.4 | A | Set |
| SEN-04 | Foot contact shall be detected within a maximum delay. | 5 ms | A dedicated sensor reached 3 ms, against about 31 ms from motor current [3] | T | Proposed |
| SEN-05 | Joint positions shall be known at power-up without a homing motion. | Absolute position | Avoids moving the legs before the controller is ready | I | Open |
| SEN-06 | Each actuator shall report its temperature. | Every packet | The `temp` field of the leg state packet (Trade Study page, section 8.2) | T | Set |

## 7. Power

Power requirements ensure that the battery delivers the energy and peak current the robot needs and that the electrical system protects itself. Table VI lists them; the Power System page describes how they are met.

**TABLE VI: Power requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| PWR-01 | The motor bus voltage shall suit the selected actuators at full battery charge. | 48 V class; the maximum charged voltage within the actuator rating | Actuator supply in Trade Study Table III | A | Proposed |
| PWR-02 | The usable battery energy shall support PERF-06 with margin. | To be calculated from the measured average power | Power System page, section 3 | A, T | Open |
| PWR-03 | Motor power and logic power shall be on separate, individually fused branches. | Emergency stop removes motor power only | Keeps the computers logging during a stop | I | Proposed |
| PWR-04 | Regenerated energy shall not raise the bus voltage above any component rating. | Measured during hard landings | Power System page, section 5 | T | Proposed |
| PWR-05 | The hub shall monitor battery voltage, current and temperature. | 1–10 Hz | Trade Study Table II | T | Set |

## 8. Safety

Safety requirements protect people, the robot and the surroundings, and the Safety page explains the reasoning behind them. Table VII lists them.

**TABLE VII: Safety requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| SAF-01 | A hardware emergency stop shall remove motor power independently of all software. | Physical and wireless buttons | Safety page, section 4 | T | Proposed |
| SAF-02 | A software soft stop shall bring the robot to a damped, crouched posture before power is removed. | Damping, then crouch | Cutting power to a walking robot causes an uncontrolled fall [4] | T | Proposed |
| SAF-03 | Each leg microcontroller shall enforce joint-angle, current and temperature limits. | Limits stored per joint | Trade Study Table XIV | T | Set |
| SAF-04 | Every processor shall run a watchdog that places the legs in a safe state on a fault. | At each level | Safety page, section 5 | T | Proposed |
| SAF-05 | Until walking is validated, the robot shall be tested on a gantry or harness. | All early walking tests | Safety page, section 6 | I | Proposed |
| SAF-06 | All lasers shall be eye-safe. | Class 1 (IEC 60825-1) | Trade Study page, section 9.3 | I | Set |

## 9. Software and development

These requirements record the software decisions made on the Trade Study and Development Environment pages, together with the practices that keep the software maintainable. Table VIII lists them.

**TABLE VIII: Software and development requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| SW-01 | All software shall be written in plain C++ without ROS. | No ROS dependency | Trade Study page | I | Set |
| SW-02 | Firmware shall use Zephyr with C++23; computer and shared code shall use C++20. | Zephyr 4.5 or later | Development Environment page, section 2 | I | Set |
| SW-03 | All code shall build in VS Code on Linux and Windows with CMake and Ninja. | GCC on Linux, MSVC on Windows | Development Environment page | D | Set |
| SW-04 | All sensor data, commands and timing statistics shall be logged with timestamps for replay. | Every run | Software Architecture page, section 6 | D | Proposed |
| SW-05 | Every packet shall carry a format version, and mismatched versions shall stop the robot from starting. | Version byte | Software Architecture page, section 3 | T | Proposed |
| SW-06 | The same controller code shall run against the simulator and the real robot. | One hardware interface | Software Architecture page, section 2 | D | Proposed |

## 10. Cost

The recommended hardware build on the Trade Study page costs $4,026.98 but excludes the battery, frame, feet, foot-contact sensors, actuator-bus transceivers, cables, connectors and power electronics, so the total budget must include an allowance for them. Table IX lists the cost requirements.

**TABLE IX: Cost requirements**

| ID | Requirement | Value | Source or rationale | Verification | Status |
| --- | --- | --- | --- | --- | --- |
| COST-01 | The listed hardware for the recommended build shall stay within its estimate. | $4,026.98 | Trade Study Table XXVI | A | Set |
| COST-02 | The total budget shall include the items excluded from the Trade Study estimate. | To be estimated | Battery, frame, feet, circuit boards, wiring and test equipment | A | Open |

## 11. Next steps

- [ ] Confirm or change every Proposed value, starting with PHY-01 (mass), PERF-01 (speed) and PERF-06 (run time).
- [ ] Decide the Open items: PERF-03 to PERF-05, PERF-07, PERF-08, PHY-03, SEN-05, PWR-02 and COST-02.
- [ ] Re-run the knee-torque check on the Mechanical Design page once leg lengths are chosen.
- [ ] Link each test in the Test Plan to the requirement identifiers it verifies.

## 12. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Sources were checked on October 31, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Stanford Doggo: an open-source, quasi-direct-drive quadruped (arXiv) | 0.9 m/s steady speed; 3:1 belt drive with plastic pulleys; coaxial linkage with continuous rotation; relay and push-button emergency stop; belt tension maintenance | https://arxiv.org/pdf/1905.04254 |
| 2 | Mini Cheetah (Robots Guide) | 9 kg; 48 × 27 × 30 cm; 8.8 km/h; 5 rad/s turning; 120 Wh battery lasting 30 min–2 h; aluminum frame with plastic protectors; operates upside down | https://robotsguide.com/robots/minicheetah |
| 3 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | Solo electronics; foot sensor triggers at 3 N within 3 ms versus about 31 ms from motor current; belt chosen over spur gears; cable routing limits joints to about three turns; motor-side encoders; tethered power | https://arxiv.org/pdf/1910.00093 |
| 4 | Toward certified functional safety for industrial humanoid robots: the fail-passive gap and a feasibility study (arXiv) | Removing power from a walking robot causes an uncontrolled fall; the safe state must be actively held; controlled stop | https://arxiv.org/pdf/2608.02809 |
