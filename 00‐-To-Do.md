# To-Do List for a Quadruped Robot

This page gathers every action item from the other wiki pages into one list, ordered by the phases of work on the Project Management page, and ends with questions that the pages do not yet answer. Each item names the page and section it comes from, so that the reasoning can be found quickly.

**As of:** October 31, 2026

**Status:** Working list. Items are ticked by editing this page.

## Contents

1. [How to use this list](#1-how-to-use-this-list)
2. [Phase 1: Confirm the requirements](#2-phase-1-confirm-the-requirements)
3. [Phase 2: Mechanical concept](#3-phase-2-mechanical-concept)
4. [Phase 3: Power and safety design](#4-phase-3-power-and-safety-design)
5. [Phase 4: Electronics design](#5-phase-4-electronics-design)
6. [Phase 5: Software skeleton and simulation](#6-phase-5-software-skeleton-and-simulation)
7. [Phase 6: Bench bring-up](#7-phase-6-bench-bring-up)
8. [Phase 7: Full-robot integration](#8-phase-7-full-robot-integration)
9. [Phase 8: Walking and localization](#9-phase-8-walking-and-localization)
10. [Ongoing tasks](#10-ongoing-tasks)
11. [Questions still to be thought out](#11-questions-still-to-be-thought-out)

---

## 1. How to use this list

- Items are grouped by the eight phases in Table I of the Project Management page, followed by tasks that continue throughout the project. Within a phase, items are roughly in the order they should be done.
- Each item has an identifier, such as P1-03, and ends with the page and section that explains it. Requirement identifiers, such as PHY-01, refer to the Requirements page.
- An item is ticked by changing `- [ ]` to `- [x]` when editing the page. When a decision is made, it should also be recorded in the decision log (Project Management page, section 9) and on the page it affects.
- Section 11 lists questions that are not yet covered by any page. When one is answered, the answer belongs on the relevant page, not only here.

## 2. Phase 1: Confirm the requirements

- [ ] **P1-01** Decide the total mass limit, PHY-01 (proposed 12 kg); it sets the actuator torque margin and the battery size. *Requirements page, section 4*
- [ ] **P1-02** Decide the trot speed, PERF-01 (proposed 0.5 m/s, goal 1.0 m/s), and the turning rate, PERF-02 (proposed 1 rad/s). *Requirements page, section 3*
- [ ] **P1-03** Decide the run time on one charge, PERF-06 (proposed 30 min); it sets the battery energy. *Requirements page, section 3*
- [ ] **P1-04** Decide the open performance targets: slope (PERF-03), obstacle height (PERF-04), payload (PERF-05), push recovery (PERF-07) and self-righting (PERF-08). *Requirements page, section 3*
- [ ] **P1-05** Confirm the operating environment: indoor floors (MIS-01), outdoor use (MIS-02), temperature range (MIS-03) and autonomous navigation (MIS-05). The outdoor decision also decides between the Unitree L2 and the Livox Mid-360. *Requirements page, section 2; Trade Study page, section 9.3*
- [ ] **P1-06** Replace the body-size requirement PHY-03 ("comparable to Mini Cheetah") with measurable length, width and standing height once leg lengths are known. *Requirements page, section 4*
- [ ] **P1-07** Confirm the fall-survival (PHY-04) and tool-free battery (PHY-05) requirements. *Requirements page, section 4*
- [ ] **P1-08** Confirm the configurable control rate (CTL-05) and the damping trigger after 3 missed packets (CTL-06). *Requirements page, section 5*
- [ ] **P1-09** Confirm the 5 ms foot-contact delay (SEN-04) and decide whether joint positions must be known at power-up without homing (SEN-05); see also question Q-02 in section 11. *Requirements page, section 6*
- [ ] **P1-10** Confirm the power requirements PWR-01, PWR-03 and PWR-04; PWR-02 is decided after the power measurement in P7-05. *Requirements page, section 7*
- [ ] **P1-11** Confirm the safety requirements SAF-01, SAF-02, SAF-04 and SAF-05. *Requirements page, section 8*
- [ ] **P1-12** Confirm the software requirements SW-04 (logging), SW-05 (packet versions) and SW-06 (one controller code base for simulation and hardware). *Requirements page, section 9*
- [ ] **P1-13** Set the total project budget, COST-02, including the items excluded from the Trade Study estimate. *Requirements page, section 10; Project Management page, section 6*
- [ ] **P1-14** Confirm the proposed pass criteria in the Test Plan against the final requirement values. *Test Plan page, section 2*
- [ ] **P1-15** Agree the order of work and set target dates for each phase. *Project Management page, section 2*

## 3. Phase 2: Mechanical concept

- [ ] **P2-01** Confirm the SteadyWin GIM8108-8 driver-variant price with the seller, then order one actuator for the test stand before ordering twelve. *Trade Study page, section 5.1; Project Management page, section 4*
- [ ] **P2-02** Choose the leg segment lengths. *Mechanical Design page, section 9*
- [ ] **P2-03** Repeat the knee-torque check with the chosen leg lengths, and check the hip joints in simulation. *Mechanical Design page, section 3*
- [ ] **P2-04** Choose the knee transmission (timing belt recommended, chain as runner-up) and check its rating against the peak knee torque. *Mechanical Design page, section 4*
- [ ] **P2-05** Start the mass budget and weigh every component on arrival. *Mechanical Design page, section 2*
- [ ] **P2-06** Design replaceable feet that accept the foot-contact sensor, using a wear-resistant rubber. *Mechanical Design page, section 5; Electronics page, section 6*
- [ ] **P2-07** Design the frame for falls: bumpers, protected sensors, thread-locking compound, removable leg modules and a battery reachable without tools. *Mechanical Design page, section 6*
- [ ] **P2-08** Plan cable paths, service loops, strain relief and connector positions for each leg module. *Mechanical Design page, section 7*
- [ ] **P2-09** Decide the cooling path for the Jetson and keep the battery away from the computer and actuators. *Mechanical Design page, section 8*
- [ ] **P2-10** Design the sensor mounts: depth camera low on the nose tilted down about 30°, lidar on top toward the front (tilted forward if hemispherical), with nothing above its window. *Trade Study page, section 9.4*
- [ ] **P2-11** Design a rigid mount for the body IMU near the body's center of mass. *Trade Study page, section 6.2; Electronics page, section 4*

## 4. Phase 3: Power and safety design

- [ ] **P3-01** Confirm the actuators' maximum input voltage with the supplier and choose the cell count (10S, 12S or 13S). *Power System page, section 4*
- [ ] **P3-02** Choose the battery pack and its battery management system (BMS), and a charger matched to the chemistry and cell count. *Power System page, sections 7 and 9*
- [ ] **P3-03** Make a preliminary battery size from the estimate method; finalize it after P7-05. *Power System page, section 3*
- [ ] **P3-04** Choose the fuses, connectors and wire gauges for every branch. *Power System page, section 7*
- [ ] **P3-05** Design the pre-charge and motor-contactor circuit with the power distribution board. *Power System page, section 6*
- [ ] **P3-06** Obtain a regeneration clamp or brake resistor for every test on a laboratory supply. *Power System page, section 5*
- [ ] **P3-07** Set the low-voltage threshold that triggers the soft stop. *Power System page, section 8*
- [ ] **P3-08** Choose the motor contactor, the physical and wireless emergency-stop buttons and the receiver; wire them fail-safe, latching, with a deliberate reset. *Safety page, sections 4 and 9*
- [ ] **P3-09** Define the crouch posture and the timeout before hardware power removal in the layered stop. *Safety page, sections 3 and 9*
- [ ] **P3-10** Review the proposed watchdog thresholds before testing begins. *Safety page, section 5*
- [ ] **P3-11** Build or buy a gantry or harness for early tests. *Safety page, sections 6 and 9; Test Plan page, section 5*
- [ ] **P3-12** Write the test-safety rules: cleared area, two people present, reduced joint limits for new firmware. *Safety page, section 6*
- [ ] **P3-13** Arrange fire-resistant battery storage and a rule to inspect the battery after every fall. *Safety page, section 7; Power System page, section 9*

## 5. Phase 4: Electronics design

- [ ] **P4-01** Choose the CAN transceivers, differential sync transceivers, Ethernet jacks and connectors. *Electronics page, section 9*
- [ ] **P4-02** Decide whether each leg carries its own IMU. *Electronics page, section 3*
- [ ] **P4-03** Choose or design the foot-contact sensor and its connector. *Electronics page, section 6*
- [ ] **P4-04** Choose the anti-aliasing filter for the foot-sensor input. *Signal Processing page, section 8*
- [ ] **P4-05** Draw the leg carrier board: Teensy socket, CAN transceivers on two CAN ports, Ethernet jack, sync receiver with hysteresis into an input-capture pin, protected power input, foot-sensor input, test points, a timing pin, access to the UART console on pins 0 and 1, LEDs and a reachable program button. *Electronics page, sections 3 and 8*
- [ ] **P4-06** Draw the hub board: body IMU on SPI, a differential sync driver for each leg, a loop-back of the sync output into an input-capture pin, battery voltage, current and temperature inputs, the emergency-stop input and status LEDs. *Electronics page, section 4*
- [ ] **P4-07** Draw the power distribution board: main fuse, pre-charge, motor contactor, branch fuses, DC-DC converters, current sensing, bus-voltage output to the hub and brake-resistor connection. *Electronics page, section 5; Power System page, Fig. 1*
- [ ] **P4-08** Define the grounding scheme and route motor power away from signal cables. *Electronics page, section 7*
- [ ] **P4-09** Review the three schematics against the Electronics page, then order the boards. *Electronics page, section 9*

## 6. Phase 5: Software skeleton and simulation

**Development environment**

- [ ] **P5-01** Set up a Linux development computer by following the one-time setup steps. *Development Environment page, section 3*
- [ ] **P5-02** Set up a Windows development computer and build the Windows preset, which has not been tested yet. *Development Environment page, section 3; Project Management page, section 4*
- [ ] **P5-03** Install a current clangd; the version packaged with Ubuntu 24.04 does not recognize `std::expected`. *Development Environment page, section 3*
- [ ] **P5-04** Add ccache to the computer presets, with embedded debug information on Windows. *Development Environment page, section 8*
- [ ] **P5-05** Install the real-time kernel on the robot's computer and isolate one or two CPU cores for the control threads. *Trade Study page, sections 7.2 and 7.3*
- [ ] **P5-06** Apply the Ethernet tuning: static IP addresses, permanent ARP entries, interrupt coalescing off, Energy-Efficient Ethernet off, network interrupt priority, `recvmmsg`, and lidar unicast. *Trade Study page, section 8.5*

**Firmware**

- [ ] **P5-07** Write the leg firmware foundations on Zephyr: actuator CAN driver, UDP sockets, sync-edge input capture and timer-triggered sampling. See question Q-01 in section 11 for the actuator protocol. *Trade Study page, sections 6.3 and 8.1*
- [ ] **P5-08** Write the hub firmware foundations: IMU sampling, sync-pulse output, battery and emergency-stop monitoring. *Trade Study page, section 8.6; Electronics page, section 4*

**Computer software**

- [ ] **P5-09** Write the hardware interface for the simulator first, then for the robot. *Software Architecture page, sections 2 and 9*
- [ ] **P5-10** Choose the controller states and transitions, including the soft stop. *Software Architecture page, section 3; Safety page, section 3*
- [ ] **P5-11** Define the configuration-file format and write the configuration into every log. *Software Architecture page, section 3*
- [ ] **P5-12** Make the control rate a single parameter and remove hard-coded time steps. *Software Architecture page, section 4*
- [ ] **P5-13** Agree the proposed synchronization fields, re-test the packet layout, and define the status packet. *Software Architecture page, sections 5 and 9*
- [ ] **P5-14** Implement the synchronization checks on the computer, the legs and the hub loop-back. *Software Architecture page, section 5*
- [ ] **P5-15** Set up MCAP logging and the flight-recorder ring buffer on each microcontroller. *Software Architecture page, section 6*
- [ ] **P5-16** Make one task flash all five boards, embed the firmware version, and block motor enable on a version mismatch. *Software Architecture page, section 7*
- [ ] **P5-17** Keep each board's configuration and calibration on the computer and send it when the robot is enabled. *Software Architecture page, section 7*
- [ ] **P5-18** Set up continuous integration for every preset, unit tests with CTest, and sanitizer builds on Linux. *Software Architecture page, section 8*
- [ ] **P5-19** Write filter classes that compute their coefficients from the sample interval, with unit tests at two rates. *Signal Processing page, sections 5 and 8*

**Simulation and estimation**

- [ ] **P5-20** Build the MuJoCo model from the CAD geometry and the measured masses. *Simulation and State Estimation page, sections 2 and 7*
- [ ] **P5-21** Implement the contact-aided invariant extended Kalman filter and compare it with a quaternion EKF on logged data. *Simulation and State Estimation page, sections 5 and 7*
- [ ] **P5-22** Write the calibration procedures and store the results with the configuration. *Simulation and State Estimation page, sections 6 and 7*
- [ ] **P5-23** Decide whether a learned locomotion policy is in scope and, if so, which GPU computer trains it. *Simulation and State Estimation page, sections 4 and 7*

## 7. Phase 6: Bench bring-up

- [ ] **P6-01** Create the test-record template. *Test Plan page, sections 6 and 7*
- [ ] **P6-02** Choose the logic analyzer. *Test Plan page, sections 5 and 7*
- [ ] **P6-03** Build the actuator test stand and the single-leg fixture. *Test Plan page, section 7*
- [ ] **P6-04** Test stage 0: run the five boards for 1 h at 1 kHz with packet loss below 0.01%, sync skew below 1 µs and the round trip within budget. *Test Plan page, section 2*
- [ ] **P6-05** Measure the Teensy's send and receive times under Zephyr, which are still estimates from a bare-metal stack. *Trade Study page, section 8.5*
- [ ] **P6-06** Measure the round-trip latency with pin toggles and an oscilloscope, and the computer's worst-case latency with `cyclictest`. *Test Plan page, section 3*
- [ ] **P6-07** Inject faults by unplugging the sync wire, an Ethernet cable and the operator link, and confirm each response. *Test Plan page, section 3*
- [ ] **P6-08** Test stage 1: measure the actuator's torque constant, torque saturation, friction, latency, velocity noise and temperature rise at the rated 7.5 N·m. *Test Plan page, section 2*
- [ ] **P6-09** Measure the delay and noise of the velocity reported by the actuator driver. *Signal Processing page, section 8*
- [ ] **P6-10** Measure the bus voltage during hard deceleration on the laboratory supply with the regeneration clamp. *Power System page, section 10*
- [ ] **P6-11** Test stage 2: run impedance control on one leg at 1–2 kHz with jitter below 50 µs, detect contact within 5 ms, and perform drop tests. *Test Plan page, section 2*
- [ ] **P6-12** Choose the cutoff of every filter inside the 1 kHz loop and add each filter's delay to the latency budget. *Signal Processing page, section 8*
- [ ] **P6-13** Trigger every joint, current and temperature limit deliberately on the test stand. *Test Plan page, section 4*
- [ ] **P6-14** Confirm the watchdog thresholds from the measured behavior. *Safety page, section 9*

## 8. Phase 7: Full-robot integration

- [ ] **P7-01** Test stage 3: with the robot suspended, verify every synchronization check, watchdog, soft stop and emergency stop. *Test Plan page, sections 2 and 4*
- [ ] **P7-02** Measure the emergency-stop response time for the physical and the wireless button. *Test Plan page, section 4*
- [ ] **P7-03** Test the low-battery soft stop with a laboratory supply lowered below the threshold. *Test Plan page, section 4*
- [ ] **P7-04** Calibrate the joint zeros, link lengths, body IMU, lidar and camera offsets and foot-contact thresholds. *Simulation and State Estimation page, section 6*
- [ ] **P7-05** Test stage 4: stand for 10 min on the gantry, measure average and peak power standing and trotting, then finalize the battery size (PWR-02). *Test Plan page, section 2; Power System page, sections 3 and 10*
- [ ] **P7-06** Measure the motor bus voltage during hard landings on battery. *Power System page, section 10*
- [ ] **P7-07** Use the pre-run checklist before every powered session. *Safety page, section 8*

## 9. Phase 8: Walking and localization

- [ ] **P8-01** Test stage 5: on a harness, walk statically, then trot to the PERF-01 and PERF-02 values. *Test Plan page, section 2*
- [ ] **P8-02** Develop the trot controller with model predictive control, using OSQP or qpOASES. *Simulation and State Estimation page, section 4*
- [ ] **P8-03** Test stage 6: walk freely indoors for the PERF-06 run time on one charge. *Test Plan page, section 2*
- [ ] **P8-04** Mount the lidar, remove points on the robot's own legs with a crop box, and measure the lidar-to-body transform. *Trade Study page, section 9.4*
- [ ] **P8-05** Run KISS-ICP lidar odometry and small_gicp map localization, measure their accuracy against a ground-truth reference, and switch to IMU deskewing if stepping degrades it. *Trade Study page, section 9.6*
- [ ] **P8-06** Replace the Unitree L2 with the Livox Mid-360 if the robot works outdoors or the lidar needs PTP. *Trade Study page, section 9.3*
- [ ] **P8-07** Test stage 7: walk outdoors and complete a mapped route with lidar localization. *Test Plan page, section 2*
- [ ] **P8-08** If in scope, train a learned policy with an actuator model and observation noise, and deploy it at 50–100 Hz. *Simulation and State Estimation page, section 4*

## 10. Ongoing tasks

- [ ] **ON-01** Confirm every price before ordering, since 2026 memory shortages raised many board prices. *Trade Study page, header note on prices*
- [ ] **ON-02** Keep the mass budget current as parts arrive or change. *Mechanical Design page, section 2*
- [ ] **ON-03** Estimate the budget items excluded from the Trade Study estimate as their designs are chosen. *Project Management page, section 6*
- [ ] **ON-04** Buy the spare parts: feet, belts or chains, one actuator, one Teensy and one of each board, Ethernet kits, transceivers, fuses, connectors and a second battery. *Project Management page, section 5*
- [ ] **ON-05** Start the interface control document with the packet formats and network addresses, then add pinouts, power rails, frames, configuration and calibration. *Project Management page, section 3*
- [ ] **ON-06** Review the risk register at every phase boundary. *Project Management page, section 4*
- [ ] **ON-07** Record each decision in the decision log and update the "As of" date of every page that changes. *Project Management page, sections 7 and 9*
- [ ] **ON-08** Tag firmware and software releases and refer to the tags in test records. *Project Management page, section 7*
- [ ] **ON-09** Move to Zephyr 4.6, the next long-term-support release, once it is released (planned for April 2027). *Trade Study page, section 6.3*
- [ ] **ON-10** Reconsider C++23 for the computer code once MSVC 14.52 is released and adopted. *Development Environment page, section 4*
- [ ] **ON-11** Optionally, replace references to other pages' table numbers with section references, so that adding a table does not break them.

## 11. Questions still to be thought out

These questions are not yet answered on any page. Each should be resolved before the phase shown, and the answer recorded on the page named.

| ID | Question | Why it matters | Resolve before | Record on |
| --- | --- | --- | --- | --- |
| Q-01 | What is the GIM8108-8 driver's CAN protocol: bit rate, message format, identifiers, and whether it accepts position, velocity, stiffness, damping and torque in one frame? | The leg firmware and the bus-load check depend on it; the Trade Study confirms this command style only for other actuators | Phase 4 | Electronics; Software Architecture |
| Q-02 | Does the actuator report an absolute joint angle at power-up, or only the motor's angle within one turn? | Behind an 8:1 gearbox, one motor turn is 45° of joint motion, so a motor-side encoder alone cannot tell where the joint is; this decides SEN-05 and whether a homing routine is needed | Phase 2 | Requirements; Mechanical Design |
| Q-03 | What are the start-up and shut-down sequences? | The legs must stay disabled until the computer has booted and enabled them, the robot must rise safely from lying down, and shut-down must sit before disabling | Phase 5 | Safety; Software Architecture |
| Q-04 | How does the operator command the robot: which gamepad, over which wireless link, and what does the operator see? | MIS-04 requires Wi-Fi teleoperation, and the operator-link watchdog needs a defined link | Phase 5 | Requirements; Software Architecture |
| Q-05 | Is the robot's network isolated, and how is it protected? | Plain UDP commands on a shared network could be sent by any device; the Wi-Fi link needs authentication | Phase 5 | Software Architecture |
| Q-06 | How much storage does the computer need for logs, and how are logs moved off the robot? | A Mid-360 alone records about 10 GB per hour (Trade Study Table XXIV) | Phase 5 | Software Architecture |
| Q-07 | What are the coordinate-frame and joint-sign conventions? | Every package, calibration and controller must agree; the interface control document lists frames but does not define them | Phase 5 | Project Management; Simulation and State Estimation |
| Q-08 | Where do the leg kinematics, inverse kinematics and Jacobians come from, and is one robot model shared by the simulator and the controllers? | The leg microcontroller computes kinematics (Trade Study Table XIV), and two separate models drift apart | Phase 5 | Simulation and State Estimation |
| Q-09 | Which gait design comes first: gait timing, foot-swing trajectories and the MPC formulation? | Controller stages are listed, but the gait itself is not designed; MIT's open Cheetah-Software is a reference | Phase 8 | Simulation and State Estimation |
| Q-10 | How does the robot detect a fall and protect itself, and should it right itself (PERF-08)? | Falls are certain during development; detection lets it go limp or tuck before impact | Phase 7 | Safety |
| Q-11 | What ground truth is used to measure walking speed and localization accuracy? | P8-05 needs a reference, such as motion capture or a surveyed course | Phase 8 | Test Plan |
| Q-12 | Which CAD and circuit-board design tools are used, and how are the files versioned? | Files must live with the code (Project Management page, section 7) | Phase 2 | Project Management |
| Q-13 | Which parts are 3D printed, machined or outsourced, and from which materials? | The Mechanical Design page deliberately leaves materials and processes open, and they set cost, mass and lead time | Phase 2 | Mechanical Design |
| Q-14 | Who owns each page, phase and risk, and who approves decisions? | The risk register and decision log have no owners | Phase 1 | Project Management |
| Q-15 | What are the lead times for actuators, boards and batteries? | One recommended actuator alternative is backordered, and lead times set the schedule | Phase 2 | Project Management |
| Q-16 | How is the robot maintained: belt tension, fasteners, feet and battery cycles? | Wear items fail between tests if not checked on a schedule | Phase 7 | Mechanical Design |
| Q-17 | How is the robot stored and transported, and where are batteries charged? | A stand protects the legs and sensors; charging needs a supervised, fire-safe place | Phase 7 | Safety; Power System |
| Q-18 | Which license does the project's own code use, and do its dependencies allow it? | Some libraries considered are GPL or LGPL; the license should be chosen before code is published | Phase 5 | Project Management |
| Q-19 | Are any regulations involved, such as radio-module certification or rules for shipping and flying with lithium batteries? | Applies if the robot is demonstrated away from the lab or built into a product | Phase 7 | Safety; Power System |
| Q-20 | What happens if one leg's board resets while the robot is walking? | Its leg goes limp while the others carry on; the computer needs a defined response | Phase 5 | Safety; Software Architecture |
