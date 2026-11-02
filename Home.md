Welcome to the Robotic-Dog wiki!

Robotic-Dog is a quadruped robot whose software is written in plain C++, without the Robot Operating System (ROS).

**First milestone:** the robot stands, walks statically and trots at 0.5 m/s indoors while hanging from a gantry, with power and commands carried by a tether ([plan](00-%E2%80%90-Plan-and-Status#1-milestone-and-constraints)). Every page is scoped to this milestone; later work is listed on the Plan and Status page.

**Key choices**

- **Development environment:** Visual Studio Code with CMake and Ninja on Linux; a Windows preset is kept but untested ([setup](02-%E2%80%90-Development-Environment#3-vs-code-environment))
- **Compilers:** GCC for the computer and the Zephyr SDK for the firmware
- **Firmware:** Zephyr real-time operating system (RTOS), written in C++23 ([why Zephyr was selected](01-%E2%80%90-Trade-Study#63-rtos-for-the-microcontrollers))
- **Computer software:** C++20 on PREEMPT_RT Linux ([why these C++ versions](02-%E2%80%90-Development-Environment#4-c-language-standards))

## Pages

| Page | What it covers |
| --- | --- |
| [00 ‐ Plan and Status](00-%E2%80%90-Plan-and-Status) | Milestone, phases, checklist, open questions, risks, budget, later work and decision log |
| [01 ‐ Trade Study](01-%E2%80%90-Trade-Study) | Component choices with their main alternatives, timing, communication, latency budget and bill of materials |
| [02 ‐ Development Environment](02-%E2%80%90-Development-Environment) | VS Code, CMake presets, compilers, C++ standards and Zephyr firmware tools |
| [03 ‐ Requirements](03-%E2%80%90-Requirements) | The 25 requirements of the first milestone and how each is verified |
| [04 ‐ Mechanical Design](04-%E2%80%90-Mechanical-Design) | Mass budget, knee-torque check, transmission, feet, frame, cables and cooling |
| [05 ‐ Power System](05-%E2%80%90-Power-System) | Bench-supply architecture, voltage limit, regenerated energy, protection and later battery operation |
| [06 ‐ Safety](06-%E2%80%90-Safety) | Hazards, layered stop, emergency stop, watchdogs, test safety and checklist |
| [07 ‐ Electronics and Custom Circuits](07-%E2%80%90-Electronics-and-Custom-Circuits) | Carrier board, power panel, contact detection, noise and debugging |
| [08 ‐ Software Architecture](08-%E2%80%90-Software-Architecture) | Layers, hardware interface, control period, sync checks, signal processing, logging and firmware management |
| [09 ‐ Simulation and State Estimation](09-%E2%80%90-Simulation-and-State-Estimation) | Simulation model, sim-to-real gap, controller stages, orientation estimate and calibration |
| [10 ‐ Test Plan](10-%E2%80%90-Test-Plan) | Test stages 0–5 from the electronics bench to trotting on a harness |

## Abbreviations

| Abbreviation | Meaning |
| --- | --- |
| CAN, CAN FD | Controller Area Network, with Flexible Data rate |
| DMA | Direct memory access |
| EKF | Extended Kalman filter |
| FOC | Field-oriented control |
| FPU | Floating-point unit |
| IMU | Inertial measurement unit |
| MCU | Microcontroller unit |
| MPC | Model predictive control |
| PHY | Physical-layer chip of an Ethernet interface |
| PTP | Precision Time Protocol (IEEE 1588) |
| RTOS | Real-time operating system |
| SDK | Software development kit |
| SPI | Serial Peripheral Interface |
| UART | Universal asynchronous receiver-transmitter |
| UDP | User Datagram Protocol |
