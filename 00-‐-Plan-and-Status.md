# Plan and Status

This page holds the first milestone, the plan to reach it, the open questions, the main risks, the budget and the decision log. It replaces the To-Do and Project Management pages; every action item lives here and only here.

**As of:** November 1, 2026

**Status:** Working page. Items are ticked by editing this page; decisions are recorded in section 8.

## Contents

1. [Milestone and constraints](#1-milestone-and-constraints)
2. [Phases](#2-phases)
3. [Checklist](#3-checklist)
4. [Open questions](#4-open-questions)
5. [Risks](#5-risks)
6. [Budget](#6-budget)
7. [Later work](#7-later-work)
8. [Decision log](#8-decision-log)

---

## 1. Milestone and constraints

**First milestone:** the robot stands, walks statically and trots at 0.5 m/s on a level indoor floor while hanging from a gantry, with power and commands carried by a tether.

The minimum viable robot for that milestone is a quadruped of 12 kg or less with 12 SteadyWin GIM8108-8 actuators, four leg Teensy 4.1 boards each driving one actuator per CAN port, a hub Teensy 4.1 with the body IMU and the sync output, an 8-port switch, a Linux computer with a real-time kernel (the Jetson, or a laptop on the tether), a current-limited bench supply at or below 48 V with a regeneration clamp, fused branches, a hardware emergency stop, a frame with belt-driven knees, and a gantry. Its software is the Zephyr leg and hub firmware, one C++20 process with the hardware interface, stand, walk and heuristic trot controllers, an IMU orientation estimate, and logging. It is verified by test stages 0–5 on the Test Plan page.

**TABLE I: Project constraints**

| Constraint | Value |
| --- | --- |
| Team: number of people and skills | To be filled |
| Time available: hours per week, months, hard deadline | To be filled |
| Budget (Requirements page, COST-02) | To be filled |
| Purpose, and who requires IEEE format | To be filled |

## 2. Phases

**TABLE II: Phases of work**

| Phase | Work | Output | Depends on |
| --- | --- | --- | --- |
| 1 | Confirm the requirements and the actuator | Requirements decided; one or two actuators tested on the stand | — |
| 2 | Mechanical concept | Leg lengths, belt ratio, mass budget, torque check (Mechanical Design page) | Phase 1 |
| 3 | Power and safety design | Bench supply, regeneration clamp, emergency stop, watchdogs (Power System and Safety pages) | Phase 1 |
| 4 | Electronics | Carrier board and power panel (Electronics page) | Phase 3 |
| 5 | Software skeleton and simulation | Firmware foundations, hardware interface, logging, MuJoCo model | Phase 1; runs in parallel with phases 2–4 |
| 6 | Bench bring-up | Test stages 0–2 passed (Test Plan page) | Phases 4 and 5 |
| 7 | Integration and walking | Test stages 3–5 passed | Phase 6 |

## 3. Checklist

**Phase 1: requirements and actuator**

- [ ] **M-01** Fill in Table I and confirm the milestone.
- [ ] **M-02** Decide every Proposed and Open value on the Requirements page, starting with PHY-01 (12 kg) and PERF-01 (0.5 m/s).
- [ ] **M-03** Order one or two GIM8108-8 with the GDS68 driver and the dual-encoder option at the regular price; obtain the CAN protocol document; confirm the 56 V limit and the power-up angle (Q-1, Q-2).
- [ ] **M-04** Run test stage 1 on those actuators before ordering the other ten.

**Phase 2: mechanical concept**

- [ ] **M-05** Choose the leg segment lengths and the knee belt ratio, and repeat the knee-torque check (Mechanical Design page, section 3).
- [ ] **M-06** Start the mass budget and weigh every part on arrival.
- [ ] **M-07** Design the feet, the frame (bumpers, removable leg modules, gantry points, reserved battery bay and lidar mount) and the cable paths.

**Phase 3: power and safety**

- [ ] **M-08** Choose the bench supply, regeneration clamp or brake resistor, fuses and wire gauges (Power System page, sections 3–5).
- [ ] **M-09** Choose the motor contactor, the physical and wireless emergency-stop buttons and the receiver; wire them fail-safe and latching (Safety page, section 4).
- [ ] **M-10** Build or buy the gantry, and write the test-safety rules (Safety page, section 6).

**Phase 4: electronics**

- [ ] **M-11** Confirm the actuator CAN frame format and keep one actuator per CAN port (Trade Study page, section 4).
- [ ] **M-12** Draw the carrier board (leg and hub variants) and the power panel, review them against the Electronics page, and order.

**Phase 5: software skeleton and simulation**

- [ ] **M-13** Set up the Linux development computer, and commit the tested setup files to the code repository (Development Environment page, section 3).
- [ ] **M-14** Install the real-time kernel on the robot computer: JetPack 7.2 with the PREEMPT_RT package on the Jetson, or Ubuntu 26.04 real-time on a laptop (Trade Study page, section 7.2); measure with `cyclictest`.
- [ ] **M-15** Write the leg and hub firmware foundations: CAN driver, UDP sockets, sync capture, impedance control, limits and watchdogs.
- [ ] **M-16** Write the hardware interface for the simulator first, then for the robot, with MCAP logging (Software Architecture page).
- [ ] **M-17** Build the MuJoCo model from the CAD geometry and the measured masses (Simulation and State Estimation page, section 2).

**Phase 6: bench bring-up**

- [ ] **M-18** Test stage 0, including the Zephyr go/no-go gate (Trade Study page, section 6.3).
- [ ] **M-19** Test stage 1 for every actuator received.
- [ ] **M-20** Test stage 2 on one leg.

**Phase 7: integration and walking**

- [ ] **M-21** Calibrate the joint zeros, IMU and contact thresholds (Simulation and State Estimation page, section 6).
- [ ] **M-22** Test stage 3: suspended robot, every check and stop.
- [ ] **M-23** Test stage 4: standing on the gantry; record average and peak power.
- [ ] **M-24** Test stage 5: static walk, then trot to PERF-01 and PERF-02.

**Ongoing**

- [ ] **M-25** Confirm every price before ordering.
- [ ] **M-26** Record every decision in section 8 and update the "As of" date of every page that changes.

## 4. Open questions

**TABLE III: Questions to resolve**

| ID | Question | Why it matters | Resolve before | Record on |
| --- | --- | --- | --- | --- |
| Q-1 | What is the GIM8108-8 driver's CAN protocol: bit rate, frame format, identifiers, maximum voltage, and does one frame carry position, velocity, stiffness, damping and torque? | The leg firmware, the bus timing and the packet layout depend on it | Phase 4 | Trade Study; Software Architecture |
| Q-2 | Does the dual-encoder option report the absolute joint angle at power-up? | Behind the 8:1 gear one motor turn is 45° of joint motion; this decides SEN-05 and whether a homing routine is needed | Phase 2 | Requirements; Mechanical Design |
| Q-3 | What are the start-up and shut-down sequences? | The legs must stay disabled until the computer enables them, and the robot must rise safely from lying down | Phase 5 | Safety; Software Architecture |
| Q-4 | How does the operator command the robot: which gamepad, over which link, and what does the operator see? | MIS-04 and the operator-link watchdog need a defined link | Phase 5 | Requirements; Software Architecture |
| Q-5 | What are the coordinate-frame and joint-sign conventions, and is one kinematic model shared by the simulator and the controllers? | Every calibration and controller must agree; two models drift apart | Phase 5 | Simulation and State Estimation |
| Q-6 | What are the gait period, swing height and foot-placement gain of the first trot, and how does the robot detect a fall? | Stage 5 needs them; a detected fall lets the legs go limp before the gantry catches the robot | Phase 7 | Simulation and State Estimation; Safety |
| Q-7 | Which parts are 3D printed, machined or bought, from which materials, and with which tools? | Sets cost, mass and lead time | Phase 2 | Mechanical Design |
| Q-8 | Who owns each page and phase, and who approves decisions? | The risks and decisions need owners | Phase 1 | This page |

## 5. Risks

Likelihood and impact are qualitative judgments.

**TABLE IV: Main risks**

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Actuator protocol, voltage or availability differs from the listing | Medium | High | Order one or two first (M-03); keep the GO-M8010-6 as the runner-up |
| Robot mass exceeds 12 kg, overheating the knees | Medium | High | Keep the mass budget current; choose a belt reduction |
| Zephyr network or control timing on the Teensy misses its budget, or the Teensy port has defects | Medium | Medium | Go/no-go gate at stage 0; bare-metal Teensyduino core as the fallback |
| Actuator CAN exchange does not fit the 1 ms cycle | Medium | Medium | One actuator per port; measure in stage 1; 500 Hz joint commands as the fallback |
| Regenerated energy damages the drivers or the bench supply | Medium | High | Regeneration clamp on every powered test |
| Controllers that work in simulation fail on the robot | High | Medium | Model the actuators and latency measured in stages 0–1 |

## 6. Budget

The priced hardware of the first milestone costs $3,496.27 with the Jetson, or $3,097.27 with an existing laptop on the tether (Trade Study page, section 10). The items below are estimated as their designs are chosen.

**TABLE V: Items still to be estimated**

| Item | Estimate | Depends on |
| --- | --- | --- |
| Frame, leg structure, belts and pulleys | To be estimated | Mechanical Design page |
| Feet | To be estimated | Mechanical Design page, section 5 |
| Carrier boards, manufactured and assembled (5 plus a spare) | To be estimated | Electronics page, section 3 |
| Power panel, bench supply and regeneration clamp | To be estimated | Power System page |
| Emergency-stop contactor, buttons and wireless receiver | To be estimated | Safety page, section 4 |
| Gantry, test stand, single-leg fixture and instruments | To be estimated | Test Plan page, section 5 |
| Cables, connectors and spares (one actuator, one Teensy, one carrier board, feet, belts, fuses) | To be estimated | — |

## 7. Later work

These items are outside the first milestone. Their October 31, 2026 analysis remains in the wiki history (commit 7a174d2) and is revisited when the work starts.

**TABLE VI: Deferred work**

| Item | Earlier location | Revisit when |
| --- | --- | --- |
| Depth camera, lidar, localization and mapping | Trade Study, section 9 | The robot walks reliably on the harness |
| Battery, battery management, pre-charge and charging | Power System, section 7 | Untethered walking starts |
| Free walking indoors and outdoor walking | Test Plan, stages 6 and 7 | After the battery |
| Foot-contact sensors and leg IMUs | Electronics, section 5 | Faster gaits or the full estimator need them |
| Model predictive trot and the invariant extended Kalman filter | Simulation and State Estimation, sections 4 and 5 | After stage 5 |
| Learned locomotion policies | Simulation and State Estimation, section 4 | After the model predictive trot |
| Windows builds and runs | Development Environment, section 1 | A team member needs Windows |
| Extended sync-health fields and a configurable control rate | Software Architecture, sections 4 and 5 | The control rate changes |

## 8. Decision log

**TABLE VII: Decision log**

| Date | Decision | Reason | Pages affected |
| --- | --- | --- | --- |
| November 1, 2026 | Proposed: wiki cut to the first milestone; To-Do and Project Management merged into this page; Signal Processing merged into Software Architecture; perception, battery and advanced control deferred | Keep the wiki to what the first milestone needs, with one place for each fact | All pages |
| November 1, 2026 | Proposed: one actuator per Teensy CAN port | Three actuators on one 1 Mb/s bus take 0.67–0.81 ms of each 1 ms cycle | Trade Study, Electronics, Requirements |
| November 1, 2026 | Proposed: bench supply at or below 48 V | GDS68 driver rated 12–56 V; margin for regeneration | Power System, Requirements |
| October 31, 2026 | Wiki divided into separate pages | Keep each page focused | All pages |
