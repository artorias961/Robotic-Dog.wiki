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
| [01 ‐ Trade Study](01-%E2%80%90-Trade-Study) | Component comparisons, recommendations, costs and the hardware budget |
| [02 ‐ Development Environment](02-%E2%80%90-Development-Environment) | VS Code, CMake, compilers, C++ standards and Zephyr firmware tools on Linux and Windows |