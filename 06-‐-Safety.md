# Safety for a Quadruped Robot

This page identifies the hazards of building and operating the quadruped robot and defines how it should stop, which watchdogs and limits protect it, and how tests should be run safely. It supplies the reasoning behind the safety requirements on the Requirements page and relies on the power architecture on the Power System page.

**As of:** October 31, 2026

**Status:** Planning document. Threshold values marked *proposed* should be confirmed during testing.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Hazards](#2-hazards)
3. [Stopping a legged robot](#3-stopping-a-legged-robot)
4. [Emergency stop hardware](#4-emergency-stop-hardware)
5. [Watchdogs and limits](#5-watchdogs-and-limits)
6. [Test safety](#6-test-safety)
7. [Battery safety](#7-battery-safety)
8. [Pre-run checklist](#8-pre-run-checklist)
9. [Open decisions and next steps](#9-open-decisions-and-next-steps)
10. [Sources](#10-sources)

---

## 1. Purpose and scope

A walking robot combines fast, powerful joints, a high-current battery and software that is still being developed, so faults are likely and some can injure people. Safety measures are cheapest when they are designed in from the start rather than added after an incident. This page covers people working near the robot during development; it does not attempt formal certification.

## 2. Hazards

A hazard is a potential source of harm; listing hazards with their causes and mitigations ensures that each one is addressed by at least one design feature or procedure. Table I lists the hazards identified so far.

**TABLE I: Hazards and mitigations**

| Hazard | Cause | Possible effect | Mitigation | Where addressed |
| --- | --- | --- | --- | --- |
| Pinching or striking by a leg | Fast leg motion near hands | Injury | Soft stop, joint limits, keeping clear during tests, gantry | Sections 3, 5 and 6 |
| Uncontrolled fall | Power loss or software fault while standing | Damage to the robot; injury to feet | Layered stop, bumpers on the frame | Section 3; Mechanical Design page, section 6 |
| Runaway motion | Software defect or stale commands | Collision with people or objects | Watchdogs, speed limits, emergency stop | Sections 4 and 5 |
| Battery fire | Short circuit, physical damage or overcharging | Fire and toxic smoke | Fuses, BMS, supervised charging, fire-resistant storage | Section 7; Power System page, sections 7 and 9 |
| Burns from a short circuit | Exposed conductors on the motor bus | Burns, damaged wiring | Fuses on every branch, insulated and locking connectors | Power System page, section 7 |
| Eye exposure to lasers | Lidar emission | Eye injury | Class 1 eye-safe lidars only | Trade Study page, section 9.3 |
| Actuator overheating | Sustained torque above the rating | Damaged motors | Temperature limits on every joint | Section 5; Mechanical Design page, section 8 |

## 3. Stopping a legged robot

Classical machine safety assumes that removing power puts a machine into a safe, stationary state. A legged robot breaks this assumption: its safe state must be actively held, and removing power from a walking robot produces an uncontrolled fall, which is itself a hazard [1]. The selected actuators are back-drivable (Trade Study page, section 5.1), so when their power is removed the legs fold under the body's weight. The cited analysis therefore describes a stop that keeps control authority until the robot reaches a stable posture, resembling the "controlled stop" category of machinery standards, rather than immediate power removal [1]. A quadruped standing on four legs is more stable than the bipeds that analysis addresses, but the same reasoning applies while it walks. Table II compares the ways the robot can stop.

A layered stop should be implemented at no extra software cost: a software soft stop first switches the joints to damping and lowers the robot into a crouch, and the hardware emergency stop then removes motor power after a timeout, or immediately when the physical button is pressed. Immediate hardware power removal alone is the runner-up, acceptable only while the robot hangs from a gantry.

**TABLE II: Stopping strategies**

| Strategy | Cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- |
| Damping soft stop (zero stiffness, damping only) | $0 | Robot sinks slowly instead of collapsing; no power removal | Depends on software and on the network being alive | ●●○ |
| Controlled crouch, then damping | $0 | Ends in a stable, low posture | Needs a working estimator and controller | ●●○ |
| Immediate hardware power removal | Contactor, buttons and receiver; not priced | Independent of all software; always works | Uncontrolled fall [1]; back-drivable legs collapse | ●●○ last resort |
| Layered: soft stop, then hardware removal after a timeout or on the physical button | Same as hardware removal | Controlled when software works, certain when it does not | More states to design and test | ●●● |

## 4. Emergency stop hardware

The emergency stop is the one safety function that must not depend on software. It should open the motor contactor on the power distribution board (Power System page, Fig. 1); Stanford Doggo implemented its emergency stop as a relay in series with a push button [2]. The following features should be included:

- A physical, latching button on the robot and a wireless button carried by the operator, both able to open the contactor.
- Fail-safe wiring: a broken wire or a lost wireless link opens the contactor rather than leaving it closed.
- The emergency-stop state wired to the hub, which already reads the e-stop input (Trade Study Table II), so that software knows a stop is in progress and starts the soft stop at once.
- A deliberate reset action, so that releasing the button does not restart the motors.
- Logic power left on during a stop, so the computers record the event (Power System page, section 2).

## 5. Watchdogs and limits

A watchdog detects that something has stopped happening on time, such as packets, pulses or a software loop, and triggers a defined response. Every level of the system should watch the level that commands it, so that a fault anywhere ends in a safe state rather than a frozen command. Table III lists the proposed watchdogs and limits.

**TABLE III: Watchdogs and limits**

| Level | Check | Trigger (proposed) | Response | Source |
| --- | --- | --- | --- | --- |
| Leg MCU | Command timeout | 3 consecutive missed command packets | Switch to damping | Trade Study Table XIV; Requirements page, CTL-06 |
| Leg MCU | Sync-pulse loss | 3–5 ms without a pulse | Run on its own timer, switch to damping, set a fault flag | Trade Study page, section 8.6 |
| Leg MCU | Hardware watchdog timer | Firmware stops refreshing it | Reset with motors disabled until re-enabled | — |
| Leg MCU | Joint angle, current and temperature limits | Any limit exceeded | Clamp the torque or disable the joint | Trade Study Table XIV |
| Hub | Emergency-stop input and battery voltage | Button pressed or voltage below threshold | Report the fault and command a soft stop | Power System page, section 8 |
| Computer | Control-thread deadline and estimator health | Missed deadline or diverging estimate | Soft stop | — |
| Computer | Operator link | No operator command for 500 ms | Stop walking and stand, then crouch | — |

## 6. Test safety

- Until standing and walking are validated, the robot should hang from a gantry or harness that catches it before it falls (Requirements page, SAF-05).
- The test area should be cleared, with no one within reach of the legs while the motors are enabled.
- Two people should be present for powered tests: one operating, one holding the emergency stop.
- New firmware should be run first with the robot suspended and the joint limits reduced.
- Every powered test should be logged (Test Plan page, section 6).

## 7. Battery safety

Lithium-ion batteries can catch fire after a short circuit, overcharging or physical damage. The protection, charging and storage practices on the Power System page, sections 7 and 9, apply, and a battery should be inspected after every fall.

## 8. Pre-run checklist

- [ ] Gantry or harness attached for any test before walking is validated.
- [ ] Physical and wireless emergency stops tested before enabling the motors.
- [ ] Battery charged, undamaged and secured.
- [ ] Joint limits and current limits loaded and confirmed in the leg packets.
- [ ] All five boards report the same firmware version and a healthy sync status (Software Architecture page, section 5).
- [ ] Area cleared and a second person present.

## 9. Open decisions and next steps

- [ ] Choose the contactor, buttons and wireless emergency-stop receiver.
- [ ] Define the crouch posture and the timeout before hardware power removal.
- [ ] Confirm the watchdog thresholds in Table III during testing.
- [ ] Build or buy a gantry for early tests.

## 10. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Sources were checked on October 31, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Toward certified functional safety for industrial humanoid robots: the fail-passive gap and a feasibility study (arXiv) | Removing power from a walking robot causes an uncontrolled fall; the safe state must be actively held; controlled stop | https://arxiv.org/pdf/2608.02809 |
| 2 | Stanford Doggo: an open-source, quasi-direct-drive quadruped (arXiv) | 0.9 m/s steady speed; 3:1 belt drive with plastic pulleys; coaxial linkage with continuous rotation; relay and push-button emergency stop; belt tension maintenance | https://arxiv.org/pdf/1905.04254 |
