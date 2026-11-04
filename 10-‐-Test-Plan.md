# Test Plan for a Quadruped Robot

> [!NOTE]
> **TODO.** This page is written when the team reaches this stage. Until then, the [Home](Home) page and the [Trade Study](01-%E2%80%90-Trade-Study) are the reference. The earlier draft is in this page's history.

**Will cover:** test stages 0–5, from the electronics bench to trotting on a harness, each with pass criteria.

## To do

- [ ] Order one or two actuators (GIM8108-8 with the GDS68 driver and the dual-encoder option), get the CAN protocol document, and run stage 1 before ordering the other ten.
- [ ] Stage 0, electronics bench: the Teensy boards, switch and computer without motors; packets, sync, timing, logging and the Zephyr go/no-go gate (Trade Study, section 6.3).
- [ ] Stage 1, actuator test stand: CAN protocol, reply delay, torque constant, friction, velocity noise, temperature rise and bus voltage during hard deceleration.
- [ ] Stage 2, single-leg fixture: impedance control with three actuators, the contact estimate and drop tests.
- [ ] Stage 3, full robot suspended on the gantry: every check, watchdog and stop.
- [ ] Stage 4, standing on the gantry: sit and stand, small pushes, average and peak power.
- [ ] Stage 5, walking on the harness: static walk, then trot.
- [ ] Write pass criteria for each stage once the Requirements page is written.
