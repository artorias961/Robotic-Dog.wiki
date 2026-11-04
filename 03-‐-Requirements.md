# Requirements for a Quadruped Robot

> [!NOTE]
> **TODO.** This page is written when the team reaches this stage. Until then, the [Home](Home) page and the [Trade Study](01-%E2%80%90-Trade-Study) are the reference. The earlier draft is in this page's history.

**Will cover:** the requirements of the first milestone, each with a value and how it is checked.

## To do

- [ ] Write the requirement table, starting from the values the Trade Study uses: 1 kHz joint control with jitter below 50 µs; one state and one command packet per leg every cycle; sync skew between legs below 1 µs; damping after 3 missed command packets; the leg's own timer and damping after 3–5 ms without sync; a motor bus at or below 48 V.
- [ ] Decide the mass limit (12 kg proposed) and the trot speed (0.5 m/s proposed).
- [ ] Define what the 50 µs jitter is measured on: the sample instant, the start of the control thread, or the CAN transmit.
- [ ] Set a reaction time for each watchdog. Zephyr's watchdog driver for this chip accepts nothing shorter than 500 ms, so faster faults must be caught in software.
- [ ] Decide whether joint angles must be known at power-up without homing; this depends on whether the actuator's dual-encoder option reports the absolute angle.
- [ ] Choose the operator's gamepad and link, and what the operator sees.
- [ ] Set the project budget.
