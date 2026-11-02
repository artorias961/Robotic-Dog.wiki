# Power System for a Quadruped Robot

This page describes how the quadruped robot is powered for its first milestone: a current-limited bench supply through the tether, a motor branch that the emergency stop can remove, protection against regenerated energy, and the logic branch. Battery operation comes later and is summarized in section 7.

**As of:** November 1, 2026

**Status:** Planning document. Power figures marked *to be measured* are filled in during bench testing.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Power architecture](#2-power-architecture)
3. [Motor-bus voltage](#3-motor-bus-voltage)
4. [Regenerated energy](#4-regenerated-energy)
5. [Protection and wiring](#5-protection-and-wiring)
6. [Monitoring and power budget](#6-monitoring-and-power-budget)
7. [Battery operation (later)](#7-battery-operation-later)
8. [Sources](#8-sources)

---

## 1. Purpose and scope

The power system must deliver short current peaks to twelve actuators during landings, a steady supply to the computers, and a safe way to remove motor power in an emergency. A bus voltage spike can destroy motor drivers within milliseconds, so the bench supply is protected against regenerated energy from the first test. The Solo research robot was likewise tethered for power and data [1].

## 2. Power architecture

The robot needs two branches: a motor branch that the emergency stop removes, and a logic branch that keeps the Teensy boards, switch and computer running during a stop so that the fault is logged. Fig. 1 shows the arrangement for the first milestone.

```mermaid
flowchart LR
    PSU["Bench supply<br/>current-limited, ≤ 48 V"] --> MF["Main fuse"]
    MF --> RC["Regeneration clamp<br/>and brake resistor"]
    RC --> K["Motor contactor"]
    K --> BUS["Motor bus"]
    BUS --> F1["Fuse"] --> L1["Leg 1<br/>3 actuators"]
    BUS --> F2["Fuse"] --> L2["Leg 2<br/>3 actuators"]
    BUS --> F3["Fuse"] --> L3["Leg 3<br/>3 actuators"]
    BUS --> F4["Fuse"] --> L4["Leg 4<br/>3 actuators"]
    MF --> LF["Logic fuse"] --> DC["DC-DC converters"]
    DC --> LOG["Teensy boards · switch<br/>computer"]
    ES["Emergency stop<br/>physical and wireless"] -.->|opens| K
    HUB["Hub MCU<br/>bus voltage and current"] -.->|measures| BUS
```

**Fig. 1.** Power architecture for the first milestone. Solid arrows carry power; dotted arrows are control and measurement signals. The emergency stop opens the motor contactor only, so the logic branch keeps running.

## 3. Motor-bus voltage

The GDS68 driver of the selected actuator is rated 48 V nominal and accepts 12–56 V [2]. The supply voltage plus any regeneration spike must stay below 56 V (Requirements page, PWR-01). The bench supply should therefore be set at 48 V or less, which leaves at least 8 V for spikes. When a battery replaces the supply, its fully charged voltage sets the bus: Table I shows the common lithium-ion pack sizes, with 3.7 V nominal and 4.2 V fully charged per cell.

**TABLE I: Lithium-ion pack voltages against the 56 V limit (calculated)**

| Configuration | Nominal voltage | Fully charged voltage | Margin to 56 V when full | Note |
| --- | --- | --- | --- | --- |
| 10S | 37.0 V | 42.0 V | 14.0 V | Lower torque at speed |
| 12S | 44.4 V | 50.4 V | 5.6 V | Recommended |
| 13S | 48.1 V | 54.6 V | 1.4 V | Too little margin for regeneration |

The 56 V limit comes from a retailer listing and should be confirmed with the seller before a supply or pack is bought (Plan and Status page, question Q-1).

## 4. Regenerated energy

When an actuator decelerates a load, as during every landing, it acts as a generator and returns energy to the bus. Most laboratory power supplies cannot absorb this current, so the bus voltage rises and can damage the drivers or the supply [3]. A regeneration clamp diverts the excess energy into a brake resistor; the ODrive clamp ($89, sold out at the last check) holds the bus within 2.5 V of its input [3].

A regeneration clamp with a brake resistor shall be fitted for every powered test on the bench supply, and the bus voltage shall be measured during hard deceleration (Requirements page, PWR-04). A brake resistor with a switching circuit on the bus is the runner-up if no clamp can be bought. A supply with no protection is not acceptable.

## 5. Protection and wiring

- **Fuses** on the main supply lead, on each leg's motor branch and on the logic branch, so that a fault in one leg does not disable the whole robot.
- **Reverse-polarity protection** and **transient-voltage suppression** on every board's power input.
- **Locking connectors** rated for the peak current, since vibration loosens friction-fit connectors.
- **Wire gauge** chosen for the peak current of each branch and the allowed voltage drop, including the tether.
- **Current limit** on the bench supply set just above the measured peak draw once stage 4 has measured it.

## 6. Monitoring and power budget

The hub measures the motor-bus voltage and current at 1–10 Hz and includes them in its packet; during testing the bus voltage is also logged at a higher rate to capture regeneration spikes. Table II lists the loads. The actuators' average power depends strongly on the gait, so it is measured on the robot in test stage 4 rather than estimated.

**TABLE II: Power budget**

| Load | Quantity | Power | Source |
| --- | --- | --- | --- |
| SteadyWin GIM8108-8 actuators | 12 | To be measured standing and trotting | — |
| Jetson Orin Nano Super (or a laptop on the tether) | 1 | 7–25 W | Trade Study page, section 7.1 |
| Teensy 4.1 boards with carrier boards | 5 | To be measured | — |
| Ethernet switch | 1 | To be measured | — |
| DC-DC converter losses | — | To be measured | — |
| Reserved for a later lidar | 1 | 15 W | Mechanical Design page, section 6 |

## 7. Battery operation (later)

A battery replaces the bench supply once the robot walks untethered. Its energy follows from E = P_avg × t / f_usable, where P_avg is the average power measured in test stage 4, t the run time and f_usable the usable fraction. As an example with assumed values, 200 W for 30 minutes at 80% usable energy needs 125 Wh (calculated); Mini Cheetah carries a 120 Wh battery [4]. Switching a battery onto the drivers' input capacitors needs a pre-charge circuit, which charges them through a resistor before the main contactor closes at 90–95% of the battery voltage [5]. The battery also needs a battery management system with cell balancing and protection, a charger matched to the chemistry, supervised charging, fire-resistant storage and a check after every fall. A full battery or a battery management system can refuse regenerated current, so the bus voltage must be measured again on battery.

## 8. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Sources were checked on November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | Solo tethered for data and external power | https://arxiv.org/pdf/1910.00093 |
| 2 | SteadyWin GIM8108-8 listing (AIFITLAB) | GDS68 driver: 48 V nominal, 12–56 V | https://aifitlab.com/products/steadywin-gim8108-8-planetary-reducer-servo-motor |
| 3 | ODrive regeneration clamp (ODrive Robotics) | Most DC supplies cannot absorb regenerated energy; clamp within 2.5 V of the input; $89, sold out | https://shop.odriverobotics.com/products/odrive-regeneration-clamp |
| 4 | Mini Cheetah (Robots Guide) | 120 Wh lithium-ion battery | https://robotsguide.com/robots/minicheetah |
| 5 | Pre-charge circuits lead to safer EVs (Electronic Design) | Inrush into capacitors; pre-charge resistor; main contactor closed at 90–95% of the voltage | https://www.electronicdesign.com/technologies/power/article/21280232/electronic-design-pre-charge-circuits-lead-to-safer-evs |
