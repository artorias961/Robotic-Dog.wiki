Welcome to the Robotic-Dog wiki!

Robotic-Dog is a quadruped robot whose software is written in plain C++, without the Robot Operating System (ROS).

**Key choices**

- **Development environment:** Visual Studio Code on Linux and Windows, built with CMake and Ninja ([setup](02-%E2%80%90-Development-Environment#3-vs-code-environment))
- **Compilers:** GCC on Linux and Microsoft Visual C++ (MSVC) on Windows
- **Firmware:** Zephyr real-time operating system (RTOS), written in C++23 ([why Zephyr was selected](01-%E2%80%90-Trade-Study#63-rtos-for-the-microcontrollers))
- **Computer software:** C++20 ([why these C++ versions](02-%E2%80%90-Development-Environment#4-alternatives-considered-c-language-standards))

## Pages

| Page | What it covers |
| --- | --- |
| [00 ‐ To-Do](00-%E2%80%90-To-Do) | Every action item from the other pages, by phase, and the questions still to be thought out |
| [01 ‐ Trade Study](01-%E2%80%90-Trade-Study) | Component comparisons, recommendations, costs and the hardware budget |
| [02 ‐ Development Environment](02-%E2%80%90-Development-Environment) | VS Code, CMake, compilers, C++ standards and Zephyr firmware tools on Linux and Windows |
| [03 ‐ Requirements](03-%E2%80%90-Requirements) | Mission, performance, physical, control, sensing, power, safety, software and cost requirements |
| [04 ‐ Mechanical Design](04-%E2%80%90-Mechanical-Design) | Mass budget, knee-torque check, leg transmission, feet, frame, cable routing and cooling |
| [05 ‐ Power System](05-%E2%80%90-Power-System) | Power architecture, battery sizing and voltage, regenerated energy, pre-charge and protection |
| [06 ‐ Safety](06-%E2%80%90-Safety) | Hazards, stopping a legged robot, emergency stop, watchdogs and test safety |
| [07 ‐ Electronics and Custom Circuits](07-%E2%80%90-Electronics-and-Custom-Circuits) | Leg carrier, hub and power distribution boards; foot-contact sensing; noise and debugging |
| [08 ‐ Signal Processing](08-%E2%80%90-Signal-Processing) | Sampling, filter delay in the control loop, velocity estimation and rate-independent filters |
| [09 ‐ Software Architecture](09-%E2%80%90-Software-Architecture) | Layers, changeable control rate, sync health monitoring, logging and firmware management |
| [10 ‐ Simulation and State Estimation](10-%E2%80%90-Simulation-and-State-Estimation) | Simulation model, sim-to-real gap, controller stages, state estimator and calibration |
| [11 ‐ Test Plan](11-%E2%80%90-Test-Plan) | Test stages from bench to walking, timing and safety tests, instruments and records |
| [12 ‐ Project Management](12-%E2%80%90-Project-Management) | Order of work, interfaces, risks, spare parts, budget items and decision log |