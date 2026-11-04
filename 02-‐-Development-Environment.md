# Development Environment and Toolchain for a Quadruped Robot

> [!NOTE]
> **TODO.** This page is written when the team reaches this stage. Until then, the [Home](Home) page and the [Trade Study](01-%E2%80%90-Trade-Study) are the reference. The earlier draft is in this page's history.

**Will cover:** VS Code, CMake presets, compilers, C++ standards and the Zephyr firmware tools.

## To do

- [ ] Describe the setup the code repository actually uses: CMake presets for Windows (portable WinLibs MinGW-w64 in `tools/mingw64`) and Linux (portable xPack GCC in `tools/linux-x64`).
- [ ] Link to the [Robotic-Dog-Leg wiki](https://github.com/artorias961/Robotic-Dog-Leg/wiki) for installing Zephyr and flashing a Teensy instead of repeating it, so there is one copy.
- [ ] Decide where the packet header shared by the computer and the firmware lives (Trade Study, section 8.2), and how both builds include it.
- [ ] Set up the Linux development computer and commit the tested setup files.
- [ ] Install the real-time kernel on the robot computer (Trade Study, section 7.2) and measure it with `cyclictest`.
- [ ] Record the C++ rules: C++20 everywhere; in the firmware, no `std::thread`, `std::mutex`, `std::jthread`, `std::counting_semaphore`, `std::latch` or `std::barrier`, because the Zephyr SDK's C++ library is built without thread support.
