# Development Environment and Toolchain for a Quadruped Robot

This page defines the development environment for the quadruped robot evaluated on the companion Trade Study page: the editor, build system, compilers, C++ language standards and firmware tools that build its plain C++ software on Linux and Windows.

**As of:** October 31, 2026

**Prices:** USD. Every selected tool is free for an individual developer or a small team; the license terms for larger organizations are given in section 2.

**Ratings:** ●●● strong · ●●○ adequate · ●○○ weak · ✗ not recommended, judged for this quadruped application as defined in section 2 of the Trade Study page.

## Contents

1. [Purpose of this page](#1-purpose-of-this-page)
2. [Selected toolchain](#2-selected-toolchain)
3. [VS Code environment](#3-vs-code-environment)
4. [Alternatives considered: C++ language standards](#4-alternatives-considered-c-language-standards)
5. [Alternatives considered: build back ends](#5-alternatives-considered-build-back-ends)
6. [Alternatives considered: CMake and the tools that could replace it](#6-alternatives-considered-cmake-and-the-tools-that-could-replace-it)
7. [Alternatives considered: building and flashing the firmware](#7-alternatives-considered-building-and-flashing-the-firmware)
8. [Alternatives considered: tools that plug into CMake](#8-alternatives-considered-tools-that-plug-into-cmake)
9. [Alternatives considered: bare-metal firmware build files](#9-alternatives-considered-bare-metal-firmware-build-files)
10. [Sources](#10-sources)

---

## 1. Purpose of this page

This page was created to define a single development environment for all of the robot's software before the code base grows. The project requires that every program be edited, built, debugged and loaded from Visual Studio Code (VS Code) on either Linux or Windows, so that developers can work on either system without maintaining two sets of project files. The computer code is compiled by each system's native compiler, GCC on Linux and the Microsoft Visual C++ compiler (MSVC) on Windows, and the leg and hub firmware, which runs on the Zephyr real-time operating system (RTOS), by the compiler in the Zephyr software development kit (SDK), which is the same on both systems. Because the firmware and the computer exchange the packet structs defined in section 8.2 of the Trade Study page, both must compile the same shared headers, and the language standards must be chosen so that those headers compile identically in every build.

A build system turns source code into executables by invoking the compiler and linker in the correct order and rebuilding only what has changed since the last build. CMake does not compile code itself. The build is described once in `CMakeLists.txt`; CMake translates it into build files for a back end such as Ninja or Make, and the back end runs the compiler. The choice between Ninja and Make is therefore made under CMake, whereas Meson or Bazel would replace CMake. CMake 4.x is current, and 4.4 appeared around July 2026 [1]. CMake 4.0 removed support for projects that declare a minimum version below 3.5 [2], so new files should declare `cmake_minimum_required(VERSION 3.28)` or newer; 3.28 is the first release with C++20 module support [3].

The environment must meet the following requirements:

- **Editor:** VS Code on Linux and Windows, with one set of project files stored in the repository.
- **Build:** CMake with the Ninja back end for every target, selected through CMake presets.
- **Computer code:** C++20, compiled natively with GCC on Linux and MSVC on Windows.
- **Firmware:** the Zephyr RTOS with C++23, compiled with the Zephyr SDK and flashed to the Teensy 4.1 boards from VS Code.
- **Shared code:** the packet headers in `common/` compile unchanged in every build.
- **Cost:** free for an individual developer or a small team.

The page is organized in two parts. Sections 2 and 3 present the selected configuration: the toolchain, and the VS Code project files that were tested. Sections 4–9 present the alternatives that were considered, beginning with the C++ language standards, and the reasons they were not selected. Choices outside this environment, such as the performance add-ons in section 7.6 of the Trade Study page, are evaluated on that page.

## 2. Selected toolchain

A toolchain is the set of programs that turns source code into a running program: an editor, a build description tool, a build back end, a compiler with its standard library and, for a microcontroller, a loader that transfers the program to the board. The robot needs two compiler toolchains in one workspace, because the computer and the Teensy boards use different processors and operating systems. The computer code is compiled natively by each system's own compiler, so that libraries and debuggers behave as in any other project on that system. The firmware is cross-compiled, that is, compiled on the development computer for the Teensy's Arm Cortex-M7, by the GCC compiler in the Zephyr SDK, which is the same version on Linux and Windows and therefore produces the same firmware on either system. CMake selects the toolchain through presets, named build configurations stored in the repository, and VS Code runs the presets through its CMake Tools extension. Table I compares the selected tools by cost, role and version.

The selected toolchain costs nothing for an individual developer or a small team: every tool is free, and MSVC is obtained through Visual Studio Community 2026, which is free for individuals, academic use, open-source projects and non-enterprise organizations of up to five users [4]. Every tool in Table I runs on both Linux and Windows except the native compilers, which are paired one per system. The runner-up environment is CLion with the same presets (section 8), which requires a paid license for commercial use.

**TABLE I: Selected development toolchain (October 31, 2026)**

| Tool | Cost | Role | Version | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- |
| VS Code with CMake Tools [5] | $0 | Editor, and front end for building and debugging on both systems | Current release | One set of project files for Linux and Windows; selects presets, builds, and starts the debugger on the built program; runs flashing as a task | Extensions must be installed on each machine; the debugger differs by system, GDB on Linux and the Visual Studio debugger on Windows [6] | ●●● |
| CMake [7] | $0 (BSD-3-Clause) | Build description and presets | 4.x current [1]; 3.28 or newer required; tested with 3.28.3 | Presets select the compiler, back end and target; a preset's `condition` hides it on systems where it does not apply; Zephyr builds through CMake directly | Unintuitive language (section 6) | ●●● |
| Ninja [8] | $0 (Apache 2.0) | Build back end for every preset | 1.11 or newer; tested with 1.11.1 | Fastest back end (section 5); the same back end for the computer and the firmware on both systems | Separate installation on each system; parallel jobs should be limited on the 8 GB Jetson | ●●● |
| GCC [9] | $0 (GPL-3.0 with runtime exception) | C++20 compiler for the computer on Linux | GCC 13 on Ubuntu 24.04, the base of JetPack 7.2 [10]; tested with 13.3.0 | Native compiler of the Jetson's operating system; complete C++20 support apart from modules | Some C++23 library features, such as `std::print`, require GCC 14 | ●●● |
| MSVC [11] | $0 under Visual Studio Community terms [4]; paid Visual Studio license for enterprises | C++20 compiler and debugger for the computer on Windows | 14.51 in Visual Studio 2026 18.6; 14.52 release candidate on October 27, 2026 [12] | Native Windows compiler with the integrated Visual Studio debugger; `/std:c++20` is a stable mode | Options and warnings differ from GCC, so compiler flags are set per preset; the C++23 mode is still a preview in 14.51 | ●●● |
| Zephyr [13] | $0 (Apache 2.0) | RTOS and firmware build system | 4.5.0, released October 28, 2026; long-term-support release 4.6 planned for April 2027 | Builds with plain CMake through `find_package(Zephyr)`, so the firmware presets sit beside the computer presets [14]; drivers, threads, logging and networking (Trade Study page, section 6.3) | Needs its Python packages and the `ZEPHYR_BASE` environment variable; Kconfig and devicetree must be learned | ●●● |
| Zephyr SDK [15] | $0 | Cross-compiler and C++ standard library for the Teensy's Cortex-M7 | 1.0.1: GCC 14.3.0 and LLVM 19.1.7; Linux, macOS and Windows hosts | The same compiler version on both systems; registers itself with CMake, so the project contains no compiler path | 172 MB to download for the minimal SDK and the Arm toolchain on Linux (measured); only the `arm-zephyr-eabi` toolchain is needed | ●●● |
| west and teensy_loader_cli [16] | $0 (Apache 2.0 and GPL-3.0) | Flashing the leg and hub boards over USB: west is Zephyr's command-line tool, and teensy_loader_cli is PJRC's command-line loader | west 1.5.0; teensy_loader_cli 2.3 | `west flash` rebuilds the image if needed and calls teensy_loader_cli through Zephyr's runner, started from a VS Code task | The board's program button must be pressed before each flash; no debugger support for this board [17] | ●●● |
| C++23 for the firmware [18] | $0 | Language standard of the leg and hub firmware | `CONFIG_STD_CPP23=y` with the full GNU C++ library | `std::expected` for error handling without exceptions and `std::byteswap` for byte order, both compiled in the test | Shared headers must avoid C++23 features, because the computer code uses C++20 | ●●● |
| C++20 for the computer and shared code | $0 | Language standard of the computer program and of `common/` | `cxx_std_20` in CMake | Stable in GCC 13 and MSVC 14.51; `std::span` and `std::bit_cast` suit packet handling | C++23 library additions unavailable until MSVC 14.52 is adopted (section 4) | ●●● |

## 3. VS Code environment

VS Code is a free source-code editor whose language support, build integration and debugging come from extensions. Three extensions make it a complete C++ environment for this project. CMake Tools reads `CMakePresets.json`, offers only the presets whose condition matches the current system, configures and builds the selected preset with Ninja, and passes the path of the built program to the debugger [5]. On Windows it also loads the MSVC environment before configuring a preset that sets the `architecture` and `toolset` fields with the `external` strategy [5], so VS Code need not be started from a Visual Studio developer prompt. The clangd language server, a background program built on the Clang compiler front end that analyzes code for the editor, provides navigation, completion and error checking from the `compile_commands.json` file that CMake writes for each build, so it follows the exact options of the active preset, including the firmware's; the Microsoft C/C++ extension supplies the debuggers. Table II compares these extensions.

All three extensions are free. CMake Tools and clangd should be installed together with the C/C++ extension, whose IntelliSense engine, its own code analyzer, should be disabled so that clangd alone analyzes the code. A current clangd should be used: the clangd 18 packaged with Ubuntu 24.04 did not recognize `std::expected` in the firmware's GCC 14 library, while clangd 22.1.1 analyzed the firmware and computer sources without errors. The runner-up is the C/C++ extension's own IntelliSense, which is re-enabled by removing one line from `settings.json`.

**TABLE II: VS Code extensions**

| Extension | Cost | Role | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| CMake Tools (`ms-vscode.cmake-tools`) [5] | $0 | Presets, configuration, building and the launch target | Reads `CMakePresets.json` directly; hides presets whose condition fails; loads the MSVC environment on Windows; supplies the built program's path to `launch.json` | Flashing is outside its scope and runs as a task | ●●● |
| clangd (`llvm-vs-code-extensions.vscode-clangd`) | $0 | Navigation, completion and diagnostics | Uses the `compile_commands.json` of the active preset, so firmware and computer code are analyzed with their own options; the same analyzer on Linux and Windows; can download the clangd program itself | Needs `--query-driver` to read the Zephyr compiler's built-in header paths, and a `.clangd` file that removes two GCC-only options (both tested); conflicts with the C/C++ extension's IntelliSense, which must be disabled | ●●● |
| C/C++ (`ms-vscode.cpptools`) [6] | $0 | Debugging the computer program | One `launch.json` serves both systems: `cppdbg` with GDB on Linux and `cppvsdbg` on Windows | Its IntelliSense duplicates clangd and is disabled; the Teensy firmware cannot be debugged, because the board has no debug probe | ●●● |

The environment consists of the files below, all stored in the repository so that every developer receives the same configuration. On the robot, the computer code is built natively on the Jetson with the `linux-gcc` preset; cross-compiling from a laptop is faster but more complex to set up.

```text
robot/
├── .vscode/
│   ├── extensions.json      # recommended extensions
│   ├── settings.json        # presets, clangd, IntelliSense off
│   ├── tasks.json           # flash the leg or hub firmware
│   └── launch.json          # debug the computer program (GDB or MSVC)
├── .clangd                  # removes GCC-only options for clangd
├── CMakePresets.json        # computer preset per system, firmware presets
├── CMakeLists.txt           # computer build or Zephyr firmware build
├── common/packets.hpp       # structs (Trade Study, section 8.2), used by both sides
├── firmware/
│   ├── leg/prj.conf         # Zephyr options: C++23, full C++ library, logging
│   ├── leg/src/main.cpp
│   ├── hub/prj.conf
│   └── hub/src/main.cpp
└── pc/
    ├── CMakeLists.txt
    └── main.cpp             # estimator, controller, perception
```

`CMakePresets.json` defines one computer preset per system and one firmware preset per board role. The `condition` field shows `linux-gcc` only on Linux and `windows-msvc` only on Windows, while the firmware presets appear on both. The `external` strategy for `architecture` and `toolset` tells CMake Tools to load the 64-bit MSVC environment before configuring [5][7].

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "base",
      "hidden": true,
      "generator": "Ninja",
      "binaryDir": "${sourceDir}/build/${presetName}",
      "cacheVariables": { "CMAKE_EXPORT_COMPILE_COMMANDS": "ON" }
    },
    {
      "name": "linux-gcc",
      "displayName": "PC, Linux, GCC",
      "inherits": "base",
      "condition": { "type": "equals", "lhs": "${hostSystemName}", "rhs": "Linux" },
      "cacheVariables": {
        "CMAKE_CXX_COMPILER": "g++",
        "CMAKE_BUILD_TYPE": "RelWithDebInfo"
      }
    },
    {
      "name": "windows-msvc",
      "displayName": "PC, Windows, MSVC",
      "inherits": "base",
      "condition": { "type": "equals", "lhs": "${hostSystemName}", "rhs": "Windows" },
      "architecture": { "value": "x64", "strategy": "external" },
      "toolset": { "value": "host=x64", "strategy": "external" },
      "cacheVariables": {
        "CMAKE_CXX_COMPILER": "cl",
        "CMAKE_BUILD_TYPE": "RelWithDebInfo"
      }
    },
    {
      "name": "teensy41-leg",
      "displayName": "Firmware, leg, Teensy 4.1, Zephyr",
      "inherits": "base",
      "cacheVariables": {
        "BOARD": "teensy41",
        "FIRMWARE_APP": "leg",
        "CONF_FILE": "${sourceDir}/firmware/leg/prj.conf"
      }
    },
    {
      "name": "teensy41-hub",
      "displayName": "Firmware, hub, Teensy 4.1, Zephyr",
      "inherits": "base",
      "cacheVariables": {
        "BOARD": "teensy41",
        "FIRMWARE_APP": "hub",
        "CONF_FILE": "${sourceDir}/firmware/hub/prj.conf"
      }
    }
  ],
  "buildPresets": [
    { "name": "linux-gcc", "configurePreset": "linux-gcc" },
    { "name": "windows-msvc", "configurePreset": "windows-msvc" },
    { "name": "teensy41-leg", "configurePreset": "teensy41-leg" },
    { "name": "teensy41-hub", "configurePreset": "teensy41-hub" }
  ]
}
```

The top-level `CMakeLists.txt` builds either the computer program or a Zephyr firmware image, depending on whether the preset defines `BOARD`. Building Zephyr through `find_package(Zephyr)` in plain CMake is a documented alternative to `west build` [14], and it lets one preset file drive both kinds of build.

```cmake
cmake_minimum_required(VERSION 3.28)

if(DEFINED BOARD)
  # Firmware presets: Zephyr selects the Zephyr SDK compiler and C++23 (prj.conf)
  find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
  project(robot_firmware LANGUAGES C CXX)
  target_sources(app PRIVATE firmware/${FIRMWARE_APP}/src/main.cpp)
  target_include_directories(app PRIVATE common)
else()
  # PC presets: native GCC on Linux, MSVC on Windows, C++20
  project(robot_pc LANGUAGES CXX)
  add_library(common INTERFACE)
  target_include_directories(common INTERFACE common)
  target_compile_features(common INTERFACE cxx_std_20)
  add_subdirectory(pc)
endif()
```

`pc/CMakeLists.txt` and a minimal test program for the computer:

```cmake
add_executable(controller main.cpp)
target_link_libraries(controller PRIVATE common)
set_target_properties(controller PROPERTIES CXX_STANDARD 20 CXX_STANDARD_REQUIRED ON CXX_EXTENSIONS OFF)
```

```cpp
#include "packets.hpp"
#include <cstdio>
#include <span>

int main() {
    static_assert(__cplusplus >= 202002L, "C++20 required");
    LegState legs[4]{};
    std::span<const LegState> view{legs};
    std::printf("C++ %ld: %zu legs, %zu bytes per state packet\n",
                static_cast<long>(__cplusplus), view.size(), sizeof(LegState));
}
```

Each firmware image has a Zephyr configuration file, `prj.conf`, which selects C++23 and the full C++ standard library; the leg and hub files are identical at this stage:

```text
CONFIG_CPP=y
CONFIG_STD_CPP23=y
CONFIG_REQUIRES_FULL_LIBCPP=y
CONFIG_LOG=y
```

A minimal leg firmware, which uses the C++23 features `std::expected` and `std::byteswap` together with Zephyr's logging; the hub firmware differs only in its module name:

```cpp
#include <zephyr/kernel.h>
#include <zephyr/logging/log.h>
#include <bit>
#include <expected>
#include "packets.hpp"

LOG_MODULE_REGISTER(leg, LOG_LEVEL_INF);

static_assert(__cplusplus >= 202302L, "C++23 required");

static std::expected<uint16_t, int> read_flags(bool ok) {
    if (!ok) return std::unexpected(-1);
    return std::byteswap(static_cast<uint16_t>(0x0102));
}

int main() {
    LegState state{};
    while (true) {
        auto flags = read_flags(true);
        state.flags = flags.value_or(0);
        ++state.seq;
        LOG_INF("seq %u, %u-byte state packet", state.seq, unsigned(sizeof(state)));
        k_msleep(1000);
    }
    return 0;
}
```

`.vscode/extensions.json` prompts VS Code to install the three extensions:

```json
{
  "recommendations": [
    "ms-vscode.cmake-tools",
    "llvm-vs-code-extensions.vscode-clangd",
    "ms-vscode.cpptools"
  ]
}
```

`.vscode/settings.json` makes CMake Tools use the presets, copies the active preset's `compile_commands.json` to the top folder for clangd, lets clangd ask the Zephyr compiler for its built-in header paths, and turns off the C/C++ extension's IntelliSense:

```json
{
  "cmake.useCMakePresets": "always",
  "cmake.copyCompileCommands": "${workspaceFolder}/compile_commands.json",
  "clangd.arguments": ["--query-driver=**/arm-zephyr-eabi-g++*"],
  "C_Cpp.intelliSenseEngine": "disabled"
}
```

`.clangd` removes two GCC options that Clang does not recognize from the firmware's compile commands:

```yaml
CompileFlags:
  Remove: [-mfp16-format=*, -fno-reorder-functions]
```

`.vscode/tasks.json` flashes the firmware through `west flash`, which rebuilds the image if needed and then calls teensy_loader_cli:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Flash leg firmware",
      "type": "shell",
      "command": "west",
      "args": ["flash", "-d", "${workspaceFolder}/build/teensy41-leg"],
      "problemMatcher": []
    },
    {
      "label": "Flash hub firmware",
      "type": "shell",
      "command": "west",
      "args": ["flash", "-d", "${workspaceFolder}/build/teensy41-hub"],
      "problemMatcher": []
    }
  ]
}
```

`.vscode/launch.json` starts the computer program built by the active preset, with GDB on Linux or the Visual Studio debugger on Windows [6]:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "PC program (Linux, GDB)",
      "type": "cppdbg",
      "request": "launch",
      "program": "${command:cmake.launchTargetPath}",
      "cwd": "${workspaceFolder}",
      "MIMode": "gdb"
    },
    {
      "name": "PC program (Windows, MSVC)",
      "type": "cppvsdbg",
      "request": "launch",
      "program": "${command:cmake.launchTargetPath}",
      "cwd": "${workspaceFolder}"
    }
  ]
}
```

**One-time setup on each system:**

1. VS Code should be installed, and the recommended extensions accepted when the repository folder is first opened.
2. The native compiler should be installed: GCC, GDB, CMake and Ninja from the system packages on Linux, or Visual Studio Community 2026 with the *Desktop development with C++* workload on Windows, plus CMake and Ninja.
3. Zephyr's host tools and Python packages should be installed as described in the Zephyr getting-started guide, which uses `apt` on Ubuntu and `winget` on Windows and places west in a Python virtual environment [19]. CMake and the flashing tasks both need that environment, so it should be activated before VS Code is started, or its scripts folder added to `PATH`.
4. Zephyr 4.5.0 should be fetched with west. The Teensy needs only the NXP hardware layer and the CMSIS modules, which a project filter selects before the download:

   ```sh
   git clone --branch v4.5.0 https://github.com/zephyrproject-rtos/zephyr zephyrproject/zephyr
   cd zephyrproject
   west init -l zephyr
   west config manifest.project-filter -- "-.*,+hal_nxp,+cmsis_6,+cmsis"
   west update
   pip install -r zephyr/scripts/requirements-base.txt
   ```

5. The Zephyr SDK 1.0.1 should be installed with its Arm toolchain and registered with CMake. `west sdk install` performs both steps [19]; alternatively, the downloaded SDK's setup script installs the toolchain with `-t arm-zephyr-eabi` and registers the SDK with `-c` on Linux (`setup.sh`), or with `/t arm-zephyr-eabi` and `/c` on Windows (`setup.cmd`) [20].
6. The `ZEPHYR_BASE` environment variable should point at the `zephyr` folder, as a user environment variable on Windows or in the shell profile on Linux, so that CMake Tools finds Zephyr.
7. The teensy_loader_cli program should be on `PATH`: built from source on Linux, together with PJRC's udev rules (device-permission rules) so that the board can be flashed without administrator rights, and on Windows from the package for MSYS2, a distribution of Unix tools for Windows [16].

**Routine use in VS Code:**

1. A configure preset is selected with the CMake Tools command *CMake: Select Configure Preset*: `PC, Linux, GCC` on Linux, `PC, Windows, MSVC` on Windows, or one of the firmware presets on either system.
2. *CMake: Build* builds it. The active preset's `compile_commands.json` is copied to the top folder, and clangd switches to its options.
3. The computer program is debugged with the matching configuration in *Run and Debug*.
4. A board is flashed by pressing its program button and then running *Tasks: Run Task* with *Flash leg firmware* or *Flash hub firmware*.
5. Log output from the firmware appears on the UART at pins 0 and 1, which the board's devicetree assigns to Zephyr's console [21], and is read through a 3.3 V USB-serial adapter; the USB port serves only for flashing unless a USB console is configured.

The same builds run from a terminal:

```sh
cmake --preset linux-gcc    && cmake --build --preset linux-gcc       # computer, Linux
cmake --preset windows-msvc && cmake --build --preset windows-msvc    # computer, Windows
cmake --preset teensy41-leg && cmake --build --preset teensy41-leg    # leg firmware, either system
west flash -d build/teensy41-leg                                      # after pressing the program button
```

Outside VS Code, the Windows computer preset must be configured from a Visual Studio developer command prompt, which provides the MSVC environment that CMake Tools otherwise loads.

These files were tested on October 31, 2026, on Ubuntu 24.04.5 with GCC 13.3.0, CMake 3.28.3, Ninja 1.11.1, Zephyr 4.5.0, Zephyr SDK 1.0.1 (GCC 14.3.0) and west 1.5.0. The Linux computer preset built and ran, printing C++ version 202002 and the 55-byte state packet size. Both firmware presets built `zephyr.hex` with `-std=c++23`, the picolibc C library and the GNU C++ standard library; each image used 42,852 bytes of flash (0.51% of 8 MB) and 6,656 bytes of the 256 KB region that the linker reports as RAM. `west flash` invoked teensy_loader_cli through Zephyr's runner, which stopped because no board was attached. Version 22.1.1 of clangd analyzed the firmware and computer sources without errors using these settings. The Windows preset, the VS Code extensions themselves and flashing a real board were not tested, because no Windows system, VS Code installation or Teensy board was available.

## 4. Alternatives considered: C++ language standards

The C++ language is revised by the ISO C++ committee (WG21) every three years, and each revision, identified by its year, adds language features and standard-library components while keeping almost all earlier code valid. Compilers implement each revision gradually, so a new standard is usable only once every compiler in the project supports the features the code relies on. This project compiles the same shared headers with three compilers, GCC on Linux, MSVC on Windows and the Zephyr SDK's GCC 14.3 for the firmware, so the computer code is limited by the less capable of the first two, and the firmware by the C++ configuration that Zephyr offers. Zephyr 4.5.0 lets the firmware select any standard from C++98 to C++26, with C++11 as its default [18], and supports classes, exceptions, run-time type information and the standard library, but not the standard library's threads and mutexes [22]. The choice of standard determines which features are available, not the speed of code that uses the same features. Table III compares the standards from C++11 to C++26 for the firmware and both computer compilers.

The firmware should use C++23 and the computer and shared code C++20, at no cost. Zephyr enables C++23 with one configuration option, and the firmware test compiled `std::expected` and `std::byteswap` with the SDK's GCC 14.3, so the firmware gains error handling without exceptions. MSVC 14.51 still labels its C++23 mode a preview [11], so the computer code should remain at C++20, which GCC 16.1 has also adopted as its default [23], until MSVC 14.52, reported on October 27, 2026 to make C++23 production-ready [12], is released and adopted. Headers in `common/` should use only C++20 features so that they compile identically in both builds. C++20 for both the firmware and the computer is the runner-up, and C++26 should not be used until all three compilers support it outside experimental modes.

**TABLE III: C++ language standards for the firmware and the computer**

| Standard | Cost | Main additions | Zephyr 4.5 firmware (SDK GCC 14.3) | Linux computer (GCC 13) | Windows computer (MSVC 14.51) | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C++11 | $0 | `auto`, lambdas, move semantics, `constexpr`, `std::atomic` | Zephyr's default (`CONFIG_STD_CPP11`) [18] | Supported | No C++11 mode; `/std:c++14` is the oldest | Widest compatibility with older libraries | No `std::optional`, `std::span` or concepts; dated style | ●○○ |
| C++14 | $0 | Generic lambdas, relaxed `constexpr`, `std::make_unique` | Supported | Supported | Supported; MSVC's default mode | Small step beyond C++11 | Same gaps as C++11 | ●○○ |
| C++17 | $0 | `std::optional`, `std::variant`, `std::string_view`, `if constexpr`, structured bindings | Supported | Supported | Supported (`/std:c++17`) | Mature and widely used in embedded C++ | No concepts, `std::span` or designated initializers | ●●○ |
| C++20 | $0 | Concepts, `std::span`, `std::bit_cast`, designated initializers, `consteval`, coroutines, modules | Supported (`CONFIG_STD_CPP20`) | Supported, except modules: CMake scans modules only with GCC 14 or newer [8] | Supported (`/std:c++20`) | Stable in all three compilers; `std::span` and `std::bit_cast` suit packet handling | Modules are not usable across the three builds | ●●● for the computer and shared code |
| C++23 | $0 | `std::expected`, `std::print`, `std::byteswap`, deducing `this` | Supported (`CONFIG_STD_CPP23`); `std::expected` and `std::byteswap` compiled in the test | Partly supported; `std::print` and other library features need GCC 14 | Preview (`/std:c++23preview`) in 14.51 [11]; the 14.52 release candidate is reported production-ready [12] | `std::expected` handles errors without exceptions; `std::byteswap` handles byte order | Not yet stable in MSVC 14.51; library gaps in GCC 13 | ●●● for the firmware; ●●○ for the computer until MSVC 14.52 is adopted |
| C++26 | $0 | Static reflection, contracts, `std::execution` | Selectable (`CONFIG_STD_CPP26`) [18], but the SDK's GCC 14.3 lacks reflection and contracts | GCC 16.1 offers reflection and contracts as experimental features [23]; GCC 13 has neither | Only through `/std:c++latest`, with no documented C++26 support [11] | Reflection could generate packet serialization and logging code from struct definitions | Completed by WG21 in March 2026 [24]; no compiler in this project supports it fully | ✗ for now |

Bare-metal firmware built with Teensyduino 1.62 uses GCC 11.3.1 [25], so on that path the C++23 features in Table III would be only partly available.

## 5. Alternatives considered: build back ends

A build back end reads a dependency graph of source files and outputs, and runs the compiler only for outputs whose inputs have changed. CMake calls these back ends generators and delegates compilation to one of them, selected with `-G` or the `generator` field in a preset. Back ends differ in speed, parallelism, platform support and support for C++20 modules, which require the build tool to scan sources for dependencies before compiling. Table IV compares those back ends to show why Ninja is the recommended choice and what the alternatives would gain or lose. The `CMakeLists.txt` files are unchanged whichever back end is selected, so this choice is inexpensive to revisit.

**TABLE IV: Back ends that CMake can drive**

| Back end (`-G`) | Cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- |
| Ninja | Free (Apache 2.0) | Fastest builds, and fastest at checking that nothing changed. Uses all cores by default. One of the few back ends with C++20 module support (Ninja 1.11 or newer) [8]. Short, clean output. Since 2025 it can share build jobs with Make-based sub-builds [26] | Extra install (`apt install ninja-build`). `build.ninja` is not meant to be read or edited. Using every core can run an 8 GB Jetson out of memory on heavy code like Eigen or Pinocchio, so parallelism should be limited with `-j4` | ●●● |
| Ninja Multi-Config | Free | Debug and Release builds in one folder. Also supports modules | `CMAKE_BUILD_TYPE` is ignored and `--config` must be passed on every build. Slightly steeper learning curve | ●●○ |
| Unix Makefiles (GNU Make) | Free (GPL-3.0) | Installed everywhere. Familiar. Allows building from any subfolder | Slower, especially when checking for changes. Parallel builds require `-j`. No C++20 module support. Noisy output | ●●○ |
| Visual Studio 2022 / 2026 (MSBuild) | Community edition free for individuals; paid editions for companies | Best Windows debugger. Debug and Release in one solution. Supports modules | Windows only, so Linux and Windows would use different back ends. Does not fit Jetson or Teensy builds. Slower than Ninja | ●○○ |
| FASTBuild (new in CMake 4.2 [27]) | Free | Built-in caching and builds spread across several machines | Newly added to CMake. Small Linux user base | ●○○ |
| Xcode | Free, macOS only | Native on macOS | Mac only. Not applicable to Jetson or Teensy builds | ✗ |
| Windows Make variants (MinGW, MSYS, NMake, JOM, Watcom) | Free | Work with older Windows toolchains | Slow. Legacy. Ninja does the same job better on Windows | ✗ |
| Green Hills MULTI | Commercial, quote only | Certified commercial embedded toolchain | Expensive. Nothing on the robot needs it | ✗ |
| "Extra" IDE generators (CodeBlocks, Eclipse CDT4, CodeLite, Kate, Sublime) | Free (part of CMake) | Generate project files for those editors | Deprecated. Use `compile_commands.json` instead, which every editor reads | ✗ |

The `ninja` program can also be replaced by others that read the same files: samurai (a small C rewrite), n2 (Rust, by Ninja's original author) or siso (Google's, built for remote execution). None offers a significant benefit here.

## 6. Alternatives considered: CMake and the tools that could replace it

A build description tool, sometimes called a meta-build system, records how a project is built (its sources, libraries, compiler options and dependencies) in a language independent of any one compiler or back end. Such tools differ in their language, how they locate third-party libraries, their support for cross-compilation, and the size of their ecosystem, which determines how many libraries already ship build files for them. Table V compares CMake with the tools that could replace it. Each row is the build description that would be written in place of `CMakeLists.txt`, with CMake in the first row as the baseline, to show what switching would gain or cost. CMake remains the recommended tool, because nearly every library in the software stack already ships CMake support. Unlike the back-end choice, switching here later would require rewriting every build file.

**TABLE V: CMake and alternative build tools**

| Tool | Build description language | License and cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| CMake | CMake language (`CMakeLists.txt`) | BSD-3-Clause, $0 | The standard for C++. Eigen, OSQP, Pinocchio, librealsense and OpenCV all ship CMake packages, so `find_package` locates them directly. Drives every back end in section 5. Cross-compiles with toolchain files for both the Teensy and the Jetson. Presets, tests (CTest) and packaging (CPack) built in. Supported by every C++ editor. Zephyr, ESP-IDF and the Pico SDK use it too | The language is unintuitive: every value is a string, scoping is confusing, and generator expressions are hard to read. Many tutorials teach the outdated global-variable style instead of modern per-target settings. Error messages can be cryptic. Two steps (configure, then build). One compiler per build folder. No package manager of its own. Old projects break as versions move on (4.0 dropped minimum versions below 3.5) | ●●● |
| Meson | Its own simple language | Apache 2.0, $0 | Cleanest syntax. Runs on Ninja. Good cross-compile files and sensible defaults | Smaller ecosystem. Most libraries in this stack ship CMake packages, not Meson | ●●○ |
| Bazel | Starlark (Python-like) | Apache 2.0, $0 | Fully reproducible builds. Shared remote cache. Scales to very large codebases with many languages | Steep learning curve and heavy to run. Embedded cross-compiling is hard. Libraries need Bazel build files | ●○○ |
| Buck2 | Starlark | MIT or Apache 2.0, $0 | Very fast. Remote execution | Small community outside Meta. Few embedded examples | ●○○ |
| SCons | Python | MIT, $0 | Real Python scripts. Precise rebuild checks. PlatformIO runs on it | Slow on big projects. Few libraries ship SCons files | ●○○ |
| xmake | Lua | Apache 2.0, $0 | Package manager built in. Simple setup. Can export CMake files and `compile_commands.json` | Smaller community. Few libraries ship xmake files, though its package manager can build CMake-based ones | ●○○ |
| build2 | Its own language | MIT, $0 | Build and package manager in one. Early C++20 module support | Small ecosystem. Unusual concepts | ●○○ |
| Premake | Lua | BSD-3-Clause, $0 | Generates Visual Studio, Xcode and Make projects. Popular in game development | No install or test steps. Ninja only through an add-on. Premake 5 has been in beta for years | ●○○ |
| waf | Python | BSD, $0 | Builds ArduPilot's flight-controller firmware | Niche. Small community | ●○○ |
| tup | Its own language | Open source, $0 | Very fast, always-correct rebuilds | Niche. Needs a filesystem driver (FUSE) on Linux | ●○○ |
| Hand-written Makefile | Make | GPL-3.0 (GNU Make), $0 | Total control. PJRC's own Teensy build uses one | Flags, dependency tracking and portability are maintained by hand. Becomes difficult to maintain as it grows | ●○○ |
| GN | Its own language | BSD-3-Clause, $0 | Very fast. Builds Chromium | Designed for Google's codebases. Awkward elsewhere | ✗ |
| Autotools (`./configure && make`) | Shell and m4 | GPL, $0 | Classic everywhere on Unix | Arcane. Slow. Poor on Windows | ✗ |
| qmake / Qbs | Their own languages | Free with Qt | Qt projects | Qt 6 moved to CMake | ✗ |

Pants and Please also exist, but they are monorepo tools with weak C++ support.

## 7. Alternatives considered: building and flashing the firmware

Microcontroller firmware is built by cross-compilation, as described in section 2. The build must also compile the board's support code, link the program at the memory addresses defined by a linker script, convert the result to a file format the bootloader accepts, and transfer it to the board. With Zephyr, the SDK compiler and Zephyr's board files supply these steps; for bare-metal or FreeRTOS firmware, they come from `arm-none-eabi-gcc` and PJRC's Teensy core library, which is packaged for the Arduino IDE rather than for CMake. Table VI compares the ways to build and flash the firmware. Each option is judged mainly on how well it integrates with the CMake project for the computer, so both sides can share the same packet headers.

Zephyr's own CMake build, flashed with `west flash`, is recommended at no cost, because it belongs to the selected RTOS and runs from the same presets as the computer code (section 3). For bare-metal or FreeRTOS firmware, the runner-up is a CMake toolchain file with teensy-cmake-macros, whose tested files are kept in section 9.

**TABLE VI: Options for building and flashing the Teensy firmware**

| Option | Build system inside | License and cost | Advantages | Disadvantages | Rating with CMake |
| --- | --- | --- | --- | --- | --- |
| Zephyr CMake build [14], flashed with `west flash` and teensy_loader_cli [16] | CMake + Ninja | Apache 2.0 and GPL-3.0, $0 | Same presets, back end and editor as the computer code. Builds without west through `find_package(Zephyr)`. The SDK compiler runs on Linux and Windows [15]. Shares `packets.hpp` directly. Tested October 31, 2026 | Requires `ZEPHYR_BASE` and Zephyr's Python packages. Teensyduino libraries unavailable. The program button must be pressed before each flash | ●●● |
| CMake toolchain file + teensy-cmake-macros [28], flashed with teensy_loader_cli [16] | CMake + Ninja | MIT and GPL-3.0, $0 | Same tools and editor as the computer. Shares `packets.hpp` directly. Straightforward to automate. Tested on Teensy 4.1; needs CMake 3.24 or newer. Generates the `.hex` file | Community-maintained. By default it builds a pinned fork of the Teensy core (`newdigate/teensy-cores`), so core versions must be tracked manually. Arduino libraries are imported one by one. No upload step, so a `teensy_loader_cli` target is added (section 9) | ●●● for bare metal or FreeRTOS |
| PlatformIO | SCons | Apache 2.0, $0 | Supports Teensy 4.1 [29]. Downloads the compiler automatically. Library manager and unit tests | A second build system next to CMake: the Teensy code builds with `pio`, not `cmake`, so the two sides do not share one build | ●●○ |
| Arduino IDE 2 / arduino-cli + Teensyduino | Arduino builder | AGPL-3.0 / GPL-3.0, $0 | Official path. Every Teensy library works. Easiest start | Sketch-folder layout. Hard to share code with the computer project. Weak for tests | ●○○ |
| PJRC's Makefile in the Teensy core | Make | Free | Official. Simple. Used as the base for scripted Teensy builds [30] | Not CMake. Libraries are managed by hand | ●○○ |
| NuttX | Make | Apache 2.0, $0 | Full Teensy port with CAN [31] | Its own build environment, separate from the main project | ●○○ |

## 8. Alternatives considered: tools that plug into CMake

Beyond the build tool itself, several supporting tools shorten the edit-compile-test cycle. Compiler caches reuse earlier results when the same source is compiled again; faster linkers shorten the final link step; dependency managers download third-party libraries at pinned versions; and editor integrations use the compiler's own command lines to provide accurate code navigation. These are not build systems but add-ons that make a CMake project faster to build, easier to navigate and easier to test. Table VII shows what each adds, to identify the few worth enabling from the start.

Three of these are used from the start at no cost: presets, `compile_commands.json` with clangd, and CTest, all within VS Code (section 3). The ccache compiler cache should be added to the computer presets once it is installed on each machine, with embedded debug information on Windows, and mold may shorten links on Linux. CLion is the runner-up editor.

**TABLE VII: Supporting tools for CMake**

| Tool | What it does | License and cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| ccache / sccache | Cache compiler output | GPL-3.0 / Apache 2.0, $0 | Rebuilds after a clean drop from minutes to seconds. Turn on with `CMAKE_CXX_COMPILER_LAUNCHER=ccache`. Supports GCC and MSVC [32] | Uses disk space. The build fails if the preset names ccache and it is not installed. With MSVC, debug information must be embedded in the object files (`/Z7`), set with `CMAKE_MSVC_DEBUG_INFORMATION_FORMAT=Embedded` in CMake 3.25 or newer [33] | ●●● |
| mold / lld | Faster linkers | MIT / Apache 2.0, $0 | Much faster links on the computer | mold does not link MSVC builds. Not used for the firmware, which keeps GNU ld and its linker script | ●●○ |
| CMakePresets.json | Saved configurations | Part of CMake, $0 | One command per target. Read by VS Code, CLion and continuous integration (CI) servers | Another file to keep current | ●●● |
| FetchContent / CPM.cmake | Download dependencies at configure time | Part of CMake / MIT, $0 | Built in (CPM is a thin wrapper). Versions pinned in the repository | Slower first configure. Needs network access the first time | ●●○ |
| vcpkg / Conan | Package managers | MIT, $0 | Prebuilt binaries for many libraries | Extra tool. Embedded support is weaker | ●○○ |
| `compile_commands.json` + clangd | Code navigation | Part of CMake / Apache 2.0, $0 | Works in any editor. Turn on with `CMAKE_EXPORT_COMPILE_COMMANDS=ON` | None worth mentioning | ●●● |
| CTest | Test runner built into CMake | Part of CMake, $0 | Runs unit tests for the controller math on the computer | Hardware tests still require a dedicated setup | ●●● |
| Editors: VS Code + CMake Tools, CLion, Qt Creator | Code editing and debugging | VS Code and Qt Creator $0; CLion free for non-commercial use since May 2025 [34], paid for commercial use | All three read CMake projects and presets directly; VS Code is selected (section 3) | CLion needs a paid license if this becomes a product | ●●● |

## 9. Alternatives considered: bare-metal firmware build files

Before Zephyr was selected, the bare-metal firmware path was set up with teensy-cmake-macros. Its toolchain file and firmware build file are kept below as tested references for bare-metal or FreeRTOS firmware; the presets and top-level files of that version are superseded by section 3. In that setup, a `teensy` preset pointed its `toolchainFile` at `cmake/teensy41.cmake`, and the top-level `CMakeLists.txt` defined the `common` interface target for both builds.

`cmake/teensy41.cmake`, adapted from teensy-cmake-macros:

```cmake
set(TEENSY_VERSION 41 CACHE STRING "Teensy version" FORCE)
set(CPU_CORE_SPEED 600000000 CACHE STRING "CPU core speed in Hz" FORCE)
set(CMAKE_EXE_LINKER_FLAGS "--specs=nano.specs" CACHE INTERNAL "")
set(COMPILERPATH "/usr/bin/")   # folder holding arm-none-eabi-gcc; edit for your machine
set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
set(CMAKE_C_COMPILER   ${COMPILERPATH}arm-none-eabi-gcc)
set(CMAKE_CXX_COMPILER ${COMPILERPATH}arm-none-eabi-g++)
set(CMAKE_CXX_LINK_EXECUTABLE "${CMAKE_C_COMPILER} <FLAGS> <CMAKE_CXX_LINK_FLAGS> <LINK_FLAGS> <OBJECTS> -o <TARGET> <LINK_LIBRARIES>")
```

`firmware/CMakeLists.txt`, with a target that flashes a leg:

```cmake
include(FetchContent)
FetchContent_Declare(teensy_cmake_macros
  GIT_REPOSITORY https://github.com/newdigate/teensy-cmake-macros
  GIT_TAG        917062ee01a2f38ac1973f51e0600d01f6a88726)   # pinned; update on purpose
FetchContent_MakeAvailable(teensy_cmake_macros)
include(${teensy_cmake_macros_SOURCE_DIR}/CMakeLists.include.txt)

import_arduino_library(cores ${teensy_cores_SOURCE_DIR}/teensy4 avr util)

teensy_add_executable(leg_firmware leg_main.cpp)     # makes leg_firmware.elf and .hex
teensy_target_link_libraries(leg_firmware cores)
target_link_libraries(leg_firmware.elf common)       # shared packets.hpp

add_custom_target(upload_leg
  COMMAND teensy_loader_cli --mcu=TEENSY41 -w -v leg_firmware.hex
  DEPENDS leg_firmware.elf)
```

A leg is then flashed with `cmake --build --preset teensy --target upload_leg`, and the hub firmware is added the same way, with its own executable and upload target. These files were test-built on October 30, 2026, with CMake 3.28, Ninja 1.11, ccache 4.9 and Ubuntu's `arm-none-eabi-gcc` 13.2. The Teensy preset built a working `.hex` from the Teensy core, which `teensy_loader_cli` 2.3 accepted for `--mcu=TEENSY41`. Flashing a real board was not tested.

---

## 10. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Software versions were checked on October 30–31, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | CMake 4.4.0 release tracking (Red Hat Bugzilla) | CMake 4.4.0 released, July 2026 | https://bugzilla.redhat.com/show_bug.cgi?id=2452239 |
| 2 | CMake 4.0.0 announcement (CMake Discourse) | Minimum versions below 3.5 no longer supported, March 2025 | https://discourse.cmake.org/t/cmake-4-0-0-available-for-download/13846 |
| 3 | CMake 3.28.0 announcement (Kitware) | C++20 modules supported from 3.28 with Ninja and Visual Studio | https://www.kitware.com/cmake-3-28-0-available-for-download/ |
| 4 | Visual Studio Community (Microsoft) | Free for individuals, academic and open-source use, and up to 5 users in non-enterprise organizations; enterprise defined as more than 250 PCs or $1 million in revenue | https://visualstudio.microsoft.com/vs/community/ |
| 5 | CMake presets in CMake Tools (GitHub, Microsoft) | Preset support, preset conditions, MSVC environment for the `external` strategy | https://github.com/microsoft/vscode-cmake-tools/blob/903aad3/docs/cmake-presets.md |
| 6 | Configure launch.json for C/C++ debugging (Visual Studio Code) | `cppdbg` and `cppvsdbg` debugger types | https://code.visualstudio.com/docs/cpp/launch-json-reference |
| 7 | cmake-presets(7) (CMake) | `condition`, `hidden`, `inherits`, `architecture` and `toolset` fields | https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html |
| 8 | cmake-cxxmodules manual (CMake) | Generators and compilers that support modules; Ninja 1.11 or newer; GCC 14 or newer for module scanning | https://cmake.org/cmake/help/git-stage/_sources/manual/cmake-cxxmodules.7.rst.txt |
| 9 | g++ package in Ubuntu 24.04 (Ubuntu Packages) | GCC 13 is the default C++ compiler on Ubuntu 24.04 | https://packages.ubuntu.com/noble/g++ |
| 10 | Setting up the Jetson Orin Nano Super dev kit on JetPack 7.2 (NVIDIA Developer Forums) | JetPack 7.2 is based on Ubuntu 24.04 | https://forums.developer.nvidia.com/t/setting-up-the-nvidia-jetson-orin-nano-super-dev-kit-on-jetpack-7-2-a-practical-guide-june-2026/372490 |
| 11 | What's new for MSVC (Microsoft Learn) | MSVC 14.51 in Visual Studio 2026 18.6; `/std:c++20`, `/std:c++23preview` and `/std:c++latest` | https://learn.microsoft.com/en-us/cpp/overview/what-s-new-for-msvc |
| 12 | MSVC 14.52 release candidate makes C++23 production-ready (Visual Studio Magazine) | MSVC 14.52 release candidate, October 27, 2026 | https://visualstudiomagazine.com/articles/2026/10/27/msvc-14-52-release-candidate-makes-cpp-23-production-ready.aspx |
| 13 | Releases (Zephyr Project) | Zephyr 4.5.0 released October 28, 2026; long-term-support release 4.6 planned for April 2027 | https://docs.zephyrproject.org/latest/releases/index.html |
| 14 | Using Zephyr without west (Zephyr Project) | Building a Zephyr application with plain CMake and `find_package(Zephyr)` | https://docs.zephyrproject.org/latest/develop/west/without-west.html |
| 15 | Zephyr SDK 1.0.1 release (NewReleases) | GCC 14.3.0 and LLVM 19.1.7; Linux, macOS and Windows hosts | https://newreleases.io/project/github/zephyrproject-rtos/sdk-ng/release/v1.0.1 |
| 16 | teensy-loader-cli package (MSYS2) | GPL-3.0 license, version 2.3, PJRC upstream; Windows package | https://packages.msys2.org/base/mingw-w64-teensy-loader-cli |
| 17 | Teensy 4 board, version 4.1 documentation (Zephyr Project) | Supported peripherals; flashing with `west flash`; debugging not supported | https://docs.zephyrproject.org/4.1.0/boards/pjrc/teensy4/doc/index.html |
| 18 | C++ library Kconfig, v4.5.0 (GitHub, Zephyr Project) | Language standards C++98 to C++26 selectable; C++11 is the default | https://github.com/zephyrproject-rtos/zephyr/blob/v4.5.0/lib/cpp/Kconfig |
| 19 | Getting started guide (Zephyr Project) | Host tools through `apt` and `winget`; Python virtual environment for west; `west sdk install` | https://docs.zephyrproject.org/latest/develop/getting_started/index.html |
| 20 | template_setup_win, v1.0.1 (GitHub, Zephyr Project) | Windows setup script options `/t` (install a toolchain) and `/c` (register the CMake package) | https://github.com/zephyrproject-rtos/sdk-ng/blob/v1.0.1/scripts/template_setup_win |
| 21 | Teensy 4 board files, v4.5.0 (GitHub, Zephyr Project) | FlexCAN1–3 and Ethernet enabled; console on LPUART6 (pins 0 and 1); teensy runner with `--mcu=TEENSY41` | https://github.com/zephyrproject-rtos/zephyr/tree/v4.5.0/boards/pjrc/teensy4 |
| 22 | C++ language support (Zephyr Project) | Supported C++ features and standard-library options; unsupported features | https://docs.zephyrproject.org/latest/develop/languages/cpp/index.html |
| 23 | GCC 16.1 released (GCC announce mailing list) | GCC 16.1, April 30, 2026; C++20 by default; experimental reflection and contracts | https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html |
| 24 | C++26 (Wikipedia) | Standard completed by WG21 in March 2026 | https://en.wikipedia.org/wiki/C%2B%2B26 |
| 25 | Teensyduino download (PJRC) | Teensyduino 1.62 with GCC 11.3.1 | https://www.pjrc.com/teensy/td_download.html |
| 26 | Ninja merges jobserver support (TheBrokenRail) | Ninja shares build jobs with Make, 2025 | https://thebrokenrail.com/2025/06/30/ninja-jobserver.html |
| 27 | CMake 4.2 release notes (CMake) | FASTBuild and Visual Studio 2026 generators added | https://cmake.org/cmake/help/v4.2/release/4.2.html |
| 28 | teensy-cmake-macros (GitHub) | MIT license, tested on Teensy 4.1, CMake 3.24 or newer | https://www.github.com/newdigate/teensy-cmake-macros |
| 29 | Teensy 4.1 board (PlatformIO docs) | PlatformIO supports Teensy 4.1 | https://docs.platformio.org/en/latest/boards/teensy/teensy41.html |
| 30 | Reproducible development environment for Teensy (kummerlaender.eu) | Make-based Teensy core build and command-line flashing | https://blog.kummerlaender.eu/article/reproducible_development_environment_teensy/ |
| 31 | Teensy 4.x board docs (Apache NuttX) | Board configs, CAN on all 3 ports, 10 µs tickless mode | https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html |
| 32 | Supported platforms, compilers and languages (ccache) | GCC and MSVC support | https://ccache.dev/platform-compiler-language-support.html |
| 33 | MS Visual Studio (GitHub, ccache wiki) | Embedded debug information (`/Z7`) required with MSVC | https://github.com/ccache/ccache/wiki/MS-Visual-Studio |
| 34 | CLion is now free for non-commercial use (JetBrains) | CLion free for non-commercial use, May 2025 | https://blog.jetbrains.com/clion/2025/05/clion-is-now-free-for-non-commercial-use/ |
