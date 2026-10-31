# Project Management for a Quadruped Robot

This page organizes the work of building the quadruped robot: the order in which the other pages' decisions should be made, the interfaces that must be documented, the main risks, the spare parts to keep, the budget items still to be estimated and how decisions are recorded. It ties together the Requirements, design and Test Plan pages.

**As of:** October 31, 2026

**Status:** Planning document.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Order of work](#2-order-of-work)
3. [Interfaces to document](#3-interfaces-to-document)
4. [Risk register](#4-risk-register)
5. [Spare parts](#5-spare-parts)
6. [Budget items still to be estimated](#6-budget-items-still-to-be-estimated)
7. [Recording decisions](#7-recording-decisions)
8. [Open decisions and next steps](#8-open-decisions-and-next-steps)
9. [Decision log](#9-decision-log)

---

## 1. Purpose and scope

A robot of this kind involves mechanical, electrical, firmware and software work that depends on each other in a definite order: the battery cannot be sized before the mass is known, the boards cannot be laid out before the power architecture is fixed, and walking cannot be tested before the safety systems work. Planning that order, documenting the interfaces between the parts and tracking the risks prevent rework. This page is maintained alongside the other pages and should be updated whenever a decision changes.

## 2. Order of work

Five decisions should be settled before parts are machined or boards are ordered, because nearly everything else depends on them: the requirements, the power system, the stopping strategy, the custom circuit boards and the test plan. Table I lists the proposed phases in order.

**TABLE I: Phases of work**

| Phase | Work | Output | Depends on |
| --- | --- | --- | --- |
| 1 | Confirm the requirements | Requirements page with every Proposed value decided | — |
| 2 | Mechanical concept | Leg lengths, knee transmission, mass budget and torque check (Mechanical Design page) | Phase 1 |
| 3 | Power and safety design | Battery, power architecture, emergency stop and watchdogs (Power System and Safety pages) | Phases 1 and 2 |
| 4 | Electronics design | Schematics and layouts of the three custom boards (Electronics page) | Phase 3 |
| 5 | Software skeleton and simulation | Hardware interface, logging, simulation model (Software Architecture and Simulation and State Estimation pages) | Phases 1 and 2; runs in parallel with phase 4 |
| 6 | Bench bring-up | Test stages 0–2 passed (Test Plan page) | Phases 4 and 5 |
| 7 | Full-robot integration | Test stages 3–4 passed | Phase 6 |
| 8 | Walking and localization | Test stages 5–7 passed | Phase 7 |

## 3. Interfaces to document

An interface control document records every boundary between parts of the system, such as a packet format, a connector pinout or a voltage, so that the people working on either side agree on it and a change is noticed by both. Table II lists the interfaces to document and where each is defined.

**TABLE II: Interfaces to document**

| Interface | Content | Defined on |
| --- | --- | --- |
| Packet formats | Layout, units, version byte and rates of every packet | Trade Study page, section 8.2; Software Architecture page, section 5 |
| Network addresses | Static IP and MAC address of every board, lidar and computer | Trade Study page, section 8.5 |
| Connector pinouts | Every connector on every custom board and actuator | Electronics page |
| Power rails | Voltage, current limit and fuse of every branch | Power System page |
| Coordinate frames and units | Body, leg, IMU, camera and lidar frames; SI units throughout | Simulation and State Estimation page, section 6 |
| Configuration files | Names, units and ranges of every parameter | Software Architecture page, section 3 |
| Calibration data | Format and storage of every calibration | Simulation and State Estimation page, section 6 |

## 4. Risk register

A risk register lists what could go wrong, how likely and how serious it is, and what is being done about it, so that risks are reduced deliberately rather than discovered late. The likelihood and impact ratings below are qualitative engineering judgments. Table III lists the main risks identified on the other pages.

**TABLE III: Risk register**

| Risk | Likelihood | Impact | Mitigation | Source |
| --- | --- | --- | --- | --- |
| Actuator pricing or availability changes | Medium | High | Confirm the price before ordering; order one unit for the test stand first; keep the runner-up actuator in view | Trade Study page, section 5.1 |
| Robot mass exceeds 12 kg, overheating the knees | Medium | High | Keep the mass budget current | Mechanical Design page, sections 2 and 3 |
| Zephyr network timing on the Teensy exceeds the latency budget | Medium | Medium | Measure in test stage 0; bare-metal firmware remains the fallback | Trade Study page, sections 6.3 and 8.4 |
| Defects in the less widely used Zephyr Teensy port | Medium | Medium | Exercise every driver on the bench early; FreeRTOS is the runner-up | Trade Study page, section 6.3 |
| Lidar software support limited to Linux, without PTP, for the Unitree L2 | High | Low | Develop lidar code on Linux; the Livox Mid-360 is the runner-up | Trade Study page, section 9.3 |
| Regenerated energy damages the drivers or the laboratory supply | Medium | High | Regeneration clamp on the bench; measure bus voltage on battery | Power System page, section 5 |
| Battery fire | Low | High | BMS, fuses, supervised charging and fire-resistant storage | Safety page, section 7 |
| Controllers that work in simulation fail on the robot | High | Medium | Model the actuators and latency; randomize parameters | Simulation and State Estimation page, section 3 |
| Prices rise before purchase | Medium | Medium | Confirm prices before each order | Trade Study page, header note on prices |
| Windows build fails, since the MSVC preset is untested | Medium | Low | Build on a Windows computer early | Development Environment page, section 3 |

## 5. Spare parts

Parts that wear or break during testing should be kept in stock so that a failure does not stop work for a delivery:

- Feet, which wear on every step (Mechanical Design page, section 5).
- Belts or chains for the knee transmissions.
- One spare actuator with driver.
- One spare Teensy 4.1 and one spare of each custom board.
- Ethernet jack kits, transceivers, fuses and connectors.
- A second battery, so that testing continues while one charges.

## 6. Budget items still to be estimated

The recommended hardware build on the Trade Study page costs $4,026.98 (Table XXVI) but excludes several items that the robot cannot be built without. Table IV lists them so that they can be estimated as their designs are chosen.

**TABLE IV: Budget items excluded from the Trade Study estimate**

| Item | Estimate | Depends on |
| --- | --- | --- |
| Battery, charger and BMS | To be estimated | Power System page, sections 3 and 4 |
| Frame, leg structure and transmissions | To be estimated | Mechanical Design page |
| Feet and foot-contact sensors | To be estimated | Electronics page, section 6 |
| Custom circuit boards, manufactured and assembled | To be estimated | Electronics page, section 2 |
| Connectors, cables and wiring | To be estimated | Electronics and Power System pages |
| Emergency-stop contactor, buttons and wireless receiver | To be estimated | Safety page, section 4 |
| Test fixtures, gantry and instruments | To be estimated | Test Plan page, section 5 |
| Spare parts | To be estimated | Section 5 |

## 7. Recording decisions

- Each page carries an "As of" date that should be updated with every change.
- Every decision should be recorded with its date, the reason and the page it affects, for example in a decision log at the end of this page, so that later readers know why a choice was made.
- Firmware and software releases should be tagged in source control, and test records should refer to those tags (Test Plan page, section 6).
- CAD files, schematics and layouts should be stored in the repository with the code.

## 8. Open decisions and next steps

- [ ] Agree the order of work in Table I and set target dates.
- [ ] Start the interface control document with the packet formats and network addresses.
- [ ] Review the risk register at each phase boundary.
- [ ] Estimate the budget items in Table IV as designs are chosen.

## 9. Decision log

The decision log records each significant decision with its date and reason. Table V starts the log.

**TABLE V: Decision log**

| Date | Decision | Reason | Pages affected |
| --- | --- | --- | --- |
| October 31, 2026 | Wiki divided into separate pages for the trade study, development environment and planning topics | Keep each page focused and short enough to read | All pages |
