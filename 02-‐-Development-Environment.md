# Development Environment and Toolchain for a Quadruped Robot

This page defines the development environment for the quadruped robot: the editor, build system, compilers, C++ language standards and firmware tools that build its plain C++ software. Linux is the platform for the first milestone; a Windows build preset is kept as an untested build check.

**As of:** November 1, 2026

**Prices:** USD. Every selected tool is free for an individual developer or a small team; license terms for larger organizations are given in section 2.

## Contents

1. [Purpose of this page](#1-purpose-of-this-page)
2. [Selected toolchain](#2-selected-toolchain)
3. [VS Code environment](#3-vs-code-environment)
4. [C++ language standards](#4-c-language-standards)
5. [Alternatives considered](#5-alternatives-considered)
6. [Sources](#6-sources)

---

## 1. Purpose of this page

Every program is edited, built, debugged and loaded from Visual Studio Code (VS Code) with one set of project files in the repository. The computer code is compiled by GCC on Linux, and the leg and hub firmware, which runs on the Zephyr real-time operating system (RTOS), by the compiler in the Zephyr software development kit (SDK). Because the firmware and the computer exchange the packet structs defined in section 8.2 of the Trade Study page, both compile the same shared headers in `common/`.

CMake describes the build once in `CMakeLists.txt` and translates it for a back end, here Ninja, which runs the compiler. CMake 4.4.0 was released on July 14, 2026 [1]. CMake 4.0 removed support for projects that declare a minimum version below 3.5 [2], so new files declare `cmake_minimum_required(VERSION 3.28)`, the first release with C++20 module support [3].

The environment must meet these requirements:

- **Editor:** VS Code, with one set of project files stored in the repository.
- **Build:** CMake with the Ninja back end for every target, selected through CMake presets.
- **Computer code:** C++20, compiled natively with GCC on Linux; a Windows preset with the Microsoft Visual C++ compiler (MSVC) is kept but not required for the first milestone.
- **Firmware:** Zephyr with C++23, compiled with the Zephyr SDK and flashed to the Teensy 4.1 boards from VS Code.
- **Shared code:** the packet headers in `common/` compile unchanged in every build.
- **Cost:** free for an individual developer or a small team.

## 2. Selected toolchain

The robot needs two compiler toolchains in one workspace. The computer code is compiled natively, so that libraries and debuggers behave as in any other project. The firmware is cross-compiled for the Teensy's Arm Cortex-M7 by the GCC compiler in the Zephyr SDK, which is the same version on every host. CMake selects the toolchain through presets, named configurations stored in the repository, and VS Code runs the presets through its CMake Tools extension. Table I lists the selected tools.

The toolchain costs nothing for a small team. MSVC, when the Windows preset is used, comes with Visual Studio Community 2026, which is free for individuals, academic use, open-source projects and organizations of up to five users that are not enterprises [4]. The runner-up environment is CLion with the same presets, which needs a paid license for commercial use [5].

**TABLE I: Selected development toolchain (November 1, 2026)**

| Tool | Cost | Role | Version | Notes | Rating |
| --- | --- | --- | --- | --- | --- |
| VS Code with CMake Tools [6] | $0 | Editor and front end for building and debugging | Current release | One set of project files; selects presets, builds and starts the debugger; runs flashing as a task | ●●● |
| CMake [7] | $0 (BSD-3-Clause) | Build description and presets | 4.x current [1]; 3.28 or newer required; tested with 3.28.3 | A preset's `condition` hides it on systems where it does not apply; Zephyr builds through CMake directly | ●●● |
| Ninja | $0 (Apache 2.0) | Build back end for every preset | 1.11 or newer; tested with 1.11.1 | Fastest back end; parallel jobs should be limited (`-j4`) on the 8 GB Jetson | ●●● |
| GCC [8] | $0 (GPL-3.0 with runtime exception) | C++20 compiler for the computer | GCC 13 on Ubuntu 24.04, the base of JetPack 7.2 [9]; tested with 13.3.0 | Complete C++20 support apart from modules; some C++23 library features, such as `std::print`, need GCC 14 | ●●● |
| MSVC [10] | $0 under Visual Studio Community terms [4] | C++20 compiler for the untested Windows preset | 14.51 in Visual Studio 2026 18.6; 14.52 release candidate announced October 15, 2026 [11] | `/std:c++20` is stable; 14.52 makes `/std:c++23` production-ready and is expected as stable with Visual Studio 18.12 in November 2026 [11] | ●●○ |
| Zephyr [12] | $0 (Apache 2.0) | RTOS and firmware build system | 4.5.0, released October 28, 2026; long-term-support release 4.6 planned for April 2027 | Builds with plain CMake through `find_package(Zephyr)` [13]; needs its Python packages and `ZEPHYR_BASE` | ●●● |
| Zephyr SDK [14] | $0 | Cross-compiler and C++ library for the Cortex-M7 | 1.0.1: GCC 14.3.0 and LLVM 19.1.7 | Same compiler on every host; registers itself with CMake; only `arm-zephyr-eabi` is needed (172 MB on Linux, measured) | ●●● |
| west and teensy_loader_cli [15] | $0 (Apache 2.0 and GPL-3.0) | Flashing the leg and hub boards over USB | west 1.5.0; teensy_loader_cli 2.3 | `west flash` rebuilds if needed and calls teensy_loader_cli; the program button must be pressed first; no debugger support for this board [16] | ●●● |

## 3. VS Code environment

Three free extensions make VS Code a complete C++ environment. CMake Tools reads `CMakePresets.json`, offers only the presets whose condition matches the current system, builds the selected preset with Ninja and passes the built program to the debugger [6]. The clangd language server provides navigation, completion and error checking from the `compile_commands.json` file that CMake writes for each build, so it follows the options of the active preset, including the firmware's. The Microsoft C/C++ extension supplies the debuggers; its own IntelliSense is disabled so that clangd alone analyzes the code. A current clangd is required: the clangd 18 packaged with Ubuntu 24.04 did not recognize `std::expected` in the firmware's GCC 14 library, while clangd 22.1.1 analyzed both code bases without errors.

**TABLE II: VS Code extensions**

| Extension | Role | Notes |
| --- | --- | --- |
| CMake Tools (`ms-vscode.cmake-tools`) [6] | Presets, configuration, building and the launch target | Flashing runs as a separate task |
| clangd (`llvm-vs-code-extensions.vscode-clangd`) | Navigation, completion and diagnostics | Needs `--query-driver` for the Zephyr compiler's header paths and a `.clangd` file that removes two GCC-only options |
| C/C++ (`ms-vscode.cpptools`) [17] | Debugging the computer program | `cppdbg` with GDB on Linux, `cppvsdbg` on Windows; the Teensy cannot be debugged, because the board has no debug probe |

The environment consists of the files below, all stored in the repository. On the robot, the computer code is built natively on the Jetson with the `linux-gcc` preset.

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

`CMakePresets.json` defines one computer preset per system and one firmware preset per board role. The `condition` field shows `linux-gcc` only on Linux and `windows-msvc` only on Windows, while the firmware presets appear on both [7].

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

The top-level `CMakeLists.txt` builds either the computer program or a Zephyr firmware image, depending on whether the preset defines `BOARD`. Building Zephyr through `find_package(Zephyr)` is a documented alternative to `west build` [13].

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

`.vscode/settings.json` makes CMake Tools use the presets, copies the active preset's `compile_commands.json` to the top folder for clangd, lets clangd ask the Zephyr compiler for its header paths, and turns off the C/C++ extension's IntelliSense:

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

`.vscode/launch.json` starts the computer program built by the active preset [17]:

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
2. GCC, GDB, CMake and Ninja should be installed from the system packages (on Windows, for the optional preset, Visual Studio Community 2026 with the *Desktop development with C++* workload, plus CMake and Ninja).
3. Zephyr's host tools and Python packages should be installed as described in the Zephyr getting-started guide, which places west in a Python virtual environment [18]. That environment should be activated before VS Code is started, or its scripts folder added to `PATH`.
4. Zephyr 4.5.0 should be fetched with west. The Teensy needs only the NXP hardware layer and the CMSIS modules, which a project filter selects before the download:

   ```sh
   git clone --branch v4.5.0 https://github.com/zephyrproject-rtos/zephyr zephyrproject/zephyr
   cd zephyrproject
   west init -l zephyr
   west config manifest.project-filter -- "-.*,+hal_nxp,+cmsis_6,+cmsis"
   west update
   pip install -r zephyr/scripts/requirements-base.txt
   ```

5. The Zephyr SDK 1.0.1 should be installed with its Arm toolchain and registered with CMake, for example with `west sdk install` [18].
6. The `ZEPHYR_BASE` environment variable should point at the `zephyr` folder, so that CMake Tools finds Zephyr.
7. The teensy_loader_cli program should be on `PATH`, built from source together with PJRC's udev rules so that the board can be flashed without administrator rights [15].

**Routine use in VS Code:**

1. A configure preset is selected with *CMake: Select Configure Preset*: `PC, Linux, GCC`, or one of the firmware presets.
2. *CMake: Build* builds it, and clangd switches to its options.
3. The computer program is debugged with the matching configuration in *Run and Debug*.
4. A board is flashed by pressing its program button and then running *Tasks: Run Task* with *Flash leg firmware* or *Flash hub firmware*.
5. Firmware log output appears on the UART at pins 0 and 1, which the board's devicetree assigns to Zephyr's console [16], and is read through a 3.3 V USB-serial adapter.

The same builds run from a terminal:

```sh
cmake --preset linux-gcc    && cmake --build --preset linux-gcc       # computer, Linux
cmake --preset windows-msvc && cmake --build --preset windows-msvc    # computer, Windows
cmake --preset teensy41-leg && cmake --build --preset teensy41-leg    # leg firmware, either system
west flash -d build/teensy41-leg                                      # after pressing the program button
```

**Test record.** These files were tested on October 31, 2026, on Ubuntu 24.04.5 with GCC 13.3.0, CMake 3.28.3, Ninja 1.11.1, Zephyr 4.5.0, Zephyr SDK 1.0.1 (GCC 14.3.0) and west 1.5.0. The Linux computer preset built and ran, printing C++ version 202002 and the 55-byte state packet size. Both firmware presets built `zephyr.hex` with `-std=c++23`; each image used 42,852 bytes of flash and 6,656 bytes of RAM. `west flash` invoked teensy_loader_cli, which stopped because no board was attached. The Windows preset, the VS Code extensions and flashing a real board were not tested. The files are not yet in the code repository, so the test cannot be repeated until they are committed.

## 4. C++ language standards

The firmware uses C++23 and the computer and shared code C++20. Zephyr 4.5.0 lets the firmware select any standard from C++98 to C++26, with C++11 as its default [19], and supports classes, exceptions, run-time type information and the standard library, but not `std::thread` or `std::mutex` [20]. The firmware test compiled `std::expected` and `std::byteswap` with the SDK's GCC 14.3, so the firmware gains error handling without exceptions. The computer code stays at C++20, which GCC 13 supports apart from modules and which GCC 16.1 has adopted as its default [21]; it can move to C++23 once the Jetson's compiler and, if the Windows preset is kept, MSVC 14.52 support the features in use. Headers in `common/` use only C++20 features so that they compile identically in both builds. C++26, completed by the standards committee in March 2026 [22], should not be used until every compiler in the project supports it outside experimental modes.

## 5. Alternatives considered

- **Build back ends:** Ninja Multi-Config, Unix Makefiles, MSBuild and FASTBuild (new in CMake 4.2 [23]) were rejected; Ninja is the fastest and the same on every host, and switching back ends needs no change to `CMakeLists.txt`.
- **Build description tools:** Meson, Bazel, Buck2, SCons, xmake, build2, Premake and hand-written Makefiles were rejected because nearly every library in the stack ships CMake support, and Zephyr builds with CMake.
- **Firmware builds:** the tested fallback for bare-metal or FreeRTOS firmware is a CMake toolchain file with teensy-cmake-macros [24], whose files are kept in the wiki history and should move to the repository if that path is taken. Teensyduino 1.62 uses GCC 11.3.1 [25], so C++23 would be only partly available on that path. PlatformIO and the Arduino IDE were rejected because they add a second build system beside CMake.
- **Supporting tools:** presets, `compile_commands.json` with clangd, and CTest are used from the start. The ccache compiler cache should be added once installed on each machine; with MSVC it needs embedded debug information (`/Z7`) [26].

## 6. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Software versions were checked between October 30 and November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | CMake 4.4.0 announcement (KDE developer mailing list) | CMake 4.4.0 released, July 14, 2026 | https://mail.kde.org/pipermail/kde-devel/2026-July/004349.html |
| 2 | CMake 4.0.0 announcement (CMake Discourse) | Minimum versions below 3.5 no longer supported, March 2025 | https://discourse.cmake.org/t/cmake-4-0-0-available-for-download/13846 |
| 3 | CMake 3.28.0 announcement (Kitware) | C++20 modules supported from 3.28 with Ninja and Visual Studio | https://www.kitware.com/cmake-3-28-0-available-for-download/ |
| 4 | Visual Studio Community (Microsoft) | Free for individuals, academic and open-source use, and up to 5 users in non-enterprise organizations; enterprise defined as more than 250 PCs or $1 million in revenue | https://visualstudio.microsoft.com/vs/community/ |
| 5 | CLion is now free for non-commercial use (JetBrains) | CLion free for non-commercial use, May 2025 | https://blog.jetbrains.com/clion/2025/05/clion-is-now-free-for-non-commercial-use/ |
| 6 | CMake presets in CMake Tools (GitHub, Microsoft) | Preset support, preset conditions, MSVC environment for the `external` strategy | https://github.com/microsoft/vscode-cmake-tools/blob/903aad3/docs/cmake-presets.md |
| 7 | cmake-presets(7) (CMake) | `condition`, `hidden`, `inherits`, `architecture` and `toolset` fields | https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html |
| 8 | g++ package in Ubuntu 24.04 (Ubuntu Packages) | GCC 13 is the default C++ compiler on Ubuntu 24.04 | https://packages.ubuntu.com/noble/g++ |
| 9 | JetPack 7.2 downloads and notes (NVIDIA) | Jetson Linux 39.2 on Ubuntu 24.04, kernel 6.8 | https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.md |
| 10 | What's new for C++ developers in Visual Studio 2026 18.1–18.6 (Microsoft C++ Team Blog) | MSVC Build Tools 14.51 installed by default in Visual Studio 2026 18.x | https://devblogs.microsoft.com/cppblog/whats-new-for-c-developers-in-visual-studio-2026-18-1-18-6/ |
| 11 | MSVC Build Tools 14.52 release candidate (Microsoft C++ Team Blog) | Announced October 15, 2026; `/std:c++23` production-ready; ships with Visual Studio 18.12, stable expected in November 2026 | https://devblogs.microsoft.com/cppblog/msvc-build-tools-version-14-52-release-candidate-now-available |
| 12 | Releases (Zephyr Project) | Zephyr 4.5.0 released October 28, 2026; long-term-support release 4.6 planned for April 2027 | https://docs.zephyrproject.org/latest/releases/index.html |
| 13 | Using Zephyr without west (Zephyr Project) | Building a Zephyr application with plain CMake and `find_package(Zephyr)` | https://docs.zephyrproject.org/latest/develop/west/without-west.html |
| 14 | Zephyr SDK 1.0.1 release (NewReleases) | GCC 14.3.0 and LLVM 19.1.7; Linux, macOS (AArch64) and Windows hosts | https://newreleases.io/project/github/zephyrproject-rtos/sdk-ng/release/v1.0.1 |
| 15 | teensy-loader-cli package (MSYS2) | GPL-3.0 license, version 2.3, PJRC upstream | https://packages.msys2.org/base/mingw-w64-teensy-loader-cli |
| 16 | Teensy 4 board documentation (Zephyr Project) | Flashing with `west flash` after pressing the button; console on pins 0 and 1; debugging not supported | https://docs.zephyrproject.org/latest/boards/pjrc/teensy4/doc/index.html |
| 17 | Configure launch.json for C/C++ debugging (Visual Studio Code) | `cppdbg` and `cppvsdbg` debugger types | https://code.visualstudio.com/docs/cpp/launch-json-reference |
| 18 | Getting started guide (Zephyr Project) | Host tools; Python virtual environment for west; `west sdk install` | https://docs.zephyrproject.org/latest/develop/getting_started/index.html |
| 19 | C++ library Kconfig, v4.5.0 (GitHub, Zephyr Project) | Language standards C++98 to C++26 selectable; C++11 is the default | https://github.com/zephyrproject-rtos/zephyr/blob/v4.5.0/lib/cpp/Kconfig |
| 20 | C++ language support (Zephyr Project) | Supported C++ features; `std::thread` and `std::mutex` not supported | https://docs.zephyrproject.org/latest/develop/languages/cpp/index.html |
| 21 | GCC 16.1 released (GCC announce mailing list) | GCC 16.1, April 30, 2026; GNU C++20 by default | https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html |
| 22 | C++26 is done: March 2026 meeting trip report (Herb Sutter) | Technical work on C++26 completed in March 2026 | https://herbsutter.com/2026/03/ |
| 23 | CMake 4.2 release notes (CMake) | FASTBuild and Visual Studio 18 2026 generators added | https://cmake.org/cmake/help/v4.2/release/4.2.html |
| 24 | teensy-cmake-macros (GitHub) | MIT license, tested on Teensy 4.1, CMake 3.24 or newer | https://www.github.com/newdigate/teensy-cmake-macros |
| 25 | Teensyduino download (PJRC) | Teensyduino 1.62 with GCC 11.3.1 | https://www.pjrc.com/teensy/td_download.html |
| 26 | MS Visual Studio (GitHub, ccache wiki) | Embedded debug information (`/Z7`) required with MSVC | https://github.com/ccache/ccache/wiki/MS-Visual-Studio |
