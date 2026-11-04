# Safety for a Quadruped Robot

> [!NOTE]
> **TODO.** This page is written when the team reaches this stage. Until then, the [Home](Home) page and the [Trade Study](01-%E2%80%90-Trade-Study) are the reference. The earlier draft is in this page's history.

**Will cover:** hazards, the layered stop, the emergency stop, watchdogs, test safety and the pre-run checklist.

## To do

- [ ] Choose the motor contactor, the physical and wireless emergency-stop buttons and the receiver; wire them fail-safe and latching.
- [ ] Build or buy the gantry, and write the test-safety rules.
- [ ] Define the start-up and shut-down sequences: the legs stay disabled until the computer enables them, and the robot rises safely from lying down.
- [ ] Find out what the actuator does when its CAN commands stop. A Teensy that resets or hangs stops sending, so this decides whether the leg goes limp or holds its last command.
- [ ] Define the soft stop (damping, then a crouch) and when the emergency stop removes motor power.
- [ ] Decide how the robot detects a fall, so the legs can go limp before the gantry catches it.
- [ ] List the watchdogs at each level with their timeouts (see the Requirements page).
- [ ] Write the pre-run checklist.
