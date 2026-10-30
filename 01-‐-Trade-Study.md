# Robot Dog Trade Study

Actuators, microcontrollers, real-time software, central computer and perception sensors for a quadruped robot written in plain C++, without ROS.

**As of:** October 29, 2026
**Prices:** USD, list or typical US retail, excluding shipping and sales tax. Memory shortages pushed many board prices up sharply in 2026, so confirm before you buy.
**Ratings:** ●●● strong · ●●○ adequate · ●○○ weak · ✗ not recommended, judged for a robot dog.

## Contents

1. [Summary](#1-summary)
2. [System architecture](#2-system-architecture)
3. [Timing requirements](#3-timing-requirements)
4. [Actuators and motor drivers](#4-actuators-and-motor-drivers)
5. [Microcontrollers and RTOS](#5-microcontrollers-and-rtos)
6. [Central computer and real-time software](#6-central-computer-and-real-time-software)
7. [Perception sensors](#7-perception-sensors)
8. [Builds and budget](#8-builds-and-budget)
9. [Sources](#9-sources)

---

## 1. Summary

The plan uses one Teensy 4.1 per leg plus a fifth as a hub, a central computer running real-time Linux with plain C++, a depth camera on the nose and a 3D lidar on the back. The fastest loops stay in the motor drivers and microcontrollers; balance, gait and perception run on the computer.

| Layer | Pick | Cost | Runner-up |
| --- | --- | --- | --- |
| Actuators (×12) | SteadyWin GIM8108-8 with CAN driver | ~$214 each, ~$2,568 for 12 | Unitree GO-M8010-6 ($369 each) |
| Leg and hub MCUs (×5) | Teensy 4.1 | $31.50 each, $157.50 for 5 | STM32 Nucleo-G474RE ($21.40) |
| MCU software | Bare-metal C++; Apache NuttX if task juggling gets messy | $0 | FreeRTOS |
| Body IMU | TDK ICM-42688-P on SPI | $88 breakout | Bosch BMI088 ($51) |
| Central computer | NVIDIA Jetson Orin Nano Super | $399 | Raspberry Pi 5 8 GB ($180) |
| Computer software | Ubuntu with PREEMPT_RT, plain C++20 | $0 | Xenomai 4 |
| Depth camera | RealSense D435i | $351 | Orbbec Gemini 335 ($264) |
| Lidar | Unitree L2 (3D, built-in IMU) | $419 | Livox Mid-360 ($979) |

Build totals ([section 8](#8-builds-and-budget)): **$1,221.64** budget, **$3,982.49** recommended, **~$7,002.50** premium.

What changed after the price recheck:

- LattePanda boards more than doubled in price. The IOTA is now $339 and currently unavailable, so it is no longer the budget computer.
- The Raspberry Pi 5 8 GB is now $180, up from $80 at launch.
- NVIDIA raised Jetson prices in July 2026. The Orin Nano 2 was announced in August but ships in the first half of 2027, with no price yet.

---

## 2. System architecture

```mermaid
flowchart TB
    CAM["Depth camera<br/>30–90 Hz frames · USB 3"]
    LID["3D lidar<br/>10–20 Hz scans · Ethernet"]
    PC["Central computer<br/>Real-time Linux + C++<br/>Estimator + balance<br/>0.5–1 kHz<br/>Gait 30–200 Hz<br/>SLAM + planning 1–20 Hz"]
    HUB["Hub MCU · Teensy 4.1<br/>IMU 1–4 kHz<br/>Battery · e-stop"]
    L1["Leg 1 MCU · Teensy 4.1<br/>Joint control 1–2 kHz"]
    L2["Leg 2 MCU · Teensy 4.1<br/>Joint control 1–2 kHz"]
    L3["Leg 3 MCU · Teensy 4.1<br/>Joint control 1–2 kHz"]
    L4["Leg 4 MCU · Teensy 4.1<br/>Joint control 1–2 kHz"]
    A1["3 actuators<br/>Current loop 10–40 kHz"]
    A2["3 actuators<br/>Current loop 10–40 kHz"]
    A3["3 actuators<br/>Current loop 10–40 kHz"]
    A4["3 actuators<br/>Current loop 10–40 kHz"]
    CAM --> PC
    LID --> PC
    PC <-->|"USB or Ethernet · 1 kHz"| HUB
    HUB <-->|RS-485| L1
    HUB <-->|RS-485| L2
    HUB <-->|RS-485| L3
    HUB <-->|RS-485| L4
    L1 <-->|"CAN, RS-485 or UART"| A1
    L2 <-->|"CAN, RS-485 or UART"| A2
    L3 <-->|"CAN, RS-485 or UART"| A3
    L4 <-->|"CAN, RS-485 or UART"| A4
```

Each layer closes its own loop at the rate shown, so a slow layer never holds up a faster one below it.

- **Actuators** contain their own field-oriented-control (FOC) driver, which closes the current loop.
- **Leg MCUs** run joint impedance control and read foot contact. The bus to the actuators depends on which actuator you pick; Teensy 4.1 has 3 CAN ports (one CAN-FD) and 8 UARTs, so it handles any of them.
- **The hub** reads the IMU, battery and e-stop and bridges the legs to the computer. This is the "rest for comms" role.
- **The central computer** runs state estimation, balance and gait, plus perception and planning.

---

## 3. Timing requirements

The tighter the jitter budget, the closer to the hardware a loop must run. Anything under about 10 µs belongs in a timer interrupt or a motor driver; 10–100 µs fits an RTOS task or a tuned real-time Linux thread; milliseconds are fine on ordinary Linux threads.

| Function | Typical rate | Jitter budget | Runs on |
| --- | --- | --- | --- |
| Motor current loop (FOC) | 10–40 kHz | < 1 µs | Actuator driver |
| Motor velocity / position loop | 1–10 kHz | < 10 µs | Actuator driver or leg MCU interrupt |
| Encoder and foot-force sampling (ADC) | 1–10 kHz | < 10 µs | Leg MCU, timer-triggered DMA |
| Joint impedance control | 1–2 kHz | < 50 µs | Leg MCU, highest-priority task |
| Leg bus exchange | 1 kHz | < 50 µs | Leg MCU ↔ actuators and hub |
| IMU sampling | 1–4 kHz | < 10 µs timestamp | Hub MCU, SPI + DMA |
| State estimator (EKF or complementary filter) | 500 Hz–1 kHz | < 100 µs | Computer real-time thread, or hub |
| Balance / whole-body controller | 500 Hz–1 kHz | < 100 µs | Computer real-time thread |
| Model predictive control (gait) | 30–200 Hz | < 1 ms | Computer |
| Footstep / gait planning | 10–100 Hz | a few ms | Computer |
| Depth camera frames | 30–90 Hz | 1–5 ms | Computer |
| Lidar scans | 10–20 Hz | 1–5 ms | Computer |
| SLAM / mapping | 5–20 Hz | tens of ms | Computer |
| Path planning | 1–10 Hz | tens of ms | Computer |
| Teleop and telemetry | 10–50 Hz | best effort | Computer, Wi-Fi |
| Battery and thermal monitoring | 1–10 Hz | best effort | Hub MCU |

**DSP workloads** the same chips handle:

- Audio (voice commands, sound localization): 16–48 kHz sampling in 1–10 ms blocks over I2S with DMA. Teensy has a mature audio library for this.
- Vibration and contact detection: FFTs or filters on IMU or motor current at 1–4 kHz.
- Encoder filtering and velocity estimation: per sample, inside the control interrupt.
- On the Cortex-M7, use CMSIS-DSP and single-precision `float` so the FPU does the work.

**Bus budget check:** 3 joints × 2 frames (command + feedback) × 1 kHz = 6,000 frames/s per leg. A classic 1 Mbit/s CAN bus carries roughly 7,000–9,000 eight-byte frames/s, so it would run at about 70–85% load. CAN-FD, with a faster data phase and 64-byte frames, leaves comfortable headroom. With classic-CAN actuators, spread each leg across two of the Teensy's three CAN ports, or run joint commands at 500 Hz.

---

## 4. Actuators and motor drivers

Choose actuators first: they set the dog's size and are usually the largest cost. Because you are writing your own controllers, pick an actuator with a built-in FOC driver that accepts torque, position and gain commands and reports position, velocity and torque. Hobby PWM servos give no feedback and cannot do torque control.

**Pick:** SteadyWin GIM8108-8 with its CAN driver, at about $214 each. It has the lowest cost per newton-metre here with a low 8:1 gear ratio, which keeps the legs back-drivable and tolerant of impacts. Seller listings disagree on driver-variant pricing (from $85 motor-only), so confirm before ordering. The Unitree GO-M8010-6 is the proven upgrade.

### 4.1 Integrated actuators

| Actuator | Cost each | Cost for 12 | Peak torque | Mass | Bus | Notes | Fit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [SteadyWin GIM8108-8](https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics) + GDS68 driver | ~$214; [from $85 motor-only](https://aifitlab.com/products/steadywin-gim8108-8-planetary-reducer-servo-motor) | ~$2,568 | 22 N·m stall, 7.5 N·m rated | 396 g with driver | CAN | 8:1 planetary, 48 V; RS-485 on other driver variants | ●●● |
| [Unitree GO-M8010-6](https://shop.unitree.com/products/go1-motor) | $369 (backordered) | $4,428 | [23.7 N·m](https://servodatabase.com/servo/unitree/go-m8010-6) | ~530 g | RS-485, 4 Mbps | 6.33:1, 12–30 V, absolute encoder, temperature sensor; sold for Unitree's own dogs | ●●● |
| [CubeMars AK70-10](https://www.cubemars.com/categorys/robot-dog-motor) | $398.90–498.90 | $4,787–5,987 | 24.8 N·m | 621 g | CAN | Integrated driver | ●●○ |
| [CubeMars AK80-9 V3.0](https://www.cubemars.com/categorys/robot-dog-motor) | $479.90–579.90 | $5,759–6,959 | 22 N·m | 490 g | CAN | Lighter than the AK70-10 at similar torque | ●●○ |
| [CubeMars AK60-6 V3.0](https://www.cubemars.com/categorys/robot-dog-motor) | $229.90–298.90 | $2,759–3,587 | 9 N·m | 380 g | CAN | For a lighter dog | ●●○ |
| [CubeMars AK45-36](https://www.cubemars.com/categorys/robot-dog-motor) | $149.90–185.90 | $1,799–2,231 | 24 N·m | 340 g | CAN | 36:1 gearing is strong but hard to back-drive, so it absorbs impacts poorly | ●○○ |
| [MyActuator RMD-X8 V3, 6:1](https://www.robotshop.com/products/myactuator-myactuator-rmd-x8-v3-can-bus-reduction-ratio-16-helical-gear-w-new-driver-mc-x-500-o) | $425 | $5,100 | 6 N·m rated, ~3× overload | 660 g | CAN, 1 Mbps | 48 V | ●●○ |
| [Feetech STS3215](https://robotshop.com/products/feetech-12v-30kgcm-magnetic-encoding-servo-sts3215) | $49.22 incl. US tariffs (out of stock) | $590.64 | 30 kg·cm (2.9 N·m) at 12 V | — | Half-duplex serial, up to 1 Mbps | Reports position, speed, load and temperature; desktop-size dogs only | ●●○ small dog |
| [Dynamixel XM430-W350-T](https://www.generationrobots.com/en/402710-dynamixel-xm430-w350-t-servo.html) | €264.50 ex VAT | €3,174 | 4.1 N·m at 12 V | 82 g | TTL multi-drop | Current-based control; expensive per N·m | ●○○ |
| [DS3225 hobby servo](https://rcdrone.top/products/dsservo-ds3225-update-servo) | $17.88 | $214.56 | ~25 kg·cm | — | PWM | No feedback, no torque control | ✗ |

CubeMars price ranges depend on configuration. CubeMars AK actuators also offer an "MIT mode" that takes position, velocity, stiffness, damping and feed-forward torque in one CAN frame, which suits impedance control.

### 4.2 Standalone drivers (for your own motor and gearbox)

| Driver | Cost each | Cost for 12 | Supply and current | Bus | Notes | Fit |
| --- | --- | --- | --- | --- | --- | --- |
| [mjbots moteus r4.11](https://m.reach.dog/shop/mjbots-robotic-systems/products/moteus-r4-11) | $59 (sale; $79 regular) | $708 | 10–44 V, 100 A peak phase, 22 A continuous with cooling | CAN-FD, 5 Mbps | Integrated absolute magnetic encoder; 14.2 g | ●●● |
| [ODrive S1](https://shop.odriverobotics.com/products/odrive-s1) | $149 (sold out) | $1,788 | 12–48 V, 40 A continuous | CAN 2.0B, 1 Mbps (CAN-FD experimental) | On-board magnetic encoder | ●●○ |

A do-it-yourself actuator also needs a motor, a gearbox and a housing. That costs more time than money, but it is where open-source designs such as MIT Mini Cheetah started.

---

## 5. Microcontrollers and RTOS

### 5.1 Microcontroller boards

**Pick:** Teensy 4.1 for every leg and for the hub, at $31.50 each. It has the fastest single core here (600 MHz Cortex-M7), a CAN-FD port, 8 UARTs for RS-485 or serial servos, and a 480 Mbit/s USB link to the computer. Its main gap is debugging: there is no on-board debug probe, so you rely on prints, GPIO timing pins and a scope. SparkFun has manufactured Teensy boards since March 2025.

| Board | Cost | CPU | RAM / flash | CAN | Other I/O | On-board debugger | Fit for a leg |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Teensy 4.1](https://www.pjrc.com/store/teensy41.html) | [$31.50 without pins](https://robotshop.com/products/teensy-41-usb-microcontroller-development-board-no-pins), [$35.50 with pins](https://pjrc.com/store/teensy41_pins.html) | Cortex-M7 600 MHz, 64- and 32-bit FPU | 1 MB / 8 MB, PSRAM option | 3 (1 is CAN-FD) | Ethernet PHY, USB host, 8 UARTs, 3 SPI, 4 encoder timers, SD | No | ●●● |
| [Teensy 4.0](https://www.robotshop.com/products/teensy-40-usb-microcontroller-development-board) | $23.80 | Same chip | 1 MB / 2 MB | 3 (CAN-FD pins are bottom pads) | Smaller; no Ethernet or SD | No | ●●● |
| [STM32 Nucleo-H753ZI](https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html) | $27.59 | Cortex-M7 480 MHz | 1 MB / 2 MB | 2 CAN-FD | Ethernet, USB | Yes (ST-LINK) | ●●○ (large board) |
| [STM32 Nucleo-G474RE](https://www.tme.com/in/en/katalog/stm-development-kits_113434/p,stmicroelectronics_35/) | $21.40 | Cortex-M4F 170 MHz | 128 KB / 512 KB | 3 CAN-FD | Motor-control timers, fast ADCs | Yes (ST-LINK) | ●●○ (also good for DIY motor drivers) |
| [ESP32-S3-DevKitC-1 N8R8](https://www.jameco.com/z/5336-Adafruit-Industries-Esp32-S3-Devkitc-1-N8R8-Esp32-S3-Wroom-1-8MB-Flash-8MB-PSRAM_2524143.html) | $31.55 (clones from ~$12) | 2× Xtensa LX7 240 MHz | 512 KB + 8 MB PSRAM / 8 MB | 1 classic CAN, no FD | Wi-Fi, Bluetooth LE; FreeRTOS built in | Yes (USB JTAG) | ●○○ for legs, ●●○ for wireless telemetry |
| [Raspberry Pi Pico 2](https://www.cnx-software.com/2024/08/08/raspberry-pi-pico-2-raspberry-pi-rp2350-dual-core-risc-v-or-arm-cortex-m33-microcontroller/) | $5 | 2× Cortex-M33 150 MHz | 520 KB / 4 MB | None (software CAN over PIO) | PIO state machines for encoders and custom buses | Via a separate debug probe | ●○○ |
| [Arduino Portenta H7](https://www.switch-science.com/collections/arduino/products/9001) | ~$114 list | Cortex-M7 480 MHz + M4 240 MHz | 1 MB / 16 MB | 2 CAN-FD (on dense connector) | Wi-Fi, Bluetooth, Ethernet | No | ●○○ (price) |
| [NXP MIMXRT1170-EVKB](https://www.nxp.jp/MIMXRT1170-EVK) | $182.85 | Cortex-M7 1 GHz + M4 400 MHz | 2 MB on chip + SDRAM | 3 CAN-FD | Gigabit Ethernet | Yes | ●○○ (bench board) |
| [nRF5340 DK](https://www.digikey.com/en/videos/n/nordic-semiconductor/introducing-the-nrf5340-dk) | $47.53 | 2× Cortex-M33 128 + 64 MHz | 512 KB / 1 MB | None | Bluetooth LE, Thread | Yes (J-Link) | ✗ for legs; ●●○ as a handheld remote |

Add one transceiver per CAN or RS-485 port (roughly $3–10 each as a breakout board); none of these boards has one built in.

### 5.2 Links between the legs and the hub

| Link | Bandwidth | Determinism | Extra cost (approx.) | Fit |
| --- | --- | --- | --- | --- |
| Point-to-point UART over RS-485, one per leg | 2–6 Mbit/s each | Excellent: no arbitration, fixed time slots | ~$3–8 per transceiver pair | ●●● |
| Shared CAN-FD backbone (legs and hub on one bus) | 1–5 Mbit/s shared | Good, but 8 frames per 1 ms cycle loads it heavily | ~$5–10 per node | ●●○ at 500 Hz, ●○○ at 1 kHz |
| Ethernet UDP through a small switch | 100 Mbit/s each | Good on a dedicated switch; ~100 µs latency | ~$10 Ethernet kit per Teensy + ~$20 switch | ●●○ |
| USB from each leg straight to the computer (no hub) | 480 Mbit/s | 125 µs USB polling interval; depends on the computer | Cables only | ●●○ (simplest wiring to start) |

### 5.3 Body IMU

**Pick:** a raw 6-axis IMU on the hub's SPI bus, read at 1–4 kHz, feeding your own estimator. The TDK ICM-42688-P is the pick; the Bosch BMI088 is the vibration-hardened runner-up. Mount it rigidly near the body's center of mass. The lidar and cameras below have their own IMUs, which help their own processing but should not replace the body IMU.

| IMU | Cost | Type | Max output rate | Interface | Notes | Fit |
| --- | --- | --- | --- | --- | --- | --- |
| [TDK ICM-42688-P breakout](https://www.elecrow.com/icm-42688-p-ultra-low-power-imu-breakout.html) | $88 | 6-axis raw | Up to 32 kHz | SPI or I2C | Very low noise; the bare chip costs a few dollars if you make your own board | ●●● |
| [Bosch BMI088 breakout](https://www.tindie.com/products/bobbiebots/bmi088-i2c-breakout-castellated-pin-version/) | $51 | 6-axis raw | Gyro 2 kHz, accel 1.6 kHz | I2C on this breakout (chip also supports SPI) | Designed to resist vibration; common in drone flight controllers | ●●● |
| [Adafruit BNO085](https://www.adafruit.com/products/4754) | $29.50 | 9-axis with on-chip fusion | Lower than raw IMUs | I2C, SPI, UART | Ready-made orientation, but the fusion is a black box and its magnetometer is disturbed by motor fields | ●●○ |
| [Xsens MTi-3 development kit](https://uk.rs-online.com/web/p/sensor-development-tools/2614472) | £407.55 ex VAT (≈$540) | Factory-calibrated AHRS module | — | USB / UART | Industrial quality; overkill for a first dog | ●●○ |
| [Xsens MTi-630 development kit](https://www.cytechsystems.com/de/product/mti-630-dk) | ~$1,619 reference price | Industrial AHRS | — | USB / RS-232 / CAN | Built for vehicles and survey rigs | ●○○ |

### 5.4 RTOS for the microcontrollers

**Pick:** start with bare-metal C++ on the Teensyduino core, using timer interrupts for the control loop. Move to Apache NuttX or FreeRTOS only if task juggling gets messy. NuttX has the most complete Teensy 4.1 port, including all three CAN buses.

| RTOS | License and cost | C++ | Teensy 4.1 support | Strengths for robotics / DSP | Weaknesses | Fit |
| --- | --- | --- | --- | --- | --- | --- |
| Bare metal (Teensyduino core) | Free | Native | Native; every Teensy library works | Lowest jitter; 4 dedicated interval timers, nested interrupt priorities, DMA | You design all scheduling; gets messy past ~5 concurrent jobs | ●●● |
| [Apache NuttX](https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html) | Apache 2.0, free | Yes (POSIX + libc++) | Official board: CAN on all 3 FlexCAN ports (CAN3 is FD), encoder, PWM, Ethernet, SD | POSIX threads like Linux; tickless mode down to 10 µs on a Teensy base-board config; powers the PX4 autopilot | Unix-style build; smaller community than FreeRTOS or Zephyr | ●●● |
| [FreeRTOS](https://www.github.com/tsandmann/freertos-teensy) | MIT, free | Yes (C API, C++ wrappers) | Community port via PlatformIO with a C++20 toolchain | Tiny, best-documented kernel; static allocation; huge example base | Port has no thread-safe Teensy drivers, so shared peripherals need your own locks | ●●○ |
| [Zephyr](https://docs.zephyrproject.org/3.7.0/boards/pjrc/teensy4/doc/index.html) | Apache 2.0, free | Yes (C++17/20) | Official board, but only GPIO, I2C, UART, USB, SD and Ethernet are enabled; CAN needs your own devicetree work | Unified drivers, CAN-FD and sensor APIs, logging, tracing; same code across STM32 and nRF | Steep learning curve (Kconfig, devicetree, west); thin Teensy port | ●●○ |
| [Eclipse ThreadX](https://threadx.io/faq/) | MIT since 2024, free | Yes | No Teensy board; generic Cortex-M7 port | Safety certified (IEC 61508, ISO 26262); very fast context switch | You write the board layer; community smaller since Microsoft handed it off | ●●○ |
| [ChibiOS/RT](https://chibios.sourceforge.net) | GPL3 kernel, Apache HAL; free commercial license up to 500 cores | Yes (C++ wrapper) | No mainline Teensy port | Very fast kernel, excellent STM32 drivers; used in ArduPilot flight controllers | Best only on STM32; license terms more complex | ●○○ on Teensy, ●●● on STM32 |
| QP/C++ active objects | GPL or paid commercial | Native C++ | Runs bare-metal on any Cortex-M or on top of an RTOS | Event-driven state machines fit gait modes, fault handling and leg state logic; no blocking calls | Different programming model to learn | ●●○ as a layer |
| RTEMS | BSD-2, free | Yes (POSIX) | No Teensy port | Space-grade heritage, multicore support | Aimed at bigger processors; heavier setup | ●○○ |
| RT-Thread | Apache 2.0, free | Yes | No Teensy port | Rich components; strong Chinese MCU ecosystem | Thinner English documentation | ●○○ |
| µC/OS-III | Apache 2.0, free | Yes | Generic Cortex-M7 port | Mature, well-documented kernel with a textbook | Smaller community today | ●○○ |
| [SEGGER embOS](https://www.segger.com/pricelist-embos.html) | Free non-commercial; commercial $4,980 (object) or $7,480 (source) per core and compiler | Yes | Generic Cortex-M7 port | Excellent tooling (SystemView timing traces) | Closed source; paid for products | ●○○ |
| Mbed OS | Free, but end of life July 2026 | Yes | — | — | [Archived by Arm](https://en.wikipedia.org/wiki/Mbed); do not start new work on it | ✗ |
| VxWorks, INTEGRITY, SafeRTOS | Commercial, quote only | Yes | — | Certified for aviation, automotive, medical | Cost and paperwork; unnecessary for a hobby robot | ✗ |

**Features that matter for a robot dog**, whatever you pick:

- Priority-preemptive scheduling with a hardware timer driving the control loop, not a software tick.
- Static memory allocation, so nothing calls `malloc` inside a loop.
- Fast interrupt-to-task notification for CAN receive and IMU data-ready.
- DMA-capable SPI, CAN and ADC drivers.
- FPU context saving, so float math in several tasks stays correct.
- A watchdog and a fault handler that put the motors into a safe state.
- Timing traces (SEGGER SystemView, Percepio Tracealyzer, or a GPIO pin on a scope) to prove your jitter numbers.
- CMSIS-DSP for filters and FFTs on the Cortex-M7.

---

## 6. Central computer and real-time software

### 6.1 Central computer boards

**Pick:** Jetson Orin Nano Super ($399) for neural-network perception and any camera here, including ZED. On a tight budget, a Raspberry Pi 5 8 GB ($180) runs the control and estimation code with Ubuntu's real-time kernel, but expect to trim perception. The PYNQ-Z2 is not suited to be the main computer: two 650 MHz cores, 512 MB of RAM and USB 2.0 cannot run SLAM, a depth camera and a 1 kHz controller together.

| Board | Cost | CPU | RAM | Accelerator | Power | Robot-dog notes | Fit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NVIDIA Jetson Orin Nano Super dev kit | [$399 since July 2026](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html) (was $249) | 6-core Cortex-A78AE | 8 GB | 67 TOPS GPU with CUDA | [7–25 W](https://microcontrollerslab.com/?p=44315) | Runs every camera here, including ZED; PREEMPT_RT kernel available. [Orin Nano 2](https://www.rttnews.com/3684264/nvidia-unveils-jetson-orin-nano-2-for-edge-ai-robotics) (~2× inference) ships in the first half of 2027 | ●●● |
| Raspberry Pi 5 (8 GB) | [$180 as of Oct 1, 2026](https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50) (launched at $80); 16 GB $305 | 4× Cortex-A76, 2.4 GHz | 8 GB | None built in | — | Huge community; [Ubuntu's real-time kernel has a Pi variant](https://ubuntu.com/blog/enable-real-time-ubuntu); tight on CPU for SLAM, vision and control at once | ●●○ |
| [Radxa ROCK 5B+](https://dev.to/revenueclaw/orange-pi-5-max-vs-rock-5b-the-32gb-sbc-battle-in-2026-3ho0) | ~$251 (8 GB, mid-2026 listing) | RK3588, 8 cores | 8–32 GB | 6 TOPS NPU | — | About twice the CPU of a Pi 5; Linux support less polished | ●●○ |
| [LattePanda IOTA](https://www.dfrobot.com/product-2989.html) | $339 (8 GB), $459 (16 GB); both currently unavailable | Intel N150, 4 cores | 8–16 GB | Intel integrated GPU | 6–15 W | Palm-sized x86 with an RP2040 co-processor on board; every SDK installs as on a laptop; weak for neural networks | ●●○ |
| [LattePanda Mu](https://www.dfrobot.com/search-lattepanda-mu.html) | $359 (N100, 8 GB) to $599 (N305, 16 GB), plus a $39–89 carrier | Intel N100 (4 cores) or N305 (8 cores) | 8–16 GB | Integrated GPU | — | Compute module, so you can design your own carrier board into the body later | ●○○ (price) |
| LattePanda Mu Ultra | $599 (Core Ultra 5 226V) / $699 (Core Ultra 7 256V), 16 GB | Intel Core Ultra | 16 GB | Intel NPU and Arc GPU | — | Newest Mu; strong CPU and NPU in a module | ●●○ |
| [LattePanda Sigma](https://www.dfrobot.com/search-Lattepanda.html) | $709 (16 GB), $819 (32 GB) | Core i5-1340P, 12 cores / 16 threads | 16–32 GB | Iris Xe | [Up to 44 W](https://www.pakronics.com.au/products/lattepanda-sigma-x86-windows-linux-single-board-computer-server-df-dfr1091) | Fastest CPU in this size; drains a dog-sized battery quickly | ●○○ |
| [LattePanda 3 Delta 864](https://www.dfrobot.com/search-Lattepanda.html) | $369 (back order) | Celeron N5105, 4 cores | 8 GB | — | — | Older generation | ✗ |
| [AMD Kria KR260](https://www.amd.com/en/products/system-on-modules/kria/k26/kr260-robotics-starter-kit.html) | $349 | 4× Cortex-A53 + 2× Cortex-R5F real-time cores + FPGA | 4 GB | FPGA fabric | — | On-chip real-time cores and FPGA are appealing, but needs FPGA skills and the A53 cores are slow for perception | ●○○ |
| [TUL PYNQ-Z2](https://amd.com/en/corporate/university-program/aup-boards/pynq-z2.html) | $129 | [2× Cortex-A9, 650 MHz + Zynq-7020 FPGA](https://www.notebookcheck.net/TUL-PYNQ-Z2-An-Arduino-and-Raspberry-Pi-compatible-Xilinx-Zynq-C7Z020-based-PYNQ-development-board.426529.0.html) | 512 MB | FPGA fabric | — | Great for learning FPGA motor control or DSP; too weak and USB 2.0-limited as the main computer | ✗ as main computer, ●○○ as an FPGA side board |
| Jetson Orin NX 16 GB | [$999 module (1,000-unit price)](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html) plus a carrier board | 8-core Cortex-A78AE | 16 GB | CUDA GPU, faster than Orin Nano | — | Same software as Orin Nano with more headroom | ●●○ |
| Jetson AGX Orin 64 GB dev kit | $3,499 (was $1,999) | 12-core Cortex-A78AE | 64 GB | 275 TOPS | Up to 60 W | Overkill and heavy for a small dog | ●○○ |
| Jetson AGX Thor dev kit | $5,499 (was $3,499) | 14-core Arm | 128 GB | Blackwell GPU | [40–130 W](https://www.electronics-lab.com/get-nvidia-jetson-agx-thor-developer-kit-at-just-3499-with-2070-tflops-ai-performance-for-edge-ai-and-robotics/) | Built for humanoids; far beyond a hobby dog | ✗ |

You can develop all the central-computer code on a laptop running Ubuntu's real-time kernel, with the Teensy hub on USB, and move it to the robot's board later. Plain C++ and POSIX threads port unchanged between x86 and ARM.

### 6.2 Real-time operating system options

Computers do have an RTOS equivalent: Linux with PREEMPT_RT. It has been part of the [mainline kernel since 6.12](https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/) on x86, ARM64 and RISC-V, it is free, and you write plain C++ against POSIX threads.

**Pick:** Ubuntu 26.04 with its real-time kernel, plain C++20, and one or two isolated CPU cores for the control threads. Keep loops faster than 1 kHz on the Teensy boards.

| Option | Cost | Worst-case latency (typical) | C++ / tooling | Pros | Cons | Fit |
| --- | --- | --- | --- | --- | --- | --- |
| PREEMPT_RT Linux + plain C++ | Free; [Ubuntu 26.04 installs it with `apt install ubuntu-realtime`](https://ubuntu.com/real-time?format=md); [free Ubuntu Pro on up to 5 machines](https://www.phoronix.com/news/Ubuntu-24.04-LTS-Real-Time) for 22.04 and 24.04 | Tens of µs on tuned hardware | Any compiler, gdb, perf, all Linux drivers (RealSense, lidar SDKs, CUDA) | Normal Linux development; same code runs on a laptop | Must tune BIOS, CPU frequency and core isolation; some GPU drivers add latency | ●●● |
| Stock Linux + plain C++ (no RT kernel) | Free | Usually under 100 µs, but occasional multi-ms spikes | Same | Zero setup; fine for perception and planning | Not trustworthy for a 1 kHz balance loop | ●●○ if the MCUs close all fast loops |
| [Xenomai 4 (EVL)](https://v4.xenomai.org/overview/) dual kernel | Free (GPL / LGPL / MIT) | [7.7 µs max under full CPU, memory and GPU stress](https://forum.khadas.com/t/xenomai-4-realtime-kernel-for-edge2-ubuntu-24-04-development-test-release/24912) on an RK3588 board | C/C++ via libevl; real-time threads must use EVL calls only | Lowest latency possible on Linux hardware | Patched kernel per board; real-time code cannot use normal Linux calls | ●●○ |
| PREEMPT_RT on NVIDIA Jetson | Free | Tens of µs | JetPack + CUDA | GPU vision and real-time control on one board; [Seeed ships prebuilt RT kernel packages](https://wiki.seeedstudio.com/flash_preempt_rt_kernel_on_recomputer_jetson_jetpack_6_2_1/) | Kernel builds can be fiddly; users report boot issues on some carriers | ●●● if Jetson is the computer |
| [QNX SDP 8.0](https://blackberry.qnx.com/en/products/qnx-everywhere) | Free for non-commercial use; paid license for products | Low µs (microkernel RTOS) | POSIX C++, Momentics IDE | True RTOS on x86 and Raspberry Pi; great to learn | Closed source; few drivers for depth cameras, lidars or GPUs | ●○○ for this robot |
| [IntervalZero RTX64](https://embedded-world.de/en/exhibitors-products/i/intervalzero/rtx64) (Windows) | Commercial, quote only | Low µs | Visual Studio C/C++; dedicates 1–63 cores to real time | Keep Windows for the GUI side | Cost; Windows only; overkill here | ●○○ |
| [TenAsys INtime](https://tenasys.com/wp-content/uploads/2021/08/TenAsys-INtime-RTOS-datasheet-07022024.pdf) (Windows) | Commercial, quote only | Low µs | Visual Studio | Hard real time next to Windows | Cost; Windows only | ●○○ |
| VxWorks | Commercial, quote only | Low µs | Wind River Workbench | Aerospace-grade | Cost; tiny hobby community | ✗ |
| Bare metal or unikernel on a PC | Free | Lowest | Your own drivers | Total control | No drivers for USB 3 cameras, lidars or GPUs | ✗ |

### 6.3 The no-framework C++ toolkit

These building blocks replace an RTOS API on Linux:

- `SCHED_FIFO` priorities via `pthread_setschedparam`, and `pthread_setaffinity_np` to pin a thread to a core.
- Kernel boot options `isolcpus=`, `nohz_full=` and `rcu_nocbs=` to keep Linux housekeeping off your control cores.
- `mlockall` at startup so the control thread never page-faults.
- `clock_nanosleep` with `TIMER_ABSTIME` for a drift-free periodic loop.
- Lock-free single-producer, single-consumer ring buffers (`std::atomic`) between the control thread and perception threads.
- `cyclictest` to measure the latency you actually get.

A minimal 1 kHz control thread:

```cpp
#include <pthread.h>
#include <sched.h>
#include <sys/mman.h>
#include <time.h>

void control_loop() {
    mlockall(MCL_CURRENT | MCL_FUTURE);                  // no page faults later

    sched_param sp{};
    sp.sched_priority = 80;
    pthread_setschedparam(pthread_self(), SCHED_FIFO, &sp);

    cpu_set_t cpus;
    CPU_ZERO(&cpus);
    CPU_SET(3, &cpus);                                   // an isolated core
    pthread_setaffinity_np(pthread_self(), sizeof(cpus), &cpus);

    timespec next;
    clock_gettime(CLOCK_MONOTONIC, &next);
    for (;;) {
        next.tv_nsec += 1'000'000;                       // 1 ms period
        if (next.tv_nsec >= 1'000'000'000) {
            next.tv_nsec -= 1'000'000'000;
            ++next.tv_sec;
        }
        clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &next, nullptr);
        read_state();                                    // no malloc,
        run_controller();                                // no blocking I/O
        send_commands();
    }
}
```

### 6.4 Messaging between processes, without ROS

**Pick:** keep the 1 kHz control path inside one process using threads and lock-free buffers. Use iceoryx2 for zero-copy hand-off of camera and lidar data between processes, and LCM or plain UDP for telemetry to your laptop.

| Tool | License and cost | Transport | Pros | Cons | Fit |
| --- | --- | --- | --- | --- | --- |
| One process, threads + lock-free ring buffers | $0 | Shared memory inside one process | Lowest latency; nothing to install | One crash stops everything | ●●● for control |
| [iceoryx2](https://docs.rs/crate/iceoryx2/latest) | Apache 2.0 or MIT, $0 | Zero-copy shared memory between processes | Latency stays flat as messages grow; C and C++ bindings on a Rust core | Same machine only | ●●● for sensor data |
| [LCM](https://github.com/lcm-proj/lcm) | LGPL 2.1, $0 | UDP multicast | Used by MIT's open-source Mini Cheetah software; simple message definitions; logging and playback tools | Older project; copies every message | ●●○ |
| [Eclipse Zenoh](https://github.com/eclipse-zenoh/zenoh) | EPL 2.0 or Apache 2.0, $0 | Shared memory, UDP, TCP | One API from microcontrollers (zenoh-pico) to the laptop | Newer; bigger dependency | ●●○ |
| [eCAL](https://github.com/eclipse-ecal/ecal) | Apache 2.0, $0 | Shared memory + UDP | Built-in recorder and player | Large install | ●●○ |
| [ZeroMQ](https://github.com/zeromq/libzmq) | MPL 2.0, $0 | TCP, IPC sockets | Mature and simple for telemetry and remote commands | No zero-copy between processes; not for the 1 kHz path | ●●○ for telemetry |
| Plain UDP + your own packed structs | $0 | UDP | Full control; also how Ethernet lidars talk to you | You write versioning, logging and playback | ●●○ |

### 6.5 C++ libraries for your own algorithms

These are libraries you call, not frameworks that own your program.

| Library | Use | License and cost | Notes |
| --- | --- | --- | --- |
| [Eigen](https://gitlab.com/libeigen/eigen) | Linear algebra, fixed-size matrices | MPL 2.0, $0 | Header-only; runs on the Teensy too |
| [Pinocchio](https://github.com/stack-of-tasks/pinocchio) | Rigid-body kinematics and dynamics | BSD-2, $0 | Fast dynamics and derivatives for MPC and whole-body control |
| [OSQP](https://github.com/osqp/osqp) | Quadratic programs (MPC, whole-body control) | Apache 2.0, $0 | Sparse solver, embedded code generation |
| [qpOASES](https://github.com/coin-or/qpOASES) | Small dense quadratic programs | LGPL 2.1, $0 | Used by MIT Cheetah-Software for its convex MPC |
| [acados](https://github.com/acados/acados) | Fast nonlinear MPC | BSD-2, $0 | Generates C code for real-time loops |
| [CasADi](https://github.com/casadi/casadi) | Symbolic modeling and code generation | LGPL 3.0, $0 | Write the model once, generate C |
| [GTSAM](https://github.com/borglab/gtsam) | Factor-graph state estimation | BSD, $0 | Leg-inertial and visual-inertial odometry |
| [KISS-ICP](https://github.com/PRBonn/kiss-icp) | Lidar odometry | MIT, $0 | C++ core usable without ROS; most lidar-inertial SLAM packages (FAST-LIO and others) are ROS-based |
| [OpenCV](https://github.com/opencv/opencv) | Image processing | Apache 2.0, $0 | Works directly with RealSense and Orbbec frames |
| [Open3D](https://github.com/isl-org/Open3D) | Point clouds and meshes | MIT, $0 | Filtering, registration, visualization |
| [MuJoCo](https://pypi.org/project/mujoco/) | Physics simulation | Apache 2.0, $0 | C API; test gaits before risking hardware |
| [Cheetah-Software](https://github.com/mit-biomimetics/Cheetah-Software) | Reference quadruped controller | MIT, $0 | MIT Mini Cheetah's C++ code: convex MPC, whole-body control, LCM, real-time Linux. Read it for structure. |

---

## 7. Perception sensors

### 7.1 Depth cameras

**Pick:** the RealSense D435i is a safe choice, with the biggest community and an open-source C++ SDK. The Orbbec Gemini 335 is the better value: cheaper, longer range, and built for indoor and outdoor use. Both have an IMU and global-shutter depth sensors, which matter on a robot that shakes as it walks.

| Camera | Cost | Depth method | Range | Depth resolution | IMU | Interface and C++ SDK | Robot-dog notes | Fit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Orbbec Gemini 335](https://www.switch-science.com/collections/%E5%85%A8%E5%95%86%E5%93%81/products/9994) | $264 list; [$304 incl. US tariffs](https://www.robotshop.com/products/orbbec-gemini-335-camera) | Active + passive stereo | 0.1–20 m | 1280×800 @ 30 fps | Yes | USB 3, Orbbec SDK | 97 g; dust-rated; works in sunlight | ●●● |
| [RealSense D435i](https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174) | $351.11 (in stock); resellers up to [$550](https://www.roboticscenter.ai/ar/store/product/intel-realsense-d435i) | Active IR stereo | ~0.2–10 m, best under 3 m | 848×480 @ 90 fps, 1280×720 @ 30 fps | Yes | USB 3, librealsense (open source) | Most examples and drivers; RealSense became [independent of Intel in July 2025](https://vision-systems.com/embedded/article/55303384/intel-completes-realsense-spinoff) | ●●● |
| [Orbbec Gemini 335L](https://www.switch-science.com/collections/%E5%A3%B2%E4%B8%8A%E3%83%A9%E3%83%B3%E3%82%AD%E3%83%B3%E3%82%B0/products/9995) | $359 list | Active + passive stereo, 95 mm baseline | Longer than the 335 | 1280×800 @ 30 fps | Yes | USB 3, Orbbec SDK | IP65; global-shutter color too; better at 2–6 m | ●●○ |
| Luxonis OAK-D Pro W | [$449](https://streakwave.focuspointsap.com/luxonis-oak-d-pro-w-12mp-imx378-wide-fixed-2xov9282-ir) | Active stereo + IR night light | Medium | 1280×800 | Yes | USB 3, DepthAI (C++ and Python) | Runs neural networks on the camera, so a smaller computer can cope; very wide view | ●●○ |
| [Stereolabs ZED 2i](https://www.stereolabs.com/en-pe/store/collections/cameras) | $499 | Passive stereo + neural depth | Up to 20 m | Up to 2208×1242 | Yes, plus magnetometer and barometer | USB 3, ZED SDK needs an NVIDIA GPU | IP66; excellent outdoors; Jetson only | ●●○ with Jetson |
| [Stereolabs ZED Mini](https://www.stereolabs.com/en-pe/store/collections/cameras) | $399 | Passive stereo | [0.1–15 m](https://www.roboticscenter.ai/de/blog/best-depth-cameras-robotics) | 2208×1242 @ 15 fps | Yes | USB-C, NVIDIA GPU required | 63 g, the lightest ZED | ●●○ with Jetson |
| Stereolabs ZED X Mini | [from $549](https://www.generation-nt.com/communiques-presse/stereolabs-eur-rugged-zed-x-is-the-first-3d-robot-camera-optimized-for-2031528) + capture card | Global-shutter stereo | 0.08–12.5 m | 1920×1200 | Yes | GMSL2, Jetson only | Most vibration-proof; extra cabling and cost | ●○○ |
| Luxonis OAK-D Lite | [$149.95 list](https://www.sparkfun.com/sensors/imaging.html?p=2) (discontinued at SparkFun) | Passive stereo + on-camera AI | Short to medium | 640×480 | Varies | USB-C, DepthAI | Cheapest stereo; struggles on blank walls and floors | ●○○ |
| [Orbbec Femto Bolt](https://store.orbbec.com/products/Femto-Bolt) | $418 | Time of flight | 0.25–5.5 m | 1024×1024 @ 15 fps | Yes | USB-C, Orbbec SDK | 335 g and indoor only | ✗ |
| [Arducam ToF](https://www.arducam.com/blog/?p=88487) | $49.99 | Time of flight | 2 m or 4 m modes | 240×180 @ 30 fps | No | MIPI CSI (Raspberry Pi, Jetson) | Cheap close-range foothold or obstacle sensor | ●○○ as a second sensor |

Also in the RealSense family: the D457 (GMSL2, IP65, [$499 list](https://www.switch-science.com/collections/intel/products/8712)) and the D405 for 7–50 cm close range.

### 7.2 Lidars

**Pick:** a 3D lidar with a built-in IMU. A walking dog pitches and rolls with every step, so a 2D lidar's single scan plane keeps tilting into the floor or the sky and its maps smear. The Unitree L2 at $419 is the best value; the Livox Mid-360 at $979 is the common choice on legged robots, with more range and points.

| Lidar | Cost | Type | Field of view | Range | Points / s | Built-in IMU | Robot-dog notes | Fit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Unitree 4D LiDAR L2](https://unitree.com/L2/) | $419; [$477.80 incl. US tariffs](https://www.robotshop.com/products/unitree-4d-lidar-l2) | 3D, hemispherical | 360° × 96° | 30 m at 90% reflectivity, 15 m at 10% | 64,000 effective (128,000 sampled) | Yes | 230 g, 10 W; 0.05 m blind zone; Ethernet (UDP) and TTL UART, so a Teensy can read it too | ●●● |
| [Livox Mid-360](https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/) | $979 list | 3D, hybrid solid-state | 360° × 59° | [40 m at 10%, 70 m at 80%](https://www.livoxtech.com/jp/mid-360) | 200,000 | Yes | ~265 g; 0.1 m minimum range; Ethernet; 9–27 V supply | ●●● |
| [Livox Mid-360L](https://openelab.io/fr/products/livox-mid-360l-3d-lidar) | Not published by Livox; €739 at one reseller | 3D, hybrid solid-state | 360° × 44° | 45 m at 10% | 100,000 | Not listed | Cheaper Mid-360 with half the points and less upward view | ●●○ |
| [Hesai JT16](https://www.hesaitech.com/product/jt16/) | [~$745](https://aifitlab.com/products/hesai-jt16-lidar) | 3D, 16-channel spinning | 360° × 40° | 0.15–100 m | Not listed | Not listed | Very small; shipped in high volume on robot lawn mowers | ●●○ |
| [RoboSense Airy](https://aifitlab.com/collections/robot-lidar/products/robosense-airy-lidar) | $1,099 | 3D, 96 beams, hemispherical | 360° × 90° | 30 m at 10% | Not listed | Not listed | IP67, ±1 cm accuracy; lists quadruped robots as a target use | ●●○ |
| [RoboSense Airy Lite](https://www.roboticscenter.ai/store/product/robosense-airy-lite) | $779 (backorder) | 3D, compact | 360° × 45° | 30 m at 10% | Not listed | Not listed | IP67; 235 g | ●○○ |
| Ouster OS0-32 / OS0-128 | Quote only; used units [~$2,200](https://www.ebay.com/itm/376113952535) to [~$6,000](https://www.ebay.de/itm/376027752274) | 3D, digital spinning | 360° × 90° | Short range | High | Yes | Research-grade; heavy and power-hungry for a small dog | ✗ |
| [Slamtec RPLIDAR C1](https://category.yahboom.net/products/rplidar_slamtec) | $99 | 2D | 360° | 12 m | Not listed | No | Cheapest 2D option; good for a flat-floor test cart | ●○○ |
| [Slamtec RPLIDAR A1M8](https://openelab.com/collections/brands-slamtec) | ~$116 | 2D, triangulation | 360° | 12 m | 8,000 | No | Older design | ●○○ |
| [LDROBOT LD19 / STL-19P](https://core-electronics.com.au/dtof-ld19-laser-lidar-sensor-kit-12m.html.plain.md) | A$209.95 (~US$135) | 2D, time of flight | 360° | 12 m | 4,500 | No | Plain 230,400-baud UART: a Teensy can read it directly | ●○○ |
| [Slamtec RPLIDAR S2](https://openelab.com/collections/brands-slamtec) | ~$584 | 2D, time of flight | 360° | 30 m | 32,000 | No | Long-range 2D; still has the tilt problem | ●○○ |
| [Slamtec RPLIDAR S3](https://openelab.com/collections/brands-slamtec) | ~$770 | 2D, time of flight | 360° | 40 m | 32,000 | No | IP65 outdoor 2D | ●○○ |

**Mounting tips:**

- Put the depth camera low on the nose, tilted down about 30°, so it sees the ground 0.3–2 m ahead for foot placement.
- Put the 3D lidar on top of the body, toward the front, with nothing above its window.
- Check the computer first: ZED cameras need an NVIDIA GPU, and the PYNQ-Z2 has only USB 2.0, which starves every USB 3 depth camera here.
- Timestamp every camera frame, point cloud and IMU sample against one clock, and feed the sensor IMUs and the body IMU into the same estimator.

---

## 8. Builds and budget

| Part | Budget (desktop-size dog) | Recommended | Premium |
| --- | --- | --- | --- |
| Actuators (×12) | Feetech STS3215 — $590.64 | SteadyWin GIM8108-8 + driver — ~$2,567.88 | Unitree GO-M8010-6 — $4,428.00 |
| Leg + hub MCUs (×5) | Teensy 4.1 — $157.50 | Teensy 4.1 — $157.50 | Teensy 4.1 — $157.50 |
| Body IMU | Adafruit BNO085 — $29.50 | TDK ICM-42688-P breakout — $88.00 | Xsens MTi-3 dev kit — ≈$540 |
| Central computer | Raspberry Pi 5 8 GB — $180.00 | Jetson Orin Nano Super — $399.00 | Jetson Orin Nano Super — $399.00 |
| Depth camera | Orbbec Gemini 335 — $264.00 | RealSense D435i — $351.11 | Stereolabs ZED 2i — $499.00 |
| Lidar | None at first — $0 | Unitree L2 — $419.00 | Livox Mid-360 — $979.00 |
| Software | $0 | $0 | $0 |
| **Total** | **$1,221.64** | **$3,982.49** | **≈$7,002.50** |

Not included: battery, frame, feet and foot-contact sensors, CAN or RS-485 transceivers ($3–10 each), connectors and wiring. The premium IMU is converted from £407.55 at about $1.33 per pound.

All software in this plan is free: Teensyduino or NuttX on the microcontrollers; PREEMPT_RT Linux, GCC or Clang, the sensor SDKs and the libraries in section 6.5 on the computer.

---

## 9. Sources

Prices and specs are linked beside each row above. Main references:

- **Actuators and drivers:** [Unitree GO-M8010-6](https://shop.unitree.com/products/go1-motor) · [GO-M8010-6 specs](https://servodatabase.com/servo/unitree/go-m8010-6) · [CubeMars robot-dog motors](https://www.cubemars.com/categorys/robot-dog-motor) · [SteadyWin GIM8108-8](https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics) · [moteus r4.11](https://m.reach.dog/shop/mjbots-robotic-systems/products/moteus-r4-11) · [ODrive S1](https://shop.odriverobotics.com/products/odrive-s1)
- **Microcontrollers and IMUs:** [PJRC Teensy 4.1 specs](https://www.pjrc.com/store/teensy41.html) · [ST Nucleo-H753ZI](https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html) · [NXP i.MX RT1170 EVK](https://www.nxp.jp/MIMXRT1170-EVK) · [Adafruit BNO085](https://www.adafruit.com/products/4754) · [Xsens MTi-3 kit](https://uk.rs-online.com/web/p/sensor-development-tools/2614472)
- **RTOS:** [NuttX Teensy-4.x board docs](https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html) · [freertos-teensy port](https://www.github.com/tsandmann/freertos-teensy) · [Zephyr Teensy 4 board](https://docs.zephyrproject.org/3.7.0/boards/pjrc/teensy4/doc/index.html) · [Eclipse ThreadX FAQ](https://threadx.io/faq/) · [SEGGER embOS price list](https://www.segger.com/pricelist-embos.html) · [Mbed end of life](https://en.wikipedia.org/wiki/Mbed) · [Hubble: Zephyr vs FreeRTOS 2026](https://hubble.com/community/comparisons/zephyr-vs-freertos-for-iot-in-2026-memory-footprint-ecosystem-and-devex-compared/)
- **Real-time computing:** [PREEMPT_RT in mainline Linux 6.12](https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/) · [Real-time Ubuntu](https://ubuntu.com/real-time?format=md) · [Xenomai 4 overview](https://v4.xenomai.org/overview/) · [EVL latency test on RK3588](https://forum.khadas.com/t/xenomai-4-realtime-kernel-for-edge2-ubuntu-24-04-development-test-release/24912) · [PREEMPT_RT on Jetson](https://wiki.seeedstudio.com/flash_preempt_rt_kernel_on_recomputer_jetson_jetpack_6_2_1/) · [QNX Everywhere](https://blackberry.qnx.com/en/products/qnx-everywhere)
- **Central computers:** [Jetson price increases, July 2026](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html) · [Jetson Orin Nano 2 announcement](https://www.rttnews.com/3684264/nvidia-unveils-jetson-orin-nano-2-for-edge-ai-robotics) · [Raspberry Pi 5 prices, Oct 2026](https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50) · [DFRobot LattePanda prices](https://www.dfrobot.com/search-Lattepanda.html) · [AMD Kria KR260](https://www.amd.com/en/products/system-on-modules/kria/k26/kr260-robotics-starter-kit.html) · [AMD PYNQ-Z2](https://amd.com/en/corporate/university-program/aup-boards/pynq-z2.html)
- **Depth cameras:** [RealSense D435i at CDW-G](https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174) · [Stereolabs store](https://www.stereolabs.com/en-pe/store/collections/cameras) · [Orbbec Femto Bolt](https://store.orbbec.com/products/Femto-Bolt) · [RealSense spin-off](https://vision-systems.com/embedded/article/55303384/intel-completes-realsense-spinoff)
- **Lidars:** [Unitree L2 specs](https://unitree.com/L2/) · [Livox Mid-360 and Mid-360L](https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/) · [Hesai JT16](https://www.hesaitech.com/product/jt16/) · [Slamtec price list](https://openelab.com/collections/brands-slamtec)
- **Software:** [iceoryx2](https://docs.rs/crate/iceoryx2/latest) · [MuJoCo license](https://pypi.org/project/mujoco/) · [MIT Cheetah-Software](https://github.com/mit-biomimetics/Cheetah-Software)
