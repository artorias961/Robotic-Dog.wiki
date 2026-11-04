# Electronics and Custom Circuits for a Quadruped Robot

> [!NOTE]
> **TODO.** This page is written when the team reaches this stage. Until then, the [Home](Home) page and the [Trade Study](01-%E2%80%90-Trade-Study) are the reference. The earlier draft is in this page's history.

**Will cover:** the carrier board, power panel, contact detection, noise and debugging.

## To do

- [ ] Settle the number of Teensy boards per leg (Trade Study, section 3); it sets the number of carrier boards and their connections.
- [ ] Confirm the actuator's CAN frame format, and keep one actuator per CAN port (Trade Study, section 4).
- [ ] Draw the carrier board (leg and hub variants) and the power panel, review them, and order.
- [ ] Choose the pins for the CAN ports, Ethernet, the sync input and the IMU from the official pin tables (PJRC's Teensy 4.1 pinout and Zephyr's Teensy 4 board page). The default console UART shares its pins with the second CAN port, so the console uses the USB port.
- [ ] Plan grounding, cable routing and connectors against motor noise.
