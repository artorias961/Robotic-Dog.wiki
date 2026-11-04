# Software Architecture for a Quadruped Robot

> [!NOTE]
> **TODO.** This page is written when the team reaches this stage. Until then, the [Home](Home) page and the [Trade Study](01-%E2%80%90-Trade-Study) are the reference. The earlier draft is in this page's history.

**Will cover:** the software layers, the hardware interface, the control period, sync checks, signal processing, logging and firmware management.

## To do

- [ ] Write the leg and hub firmware foundations: CAN driver, UDP sockets, sync-edge timestamping, impedance control, limits and watchdogs.
- [ ] Write the hardware interface for the simulator first, then for the robot, with MCAP logging.
- [ ] Plan the firmware threads and interrupt priorities. Zephyr's Ethernet driver handles received packets in a cooperative thread, and most interrupts on this chip share one default priority, so both affect the 50 µs jitter budget.
- [ ] Add CMSIS-DSP (`CONFIG_CMSIS_DSP=y`) when signal processing starts; the hardware floating-point unit is already enabled in the leg firmware's `prj.conf`.
- [ ] Define the start-up and shut-down sequences together with the Safety page.
- [ ] Decide how each board reports its firmware version and how all boards are flashed.
