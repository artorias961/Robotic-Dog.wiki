# Mechanical Design for a Quadruped Robot

This page collects the mechanical decisions that must be made before parts are machined or printed: the mass budget, actuator torque margin, leg geometry and transmission, feet, frame, cable routing and thermal management. It builds on the actuators selected on the Trade Study page and supplies the mass and torque figures used on the Requirements page.

**As of:** October 31, 2026

**Status:** Planning document. Calculated values use the stated assumptions and should be repeated once leg dimensions are chosen.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Mass budget](#2-mass-budget)
3. [Actuator torque check](#3-actuator-torque-check)
4. [Leg geometry and knee transmission](#4-leg-geometry-and-knee-transmission)
5. [Feet](#5-feet)
6. [Frame, falls and serviceability](#6-frame-falls-and-serviceability)
7. [Cable routing](#7-cable-routing)
8. [Thermal management](#8-thermal-management)
9. [Open decisions and next steps](#9-open-decisions-and-next-steps)
10. [Sources](#10-sources)

---

## 1. Purpose and scope

The mechanical design determines whether the selected actuators can carry the robot, whether the legs survive impacts, and how easily the robot can be repaired. Most of these choices are difficult to change after parts are made, so they should be settled early, using the requirements on the Requirements page as targets. This page does not select materials or manufacturing processes in detail; it records the decisions that affect the rest of the system.

## 2. Mass budget

A mass budget lists the mass of every component and compares the total with the mass limit, which the Requirements page proposes as 12 kg (PHY-01). It is the main input to the torque check in section 3 and to battery sizing on the Power System page. The actuators dominate: twelve SteadyWin GIM8108-8 units with drivers weigh 4.75 kg, about 40% of the proposed limit, before any frame, battery or computer is added. Components whose mass has not been published should be weighed on arrival, and the budget should be updated whenever a part changes. Table I lists the masses known so far.

**TABLE I: Mass budget against the proposed 12 kg limit**

| Item | Quantity | Mass each | Mass total | Source |
| --- | --- | --- | --- | --- |
| SteadyWin GIM8108-8 with driver | 12 | 396 g | 4,752 g | Trade Study Table III |
| Unitree L2 lidar | 1 | 230 g | 230 g | Trade Study Table XXII |
| Depth camera | 1 | To be weighed | — | — |
| Jetson Orin Nano Super with carrier | 1 | To be weighed | — | — |
| Teensy 4.1 boards with carrier boards | 5 | To be weighed | — | — |
| Ethernet switch, power board and wiring | — | To be weighed | — | — |
| Battery | 1 | Set by the Power System page | — | — |
| Frame, legs, transmissions and feet | — | Set by the design | — | — |
| **Known subtotal** | | | **4,982 g** | Calculated |
| **Remaining allowance** | | | **7,018 g** | Calculated against 12 kg |

## 3. Actuator torque check

The knee usually carries the largest sustained torque in a quadruped leg. A first estimate multiplies the vertical force on a foot by the horizontal distance between the knee and the foot. During a trot, two legs support the body, so each stance foot carries about half of the robot's weight; landing impacts raise this by a dynamic factor, assumed here to be 2.5. With a lower leg of 0.20 m held 30° from vertical, the horizontal knee-to-foot distance is 0.10 m. Table II compares the resulting knee torques for several robot masses with the GIM8108-8 ratings of 7.5 N·m continuous and 22 N·m at stall (Trade Study Table III).

A mass of 12 kg or less should be held as the design limit. At 12 kg the static knee torque is 5.9 N·m, about 79% of the continuous rating, and the dynamic peak of 14.7 N·m stays below the stall torque; at 15 kg the static torque reaches the continuous rating and leaves no thermal margin for standing. The calculation is a first estimate only, and it should be repeated with the final leg lengths and checked in simulation (Simulation and State Estimation page) for the hip joints and for gaits other than trotting.

**TABLE II: Knee torque for a trot, by robot mass (calculated)**

| Robot mass | Force per stance foot (static) | Knee torque, static | Knee torque, peak (×2.5) | Static torque as share of the 7.5 N·m rating | Rating |
| --- | --- | --- | --- | --- | --- |
| 8 kg | 39.2 N | 3.9 N·m | 9.8 N·m | 52% | ●●● |
| 10 kg | 49.1 N | 4.9 N·m | 12.3 N·m | 65% | ●●● |
| 12 kg | 58.9 N | 5.9 N·m | 14.7 N·m | 79% | ●●○ |
| 15 kg | 73.6 N | 7.4 N·m | 18.4 N·m | 98% | ✗ |

Assumptions: two feet in stance; g = 9.81 m/s²; 0.20 m lower leg at 30° from vertical; dynamic factor 2.5; no transmission ratio between the knee actuator and the joint.

## 4. Leg geometry and knee transmission

Leg inertia limits how fast a leg can swing and how hard it strikes the ground, so heavy parts should sit as close to the hip as possible. Placing the knee actuator at the hip and driving the knee through a transmission removes a motor from the lower leg and significantly reduces leg inertia [1]. The transmission options differ in reduction ratio, range of motion, friction and tolerance to impact. Belts are light and were used by both Stanford Doggo, with a 3:1 reduction and 3D-printed plastic pulleys [2], and the Solo robot, whose designers chose a two-stage timing belt over spur gears because gears handle impact loads poorly [3]. Chains carry higher loads; four-bar linkages limit knee travel to under 90°; and mounting the motor at the knee is simplest but raises leg inertia and control effort [1]. Table III compares these options.

A timing belt from a hip-mounted knee actuator is recommended, because it is the lightest option and is proven on open quadrupeds; its cost is low, since the belt and pulleys cost little next to an actuator. A chain is the runner-up if the knee torque in section 3 exceeds the belt's tooth-load rating after the leg length is chosen.

**TABLE III: Knee transmission options**

| Option | Relative cost | Leg inertia | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| Timing belt from a hip-mounted motor | Low | Low | Light; tolerates impact better than spur gears [3]; plastic pulleys are adequate because the belt spreads load over several teeth [2] | Needs a tensioner, which adds friction [1]; belt tension must be maintained [2] | ●●● |
| Chain from a hip-mounted motor | Low | Low | Carries higher loads; 8.18:1 overall reduction combined with a planetary stage in one design [1] | Typically heavier than a belt; also needs tension adjustment | ●●○ |
| Four-bar linkage | Low | Low | No tensioner; stiff | Knee range limited to under 90° [1] | ●●○ |
| Coaxial parallel linkage | Medium | Low | Continuous rotation in either direction, as on Stanford Doggo [2] | Two-joint planar leg; more complex shafts | ●●○ |
| Knee motor mounted at the knee | Low | High | Simplest; no transmission losses | Raises leg inertia and control effort [1] | ●○○ |

## 5. Feet

The feet absorb every impact and wear on every step, and they also carry the foot-contact sensor described on the Electronics page. A molded silicone foot wears quickly on abrasive ground, and one research team moved to vulcanized rubber for durability [1]. Feet should therefore be replaceable without disassembling the leg, and spare feet should be kept (Project Management page, section 5).

## 6. Frame, falls and serviceability

The frame should be designed to survive falls, because falls are certain during development; Mini Cheetah uses an aluminum frame with plastic protectors for this reason [4]. The following practices should be applied:

- Bumpers or sacrificial covers on the corners and on the sensors.
- Thread-locking compound on screws, since walking vibration loosens fasteners.
- Legs built as modules that can be removed with their actuators and wiring.
- The battery reachable without removing the sensors or the computer (Requirements page, PHY-05).
- Mounting points for the depth camera and lidar as described in the mounting guidelines on the Trade Study page, section 9.4, including a forward tilt for a hemispherical lidar.

## 7. Cable routing

Cables crossing rotating joints limit joint travel and are a common source of intermittent faults; on the Solo robot, cable routing limited the multi-turn joints to about three turns in each direction [3]. Cables should run along the joint axis where possible, with service loops sized for the full range of motion, strain relief at both ends and connectors at the base of each leg so that a leg can be replaced as a unit. Strain relief was one of the main reliability measures in a recent open quadruped design [1].

## 8. Thermal management

Each actuator heats in proportion to the square of its current, so its continuous torque must stay below the rated value (section 3); the leg packets already carry each motor's temperature (Trade Study page, section 8.2), which should be logged and limited. The Jetson dissipates 7–25 W (Trade Study Table VIII) and needs airflow inside the body, and the battery should not sit against the computer or the actuators.

## 9. Open decisions and next steps

- [ ] Choose leg segment lengths and repeat the torque check in section 3.
- [ ] Choose the knee transmission (section 4) and check the belt or chain rating against the peak knee torque.
- [ ] Weigh every component on arrival and keep the mass budget in section 2 current.
- [ ] Design the feet to accept the foot-contact sensor and to be replaceable.
- [ ] Plan cable paths and connector positions for each leg module.
- [ ] Decide the cooling path for the Jetson inside the body.

## 10. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Sources were checked on October 31, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | A chain-driven, sandwich-legged quadruped robot: design and experimental analysis (arXiv) | Hip-mounted knee actuator reduces leg inertia; chain, belt, linkage and direct-drive trade-offs; 8.18:1 reduction; silicone feet wear; strain relief | https://arxiv.org/pdf/2503.14255 |
| 2 | Stanford Doggo: an open-source, quasi-direct-drive quadruped (arXiv) | 0.9 m/s steady speed; 3:1 belt drive with plastic pulleys; coaxial linkage with continuous rotation; relay and push-button emergency stop; belt tension maintenance | https://arxiv.org/pdf/1905.04254 |
| 3 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | Solo electronics; foot sensor triggers at 3 N within 3 ms versus about 31 ms from motor current; belt chosen over spur gears; cable routing limits joints to about three turns; motor-side encoders; tethered power | https://arxiv.org/pdf/1910.00093 |
| 4 | Mini Cheetah (Robots Guide) | 9 kg; 48 × 27 × 30 cm; 8.8 km/h; 5 rad/s turning; 120 Wh battery lasting 30 min–2 h; aluminum frame with plastic protectors; operates upside down | https://robotsguide.com/robots/minicheetah |
