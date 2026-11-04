Welcome to the Robotic-Dog wiki!

Robotic-Dog is a quadruped robot whose software is written in plain C++, without the Robot Operating System (ROS).

**First milestone:** the robot stands, walks statically and trots at 0.5 m/s indoors while hanging from a gantry, with power and commands carried by a tether. Every page is scoped to this milestone.

**Key choices**

- **Development environment:** Visual Studio Code with CMake and Ninja on Windows or Linux, using portable compilers kept in the [code repository](https://github.com/artorias961/Robotic-Dog): WinLibs MinGW-w64 GCC in `tools/mingw64` on Windows and xPack GCC in `tools/linux-x64` on Linux
- **Compilers:** GCC for the computer and the Zephyr SDK 1.0.1 for the firmware
- **Firmware:** Zephyr 4.4.0 real-time operating system (RTOS) on Teensy 4.1 boards, written in C++20 ([why Zephyr was selected](01-%E2%80%90-Trade-Study#63-rtos-for-the-microcontrollers))
- **Leg firmware code:** the [Robotic-Dog-Leg](https://github.com/artorias961/Robotic-Dog-Leg) repository, included in the code repository as `submodule/legs`; its [wiki](https://github.com/artorias961/Robotic-Dog-Leg/wiki) explains how to install Zephyr and flash a Teensy
- **Computer software:** C++20 on PREEMPT_RT Linux ([decision log](01-%E2%80%90-Trade-Study#11-decision-log))

## Pages

The Trade Study is the reference for the design. Pages marked **TODO** are to-do lists for now; each is written when the team reaches that stage, and its earlier draft stays in the page history.

| Page | What it covers | Status |
| --- | --- | --- |
| [01 ‐ Trade Study](01-%E2%80%90-Trade-Study) | Component choices with their main alternatives, timing, communication, latency budget, bill of materials and decision log | Current |
| [02 ‐ Development Environment](02-%E2%80%90-Development-Environment) | VS Code, CMake presets, compilers, C++ standards and Zephyr firmware tools | TODO |
| [03 ‐ Requirements](03-%E2%80%90-Requirements) | Requirements of the first milestone, each with a value and how it is checked | TODO |
| [04 ‐ Mechanical Design](04-%E2%80%90-Mechanical-Design) | Mass budget, knee-torque check, transmission, feet, frame, cables and cooling | TODO |
| [05 ‐ Power System](05-%E2%80%90-Power-System) | Bench-supply architecture, voltage limit, regenerated energy, protection and later battery operation | TODO |
| [06 ‐ Safety](06-%E2%80%90-Safety) | Hazards, layered stop, emergency stop, watchdogs, test safety and checklist | TODO |
| [07 ‐ Electronics and Custom Circuits](07-%E2%80%90-Electronics-and-Custom-Circuits) | Carrier board, power panel, contact detection, noise and debugging | TODO |
| [08 ‐ Software Architecture](08-%E2%80%90-Software-Architecture) | Layers, hardware interface, control period, sync checks, signal processing, logging and firmware management | TODO |
| [09 ‐ Simulation and State Estimation](09-%E2%80%90-Simulation-and-State-Estimation) | Simulation model, sim-to-real gap, controller stages, orientation estimate and calibration | TODO |
| [10 ‐ Test Plan](10-%E2%80%90-Test-Plan) | Test stages 0–5 from the electronics bench to trotting on a harness | TODO |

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
