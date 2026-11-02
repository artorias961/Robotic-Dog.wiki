# Test Plan for a Quadruped Robot

This page defines how the quadruped robot is brought up and verified for its first milestone: the order of test stages from bare electronics to trotting on a harness, the timing, synchronization and safety tests, the instruments needed, and the records kept for every test. Each stage names the requirements on the Requirements page that it verifies.

**As of:** November 1, 2026

**Status:** Planning document. Pass criteria marked *proposed* are confirmed with the requirements.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Test stages](#2-test-stages)
3. [Timing and synchronization tests](#3-timing-and-synchronization-tests)
4. [Safety tests](#4-safety-tests)
5. [Instruments and fixtures](#5-instruments-and-fixtures)
6. [Test records](#6-test-records)

---

## 1. Purpose and scope

A robot assembled all at once and switched on for the first time tends to fail in several ways simultaneously, and the faults are then difficult to separate. Testing in stages, each adding one layer to a configuration already verified, keeps every fault close to its cause. Each stage below must pass before the next begins, and a failure returns the work to the stage where the fault belongs. Free walking, battery operation and outdoor tests are later stages, planned when that work starts.

## 2. Test stages

**TABLE I: Test stages of the first milestone**

| Stage | Setup | Verifies | Pass criteria (proposed) | Requirements |
| --- | --- | --- | --- | --- |
| 0. Electronics bench | Five boards, switch and computer; no motors | Packets, sync, timing, logging, the Zephyr go/no-go gate | 1 h at 1 kHz with packet loss below 0.01%; sync skew below 1 µs; network round trip within 197–447 µs (Trade Study page, section 8.4) | CTL-02, CTL-03, SW-04, SW-05 |
| 1. Actuator test stand | One actuator on a fixture with a lever arm, on the bench supply with a regeneration clamp | CAN protocol, reply delay, torque constant, friction, velocity noise, temperature rise, bus voltage during hard deceleration | Values measured and recorded; command-to-reply time within 270 µs; temperature within the limit at the rated 7.5 N·m for the chosen duration; bus below 56 V | CTL-01, SAF-03, PWR-01, PWR-04 |
| 2. Single-leg fixture | One leg on a fixture with a vertical slide | Impedance control with three actuators, contact estimate, belt slippage, drop tests | Control at 1 kHz with jitter below 50 µs; sync edge to actuator reply within 1 ms | CTL-01, CTL-02 |
| 3. Full robot on the gantry, feet clear of the ground | Robot suspended | All legs together, sync checks, watchdogs, soft stop and emergency stop | Every check in Software Architecture page Table I and Safety page Table II responds as designed | CTL-06, CTL-07, SAF-01, SAF-02, SAF-04 |
| 4. Standing on the gantry with slack | Feet on the ground; the gantry catches falls | Standing, sit and stand transitions, small pushes, power draw | Stands for 10 min; average and peak power recorded for the supply limit and later battery sizing | PHY-01, PHY-04 |
| 5. Walking on the harness | Harness or gantry following the robot | Static walk, then heuristic trot, operator commands | Reaches PERF-01 and PERF-02 without a fall | PERF-01, PERF-02, MIS-01, MIS-04 |

## 3. Timing and synchronization tests

- **Round-trip latency:** a leg toggles a spare pin at the sync edge and again when the actuator reply to that tick's command arrives, and an oscilloscope measures the interval (Trade Study page, section 8.4).
- **Actuator bus:** a logic analyzer on each CAN port measures the command and reply frames per cycle and the driver's reply delay.
- **Linux latency:** `cyclictest` measures the worst-case wake-up latency of the computer's real-time kernel (Trade Study page, section 7.3).
- **Sync skew:** every board toggles a spare pin at the sync edge, and a multi-channel logic analyzer measures the skew between boards (Software Architecture page, section 5).
- **Fault injection:** unplugging the sync wire, an Ethernet cable or the operator link, one at a time, triggers the responses in Software Architecture page Table I and Safety page Table II.

## 4. Safety tests

- **Emergency-stop response time:** the time from pressing each button, physical and wireless, to the contactor opening and the motor bus discharging is measured and recorded.
- **Soft stop:** the robot reaches the damped crouch from standing and from walking (Safety page, section 3).
- **Overvoltage:** hard deceleration on the bench supply keeps the bus below 56 V with the regeneration clamp fitted (Power System page, section 4).
- **Limits:** each joint limit, current limit and temperature limit is triggered deliberately on the test stand.

## 5. Instruments and fixtures

- Oscilloscope and a multi-channel logic analyzer with CAN decoding.
- Current-limited bench supply with a regeneration clamp (Power System page, section 4).
- Multimeter and a current probe or shunt for the motor bus.
- Actuator test stand with a lever arm and a scale or load cell for torque measurement.
- Single-leg fixture with a vertical slide.
- Gantry or harness for the full robot (Safety page, section 6).
- Scale for weighing components (Mechanical Design page, section 2).
- Optional thermal camera or infrared thermometer.

## 6. Test records

Every powered test produces a record, so that results can be compared across firmware versions and faults can be traced. Table II lists what each record contains.

**TABLE II: Contents of a test record**

| Field | Example |
| --- | --- |
| Date, time and people present | November 15, 2026, 14:00; operator and safety observer |
| Test stage and procedure | Stage 2, contact test |
| Firmware and software versions | Commit identifier of each board and of the computer software |
| Configuration | Configuration file name and control period |
| Power source | Supply voltage and current limit |
| Result | Pass or fail against the criteria in Table I |
| Log files | MCAP file names (Software Architecture page, section 7) |
| Notes and follow-up actions | Observations, faults and actions |
