# 00 ‐ Software Requirements

This page identifies the software required for the [Robotic-Dog](https://github.com/artorias961/Robotic-Dog) project and its [leg](https://github.com/artorias961/Robotic-Dog-Leg) and [electrical](https://github.com/artorias961/Robotic-Dog-Electrical) submodule repositories. Installation instructions are provided for Windows and Linux where applicable.

> **Note — Repository scope:** If working on one repository only, install the software listed for that repository. Tools for unrelated repositories are not required.
>
> **Note — Shared tools:** Some software and extensions are listed again for developers working on individual repositories. If working across multiple repositories, do not reinstall software already available. Install only missing tools and extensions.

---

## 1. Main Repository — Robotic-Dog

The main repository contains the C++20 desktop software and supporting build configuration.

### 1.1 Visual Studio Code

Visual Studio Code (VS Code) is the recommended editor for the project's C++ source code and build configuration.

**Official download:** [Visual Studio Code](https://code.visualstudio.com/download)

<details>
<summary><strong>Linux — Ubuntu, Fedora, Arch Linux, and openSUSE Tumbleweed</strong></summary>

#### Ubuntu

Download the `.deb` package from the official website. In the download directory, run:

```bash
sudo apt install ./code_*.deb
```

#### Fedora

Download the x86-64 `.rpm` package from the official website. In the download directory, run:

```bash
sudo dnf install ./code-*.x86_64.rpm
```

#### Arch Linux

The community-maintained [visual-studio-code-bin](https://aur.archlinux.org/packages/visual-studio-code-bin) AUR package may be used. If `yay` is already installed:

```bash
yay -S visual-studio-code-bin
```

#### openSUSE Tumbleweed

Download the x86-64 `.rpm` package from the official website. In the download directory, run:

```bash
sudo zypper install ./code-*.x86_64.rpm
```

For other installation methods, see the [official Linux guide](https://code.visualstudio.com/docs/setup/linux).

</details>

<details>
<summary><strong>Windows</strong></summary>

Download and run the installer from the [official VS Code website](https://code.visualstudio.com/download), or install using WinGet:

```powershell
winget install --id Microsoft.VisualStudioCode --exact --source winget
```

See the [official Windows guide](https://code.visualstudio.com/docs/setup/windows).

</details>

### 1.2 Visual Studio Code Extensions

The following extension links correspond to the ten recommendations in the main repository's [`.vscode/extensions.json`](https://github.com/artorias961/Robotic-Dog/blob/main/.vscode/extensions.json).

**Visual Studio Code Extensions**  
├── **C/C++**  
│   ├── [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)  
│   ├── [C/C++ DevTools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpp-devtools)  
│   ├── [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack)  
│   └── [C/C++ Themes](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-themes)  
├── **CMake**  
│   └── [CMake Tools](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cmake-tools)  
└── **Git**  
&nbsp;&nbsp;&nbsp;&nbsp;├── [Git Extension Pack](https://marketplace.visualstudio.com/items?itemName=donjayamanne.git-extension-pack)  
&nbsp;&nbsp;&nbsp;&nbsp;├── [Git Graph](https://marketplace.visualstudio.com/items?itemName=mhutchie.git-graph)  
&nbsp;&nbsp;&nbsp;&nbsp;├── [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)  
&nbsp;&nbsp;&nbsp;&nbsp;├── [gitignore](https://marketplace.visualstudio.com/items?itemName=codezombiech.gitignore)  
&nbsp;&nbsp;&nbsp;&nbsp;└── [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

To install workspace recommendations, open the repository in VS Code, open Extensions (`Ctrl+Shift+X`), search for `@recommended`, and install the extensions listed under **Workspace Recommendations**.

### 1.3 CMake

CMake configures the C++20 desktop project. The project's [`CMakePresets.json`](https://github.com/artorias961/Robotic-Dog/blob/main/CMakePresets.json) selects Ninja and the portable toolchain. When the repository's toolchain is available, a separate system-wide CMake installation is not required.

**Official download:** [CMake](https://cmake.org/download/)

<details>
<summary><strong>Linux — Ubuntu, Fedora, Arch Linux, and openSUSE Tumbleweed</strong></summary>

#### Project toolchain (recommended)

From the main repository directory, run:

```bash
bash tools/linux-x64/setup.sh
```

This prepares the portable tools for the supported x86-64 Linux environment.

#### Manual installation (optional)

**Ubuntu**

```bash
sudo apt update
sudo apt install cmake ninja-build
```

**Fedora**

```bash
sudo dnf install cmake ninja-build
```

**Arch Linux**

```bash
sudo pacman -S cmake ninja
```

**openSUSE Tumbleweed**

```bash
sudo zypper install cmake ninja
```

</details>

<details>
<summary><strong>Windows</strong></summary>

The Windows preset references the project-local executable at:

```text
tools/mingw64/bin/cmake.exe
```

When this toolchain is available, a separate CMake installation is unnecessary. For an optional system-wide installation:

```powershell
winget install --id Kitware.CMake --exact --source winget
```

Alternatively, use the [official CMake installer](https://cmake.org/download/).

</details>

> **Note:** Installing system-wide CMake does not automatically change the executable or compiler selected in the repository's CMake presets.

### 1.4 Compiler

A separate system compiler installation is **not required** when using the main repository's portable toolchain and CMake presets. The Windows preset uses WinLibs MinGW-w64 GCC/G++ under `tools/mingw64/`; the Linux preset uses xPack GCC/G++ under `tools/linux-x64/`. CMake configures the build; it does not compile source code itself.

Install an independent compiler only if required for another workflow.

<details>
<summary><strong>Linux — Ubuntu, Fedora, Arch Linux, and openSUSE Tumbleweed</strong></summary>

**Ubuntu**

```bash
sudo apt update
sudo apt install build-essential
```

**Fedora**

```bash
sudo dnf install gcc-c++
```

**Arch Linux**

```bash
sudo pacman -S gcc
```

**openSUSE Tumbleweed**

```bash
sudo zypper install gcc-c++
```

Verify the installation:

```bash
g++ --version
```

</details>

<details>
<summary><strong>Windows</strong></summary>

An independent GCC toolchain may be installed using [MSYS2](https://www.msys2.org/):

```powershell
winget install --id MSYS2.MSYS2 --exact
```

Open the **MSYS2 UCRT64** terminal and run:

```bash
pacman -S --needed mingw-w64-ucrt-x86_64-gcc
g++ --version
```

The project's Windows preset continues to use its configured `tools/mingw64/` compiler unless changed explicitly.

</details>

---

## 2. Robotic-Dog-Leg Submodule Repository

The [Robotic-Dog-Leg](https://github.com/artorias961/Robotic-Dog-Leg) repository contains the Teensy 4.1 firmware, written in C++20 using Zephyr RTOS v4.4.0. The complete procedure is maintained in its [00 ‐ Installation and Setup](https://github.com/artorias961/Robotic-Dog-Leg/wiki/00-%E2%80%90-Installation-and-Setup) wiki page.

### 2.1 Visual Studio Code and Extensions

Use Visual Studio Code and the applicable workspace extensions described in **Sections 1.1 and 1.2**. Do not reinstall extensions already installed.

### 2.2 Python

Python **3.12 or newer** is required by the project's Zephyr v4.4.0 setup. The installer creates a workspace-local virtual environment.

**Official download:** [Python](https://www.python.org/downloads/)

<details>
<summary><strong>Linux</strong></summary>

Check the existing version:

```bash
python3 --version
```

If the version is below 3.12, install a supported version before running the project installer. Ubuntu 24.04 LTS or newer is recommended.

</details>

<details>
<summary><strong>Windows</strong></summary>

Check the existing version:

```powershell
python --version
```

The project installer can install Python 3.12 through WinGet if a suitable installation is not available.

</details>

### 2.3 Zephyr RTOS, West, and ARM Toolchain

The leg firmware requires Zephyr RTOS v4.4.0, West, Zephyr host dependencies, and the Zephyr SDK ARM toolchain (`arm-zephyr-eabi`). Use the installation scripts provided under [`tools/zephyr_west/`](https://github.com/artorias961/Robotic-Dog/tree/main/tools/zephyr_west) in the **main repository**.

<details>
<summary><strong>Linux</strong></summary>

From the cloned main repository directory:

```bash
python3 --version
bash tools/zephyr_west/installer_west.sh "$HOME/zephyr"
```

In a new terminal, activate the environment and verify West:

```bash
source "$HOME/zephyr/.venv/bin/activate"
python --version
west --version
```

The script installs host dependencies automatically on Ubuntu/Debian. Fedora, Arch Linux, and openSUSE Tumbleweed may require manual host-dependency installation.

</details>

<details>
<summary><strong>Windows — Command Prompt</strong></summary>

From the cloned main repository directory:

```bat
tools\zephyr_west\installer_west.bat C:\zephyr
```

In a new Command Prompt, activate the environment and verify West:

```bat
call C:\zephyr\.venv\Scripts\activate.bat
python --version
west --version
```

</details>

> **Note:** Keep the project and Zephyr workspace outside OneDrive and Dropbox and use paths without spaces. Reserve sufficient free space for Zephyr sources, SDK downloads, dependencies, and builds. The desktop GCC toolchain cannot compile Teensy 4.1 ARM firmware.

### 2.4 Firmware Verification

Build and flash Zephyr's Blinky sample to verify the Teensy 4.1 toolchain and USB flashing procedure. This replaces the firmware currently on the board; it is **not** the robotic dog's leg-control application.

See [Section 5 — Final Check: Teensy 4.1 Blinky Test](https://github.com/artorias961/Robotic-Dog-Leg/wiki/00-%E2%80%90-Installation-and-Setup#5-final-check--teensy-41-blinky-test) for the exact Linux and Windows commands. If West cannot locate the Teensy loader, see the [PJRC Teensy Loader](https://www.pjrc.com/teensy/loader.html).

---

## 3. Robotic-Dog-Electrical Submodule Repository

The [Robotic-Dog-Electrical](https://github.com/artorias961/Robotic-Dog-Electrical) repository contains component datasheets and electrical design documentation, including schematics and PCB designs.

### 3.1 KiCad

**KiCad is the only software required** for editing the repository's electrical schematics and PCB layouts.

**Official download:** [KiCad](https://www.kicad.org/download/)

Download and install the appropriate version for Windows or Linux. The compiler, CMake, Zephyr SDK, and VS Code extensions are not required for KiCad schematic and PCB work.
