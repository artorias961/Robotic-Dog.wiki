# Safety for a Quadruped Robot

This page identifies the hazards of building and testing the quadruped robot and defines how it stops, which watchdogs and limits protect it, and how tests are run safely. It supplies the reasoning behind the safety requirements on the Requirements page and relies on the power architecture on the Power System page.

**As of:** November 1, 2026

**Status:** Planning document. Threshold values marked *proposed* are confirmed during testing.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Hazards](#2-hazards)
3. [Stopping a legged robot](#3-stopping-a-legged-robot)
4. [Emergency stop hardware](#4-emergency-stop-hardware)
5. [Watchdogs and limits](#5-watchdogs-and-limits)
6. [Test safety](#6-test-safety)
7. [Pre-run checklist](#7-pre-run-checklist)
8. [Sources](#8-sources)

---

## 1. Purpose and scope

A walking robot combines fast, powerful joints, a high-current supply and software that is still being developed, so faults are likely and some can injure people. This page covers people working near the robot during development; it does not attempt formal certification. Battery hazards are added when the robot moves to battery power (Power System page, section 7).

## 2. Hazards

**TABLE I: Hazards and mitigations**

| Hazard | Cause | Possible effect | Mitigation | Where addressed |
| --- | --- | --- | --- | --- |
| Pinching or striking by a leg | Fast leg motion near hands | Injury | Soft stop, joint limits, keeping clear during tests, gantry | Sections 3, 5 and 6 |
| Uncontrolled fall | Power loss or software fault while standing | Damage to the robot; injury to feet | Layered stop, gantry, bumpers on the frame | Section 3; Mechanical Design page, section 6 |
| Runaway motion | Software defect or stale commands | Collision with people or objects | Watchdogs, speed limits, emergency stop | Sections 4 and 5 |
| Overvoltage on the motor bus | Regenerated energy into a bench supply | Destroyed drivers or supply | Regeneration clamp and brake resistor | Power System page, section 4 |
| Burns or fire from a short circuit | Exposed conductors on the motor bus or tether | Burns, damaged wiring | Fuses on every branch, insulated and locking connectors, current-limited supply | Power System page, section 5 |
| Actuator overheating | Sustained torque above the rating | Damaged motors | Temperature limits on every joint | Section 5; Mechanical Design page, section 8 |
| Tripping over the tether | Cable across the test area | Injury; robot pulled off the gantry | Tether routed overhead along the gantry | Section 6 |

## 3. Stopping a legged robot

Classical machine safety assumes that removing power puts a machine into a safe, stationary state. A legged robot breaks this assumption: its safe state must be actively held, and removing power from a walking robot produces an uncontrolled fall, which is itself a hazard [1]. The selected actuators are back-drivable, so when their power is removed the legs fold under the body's weight. The cited analysis, written for bipeds, therefore describes a stop that keeps control until the robot reaches a stable posture, resembling the "controlled stop" category of machinery standards [1].

A layered stop is used. A software soft stop first switches the joints to damping and lowers the robot into a crouch; the hardware emergency stop then removes motor power after a timeout, or at once when the physical button is pressed. Immediate power removal alone is acceptable only while the robot hangs from the gantry, which is the case for every test of the first milestone.

## 4. Emergency stop hardware

The emergency stop is the one safety function that must not depend on software. It opens the motor contactor (Power System page, Fig. 1); Stanford Doggo implemented its emergency stop as a relay in series with a push button [2]. The following features are included:

- A physical, latching button on the robot or gantry and a wireless button carried by the operator, both able to open the contactor.
- Fail-safe wiring: a broken wire or a lost wireless link opens the contactor rather than leaving it closed.
- The emergency-stop state wired to the hub, so that software knows a stop is in progress and starts the soft stop at once.
- A deliberate reset action, so that releasing the button does not restart the motors.
- Logic power left on during a stop, so the computers record the event.

## 5. Watchdogs and limits

Every level of the system watches the level that commands it, so that a fault anywhere ends in a safe state rather than a frozen command. Table II lists the proposed watchdogs and limits.

**TABLE II: Watchdogs and limits**

| Level | Check | Trigger (proposed) | Response | Source |
| --- | --- | --- | --- | --- |
| Leg MCU | Command timeout | 3 consecutive missed command packets | Switch to damping | Requirements page, CTL-06 |
| Leg MCU | Sync-pulse loss | 3–5 ms without a pulse | Run on its own timer, damp, set a fault flag | Requirements page, CTL-07 |
| Leg MCU | Hardware watchdog timer | Firmware stops refreshing it | Reset with motors disabled until re-enabled | — |
| Leg MCU | Joint angle, current and temperature limits | Any limit exceeded | Clamp the torque or disable the joint | Requirements page, SAF-03 |
| Hub | Emergency-stop input and bus voltage | Button pressed, or voltage outside limits | Report the fault and command a soft stop | Power System page, section 6 |
| Computer | Control-thread deadline and estimator health | Missed deadline or diverging estimate | Soft stop | — |
| Computer | Operator link | No operator command for 500 ms | Stop walking and stand, then crouch | — |

## 6. Test safety

- Every test of the first milestone runs with the robot on a gantry or harness that catches it before it falls (Requirements page, SAF-05).
- The test area is cleared, with no one within reach of the legs while the motors are enabled, and the tether runs overhead.
- Two people are present for powered tests: one operating, one holding the emergency stop.
- New firmware is run first with the robot suspended and the joint limits reduced.
- Every powered test is logged (Test Plan page, section 6).

## 7. Pre-run checklist

- [ ] Gantry or harness attached.
- [ ] Physical and wireless emergency stops tested before enabling the motors.
- [ ] Supply voltage and current limit set; regeneration clamp connected.
- [ ] Joint limits and current limits loaded and confirmed in the leg packets.
- [ ] All five boards report the same firmware version and a healthy sync status (Software Architecture page, section 5).
- [ ] Area cleared and a second person present.

## 8. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Sources were checked on November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Toward certified functional safety for industrial humanoid robots: the fail-passive gap and a feasibility study (arXiv) | Removing power from a walking robot causes an uncontrolled fall; the safe state must be actively held; controlled stop | https://arxiv.org/pdf/2608.02809 |
| 2 | Stanford Doggo: an open-source, quasi-direct-drive quadruped (arXiv) | Relay and push-button emergency stop | https://arxiv.org/pdf/1905.04254 |
