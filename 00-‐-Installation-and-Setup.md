
Set up Visual Studio Code, install the project extensions, and prepare a Zephyr development environment for the Teensy 4.1.

Use the expandable **Linux** and **Windows** sections below. GitHub Wiki supports these sections; custom interactive tabs are not included in this Markdown page.

## 1. Install Visual Studio Code

<details>
<summary><strong>Linux — Ubuntu, Fedora, Arch Linux, and openSUSE Tumbleweed</strong></summary>

### Ubuntu

Ubuntu **24.04 LTS or newer** is recommended for this setup. Download the **Debian/Ubuntu `.deb` package** from the [official VS Code downloads page](https://code.visualstudio.com/Download).

Open the downloaded package with your software installer, or run this from the folder containing it:

```bash
sudo apt install ./code_*.deb
```

### Fedora

Download the **RPM package** from the [official VS Code downloads page](https://code.visualstudio.com/Download). From the download folder, run:

```bash
sudo dnf install ./code-*.x86_64.rpm
```

### Arch Linux

The Microsoft binary is available through the community-maintained AUR package [`visual-studio-code-bin`](https://aur.archlinux.org/packages/visual-studio-code-bin). Follow the [Arch AUR installation instructions](https://wiki.archlinux.org/title/Arch_User_Repository#Installing_and_upgrading_packages). If you already use `yay`, you can run:

```bash
yay -S visual-studio-code-bin
```

### openSUSE Tumbleweed

Download the **RPM package** from the [official VS Code downloads page](https://code.visualstudio.com/Download). From the download folder, run:

```bash
sudo zypper install ./code-*.x86_64.rpm
```

These package commands assume that folder contains only the VS Code package you intend to install. The RPM examples target Intel/AMD x86-64.

For repository-based installation and updates, see [Microsoft's Linux installation guide](https://code.visualstudio.com/docs/setup/linux).

</details>

<details>
<summary><strong>Windows</strong></summary>

Download and run the **Windows User Installer** from the [official VS Code downloads page](https://code.visualstudio.com/Download), or install with WinGet:

```bat
winget install --id Microsoft.VisualStudioCode --exact --source winget
```

After installation, reopen your terminal so the `code` command is available. See [Microsoft's Windows installation guide](https://code.visualstudio.com/docs/setup/windows).

</details>

## 2. Get the project and install VS Code extensions

Install Git if needed, then clone the project:

```sh
git clone https://github.com/artorias961/Robotic-Dog.git
cd Robotic-Dog
code .
```

Alternatively, use **File → Open Folder** in VS Code and select the cloned `Robotic-Dog` folder.

### Find the recommended extensions

The extension IDs are the same on Linux and Windows, so separate platform instructions are unnecessary:

1. Open **Extensions** with **Ctrl+Shift+X**.
2. Search for `@recommended`.
3. Look under **Workspace Recommendations** and install the recommended extensions.

The list is maintained in [`.vscode/extensions.json`](https://github.com/artorias961/Robotic-Dog/blob/main/.vscode/extensions.json). Recommendations do **not** install automatically.

| Extension | Purpose |
| --- | --- |
| C/C++ | IntelliSense, code navigation, and C/C++ debugger integration |
| CMake Tools | Configure and build the desktop CMake project |
| GitLens | Git history and code authorship tools |
| Other workspace recommendations | Additional C/C++ and Git tooling selected for this project |

Extension packs can install additional bundled extensions. An extension does not replace Python, a compiler, or the Zephyr SDK.

## 3. Prepare Python and the compilers

| Component | Linux | Windows |
| --- | --- | --- |
| Python | Often already installed, but verify the version. Zephyr v4.4.0 requires **Python 3.12+**; Python 3.12 is a suitable baseline. | The installer looks for an existing Python and can install Python 3.12 using WinGet. It creates a workspace-local virtual environment. |
| Desktop GCC/G++ | Available through the distribution's package manager; **not guaranteed to be installed by default**. | The desktop CMake preset uses the portable compiler in `tools/mingw64/`. |
| Teensy firmware compiler | The installer downloads the Zephyr SDK's `arm-zephyr-eabi` toolchain. | The installer downloads the Zephyr SDK's `arm-zephyr-eabi` toolchain. |

The desktop Intel/AMD compiler does not produce Teensy firmware. Teensy 4.1 uses an ARM Cortex-M7, so its firmware needs the Zephyr ARM toolchain.

The main desktop project uses **C++20**. The planned leg firmware uses **C++23**, which must be enabled in the firmware application's Zephyr configuration; installing the SDK alone does not enable it.

> [!IMPORTANT]
> **Current installer limitation:** both Zephyr installer scripts still accept Python 3.10+, but their pinned Zephyr v4.4.0 requires Python 3.12+. Check the Python used by the workspace before building. The scripts' older Python check does not guarantee compatibility. See [Zephyr v4.4.0's Python requirement](https://github.com/zephyrproject-rtos/zephyr/blob/v4.4.0/cmake/modules/python.cmake).

## 4. Run the Zephyr + west installer

**Start with the project's installer script for your operating system.** The scripts are in [`tools/zephyr_west/`](https://github.com/artorias961/Robotic-Dog/tree/main/tools/zephyr_west):

- **Linux:** `installer_west.sh`
- **Windows:** `installer_west.bat`

They prepare host tools, a Python virtual environment, `west`, Zephyr sources, Python dependencies, and the ARM SDK toolchain. If installation stops because a dependency is missing, install that dependency and rerun the same script.

> [!WARNING]
> **Allow disk space and time.** Zephyr, its modules, Python packages, SDK archives, extracted tools, and build output use several gigabytes. Reserve roughly **20 GB of free working space** as a planning allowance; actual usage varies. The first installation can take tens of minutes or longer depending on your network and computer. Keep the terminal open and wait for the final success message.

Keep the **Zephyr workspace** outside OneDrive/Dropbox and use a path without spaces. The project checkout may be elsewhere; the installer workspace is a separate folder.

<details>
<summary><strong>Linux</strong></summary>

### Before running

- Use a normal user account with access to `sudo`; do not start the entire script with `sudo`.
- Verify that Python is **3.12 or newer**. On Ubuntu 22.04, the default Python 3.10 is too old for the pinned Zephyr release; Ubuntu 24.04 is the simpler starting point.
- On Ubuntu/Debian, the script installs dependencies using APT.
- On **Fedora, Arch, and Tumbleweed**, the current script does not install host packages automatically. If it reports missing dependencies, install those packages using DNF, Pacman, or Zypper, then rerun the script. See [Zephyr's Linux host dependency guide](https://docs.zephyrproject.org/latest/develop/getting_started/installation_linux.html) for Fedora/Arch; use the corresponding distribution packages on Tumbleweed.

The host tools include Git, CMake, Ninja, gperf, the Devicetree compiler (`dtc`), Wget, Python with pip/venv support, and the supporting build libraries described in that guide.

### Run from the cloned project folder

```bash
python3 --version
bash tools/zephyr_west/installer_west.sh "$HOME/zephyr"
```

The default workspace is `~/zephyr`. The installer creates its virtual environment at `~/zephyr/.venv`. It also attempts to install PJRC's USB permission rules for flashing a Teensy without running the loader as root.

If installation stops because Wget is missing, install it with your distribution's package manager, or run the project's Wget installer, then rerun the Zephyr installer:

```bash
bash tools/wget/install_wget.sh
bash tools/zephyr_west/installer_west.sh "$HOME/zephyr"
```

In each new terminal, activate the environment before using west:

```bash
source "$HOME/zephyr/.venv/bin/activate"
python --version
west --version
```

Confirm that the activated environment reports Python **3.12+**. If it reports 3.10 or 3.11, stop and recreate the workspace environment with a suitable Python before building.

</details>

<details>
<summary><strong>Windows — Command Prompt</strong></summary>

Use **Command Prompt**, including a Command Prompt terminal inside VS Code. WinGet must be available; install or update Microsoft's **App Installer** if it is missing. Package installations may request administrator approval.

From the cloned project folder, run:

```bat
tools\zephyr_west\installer_west.bat C:\zephyr
```

The default workspace is `C:\zephyr`, with its Python virtual environment at `C:\zephyr\.venv`. Let the batch installer prepare the required host tools and ARM SDK.

### If Wget fails to install

If WinGet cannot install Wget, or reports **Installer hash does not match**, install Wget manually and rerun our script:

1. Open the [Wget for Windows download page](https://eternallybored.org/misc/wget/).
2. Download the **x64 EXE** for an Intel/AMD 64-bit Windows computer.
3. Save the executable as **`wget.exe`** inside the project's **`tools\wget\`** folder. Keep the existing installer scripts in that folder.
4. From the project root, run the Zephyr installer again:

```bat
tools\zephyr_west\installer_west.bat C:\zephyr
```

The script detects `tools\wget\wget.exe` and adds that folder to its own PATH. You do not need to add it to the Windows system PATH manually. For a WinGet hash mismatch, use this manual-download fallback rather than disabling checksum verification.

If a newly installed command is not found, close the terminal, open a new Command Prompt, and rerun the installer. A package-manager error must be resolved before continuing.

In every new Command Prompt, activate the environment:

```bat
call C:\zephyr\.venv\Scripts\activate.bat
python --version
west --version
```

Confirm that Python reports **3.12+**. The workspace-local virtual environment still depends on the Python installation that created it; the installer does not bundle a fully portable Windows Python distribution.

If the script ends with **Press any key to continue**, that prompt only keeps its window open. Open a new Command Prompt and activate the environment there before running the commands in the next section.

</details>

If an existing workspace is on another Zephyr version, the current installers warn and continue. Verify the intended `v4.4.0` checkout rather than assuming that rerunning the installer changes versions. Also, an existing SDK directory does not prove that its ARM compiler installation completed; a successful sample build is the useful check.

## 5. Final check — Teensy 4.1 Blinky test

> [!CAUTION]
> **TEENSY 4.1 TEST — flashing replaces the firmware currently on the board.** Use these commands for a Teensy **4.1**. If you have a different model, select its corresponding Zephyr board target. The Blinky example verifies the toolchain and board flashing; it is not the robotic dog's leg-control firmware.

The commands below follow the installer's final instructions. If you chose a custom workspace, substitute that path.

<details>
<summary><strong>Linux — build and flash</strong></summary>

```bash
source "$HOME/zephyr/.venv/bin/activate"
cd "$HOME/zephyr/zephyr"
west build -p always -b teensy41 samples/basic/blinky
```

After the build succeeds:

1. Connect the Teensy 4.1 using a USB data cable.
2. Press its program button to enter the bootloader.
3. Run:

```bash
west flash
```

If USB access is denied, check that PJRC's udev rules were installed, then unplug and reconnect the board.

</details>

<details>
<summary><strong>Windows — build and flash</strong></summary>

In **Command Prompt**:

```bat
call C:\zephyr\.venv\Scripts\activate.bat
cd /d C:\zephyr\zephyr
west build -p always -b teensy41 samples\basic\blinky
```

After the build succeeds, connect the Teensy 4.1 using a USB data cable, press its program button, and run:

```bat
west flash
```

</details>

### If west cannot find the Teensy loader

Install or open the [PJRC Teensy Loader application](https://www.pjrc.com/teensy/loader.html) for your operating system. Open the generated file:

- Linux: `~/zephyr/zephyr/build/zephyr/zephyr.hex`
- Windows: `C:\zephyr\zephyr\build\zephyr\zephyr.hex`

Press the Teensy's program button and use the loader to program the board. After successful flashing, the onboard LED should blink. See [Zephyr's Teensy board instructions](https://docs.zephyrproject.org/latest/boards/pjrc/teensy4/doc/index.html#programming-and-debugging).

The Teensy USB bootloader provides flashing, not source-level hardware debugging. The desktop GDB configuration is separate from debugging firmware on the board.

Once this test passes, the development environment is ready for the next step: configuring and building the actual Zephyr leg-firmware application.
