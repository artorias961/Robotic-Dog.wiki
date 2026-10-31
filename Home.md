Welcome to the Robotic-Dog wiki!

The Robotic-Dog project develops a quadruped robot whose software is written in plain C++ without the Robot Operating System (ROS); its hardware and software components are compared, selected and costed in the [01 ‐ Trade Study](01-%E2%80%90-Trade-Study) page. All software is built in a single Visual Studio Code (VS Code) environment on both Linux and Windows, using CMake with the Ninja build system and the native compiler of each platform: GCC on Linux and the Microsoft Visual C++ compiler (MSVC) on Windows. The microcontroller firmware runs on the Zephyr real-time operating system (RTOS), selected in [section 6.3](01-%E2%80%90-Trade-Study#63-rtos-for-the-microcontrollers) of the Trade Study, and is written in C++23, while the central-computer software is written in C++20. The [02 ‐ Development Environment](02-%E2%80%90-Development-Environment) page explains the choice of language standards in [section 4](02-%E2%80%90-Development-Environment#4-alternatives-considered-c-language-standards) and gives the tested setup for both systems in [section 3](02-%E2%80%90-Development-Environment#3-vs-code-environment).

## Pages

| Page | What it covers |
| --- | --- |
| [01 ‐ Trade Study](01-%E2%80%90-Trade-Study) | Component comparisons, recommendations, costs and the hardware budget |
| [02 ‐ Development Environment](02-%E2%80%90-Development-Environment) | VS Code, CMake, compilers, C++ standards and Zephyr firmware tools on Linux and Windows |