# Mechanical Design for a Quadruped Robot

This page collects the mechanical decisions that must be made before parts are machined or printed: the mass budget, actuator torque margin, leg geometry and transmission, feet, frame, cable routing and thermal management. It builds on the actuators selected on the Trade Study page and supplies the mass and torque figures used on the Requirements page.

**As of:** November 1, 2026

**Status:** Planning document. Calculated values use the stated assumptions and should be repeated once leg dimensions and the knee belt ratio are chosen.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Mass budget](#2-mass-budget)
3. [Actuator torque check](#3-actuator-torque-check)
4. [Leg geometry and knee transmission](#4-leg-geometry-and-knee-transmission)
5. [Feet](#5-feet)
6. [Frame, falls and serviceability](#6-frame-falls-and-serviceability)
7. [Cable routing](#7-cable-routing)
8. [Thermal management](#8-thermal-management)
9. [Sources](#9-sources)

---

## 1. Purpose and scope

The mechanical design determines whether the selected actuators can carry the robot, whether the legs survive impacts, and how easily the robot can be repaired. Most of these choices are difficult to change after parts are made, so they should be settled early. This page does not select materials or manufacturing processes in detail (Plan and Status page, question Q-7).

## 2. Mass budget

The mass budget lists the mass of every component against the 12 kg limit of PHY-01. The first milestone is tethered, but the frame must later carry a battery and a lidar, so their mass is reserved now. The actuators dominate: twelve GIM8108-8 units with drivers weigh 4.75 kg, about 40% of the limit. Components whose mass has not been published should be weighed on arrival.

**TABLE I: Mass budget against the 12 kg limit**

| Item | Quantity | Mass each | Mass total | Source |
| --- | --- | --- | --- | --- |
| SteadyWin GIM8108-8 with GDS68 driver | 12 | 396 g | 4,752 g | [1] |
| Lidar, reserved for later (Unitree L2) | 1 | 230 g | 230 g | [2] |
| Battery, reserved for later | 1 | 1,000 g (estimate) | 1,000 g | About 125 Wh at 125 Wh/kg pack level (Power System page, section 7) |
| Jetson Orin Nano Super with carrier | 1 | To be weighed | — | — |
| Teensy 4.1 boards with carrier boards | 5 | To be weighed | — | — |
| Ethernet switch, power panel and wiring | — | To be weighed | — | — |
| Frame, legs, transmissions and feet | — | Set by the design | — | — |
| **Known and reserved subtotal** | | | **5,982 g** | Calculated |
| **Remaining allowance** | | | **6,018 g** | Calculated against 12 kg |

## 3. Actuator torque check

The knee usually carries the largest sustained joint torque in a quadruped leg. A first estimate multiplies the vertical force on a foot by the horizontal distance between the knee and the foot. During a trot, two legs support the body, so each stance foot carries about half of the robot's weight; landing impacts raise this by a dynamic factor, assumed here to be 2.5 until simulation gives a better value. With a lower leg of 0.20 m held 30° from vertical, the horizontal knee-to-foot distance is 0.10 m. Table II gives the joint torque at the knee; the actuator torque is the joint torque divided by the knee belt ratio N, which is not yet chosen.

**TABLE II: Knee joint torque for a trot, by robot mass (calculated)**

| Robot mass | Force per stance foot | Joint torque, two feet in stance | Joint torque, peak (×2.5) | Actuator share of the 7.5 N·m rating, N = 1 | Actuator share, N = 2 |
| --- | --- | --- | --- | --- | --- |
| 8 kg | 39.2 N | 3.9 N·m | 9.8 N·m | 52% | 26% |
| 10 kg | 49.1 N | 4.9 N·m | 12.3 N·m | 65% | 33% |
| 12 kg | 58.9 N | 5.9 N·m | 14.7 N·m | 79% | 39% |
| 15 kg | 73.6 N | 7.4 N·m | 18.4 N·m | 98% | 49% |

Assumptions: g = 9.81 m/s²; 0.20 m lower leg at 30° from vertical; dynamic factor 2.5 (unsourced); belt losses, a crouched stance and hip torque ignored. Standing on four feet halves the two-feet values.

A mass of 12 kg or less should be held as the design limit. Even with no knee reduction, the 12 kg trot torque is 79% of the continuous rating and the 14.7 N·m peak stays below the 22 N·m stall torque [1]; a belt reduction adds margin in proportion to its ratio. The check should be repeated with the final leg lengths, belt ratio and simulated gait loads (Simulation and State Estimation page), including the hip joints.

## 4. Leg geometry and knee transmission

Leg inertia limits how fast a leg can swing and how hard it strikes the ground, so heavy parts should sit near the hip. Placing the knee actuator at the hip and driving the knee through a transmission removes a motor from the lower leg [3]. Stanford Doggo used two 3:1 belt drives with plastic pulleys [4], and the Solo robot uses a two-stage 9:1 timing belt because spur gears handle impact loads poorly [5]. The authors of a chain-driven design report that Solo's belt is prone to slippage under high loads and chose a chain with an 8.18:1 overall reduction [3]. Table III compares the options.

A timing belt from a hip-mounted knee actuator is recommended, because it is light and proven on open quadrupeds and costs little next to an actuator. Its tooth rating should be checked against the peak torque with margin, and slippage tested on the single-leg fixture (Test Plan page, stage 2). A chain is the runner-up if the belt cannot carry the peak torque.

**TABLE III: Knee transmission options**

| Option | Relative cost | Leg inertia | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| Timing belt from a hip-mounted motor | Low | Low | Light; tolerates impact better than spur gears [5]; plastic pulleys are adequate [4] | Needs a tensioner; belt tension must be maintained [4]; can slip under high loads [3] | ●●● |
| Chain from a hip-mounted motor | Low | Low | Carries higher loads; 8.18:1 overall with a planetary stage in one design [3] | Heavier than a belt; needs tension adjustment | ●●○ |
| Four-bar linkage | Low | Low | No tensioner; stiff | Limited knee range | ●●○ |
| Knee motor mounted at the knee | Low | High | Simplest; no transmission losses | Raises leg inertia | ●○○ |

## 5. Feet

The feet absorb every impact and wear on every step. A molded silicone foot wears quickly on abrasive ground, and one research team plans vulcanized rubber for durability [3]. Feet should be replaceable without disassembling the leg, and spare feet should be kept. A foot-contact sensor is not part of the first milestone (Electronics page, section 5), but the foot should leave room for one.

## 6. Frame, falls and serviceability

The frame should survive falls, because falls are certain during development; Mini Cheetah uses an aluminum frame with plastic protectors for this reason [6]. The following practices should be applied:

- Bumpers or sacrificial covers on the corners.
- Thread-locking compound on screws, since walking vibration loosens fasteners.
- Legs built as modules that can be removed with their actuators and wiring.
- A battery bay reachable without removing the computer, reserved for later.
- A mount on top of the body toward the front, with nothing above it, reserved for a later lidar, and 15 W reserved for it in the power design.
- Attachment points for the gantry or harness near the center of mass.

## 7. Cable routing

Cables crossing rotating joints limit joint travel and are a common source of intermittent faults; on the Solo robot, cable routing limited the multi-turn joints to about three turns in each direction [5]. Cables should run along the joint axis where possible, with service loops sized for the full range of motion, strain relief at both ends and connectors at the base of each leg so that a leg can be replaced as a unit. Cable strain reliefs resolved disconnection problems in a recent open quadruped [3].

## 8. Thermal management

Each actuator heats in proportion to the square of its current, so its continuous torque must stay below the rated value (section 3); the leg packets carry each motor's temperature (Trade Study page, section 8.2), which is logged and limited. The Jetson dissipates 7–25 W and needs airflow inside the body, and the battery bay should not sit against the computer or the actuators.

## 9. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Sources were checked on November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | SteadyWin GIM8108-8 listing (AIFITLAB) | 396 g with driver; 7.5 N·m rated; 22 N·m stall | https://aifitlab.com/products/steadywin-gim8108-8-planetary-reducer-servo-motor |
| 2 | 4D LiDAR L2 (Unitree) | 230 g | https://unitree.com/L2/ |
| 3 | A chain-driven, sandwich-legged quadruped robot: design and experimental analysis (arXiv) | Hip-mounted knee actuator; 8.18:1 reduction; Solo's belt prone to slippage under high loads; silicone feet wear and vulcanized rubber planned; strain relief | https://arxiv.org/html/2503.14255v1 |
| 4 | Stanford Doggo: an open-source, quasi-direct-drive quadruped (arXiv) | Two 3:1 belt drives with plastic pulleys; belt-tension maintenance | https://arxiv.org/pdf/1905.04254 |
| 5 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | Two-stage 9:1 timing belt chosen over spur gears; cable routing limits joints to about three turns | https://arxiv.org/pdf/1910.00093 |
| 6 | Mini Cheetah (Robots Guide) | Aluminum frame with plastic protectors | https://robotsguide.com/robots/minicheetah |
