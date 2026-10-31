# Test Plan for a Quadruped Robot

This page defines how the quadruped robot should be brought up and verified: the order of test stages from bare electronics to free walking, the timing, synchronization and safety tests, the instruments needed, and the records kept for every test. Each stage refers to the requirement identifiers on the Requirements page that it verifies.

**As of:** October 31, 2026

**Status:** Planning document. Pass criteria marked *proposed* should be confirmed with the requirements.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Test stages](#2-test-stages)
3. [Timing and synchronization tests](#3-timing-and-synchronization-tests)
4. [Safety tests](#4-safety-tests)
5. [Instruments and fixtures](#5-instruments-and-fixtures)
6. [Test records](#6-test-records)
7. [Open decisions and next steps](#7-open-decisions-and-next-steps)

---

## 1. Purpose and scope

A robot assembled all at once and switched on for the first time tends to fail in several ways simultaneously, and the faults are then difficult to separate. Testing in stages, each adding one layer to a configuration already verified, keeps every fault close to its cause. Each stage below must pass before the next begins, and a failure returns the work to the stage where the fault belongs. The plan also makes timing visible, because most problems in a distributed control system appear first as timing faults.

## 2. Test stages

The stages progress from electronics without motors, through a single actuator and a single leg, to the full robot suspended from a gantry and finally to free walking. Table I lists the stages, what each verifies, its proposed pass criteria and the requirements it covers.

**TABLE I: Test stages**

| Stage | Setup | Verifies | Pass criteria (proposed) | Requirements |
| --- | --- | --- | --- | --- |
| 0. Electronics bench | Five boards, switch and computer; no motors | Packets, sync, timing, logging | 1 h at 1 kHz with packet loss below 0.01%; sync skew below 1 µs; round trip within 197–447 µs (Trade Study Table XVI) | CTL-02, CTL-03, SW-04, SW-05 |
| 1. Actuator test stand | One actuator on a fixture with a lever arm, on a laboratory supply with a regeneration clamp | Torque constant, friction, latency, velocity noise, temperature rise | Values measured and recorded; temperature stays within the limit at the rated 7.5 N·m for the chosen duration | SEN-06, PWR-04 |
| 2. Single-leg stand | One leg on a fixture with a vertical slide | Impedance control, contact detection, drop tests | Control at 1–2 kHz with jitter below 50 µs; contact detected within 5 ms | CTL-01, SEN-04 |
| 3. Full robot on a gantry, feet clear of the ground | Robot suspended | All legs together, sync health, watchdogs, soft stop and emergency stop | Every check in the Software Architecture page, Table III responds as designed; stops behave as on the Safety page | CTL-06, CTL-07, SAF-01, SAF-02, SAF-04 |
| 4. Standing on the gantry with slack | Feet on the ground, gantry catches falls | Standing, sit and stand transitions, small pushes, power draw | Stands for 10 min; battery power recorded for sizing | PHY-01, PWR-02, PERF-07 |
| 5. Walking on a harness | Harness or gantry following the robot | Static walk, then trot | Reaches PERF-01 and PERF-02 values without a fall | PERF-01, PERF-02 |
| 6. Free walking indoors | No harness; operator with emergency stop | Run time, teleoperation, logging | Walks for the PERF-06 run time on one charge | PERF-06, MIS-01, MIS-04 |
| 7. Outdoor and localization | Mapped area, lidar localization | Outdoor walking, map-based localization | Completes a mapped route | MIS-02, MIS-05 |

## 3. Timing and synchronization tests

- **Round-trip latency:** a leg toggles a spare pin at the sync edge and again when the command for that tick is applied, and an oscilloscope measures the interval (Trade Study page, section 8.5).
- **Linux latency:** `cyclictest` measures the worst-case wake-up latency of the computer's real-time kernel (Trade Study page, section 7.3).
- **Sync skew:** every board toggles a spare pin at the sync edge and a multi-channel logic analyzer measures the skew between boards (Software Architecture page, section 5).
- **Fault injection:** unplugging the sync wire, an Ethernet cable or the operator link, one at a time, must trigger the responses in the Software Architecture page, Table III, and the Safety page, Table III.

## 4. Safety tests

- **Emergency-stop response time:** the time from pressing each button, physical and wireless, to the contactor opening and the motor bus discharging should be measured and recorded.
- **Soft stop:** the robot should reach the damped crouch from standing and from walking (Safety page, section 3).
- **Low battery:** a laboratory supply lowered below the threshold should trigger the soft stop (Power System page, section 8).
- **Limits:** each joint limit, current limit and temperature limit should be triggered deliberately on the test stand.

## 5. Instruments and fixtures

- Oscilloscope or multi-channel logic analyzer for timing and synchronization.
- Current-limited laboratory power supply with a regeneration clamp (Power System page, section 5).
- Multimeter and a current probe or shunt for the motor bus.
- Actuator test stand with a lever arm and a scale or load cell for torque measurement.
- Single-leg fixture with a vertical slide.
- Gantry or harness for the full robot (Safety page, section 6).
- Scale for weighing components (Mechanical Design page, section 2).
- Optional thermal camera or infrared thermometer for actuator and electronics temperatures.

## 6. Test records

Every powered test should produce a record, so that results can be compared across firmware versions and faults can be traced. Table II lists what each record should contain.

**TABLE II: Contents of a test record**

| Field | Example |
| --- | --- |
| Date, time and people present | October 31, 2026, 14:00; operator and safety observer |
| Test stage and procedure | Stage 2, contact-detection test |
| Firmware and software versions | Commit identifier of each board and of the computer software |
| Configuration | Configuration file name and control rate |
| Power source | Battery identifier and starting voltage, or laboratory supply |
| Result | Pass or fail against the criteria in Table I |
| Log files | MCAP file names (Software Architecture page, section 6) |
| Notes and follow-up actions | Observations, faults and actions |

## 7. Open decisions and next steps

- [ ] Confirm the proposed pass criteria with the Requirements page.
- [ ] Design and build the actuator test stand and the single-leg fixture.
- [ ] Choose the logic analyzer and the gantry or harness.
- [ ] Create the test-record template in the repository or the wiki.
