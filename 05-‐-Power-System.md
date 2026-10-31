# Power System for a Quadruped Robot

This page describes how the quadruped robot should store, distribute and protect electrical power: the power architecture, the power budget and battery sizing, battery voltage, regenerated energy, pre-charging, protection, monitoring and battery handling. The battery is not yet included in the hardware budget on the Trade Study page, and its size follows from the run-time requirement on the Requirements page.

**As of:** October 31, 2026

**Status:** Planning document. Power figures marked *to be measured* should be filled in during bench testing.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Power architecture](#2-power-architecture)
3. [Power budget and battery sizing](#3-power-budget-and-battery-sizing)
4. [Battery voltage](#4-battery-voltage)
5. [Regenerated energy](#5-regenerated-energy)
6. [Pre-charge](#6-pre-charge)
7. [Protection and wiring](#7-protection-and-wiring)
8. [Monitoring](#8-monitoring)
9. [Charging, storage and bench power](#9-charging-storage-and-bench-power)
10. [Open decisions and next steps](#10-open-decisions-and-next-steps)
11. [Sources](#11-sources)

---

## 1. Purpose and scope

The power system must deliver short current peaks to twelve actuators during landings, a steady supply to the computers and sensors, and a safe way to remove motor power in an emergency. Mistakes here damage hardware quickly: a bus voltage spike can destroy motor drivers, and a short circuit in a lithium battery can start a fire. This page sets out the architecture and the decisions that must be made before the power distribution board on the Electronics page is designed.

## 2. Power architecture

A power architecture defines how energy flows from the battery to each load and where it can be switched off. The robot needs two branches: a high-current motor branch that the emergency stop can remove, and a logic branch that keeps the Teensy boards, network switch, computer and sensors running during a stop so that the fault is logged. Fig. 1 shows the proposed arrangement.

```mermaid
flowchart LR
    BAT["Battery pack<br/>with BMS"] --> MF["Main fuse"]
    MF --> PRE["Pre-charge<br/>and motor contactor"]
    PRE --> BUS["Motor bus<br/>48 V class"]
    BUS --> F1["Fuse"] --> L1["Leg 1<br/>3 actuators"]
    BUS --> F2["Fuse"] --> L2["Leg 2<br/>3 actuators"]
    BUS --> F3["Fuse"] --> L3["Leg 3<br/>3 actuators"]
    BUS --> F4["Fuse"] --> L4["Leg 4<br/>3 actuators"]
    MF --> LF["Logic fuse"] --> DC["DC-DC converters"]
    DC --> LOG["Teensy boards · switch<br/>Jetson · camera · lidar"]
    ES["Emergency stop<br/>physical and wireless"] -.->|opens| PRE
    HUB["Hub MCU<br/>V, I, temperature"] -.->|measures| BUS
```

**Fig. 1:** Proposed power architecture. Solid arrows carry power; dotted arrows are control and measurement signals. The emergency stop opens the motor contactor only, so the logic branch keeps running.

## 3. Power budget and battery sizing

A power budget lists the average and peak power of every load and determines the battery energy needed for the required run time. Usable energy is the battery's rated energy multiplied by the fraction that can be drawn without damaging the cells or dropping below the actuators' minimum voltage. The actuators' average power depends strongly on the gait and on terrain, so it must be measured on the robot rather than estimated from data sheets. Table I lists the loads, with the values already known from the Trade Study page.

**TABLE I: Power budget**

| Load | Quantity | Power | Source |
| --- | --- | --- | --- |
| SteadyWin GIM8108-8 actuators | 12 | To be measured while standing and trotting | — |
| Jetson Orin Nano Super | 1 | 7–25 W | Trade Study Table VIII |
| Unitree L2 lidar (or Livox Mid-360) | 1 | 10 W, 13 W peak while self-heating (Mid-360: 6.5 W) | Trade Study Table XXII |
| Depth camera | 1 | To be measured | — |
| Teensy 4.1 boards with carrier boards | 5 | To be measured | — |
| Ethernet switch | 1 | To be measured | — |
| DC-DC converter losses | — | To be measured | — |

The battery energy then follows from

E = P_avg × t / f_usable,

where P_avg is the measured average power, t the required run time and f_usable the usable fraction. As an example with assumed values, an average of 200 W for the 30-minute run time of PERF-06 with 80% usable energy requires 200 W × 0.5 h / 0.8 = 125 Wh (calculated). For comparison, Mini Cheetah carries a 120 Wh lithium-ion battery that lasts 30 minutes to 2 hours depending on the task [1].

## 4. Battery voltage

The battery's voltage varies with its state of charge, so the fully charged voltage, not the nominal voltage, must stay within every motor driver's maximum rating. Lithium-ion packs are built from cells in series (written as, for example, 13S); with a typical 3.7 V nominal and 4.2 V fully charged per cell, a "48 V" 13S pack reaches 54.6 V when full, a 12S pack 50.4 V and a 10S pack 42 V (calculated). A higher voltage lowers the current for the same power, which reduces cable losses, but leaves less margin below the drivers' limits. Table II compares these configurations. The selected actuators are specified for a 48 V supply (Trade Study Table III), so their maximum input voltage should be confirmed with the supplier before a pack is chosen; the mjbots moteus driver, for example, accepts only 10–44 V (Trade Study Table IV).

**TABLE II: Lithium-ion pack voltages (calculated)**

| Configuration | Nominal voltage | Fully charged voltage | Note |
| --- | --- | --- | --- |
| 10S | 37.0 V | 42.0 V | Within a 44 V driver limit |
| 12S | 44.4 V | 50.4 V | Must be within the actuator's maximum input |
| 13S | 48.1 V | 54.6 V | Matches "48 V" nominal; highest charged voltage |

## 5. Regenerated energy

When an actuator decelerates a load, as during every landing, it acts as a generator and returns the kinetic energy to the DC bus as current. A battery can usually absorb this current, but most laboratory power supplies cannot, so the bus voltage rises and can damage the drivers or the supply [2]. The regenerated current can also be refused by a fully charged battery or by a battery management system (BMS) that blocks charging current, so the bus voltage should be measured during hard landings even when running on battery. A regeneration clamp diverts the excess energy into a brake resistor and holds the bus within a few volts of the supply; the ODrive product clamps it to within 2.5 V of the input [2]. Table III compares the options for handling regenerated energy.

A brake resistor or regeneration clamp should be used whenever the robot runs from a laboratory supply, and the bus voltage should be logged on battery; the battery-only arrangement costs nothing extra and remains acceptable once measurements show that the bus stays within ratings. A regeneration clamp with a brake resistor is the runner-up for battery operation if those measurements show spikes.

**TABLE III: Options for handling regenerated energy**

| Option | Extra cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- |
| Battery absorbs regenerated energy | $0 | No extra parts; recovers some energy | Fails when the battery is full or the BMS blocks charging | ●●○ on battery |
| Brake resistor with a switching circuit on the bus | Not priced; a resistor and a switch | Works with any source; protects the drivers | Wastes the energy as heat; the resistor needs cooling | ●●● |
| Regeneration clamp with a brake resistor | Not priced | Blocks all reverse current to the supply and clamps the bus [2] | One more module to power and mount | ●●● for bench supplies |
| Laboratory supply with no protection | $0 | None | Bus voltage rises during deceleration and can damage the drivers or the supply [2] | ✗ |

## 6. Pre-charge

Motor drivers have large capacitors on their supply input, and connecting a charged battery directly to them draws a very large inrush current that stresses the capacitors and causes arcing and pitting in the switch or contactor [3]. A pre-charge circuit first connects the capacitors through a resistor, so that the bus voltage rises slowly, and closes the main contactor only when the capacitors are close to the battery voltage, typically 90–95% [3]. The pre-charge resistor, its switch and the main contactor should be placed on the power distribution board (Electronics page, section 5), ahead of the emergency stop.

## 7. Protection and wiring

- **Fuses** on the main battery lead, on each leg's motor branch and on the logic branch, so that a fault in one leg does not disable the whole robot.
- **Reverse-polarity protection** and **transient-voltage suppression** on every board's power input.
- **Locking connectors** rated for the peak current, since vibration loosens friction-fit connectors.
- **Wire gauge** chosen for the peak current of each branch and the allowed voltage drop.
- **Battery management system (BMS)** with cell balancing and protection against over-current, over-voltage, under-voltage and over-temperature.

## 8. Monitoring

The hub should measure the battery voltage, current and temperature at 1–10 Hz (Trade Study Table II) and include them in its packet. The computer should command a soft stop (Safety page, section 3) when the voltage falls below a threshold set from the battery's discharge curve, so that the robot sits down before it loses power. The motor bus voltage should be logged at a higher rate during testing to capture regeneration spikes (section 5).

## 9. Charging, storage and bench power

- Batteries should be charged under supervision, with a charger matched to the cell chemistry and cell count, and stored in a fire-resistant container.
- A battery that has been dropped, punctured or swollen should be removed from service.
- During early development the robot can be powered from a current-limited laboratory supply with a regeneration clamp (section 5); the Solo research robot was tethered for both power and data [4].

## 10. Open decisions and next steps

- [ ] Confirm the actuators' maximum input voltage and choose the cell count (section 4).
- [ ] Measure the average and peak power of standing and trotting, then size the battery (section 3).
- [ ] Choose the BMS, fuses, connectors and wire gauges.
- [ ] Design the pre-charge and contactor circuit with the power distribution board.
- [ ] Measure the motor bus voltage during hard landings on battery and on the laboratory supply.
- [ ] Set the low-voltage soft-stop threshold.

## 11. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Sources were checked on October 31, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Mini Cheetah (Robots Guide) | 9 kg; 48 × 27 × 30 cm; 8.8 km/h; 5 rad/s turning; 120 Wh battery lasting 30 min–2 h; aluminum frame with plastic protectors; operates upside down | https://robotsguide.com/robots/minicheetah |
| 2 | ODrive regeneration clamp (ODrive Robotics) | Regenerated energy raises the DC bus voltage on most power supplies; batteries can absorb it; clamp within 2.5 V of the input | https://shop.odriverobotics.com/products/odrive-regeneration-clamp |
| 3 | Pre-charge circuits lead to safer EVs (Electronic Design) | Inrush current into capacitors; contactor arcing and pitting; pre-charge resistor; main contactor closed at 90–95% of the voltage | https://www.electronicdesign.com/technologies/power/article/21280232/electronic-design-pre-charge-circuits-lead-to-safer-evs |
| 4 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | Solo electronics; foot sensor triggers at 3 N within 3 ms versus about 31 ms from motor current; belt chosen over spur gears; cable routing limits joints to about three turns; motor-side encoders; tethered power | https://arxiv.org/pdf/1910.00093 |
