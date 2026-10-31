# Trade Study: Hardware and Software for a Quadruped Robot

This study evaluates actuators, microcontrollers, real-time software, communication and timing, the central computer, perception sensors and the development environment for a quadruped robot whose software is written in plain C++ without ROS.

**As of:** October 31, 2026
**Prices:** USD, list or typical US retail, excluding shipping and sales tax. Memory shortages raised many board prices sharply in 2026; for example, LattePanda boards more than doubled and the Raspberry Pi 5 8 GB rose from $80 at launch to $180, so prices should be confirmed before purchase. Prices quoted in other currencies are converted at €1 = $1.117 [1], £1 = $1.34 [2] and A$1 = $0.7029 [3], with the original amount in parentheses.
**Ratings:** ●●● strong · ●●○ adequate · ●○○ weak · ✗ not recommended, judged for this quadruped application as defined in section 2.

## Contents

1. [Summary](#1-summary)
2. [Evaluation method](#2-evaluation-method)
3. [System architecture](#3-system-architecture)
4. [Timing requirements](#4-timing-requirements)
5. [Actuators and motor drivers](#5-actuators-and-motor-drivers)
    - [5.1 Integrated actuators](#51-integrated-actuators)
    - [5.2 Standalone drivers (for custom motor and gearbox designs)](#52-standalone-drivers-for-custom-motor-and-gearbox-designs)
6. [Microcontrollers and RTOS](#6-microcontrollers-and-rtos)
    - [6.1 Microcontroller boards](#61-microcontroller-boards)
    - [6.2 Body IMU](#62-body-imu)
    - [6.3 RTOS for the microcontrollers](#63-rtos-for-the-microcontrollers)
7. [Central computer and real-time software](#7-central-computer-and-real-time-software)
    - [7.1 Central computer boards](#71-central-computer-boards)
    - [7.2 Real-time operating system options](#72-real-time-operating-system-options)
    - [7.3 Framework-free C++ building blocks](#73-framework-free-c-building-blocks)
    - [7.4 Messaging between processes, without ROS](#74-messaging-between-processes-without-ros)
    - [7.5 C++ libraries for custom algorithms](#75-c-libraries-for-custom-algorithms)
    - [7.6 Performance add-ons and portability](#76-performance-add-ons-and-portability)
8. [Communication and time sync](#8-communication-and-time-sync)
    - [8.1 What each board computes](#81-what-each-board-computes)
    - [8.2 Packets](#82-packets)
    - [8.3 Link options](#83-link-options)
    - [8.4 Advantages and disadvantages of each link](#84-advantages-and-disadvantages-of-each-link)
    - [8.5 Latency budget](#85-latency-budget)
    - [8.6 Time synchronization](#86-time-synchronization)
    - [8.7 Timing hardware in the microcontrollers](#87-timing-hardware-in-the-microcontrollers)
    - [8.8 Required timing resolution](#88-required-timing-resolution)
    - [8.9 Keeping ML and DSP off the control path](#89-keeping-ml-and-dsp-off-the-control-path)
9. [Perception sensors](#9-perception-sensors)
    - [9.1 Depth cameras](#91-depth-cameras)
    - [9.2 Lidar operating principles and types](#92-lidar-operating-principles-and-types)
    - [9.3 Lidar requirements for localization and mapping](#93-lidar-requirements-for-localization-and-mapping)
    - [9.4 Lidar products](#94-lidar-products)
    - [9.5 Lidar data rates and resolution](#95-lidar-data-rates-and-resolution)
    - [9.6 Lidar localization and mapping software](#96-lidar-localization-and-mapping-software)
10. [Development environment and toolchain](#10-development-environment-and-toolchain)
    - [10.1 Purpose of this section](#101-purpose-of-this-section)
    - [10.2 Selected toolchain](#102-selected-toolchain)
    - [10.3 VS Code environment](#103-vs-code-environment)
    - [10.4 Alternatives considered: C++ language standards](#104-alternatives-considered-c-language-standards)
    - [10.5 Alternatives considered: build back ends](#105-alternatives-considered-build-back-ends)
    - [10.6 Alternatives considered: CMake and the tools that could replace it](#106-alternatives-considered-cmake-and-the-tools-that-could-replace-it)
    - [10.7 Alternatives considered: building and flashing the firmware](#107-alternatives-considered-building-and-flashing-the-firmware)
    - [10.8 Alternatives considered: tools that plug into CMake](#108-alternatives-considered-tools-that-plug-into-cmake)
    - [10.9 Alternatives considered: bare-metal firmware build files](#109-alternatives-considered-bare-metal-firmware-build-files)
11. [Hardware builds and budget](#11-hardware-builds-and-budget)
12. [Sources](#12-sources)
    - [12.1 Prices and exchange rates](#121-prices-and-exchange-rates)
    - [12.2 Actuators and motor drivers](#122-actuators-and-motor-drivers)
    - [12.3 Microcontrollers and IMUs](#123-microcontrollers-and-imus)
    - [12.4 Microcontroller RTOS](#124-microcontroller-rtos)
    - [12.5 Central computers](#125-central-computers)
    - [12.6 Real-time software and libraries](#126-real-time-software-and-libraries)
    - [12.7 Communication links](#127-communication-links)
    - [12.8 Time synchronization](#128-time-synchronization)
    - [12.9 Depth cameras](#129-depth-cameras)
    - [12.10 Lidars](#1210-lidars)
    - [12.11 Development environment and toolchain](#1211-development-environment-and-toolchain)

---

## 1. Summary

The proposed architecture uses one Teensy 4.1 microcontroller per leg plus a fifth as a hub, a central computer running real-time Linux with plain C++, a depth camera on the nose and a 3D lidar on the back. All five Teensy boards communicate with the computer over 100 Mbit/s Ethernet (UDP) through a small switch, and the hub distributes a 1 kHz pulse on a dedicated sync wire so that every leg samples at the same instant. The fastest loops run in the motor drivers and microcontrollers; balance, gait and perception run on the computer. The leg and hub firmware runs on the Zephyr real-time operating system and is written in C++23, and the computer code is written in C++20. All code is built with CMake and Ninja from a single repository in Visual Studio Code (VS Code), on Linux with the GCC compiler or on Windows with the Microsoft Visual C++ compiler (MSVC).

Table I lists the recommended component for each layer of the robot, its cost and its runner-up, which is the option to adopt if the primary choice becomes unavailable or too expensive. Each choice results from the comparisons in sections 4–10, where every option is rated on performance, timing determinism, software support and cost.

**TABLE I: Recommended components, costs and runners-up**

| Layer | Recommended | Cost | Runner-up |
| --- | --- | --- | --- |
| Actuators (×12) | SteadyWin GIM8108-8 with CAN driver | ~$214 each, ~$2,568 for 12 | Unitree GO-M8010-6 ($369 each) |
| Leg and hub MCUs (×5) | Teensy 4.1 | $31.50 each, $157.50 for 5 | STM32 Nucleo-H753ZI ($27.59; Ethernet and an on-board debugger) |
| MCU software | Zephyr RTOS 4.5, firmware in C++23 | $0 | FreeRTOS |
| Link to the computer | 100 Mbit Ethernet with UDP through an 8-port gigabit switch | $44.49 (5 jack kits $19.50 + switch $24.99) | Full-duplex RS-485 through the hub (~$25–50 in parts) |
| Time sync | 1 kHz sync wire from the hub to each leg | ~$0 | PTP (IEEE 1588) over the same Ethernet |
| Body IMU | TDK ICM-42688-P on SPI | $88 breakout | Bosch BMI088 ($51) |
| Central computer | NVIDIA Jetson Orin Nano Super | $399 | Raspberry Pi 5 8 GB ($180) |
| Computer software | Ubuntu with PREEMPT_RT, plain C++20 | $0 | Xenomai 4 |
| Depth camera | RealSense D435i | $351 | Orbbec Gemini 335 ($264) |
| Lidar | Unitree L2 (3D, built-in IMU) | $419 | Livox Mid-360 ($979) |
| Development environment | VS Code with CMake Tools and clangd, on Linux or Windows | $0 | CLion with the same CMake presets |
| Build system and compilers | CMake presets with Ninja; GCC on Linux and MSVC on Windows for the computer, Zephyr SDK for the firmware | $0 (MSVC under Visual Studio Community terms) | Meson |
| Language standard | C++23 for the firmware; C++20 for the computer and shared code | $0 | C++20 for both |

Hardware totals (Table XXXIII): **$1,266.13** budget, **$4,026.98** recommended, **≈$7,053.11** premium.

---

## 2. Evaluation method

This study evaluates each candidate against five criteria, chosen for a research quadruped built by a small team with custom C++ software and no robotics framework:

1. **Performance:** the measurable capability that matters for the component's role, such as peak torque, core speed, link latency, sensing range or point rate.
2. **Timing determinism:** whether the component meets its rate and jitter budget from Table II, including bus load and worst-case latency.
3. **Integration and software support:** the availability of C++ interfaces, drivers, documentation and an active community, and compatibility with plain C++, PREEMPT_RT Linux and CMake without ROS, and the ability to build in VS Code on both Linux and Windows.
4. **Cost:** the unit price in USD and the total for the quantity required, such as 12 actuators or 5 microcontrollers.
5. **Availability and risk:** stock status, supplier continuity, license terms and technical maturity.

The criteria are weighed qualitatively for each component class, and the background paragraph of each subsection states which criteria dominate; for example, back-drivability and torque per dollar dominate for actuators, and worst-case latency dominates for links. Each candidate then receives one overall rating:

- **●●● strong:** meets every requirement with margin; a recommended or equally suitable option.
- **●●○ adequate:** meets the requirements with a limitation that is acceptable in some configurations.
- **●○○ weak:** usable only with significant compromises or in a secondary role.
- **✗ not recommended:** fails at least one requirement for this robot.

A rating with a qualifier, such as "●●○ with Jetson", applies only under the stated condition. Prices are list or typical US retail prices checked on October 29–31, 2026, excluding shipping and tax, and amounts in other currencies are converted at the rates given in the Prices note above. Specifications come from manufacturer data sheets and retailer listings, cited by number in square brackets. Software latency figures are engineering estimates and are labeled as such; wire times and bus loads are calculated.

---

## 3. System architecture

A legged robot is controlled by a hierarchy of feedback loops. Fast inner loops regulate motor current and joint position from local measurements, while slower outer loops plan body motion from the state of the whole robot and from perception. Placing each loop on the processor closest to its sensors and actuators keeps the fast loops short and deterministic, and lets the slow loops use a more powerful but less predictable computer. Fig. 1 shows this hierarchy for the proposed design, with the update rate of each layer and the link that connects it to the next.

```mermaid
flowchart TB
    CAM["Depth camera<br/>30–90 Hz frames · USB 3"]
    LID["3D lidar<br/>10–20 Hz scans · Ethernet"]
    PC["Central computer<br/>Real-time Linux + C++<br/>Estimator + balance<br/>0.5–1 kHz<br/>Gait 30–200 Hz<br/>SLAM + planning 1–20 Hz"]
    SW["Gigabit Ethernet switch<br/>8 ports"]
    HUB["Hub MCU · Teensy 4.1<br/>IMU 1–4 kHz<br/>Battery · e-stop<br/>Sync pulse 1 kHz"]
    L1["Leg 1 MCU · Teensy 4.1<br/>Joint control 1–2 kHz"]
    L2["Leg 2 MCU · Teensy 4.1<br/>Joint control 1–2 kHz"]
    L3["Leg 3 MCU · Teensy 4.1<br/>Joint control 1–2 kHz"]
    L4["Leg 4 MCU · Teensy 4.1<br/>Joint control 1–2 kHz"]
    A1["3 actuators<br/>Current loop 10–40 kHz"]
    A2["3 actuators<br/>Current loop 10–40 kHz"]
    A3["3 actuators<br/>Current loop 10–40 kHz"]
    A4["3 actuators<br/>Current loop 10–40 kHz"]
    CAM -->|USB 3| PC
    LID -->|UDP| SW
    PC <-->|"1 Gbit"| SW
    SW <-->|"UDP · 1 kHz"| HUB
    SW <-->|"UDP · 1 kHz"| L1
    SW <-->|"UDP · 1 kHz"| L2
    SW <-->|"UDP · 1 kHz"| L3
    SW <-->|"UDP · 1 kHz"| L4
    HUB -.->|sync wire| L1
    HUB -.-> L2
    HUB -.-> L3
    HUB -.-> L4
    L1 <-->|"CAN, RS-485 or UART"| A1
    L2 <-->|"CAN, RS-485 or UART"| A2
    L3 <-->|"CAN, RS-485 or UART"| A3
    L4 <-->|"CAN, RS-485 or UART"| A4
```

**Fig. 1:** System architecture of the proposed quadruped. Solid arrows are data links labeled with their bus and rate; dotted arrows are the 1 kHz sync wire.

Each layer closes its own loop at the rate shown, so a slower layer never delays a faster one below it.

- **Actuators** contain their own field-oriented-control (FOC) driver, which closes the current loop.
- **Leg MCUs** run joint impedance control, read foot contact, and exchange one small UDP packet with the computer every millisecond. The actuator bus depends on the actuator selected; the Teensy 4.1 provides 3 CAN ports (one CAN-FD) and 8 UARTs, so it supports any of them.
- **The hub** reads the IMU, battery and e-stop, and drives the 1 kHz sync wire that defines when every leg samples. It serves as the dedicated communication and timing node.
- **The switch** connects the five Teensy boards, the lidar and the computer. Section 8 compares this topology with RS-485, CAN, USB and EtherCAT.
- **The central computer** runs state estimation, balance and gait, plus perception and planning.

---

## 4. Timing requirements

A control loop is a periodic computation that reads sensors, computes a command and applies it, repeated at a fixed rate. Two timing properties determine where each loop can run: its rate, the number of iterations per second, and its jitter, the variation in the instant at which each iteration starts or completes. Jitter acts as a random time delay inside the loop and degrades stability, so faster and stiffer loops tolerate less of it; a common rule of thumb keeps jitter below about 5% of the period. The tighter the jitter budget, the closer to the hardware a loop must run. Budgets below about 10 µs require a timer interrupt or a motor driver; 10–100 µs suits an RTOS task or a tuned real-time Linux thread; millisecond budgets are met by ordinary Linux threads. Table II lists each function of the robot with its typical rate, its jitter budget and the processor assigned to it.

**TABLE II: Timing requirements by function**

| Function | Typical rate | Jitter budget | Runs on |
| --- | --- | --- | --- |
| Motor current loop (FOC) | 10–40 kHz | < 1 µs | Actuator driver |
| Motor velocity / position loop | 1–10 kHz | < 10 µs | Actuator driver or leg MCU interrupt |
| Encoder and foot-force sampling (ADC) | 1–10 kHz | < 10 µs | Leg MCU, timer-triggered DMA |
| Sync pulse | 1 kHz | < 100 ns | Hub timer output → leg timer input capture |
| Joint impedance control | 1–2 kHz | < 50 µs | Leg MCU, highest-priority task |
| Actuator bus exchange | 1 kHz | < 50 µs | Leg MCU ↔ its 3 actuators |
| Leg ↔ computer packets | 1 kHz | < 50 µs | Ethernet UDP (section 8) |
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

**DSP workloads** handled by the same processors:

- Audio (voice commands, sound localization): 16–48 kHz sampling in 1–10 ms blocks over I2S with DMA. Zephyr provides an I2S driver for the Teensy (section 6.3); PJRC's mature Teensy audio library is available only with the Teensyduino core.
- Vibration and contact detection: FFTs or filters on IMU or motor current at 1–4 kHz.
- Encoder filtering and velocity estimation: per sample, inside the control interrupt.
- On the Cortex-M7, CMSIS-DSP with single-precision `float` keeps the computation on the hardware FPU.

**Bus budget check:** 3 joints × 2 frames (command + feedback) × 1 kHz = 6,000 frames/s per leg. An eight-byte classic CAN frame is 111–135 bits long depending on stuff bits, so a 1 Mbit/s bus carries about 7,400–9,000 of them per second and would run at about 67–81% load. CAN-FD, with a faster data phase and 64-byte frames, leaves comfortable headroom. With classic-CAN actuators, each leg should be split across two of the Teensy's three CAN ports, or joint commands reduced to 500 Hz.

---

## 5. Actuators and motor drivers

Actuators are selected first because they determine the robot's size and usually dominate its cost. Because every controller in this project is custom, the actuator must include a built-in FOC driver that accepts torque, position and gain commands and reports position, velocity and torque. Hobby PWM servos provide no feedback and cannot perform torque control.

### 5.1 Integrated actuators

An integrated actuator, often called a quasi-direct-drive actuator in legged robotics, combines a brushless motor, a low-ratio planetary gearbox, a position encoder and a motor driver in one housing. The driver runs field-oriented control (FOC), a method that regulates the motor's phase currents, and therefore its torque, tens of thousands of times per second. A low gear ratio keeps the joint back-drivable: external forces can turn the motor, so the leg absorbs ground impacts compliantly and the controller can estimate contact forces from motor current. Higher ratios increase torque density but make the joint stiff and vulnerable to impact loads. The options in Table III differ in peak torque, mass, gear ratio, bus type and price, and the ratings weigh torque per dollar against back-drivability for a small-to-medium quadruped.

The recommended actuator is the SteadyWin GIM8108-8 with its CAN driver, at about $214 per unit. At about $9.70 per newton-metre of peak torque, it is the least expensive back-drivable actuator evaluated (only the 36:1 AK45-36 and the feedback-less DS3225 hobby servo cost less per N·m), and its low 8:1 gear ratio keeps the legs back-drivable and tolerant of impacts. Seller listings disagree on driver-variant pricing (from $85 motor-only), so pricing should be confirmed before ordering. The Unitree GO-M8010-6 is the proven higher-cost alternative.

**TABLE III: Integrated actuators**

| Actuator | Cost each | Cost for 12 | Peak torque | Mass | Bus | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SteadyWin GIM8108-8 [4] + GDS68 driver | ~$214; from $85 motor-only [5] | ~$2,568 | 22 N·m stall, 7.5 N·m rated | 396 g with driver | CAN | Lowest cost per N·m of the back-drivable actuators (about $9.70); low 8:1 planetary ratio; 48 V supply; RS-485 on other driver variants | Driver-variant pricing differs between sellers; rated torque is about one third of the stall figure | ●●● |
| Unitree GO-M8010-6 [6] | $369 (backordered) | $4,428 | 23.7 N·m [7] | ~530 g | RS-485, 4 Mbps | Proven in Unitree's own quadrupeds; absolute encoder and temperature sensor; 6.33:1 ratio keeps the joint back-drivable | About 1.7× the cost of the GIM8108-8; backordered; lower supply voltage (12–30 V) than the 48 V options | ●●● |
| CubeMars AK70-10 [8] | $398.90–498.90 | $4,787–5,987 | 24.8 N·m | 621 g | CAN | Highest peak torque evaluated; integrated driver; MIT mode for impedance control | Heaviest CubeMars option; about twice the cost of the GIM8108-8 | ●●○ |
| CubeMars AK80-9 V3.0 [8] | $479.90–579.90 | $5,759–6,959 | 22 N·m | 490 g | CAN | Lighter than the AK70-10 at similar torque; MIT mode | Most expensive CubeMars option | ●●○ |
| CubeMars AK60-6 V3.0 [8] | $229.90–298.90 | $2,759–3,587 | 9 N·m | 380 g | CAN | Light; moderate cost; MIT mode | 9 N·m peak suits only a lighter robot | ●●○ |
| CubeMars AK45-36 [8] | $149.90–185.90 | $1,799–2,231 | 24 N·m | 340 g | CAN | Lowest cost per N·m of all actuators evaluated (about $6.25); light | 36:1 gearing is hard to back-drive, so it absorbs impacts poorly and limits force estimation from motor current | ●○○ |
| MyActuator RMD-X8 V3, 6:1 [9] | $425 | $5,100 | 6 N·m rated, ~3× overload | 660 g | CAN, 1 Mbps | Low 6:1 ratio; 48 V supply; ~3× overload capacity | Low rated torque; heaviest unit evaluated; about twice the cost of the GIM8108-8 | ●●○ |
| Feetech STS3215 [10] | $49.22 incl. US tariffs (out of stock) | $590.64 | 30 kg·cm (2.9 N·m) at 12 V | — | Half-duplex serial, up to 1 Mbps | Lowest cost of the options with feedback; reports position, speed, load and temperature | 2.9 N·m limits it to desktop-scale robots; currently out of stock | ●●○ small robot |
| Dynamixel XM430-W350-T [11] | ≈$295 (€264.50 ex VAT) | ≈$3,545 (€3,174) | 4.1 N·m at 12 V | 82 g | TTL multi-drop | Current-based control; very light | Highest cost per N·m evaluated (about $72); 4.1 N·m limits it to small robots | ●○○ |
| DS3225 hobby servo [12] | $17.88 | $214.56 | ~25 kg·cm | — | PWM | Lowest unit cost | PWM only: no position or torque feedback and no torque control | ✗ |

CubeMars price ranges depend on configuration. CubeMars AK actuators also offer an "MIT mode" that takes position, velocity, stiffness, damping and feed-forward torque in one CAN frame, which suits impedance control.

### 5.2 Standalone drivers (for custom motor and gearbox designs)

A standalone motor driver is the electronics of an integrated actuator sold separately: it runs FOC for a motor chosen by the designer and accepts position, velocity or torque commands over a bus. This route suits designs that need a specific motor, gearbox or form factor, at the cost of additional mechanical design work. The drivers in Table IV differ in supply voltage, continuous and peak current, bus type and the presence of an on-board encoder.

Should a custom actuator be built, the mjbots moteus r4.11 is the recommended driver: it is the least expensive option at $59 on sale ($79 regular), and it adds an integrated absolute encoder and a 5 Mbps CAN-FD interface. The recommended design does not require a standalone driver, because the recommended actuators include their own.

**TABLE IV: Standalone motor drivers**

| Driver | Cost each | Cost for 12 | Supply and current | Bus | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mjbots moteus r4.11 [13] | $59 (sale; $79 regular) | $708 | 10–44 V, 100 A peak phase, 22 A continuous with cooling | CAN-FD, 5 Mbps | Integrated absolute magnetic encoder; CAN-FD; very light (14.2 g); lowest cost | Requires a separately sourced motor, gearbox and housing; sale price may not persist | ●●● |
| ODrive S1 [14] | $149 (sold out) | $1,788 | 12–48 V, 40 A continuous | CAN 2.0B, 1 Mbps (CAN-FD experimental) | On-board magnetic encoder; 40 A continuous; 48 V maximum supply | Classic CAN only (CAN-FD experimental); more than twice the moteus sale price; sold out | ●●○ |

A custom actuator also requires a motor, a gearbox and a housing. This approach costs more time than money, and it is how open-source designs such as the MIT Mini Cheetah began.

---

## 6. Microcontrollers and RTOS

### 6.1 Microcontroller boards

A microcontroller (MCU) is a single-chip computer that combines a processor, memory and peripherals such as timers, analog-to-digital converters and communication controllers, and runs one dedicated program with predictable timing. In this design, one MCU per leg samples the joint sensors, runs the joint impedance controller and exchanges data with the central computer every millisecond. The relevant criteria are processor speed and floating-point support for the control mathematics, the number of CAN and serial ports for the actuator bus, an Ethernet or fast serial link to the computer, and the availability of debugging tools. The candidates in Table V range from a $5 dual-core board (Raspberry Pi Pico 2) to a 1 GHz evaluation board (NXP i.MX RT1170) at about $183, and they differ most in core speed, CAN-FD support and on-board debugging.

The Teensy 4.1 is recommended for each of the four leg controllers and for the hub. Of the compact boards evaluated, it offers the highest single-core performance (a 600 MHz Arm Cortex-M7 with a double-precision FPU); only the much larger and costlier i.MX RT1170 evaluation board is faster. It also provides three CAN controllers, one of which supports CAN FD, and eight UARTs for RS-485 or serial-bus servos. Its 100 Mbit/s Ethernet PHY includes IEEE 1588 timestamping hardware [15] and requires an external RJ45 jack. A 480 Mbit/s USB interface serves programming and bench testing. At $31.50 per board, the five controllers cost $157.50, under 4% of the recommended build's hardware cost. The principal limitation is the absence of an on-board debug probe, so firmware is verified through serial logging, GPIO timing signals and an oscilloscope. SparkFun's production of Teensy boards since March 2025 reduces supply risk.

**TABLE V: Microcontroller boards**

| Board | Cost | CPU | RAM / flash | CAN | Other I/O | On-board debugger | Advantages | Disadvantages | Rating for a leg |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Teensy 4.1 [16] | $31.50 without pins [17], $35.50 with pins [18] | Cortex-M7 600 MHz, 64- and 32-bit FPU | 1 MB / 8 MB, PSRAM option | 3 (1 is CAN-FD) | 100 Mbit Ethernet PHY, USB host, 8 UARTs, 3 SPI, 4 encoder timers, SD | No | Fastest core of the compact boards; CAN-FD plus two CAN 2.0 ports; Ethernet with IEEE 1588 timestamping; large library ecosystem | No on-board debugger; only one CAN-FD port; Ethernet requires an external jack | ●●● |
| Teensy 4.0 [19] | $23.80 | Same chip | 1 MB / 2 MB | 3 (CAN-FD pins are bottom pads) | Smaller; no Ethernet or SD | No | Same processor at lower cost and smaller size | No Ethernet or SD; CAN-FD only on bottom pads; no on-board debugger | ●●● |
| STM32 Nucleo-H753ZI [20] | $27.59 | Cortex-M7 480 MHz | 1 MB / 2 MB | 2 CAN-FD | Ethernet, USB | Yes (ST-LINK) | On-board debugger; two CAN-FD ports; Ethernet with PTP software available | Large board; slower core than the Teensy | ●●○ (large board) |
| STM32 Nucleo-G474RE [21] | $21.40 | Cortex-M4F 170 MHz | 128 KB / 512 KB | 3 CAN-FD | Motor-control timers, fast ADCs; no Ethernet | Yes (ST-LINK) | Three CAN-FD ports; motor-control timers and fast ADCs; on-board debugger | No Ethernet; 170 MHz Cortex-M4F; 128 KB RAM | ●●○ (also good for DIY motor drivers) |
| ESP32-S3-DevKitC-1 N8R8 [22] | $31.55 (clones from ~$12) | 2× Xtensa LX7 240 MHz | 512 KB + 8 MB PSRAM / 8 MB | 1 classic CAN, no FD | Wi-Fi, Bluetooth LE; FreeRTOS built in | Yes (USB JTAG) | Built-in Wi-Fi and Bluetooth LE; USB JTAG debugging; low-cost clones | Classic CAN only; Wi-Fi activity adds interrupt jitter; no Ethernet controller | ●○○ for legs, ●●○ for wireless telemetry |
| Raspberry Pi Pico 2 [23] | $5 | 2× Cortex-M33 150 MHz | 520 KB / 4 MB | None (software CAN over PIO) | PIO state machines for encoders and custom buses | Via a separate debug probe | Lowest cost; programmable I/O (PIO) for encoders and custom buses | No hardware CAN; no Ethernet; debugging needs a separate probe | ●○○ |
| Arduino Portenta H7 [24] | ~$114 list | Cortex-M7 480 MHz + M4 240 MHz | 1 MB / 16 MB | 2 CAN-FD (on dense connector) | Wi-Fi, Bluetooth, Ethernet | No | Dual-core processor; Wi-Fi, Bluetooth and Ethernet on one board | Highest price of the compact boards; CAN-FD only on a dense connector; no on-board debugger | ●○○ (price) |
| NXP MIMXRT1170-EVKB [25] | $182.85 | Cortex-M7 1 GHz + M4 400 MHz | 2 MB on chip + SDRAM | 3 CAN-FD | Gigabit Ethernet | Yes | Fastest core evaluated; three CAN-FD ports; gigabit Ethernet; on-board debugger | Evaluation-board size and price; impractical to mount on a leg | ●○○ (bench board) |
| nRF5340 DK [26] | $47.53 | 2× Cortex-M33 128 + 64 MHz | 512 KB / 1 MB | None | Bluetooth LE, Thread | Yes (J-Link) | Bluetooth LE and Thread; J-Link debugger | No CAN or Ethernet; slow cores for joint control | ✗ for legs; ●●○ as a handheld remote |

Each CAN or RS-485 port requires an external transceiver, such as the $3.95 Adafruit CAN Pal [27] or the $12.50 SparkFun RS-485 breakout [28]; none of these boards includes one. Links between the boards and the computer are compared in section 8.

### 6.2 Body IMU

An inertial measurement unit (IMU) combines a three-axis accelerometer and a three-axis gyroscope, and sometimes a magnetometer, to measure linear acceleration and angular rate. The state estimator fuses these measurements with leg kinematics to estimate the body's orientation and velocity, so IMU noise, bias stability and sampling rate directly affect balance. Raw IMUs output unprocessed samples at high rates and leave sensor fusion to the estimator. Fusion IMUs and attitude and heading reference systems (AHRS) compute orientation internally, which simplifies integration but hides the algorithm and its latency. Table VI compares both types by cost, output rate, interface and suitability.

The body IMU should be a raw 6-axis sensor on the hub's SPI bus, sampled at 1–4 kHz and fed to a custom state estimator. The TDK ICM-42688-P is recommended; the Bosch BMI088 is the vibration-hardened runner-up. The IMU should be mounted rigidly near the body's center of mass. The lidar and cameras in section 9 contain their own IMUs, which support their own processing but should not replace the body IMU.

**TABLE VI: Body IMU options**

| IMU | Cost | Type | Max output rate | Interface | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TDK ICM-42688-P breakout [29] | $88 | 6-axis raw | Up to 32 kHz | SPI or I2C | Very low noise; highest output rate; the bare chip costs a few dollars on a custom board | Breakout price is high relative to the chip; fusion must be implemented in the estimator | ●●● |
| Bosch BMI088 breakout [30] | $51 | 6-axis raw | Gyro 2 kHz, accel 1.6 kHz | I2C on this breakout (chip also supports SPI) | Designed to resist vibration; common in drone flight controllers | Lower output rates; this breakout exposes only I2C | ●●● |
| Adafruit BNO085 [31] | $29.50 | 9-axis with on-chip fusion | Lower than raw IMUs | I2C, SPI, UART | Ready-made orientation output; lowest cost; three interfaces | Fusion algorithm is a black box; magnetometer disturbed by motor fields; lower output rate than raw IMUs | ●●○ |
| Xsens MTi-3 development kit [32] | ≈$546 (£407.55 ex VAT) | Factory-calibrated AHRS module | — | USB / UART | Factory-calibrated industrial AHRS | Cost exceeds the needs of a first prototype; fusion is internal to the module | ●●○ |
| Xsens MTi-630 development kit [33] | ~$1,619 reference price | Industrial AHRS | — | USB / RS-232 / CAN | Industrial AHRS with a CAN interface | Highest cost evaluated; designed for vehicles and survey rigs rather than legged robots | ●○○ |

### 6.3 RTOS for the microcontrollers

A real-time operating system (RTOS) is a lightweight kernel that guarantees bounded response times: a high-priority task, such as a 1 kHz joint controller, is always dispatched within a known worst-case delay regardless of other activity. General-purpose operating systems optimize average throughput and cannot offer this guarantee. On a microcontroller, an RTOS provides priority-preemptive scheduling, timers, inter-task messaging and synchronization; some also supply drivers, networking and file systems. The options differ mainly in scope: minimal kernels such as FreeRTOS and ThreadX schedule tasks and leave drivers to the vendor SDK. Integrated platforms such as Zephyr and NuttX add portable drivers and POSIX-style interfaces at the cost of complexity. Certified commercial kernels such as VxWorks add safety documentation at significant cost, while bare-metal firmware uses no kernel and gives the lowest jitter but leaves all scheduling to the developer. Table VII compares these options for the Teensy 4.1.

Zephyr 4.5.0, released on October 28, 2026 [34], is the recommended RTOS for the leg and hub controllers, at no cost under the Apache 2.0 license. Its Teensy 4.1 board files enable all three CAN controllers and the Ethernet controller [35], and it adds preemptive threads, a logging subsystem, a command shell, tracing and a BSD-socket network stack [36] whose Apache 2.0 license avoids the AGPL-3.0 terms of the usual bare-metal Ethernet library (section 8.4). The firmware can be written in C++23, which Zephyr selects with one configuration option [37], with the standard library, exceptions and run-time type information (RTTI) available [38] (section 10.4). The Zephyr software development kit (SDK) provides the cross-compiler on Linux, macOS and Windows [39], so the firmware builds in the same VS Code workspace as the computer code (section 10). The principal drawbacks are a steeper learning curve [40] and a Teensy port that is less widely used than the Teensyduino core (PJRC's Arduino-compatible support library), whose libraries do not run under Zephyr. FreeRTOS is the runner-up, as a smaller kernel that keeps the Teensyduino libraries, and bare-metal C++ remains the fallback if the measured jitter of the joint controller under Zephyr exceeds its budget in Table II. The next long-term-support release, Zephyr 4.6, is planned for April 2027 [34], and the firmware should move to it once it is released.

**TABLE VII: RTOS options for the leg and hub microcontrollers**

| RTOS | License and cost | C++ | Teensy 4.1 support | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- |
| Zephyr 4.5 [34] | Apache 2.0, free | C++98 to C++26 selectable [37]; standard library, exceptions and RTTI available [38] | Official board: all 3 FlexCAN ports and Ethernet enabled in the 4.5.0 board files [35]; GPIO, I2C, I2S, SPI, PWM, ADC, UART, USB, watchdog and SD card supported [41]; flashed with `west flash`; no debugger support | Threads, logging, shell and tracing; unified CAN-FD, sensor and network APIs; BSD sockets under Apache 2.0; SDK for Linux, macOS and Windows [39]; same code across STM32 and nRF | Steep learning curve [40] (Kconfig, devicetree, west); Teensy port less widely used than the Teensyduino core, whose libraries do not run under it; standard-library threads and mutexes unavailable [38] | ●●● |
| FreeRTOS [42] | MIT, free | Yes (C API, C++ wrappers) | Community port via PlatformIO with a C++20 toolchain | Tiny, best-documented kernel; static allocation; very large example base; runs alongside the Teensyduino libraries | Port has no thread-safe Teensy drivers, so shared peripherals require application-level locking; no logging or networking of its own | ●●○ |
| Bare metal (Teensyduino core) | Free | Native | Native; every Teensy library works | Lowest jitter; 4 dedicated interval timers, nested interrupt priorities, DMA | All scheduling is hand-designed; becomes difficult to maintain beyond ~5 concurrent tasks; no threads or logging framework | ●●○ |
| Apache NuttX [43] | Apache 2.0, free | Yes (POSIX + libc++) | Official board: CAN on all 3 FlexCAN ports (CAN3 is FD), encoder, PWM, Ethernet, SD | POSIX threads like Linux; tickless mode down to 10 µs on a Teensy base-board config; powers the PX4 autopilot | Unix-style build, separate from the project's CMake presets and not evaluated on Windows; smaller community than FreeRTOS or Zephyr | ●●○ |
| Eclipse ThreadX [44] | MIT since 2024, free | Yes | No Teensy board; generic Cortex-M7 port | Safety certified (IEC 61508, ISO 26262); very fast context switch | Board support layer must be written; community smaller since Microsoft transferred the project to Eclipse | ●●○ |
| ChibiOS/RT [45] | GPL3 kernel, Apache HAL; zero-cost commercial license up to 500 cores [46] (reduced feature set, no source changes) | Yes (C++ wrapper) | No mainline Teensy port | Very fast kernel, excellent STM32 drivers; used in ArduPilot flight controllers | Best only on STM32; license terms more complex | ●○○ on Teensy, ●●● on STM32 |
| QP/C++ active objects | GPL or paid commercial | Native C++ | Runs bare-metal on any Cortex-M or on top of an RTOS | Event-driven state machines fit gait modes, fault handling and leg state logic; no blocking calls | Different programming model to learn | ●●○ as a layer |
| RTEMS | BSD-2, free | Yes (POSIX) | No Teensy port | Space-grade heritage, multicore support | Aimed at bigger processors; heavier setup | ●○○ |
| RT-Thread | Apache 2.0, free | Yes | No Teensy port | Rich components; strong Chinese MCU ecosystem | Thinner English documentation | ●○○ |
| µC/OS-III | Apache 2.0, free | Yes | Generic Cortex-M7 port | Mature, well-documented kernel with a textbook | Smaller community today | ●○○ |
| SEGGER embOS [47] | Free non-commercial; commercial $4,980 (object) or $7,480 (source) per core and compiler | Yes | Generic Cortex-M7 port | Excellent tooling (SystemView timing traces) | Closed source; paid for products | ●○○ |
| Mbed OS | Free, but end of life July 2026 | Yes | — | — | Archived by Arm [48]; do not start new work on it | ✗ |
| VxWorks, INTEGRITY, SafeRTOS | Commercial, quote only | Yes | — | Certified for aviation, automotive, medical | Cost and paperwork; unnecessary for a research prototype | ✗ |

**RTOS features relevant to a quadruped**, regardless of the kernel selected:

- Priority-preemptive scheduling with a hardware timer driving the control loop, not a software tick.
- Static memory allocation, so nothing calls `malloc` inside a loop.
- Fast interrupt-to-task notification for CAN receive and IMU data-ready.
- DMA-capable SPI, CAN and ADC drivers.
- FPU context saving, so float math in several tasks stays correct.
- A watchdog and a fault handler that put the motors into a safe state.
- Timing traces (SEGGER SystemView, Percepio Tracealyzer, or a GPIO pin on a scope) to verify jitter measurements.
- CMSIS-DSP for filters and FFTs on the Cortex-M7.

---

## 7. Central computer and real-time software

### 7.1 Central computer boards

The central computer runs the workloads that need the state of the whole robot or large volumes of sensor data: state estimation, balance control, gait planning, mapping and neural-network perception. These tasks call for a multicore application processor, several gigabytes of memory, USB 3 or Ethernet bandwidth for the depth camera and lidar, and, for neural networks, a GPU or neural processing unit (NPU). Power draw also matters, because the computer shares the robot's battery with twelve motors. Single-board computers differ mainly in processor architecture (Arm or x86), accelerator, memory and power; FPGA-based boards add programmable logic but pair it with weak application processors. Table VIII compares these boards for this role.

The Jetson Orin Nano Super ($399) is the recommended central computer, because it supports neural-network perception and every camera evaluated, including ZED. For a constrained budget, a Raspberry Pi 5 8 GB ($180) runs the control and estimation code on Ubuntu's real-time kernel, at the cost of reduced perception capability. The PYNQ-Z2 is unsuitable as the main computer: two 650 MHz cores, 512 MB of RAM and USB 2.0 cannot run SLAM, a depth camera and a 1 kHz controller together.

**TABLE VIII: Central computer boards**

| Board | Cost | CPU | RAM | Accelerator | Power | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| NVIDIA Jetson Orin Nano Super dev kit | $399 since July 2026 [49] (was $249) | 6-core Cortex-A78AE | 8 GB | 67 TOPS GPU with CUDA | 7–25 W [50] | Runs every camera evaluated, including ZED; GPU for neural networks; PREEMPT_RT kernel available | Price rose from $249 in July 2026; successor Orin Nano 2 [51] (~2× inference) ships in the first half of 2027 | ●●● |
| Raspberry Pi 5 (8 GB) | $180 as of Oct 1, 2026 [52] (launched at $80); 16 GB $305 | 4× Cortex-A76, 2.4 GHz | 8 GB | None built in | — | Very large community; Ubuntu's real-time kernel has a Pi variant [53]; lowest cost of the capable boards | No neural-network accelerator; tight on CPU for SLAM, vision and control at once; price more than doubled since launch | ●●○ |
| Radxa ROCK 5B+ [54] | ~$251 (8 GB, mid-2026 listing) | RK3588, 8 cores | 8–32 GB | 6 TOPS NPU | — | About twice the CPU of a Pi 5; NPU; up to 32 GB | Linux support less polished | ●●○ |
| LattePanda IOTA [55] | $339 (8 GB), $459 (16 GB); both currently unavailable | Intel N150, 4 cores | 8–16 GB | Intel integrated GPU | 6–15 W | Palm-sized x86 with an RP2040 co-processor; every SDK installs as on a laptop | Weak for neural networks; currently unavailable | ●●○ |
| LattePanda Mu [56] | $359 (N100, 8 GB) to $599 (N305, 16 GB), plus a $39–89 carrier | Intel N100 (4 cores) or N305 (8 cores) | 8–16 GB | Integrated GPU | — | Compute module, allowing a custom carrier board to be integrated into the body later | High price plus a separate carrier board | ●○○ (price) |
| LattePanda Mu Ultra | $599 (Core Ultra 5 226V) / $699 (Core Ultra 7 256V), 16 GB | Intel Core Ultra | 16 GB | Intel NPU and Arc GPU | — | Newest Mu; strong CPU and NPU in a module | High price; needs a carrier board | ●●○ |
| LattePanda Sigma [57] | $709 (16 GB), $819 (32 GB) | Core i5-1340P, 12 cores / 16 threads | 16–32 GB | Iris Xe | Up to 44 W [58] | Fastest CPU in this size | High power draw drains a quadruped-scale battery quickly; high price | ●○○ |
| LattePanda 3 Delta 864 [57] | $369 (back order) | Celeron N5105, 4 cores | 8 GB | — | — | x86 compatibility | Older generation; back-ordered | ✗ |
| AMD Kria KR260 [59] | $349 | 4× Cortex-A53 + 2× Cortex-R5F real-time cores + FPGA | 4 GB | FPGA fabric | — | On-chip real-time cores and FPGA fabric | Requires FPGA skills; A53 cores are slow for perception; 4 GB RAM | ●○○ |
| TUL PYNQ-Z2 [60] | $129 | 2× Cortex-A9, 650 MHz + Zynq-7020 FPGA [61] | 512 MB | FPGA fabric | — | Well suited to learning FPGA motor control or DSP; low cost | Too weak and USB 2.0-limited as the main computer | ✗ as main computer, ●○○ as an FPGA side board |
| Jetson Orin NX 16 GB | $999 module (1,000-unit price) [49] plus a carrier board | 8-core Cortex-A78AE | 16 GB | CUDA GPU, faster than Orin Nano | — | Same software as Orin Nano with more headroom | Module price plus a carrier board | ●●○ |
| Jetson AGX Orin 64 GB dev kit | $3,499 (was $1,999) | 12-core Cortex-A78AE | 64 GB | 275 TOPS | Up to 60 W | Very high GPU throughput; 64 GB | Exceeds requirements; heavy and power-hungry for a small robot | ●○○ |
| Jetson AGX Thor dev kit | $5,499 (was $3,499) | 14-core Arm | 128 GB | Blackwell GPU | 40–130 W [62] | Highest compute evaluated | Designed for humanoids; cost and power far exceed this robot's needs | ✗ |

All central-computer code can be developed on a laptop running Ubuntu's real-time kernel, with the Teensy boards connected to the same switch, and later moved to the robot's computer. Plain C++ and POSIX threads port unchanged between x86 and ARM. The same C++20 code also builds on a Windows laptop with MSVC (section 10), provided that operating-system calls, such as the real-time thread setup in section 7.3 and the UDP sockets of section 8, are kept behind a small platform layer with one implementation per system. Real-time timing should be measured only on Linux, because Windows offers no comparable latency guarantee without the commercial extensions in Table IX.

### 7.2 Real-time operating system options

A standard Linux kernel is designed for throughput: it can delay a waiting high-priority thread while it completes other work, which produces occasional latency spikes of several milliseconds. Real-time variants bound this worst-case latency, measured as the delay between a timer expiring and the waiting thread running. PREEMPT_RT achieves this by making nearly all kernel code preemptible. It has been part of the mainline kernel since 6.12 [63] on x86, ARM64 and RISC-V, it is free, and applications are written in plain C++ against POSIX threads. Dual-kernel systems such as Xenomai run a small real-time co-kernel beside Linux for lower latency, at the cost of a separate programming interface, while commercial RTOSes such as QNX replace Linux entirely and lose most of its device drivers. Table IX compares these options by cost, typical worst-case latency, tooling and suitability.

The recommended configuration is Ubuntu 26.04 with its real-time kernel, plain C++20, and one or two isolated CPU cores for the control threads. Loops faster than 1 kHz remain on the Teensy boards.

**TABLE IX: Real-time operating system options for the central computer**

| Option | Cost | Worst-case latency (typical) | C++ / tooling | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- |
| PREEMPT_RT Linux + plain C++ | Free; Ubuntu 26.04 installs it with `apt install ubuntu-realtime` [64]; free Ubuntu Pro on up to 5 machines [65] for 22.04 and 24.04 | Tens of µs on tuned hardware | Any compiler, gdb, perf, all Linux drivers (RealSense, lidar SDKs, CUDA) | Normal Linux development; same code runs on a laptop | Must tune BIOS, CPU frequency and core isolation; some GPU drivers add latency | ●●● |
| Stock Linux + plain C++ (no RT kernel) | Free | Usually under 100 µs, but occasional multi-ms spikes | Same | Zero setup; fine for perception and planning | Not trustworthy for a 1 kHz balance loop | ●●○ if the MCUs close all fast loops |
| Xenomai 4 (EVL) [66] dual kernel | Free (GPL / LGPL / MIT) | 7.7 µs max under full CPU, memory and GPU stress [67] on an RK3588 board | C/C++ via libevl; real-time threads must use EVL calls only | Lowest latency possible on Linux hardware | Patched kernel per board; real-time code cannot use normal Linux calls | ●●○ |
| PREEMPT_RT on NVIDIA Jetson | Free | Tens of µs | JetPack + CUDA | GPU vision and real-time control on one board; Seeed ships prebuilt RT kernel packages [68] | Kernel builds can be error-prone; users report boot issues on some carriers | ●●● if Jetson is the computer |
| QNX SDP 8.0 [69] | Free for non-commercial use; paid license for products | Low µs (microkernel RTOS) | POSIX C++, Momentics IDE | True RTOS on x86 and Raspberry Pi; valuable for learning | Closed source; few drivers for depth cameras, lidars or GPUs | ●○○ for this robot |
| IntervalZero RTX64 [70] (Windows) | Commercial, quote only | Low µs | Visual Studio C/C++; dedicates 1–63 cores to real time | Retains Windows for the user interface | Cost; Windows only; exceeds requirements here | ●○○ |
| TenAsys INtime [71] (Windows) | Commercial, quote only | Low µs | Visual Studio | Hard real time next to Windows | Cost; Windows only | ●○○ |
| VxWorks | Commercial, quote only | Low µs | Wind River Workbench | Aerospace-grade | Cost; very small hobbyist community | ✗ |
| Bare metal or unikernel on a PC | Free | Lowest | Custom drivers | Total control | No drivers for USB 3 cameras, lidars or GPUs | ✗ |

### 7.3 Framework-free C++ building blocks

These building blocks replace an RTOS API on Linux:

- `SCHED_FIFO` priorities via `pthread_setschedparam`, and `pthread_setaffinity_np` to pin a thread to a core.
- Kernel boot options `isolcpus=`, `nohz_full=` and `rcu_nocbs=` to keep Linux housekeeping off the control cores.
- `mlockall` at startup so the control thread never page-faults.
- `clock_nanosleep` with `TIMER_ABSTIME` for a drift-free periodic loop.
- Lock-free single-producer, single-consumer ring buffers (`std::atomic`) between the control thread and perception threads.
- `cyclictest` to measure the latency actually achieved.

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

With the sync wire in section 8, the loop can instead wake when the legs' packets for the current pulse arrive, so the computer follows the hub's clock rather than its own.

### 7.4 Messaging between processes, without ROS

When software is divided into several processes, such as a control process and a perception process, the processes need a mechanism to exchange messages. Robotics middleware such as ROS provides this as part of a complete framework; this project uses standalone libraries instead. The main design choices are the transport (shared memory within one machine, or UDP and TCP across machines), whether messages are copied or passed by reference (zero-copy), and whether logging and replay tools are included. Zero-copy shared memory suits large data such as images and point clouds, while plain UDP suits small telemetry messages to a remote laptop. Table X compares these options.

The 1 kHz control path should stay inside one process, using threads and lock-free buffers. iceoryx2 handles zero-copy transfer of camera and lidar data between processes, and LCM or plain UDP carries telemetry to a development laptop.

**TABLE X: Inter-process messaging options**

| Tool | License and cost | Transport | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| One process, threads + lock-free ring buffers | $0 | Shared memory inside one process | Lowest latency; nothing to install | One crash stops everything | ●●● for control |
| iceoryx2 [72] | Apache 2.0 or MIT, $0 | Zero-copy shared memory between processes | Latency stays flat as messages grow; C and C++ bindings on a Rust core | Same machine only | ●●● for sensor data |
| LCM [73] | LGPL 2.1, $0 | UDP multicast | Used by MIT's open-source Mini Cheetah software; simple message definitions; logging and playback tools | Older project; copies every message | ●●○ |
| Eclipse Zenoh [74] | EPL 2.0 or Apache 2.0, $0 | Shared memory, UDP, TCP | One API from microcontrollers (zenoh-pico) to the laptop | Newer; bigger dependency | ●●○ |
| eCAL [75] | Apache 2.0, $0 | Shared memory + UDP | Built-in recorder and player | Large install | ●●○ |
| ZeroMQ [76] | MPL 2.0, $0 | TCP, IPC sockets | Mature and simple for telemetry and remote commands | No zero-copy between processes; not for the 1 kHz path | ●●○ for telemetry |
| Plain UDP + custom packed structs | $0 | UDP | Full control; also the protocol used by Ethernet lidars and the leg boards (section 8.2) | Versioning, logging and playback must be written by hand | ●●○ |

### 7.5 C++ libraries for custom algorithms

Without a robotics framework, the control and perception algorithms are built from general-purpose C++ libraries. A library is called by the application and leaves the program structure to the developer, unlike a framework, which controls the program structure and calls the developer's code. The libraries in Table XI cover the main mathematical needs of a legged robot: linear algebra, rigid-body dynamics, quadratic programming for model predictive control (MPC), factor-graph state estimation, lidar odometry, image and point-cloud processing, and physics simulation. All are open source and free; their licenses differ, which matters only if the software is later distributed as a product.

**TABLE XI: C++ libraries for custom algorithms**

| Library | Use | License and cost | Notes |
| --- | --- | --- | --- |
| Eigen [77] | Linear algebra, fixed-size matrices | MPL 2.0, $0 | Header-only; runs on the Teensy too |
| Pinocchio [78] | Rigid-body kinematics and dynamics | BSD-2, $0 | Fast dynamics and derivatives for MPC and whole-body control |
| OSQP [79] | Quadratic programs (MPC, whole-body control) | Apache 2.0, $0 | Sparse solver, embedded code generation |
| qpOASES [80] | Small dense quadratic programs | LGPL 2.1, $0 | Used by MIT Cheetah-Software for its convex MPC |
| acados [81] | Fast nonlinear MPC | BSD-2, $0 | Generates C code for real-time loops |
| CasADi [82] | Symbolic modeling and code generation | LGPL 3.0, $0 | Write the model once, generate C |
| GTSAM [83] | Factor-graph state estimation | BSD, $0 | Leg-inertial and visual-inertial odometry |
| KISS-ICP [84] | Lidar odometry | MIT, $0 | C++ core usable without ROS; most lidar-inertial SLAM packages (FAST-LIO and others) are ROS-based |
| OpenCV [85] | Image processing | Apache 2.0, $0 | Works directly with RealSense and Orbbec frames |
| Open3D [86] | Point clouds and meshes | MIT, $0 | Filtering, registration, visualization |
| MuJoCo [87] | Physics simulation | Apache 2.0, $0 | C API; test gaits before risking hardware |
| Cheetah-Software [88] | Reference quadruped controller | MIT, $0 | MIT Mini Cheetah's C++ code: convex MPC, whole-body control, LCM, real-time Linux. Read it for structure. |

### 7.6 Performance add-ons and portability

Plain C++ compiled with optimization is fast enough for most of the computer's work, and an add-on is worthwhile only where profiling, for example with `perf` on Linux, shows a bottleneck. The add-ons in this subsection accelerate different kinds of work: compiler settings speed up all code; numerical libraries speed up linear algebra, rigid-body dynamics and quadratic programming; GPU programming speeds up perception; and a real-time kernel and a shared-memory transport reduce latency rather than computation time. Because the computer code must build in VS Code on both Linux and Windows (section 10), each add-on is also judged on whether it installs and builds with GCC on Linux and with MSVC on Windows. Header-only libraries, and libraries distributed through a cross-platform package manager such as conda-forge, a community-maintained package collection, are the simplest to adopt on both systems, while libraries built around Linux-specific tools need a separate installation path on Windows. Table XII compares these add-ons by cost, the work each speeds up, support on each system and installation effort.

All recommended add-ons are free. The computer code should first rely on an optimized build type, here RelWithDebInfo, a CMake build type that enables optimization and keeps debugging symbols, and then add Eigen for linear algebra and OSQP for quadratic programs, all of which build with both compilers; PREEMPT_RT applies only to the robot's Linux computer. Pinocchio and qpOASES are the runners-up, to be added when whole-body control or a dense MPC formulation requires them. The acados and iceoryx2 libraries should wait for a measured need, because the native Windows build of acados is preliminary [89] and iceoryx2 adds a Rust toolchain to the build.

**TABLE XII: Performance add-ons for the computer code, with Linux and Windows support**

| Add-on | Cost | Speeds up | Linux (GCC) | Windows (MSVC) | Installation | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Optimized build type and link-time optimization (LTO) | $0 | All code | Yes | Yes | `CMAKE_BUILD_TYPE` set to `RelWithDebInfo` or `Release` in the preset; LTO through the `INTERPROCEDURAL_OPTIMIZATION` target property | No new dependency; one preset setting applies to every target; LTO lets the compiler optimize across source files | Optimized code is harder to step through in a debugger; LTO lengthens link times | ●●● |
| Eigen [77] | $0 (MPL 2.0) | Linear algebra; fixed-size matrices for joint and body states | Yes | Yes | Header-only; system package, conda-forge or CMake `FetchContent` | Nothing to compile or link; fixed-size matrices avoid heap allocation in the control loop; also runs on the Teensy | Template-heavy code compiles slowly and produces long error messages | ●●● |
| OSQP [79] | $0 (Apache 2.0) | Quadratic programs for MPC and whole-body control | Yes | Yes; the Windows build is documented with MinGW, and CMake can generate Visual Studio projects [90] | Build from source with CMake | Sparse solver with warm starts; generates embedded C code; plain C interface | Problem matrices must be assembled in sparse form; the MSVC build is less documented than the MinGW build | ●●● |
| qpOASES [80] | $0 (LGPL 2.1) | Small dense quadratic programs | Yes | Yes; a makefile for Visual Studio is provided [91] | Build from source | Used by MIT Cheetah-Software for its convex MPC; its active-set method suits a sequence of similar problems | LGPL terms apply if linked into a distributed product; the Windows build is documented through a separate Visual Studio makefile | ●●○ |
| Pinocchio [78] | $0 (BSD-2) | Rigid-body kinematics, dynamics and their derivatives | Yes (linux-64 and linux-aarch64 packages) | Yes (win-64 package) | conda-forge package, version 4.1.0 on all three platforms [92] | Fast dynamics and analytic derivatives for whole-body control and MPC | Several dependencies; conda adds a second package system beside the native compiler | ●●○ |
| acados [81] | $0 (BSD-2) | Nonlinear MPC through generated C code | Yes | Preliminary: the native MSVC build is "not thoroughly tested", and the Windows Subsystem for Linux (WSL) or MinGW is recommended instead [89] | Build from source; models written in Python or MATLAB with CasADi | Fast real-time nonlinear MPC; the generated solver runs inside the control thread | Windows path preliminary; model generation needs Python or MATLAB | ●○○ until nonlinear MPC is needed |
| CUDA | $0 | Neural networks and image processing on an NVIDIA GPU | Yes, on the Jetson through JetPack | Only on a computer with an NVIDIA GPU | JetPack on the Jetson; CUDA Toolkit on Windows | Large speedups for perception on the Jetson's GPU | NVIDIA hardware only; adds the `nvcc` compiler to the build; not suitable for the control loop | ●●○ for perception |
| iceoryx2 [72] | $0 (Apache 2.0 or MIT) | Zero-copy transfer of images and point clouds between processes | Yes (tier 2) | Yes (tier 2) [93] | Rust toolchain to build the C and C++ bindings | Latency stays flat as messages grow | Adds a Rust toolchain; tier 2 is below the project's top support level on both systems; unnecessary while control and perception share one process | ●○○ until perception runs in separate processes |
| PREEMPT_RT [63] | $0 | Worst-case latency of the control thread, not computation | Yes | No; Linux kernel only | Ubuntu real-time kernel package (section 7.2) | Bounds the wake-up latency of the 1 kHz loop | Linux only; Windows builds run the same code without latency guarantees, which suits development but not operation | ●●● on the robot's computer |

---

## 8. Communication and time sync

The leg controllers and the central computer form a distributed control system: each leg samples its sensors locally, the computer combines all legs into one estimate of the body state, and commands return to the legs every cycle. Two properties of the communication network determine whether this works. The first is latency, the time from a measurement to the command computed from it, which acts as a delay inside the feedback loop. The second is synchronization, which ensures that all legs sample at the same instant and share one time base. For control, a short and consistent delay matters more than raw bandwidth: at 1 kHz, a jitter budget of 5% of the period is 50 µs, so each link is judged on whether it can carry every leg's packet both ways, every millisecond, with time to spare for the control mathematics.

The recommended link is 100 Mbit/s Ethernet with UDP. Each of the five Teensy boards (four legs and the hub) connects by its own cable to an 8-port gigabit switch, to which the computer and the lidar also connect. A separate 1 kHz sync wire from the hub defines when every leg samples. The actuator buses (CAN, RS-485 or UART) remain local to each leg. Should Ethernet prove problematic, the fallback is full-duplex RS-485 from each leg to the hub, with the hub forwarding to the computer. Table XIII lists the parts and their cost.

**TABLE XIII: Parts and cost of the recommended network**

| Item | Part | Cost |
| --- | --- | --- |
| Ethernet jack kit ×5 | PJRC Ethernet Kit for Teensy 4.1 [94] (also $9.95 at SparkFun [95]); soldering required | $3.90 each, $19.50 |
| Switch | TP-Link TL-SG108S [96], 8-port gigabit, unmanaged | $24.99 list (seen at $17.49) |
| Cables | 7 short Cat5e or Cat6 patch cables; 7 of the 8 ports are used (4 legs, hub, computer, lidar), leaving one for a laptop | Not priced; a few dollars each |
| Sync wire | One extra conductor plus ground from the hub to each leg | ~$0 |
| Software | Zephyr BSD sockets [36] on the Teensy (QNEthernet [97] for bare-metal firmware); plain UDP sockets on the computer | $0 |
| **Total** | | **$44.49** plus cables |

### 8.1 What each board computes

Partitioning computation across processors is a trade-off between locality and global information. Computation placed on a leg MCU runs close to the sensors with microsecond timing but sees only that leg; computation on the central computer sees the whole robot but receives its data over the network, after a delay. Work that needs only one leg's sensors and must happen every cycle therefore stays on that leg's MCU. Work that needs the whole body goes to the computer's real-time thread, and work that can arrive late goes to ordinary threads. This keeps packets small, and it keeps each leg safe when a packet is late. Table XIV assigns each function to a processor and states the reason.

**TABLE XIV: Division of computation between the boards**

| Job | Rate | Runs on | Why there |
| --- | --- | --- | --- |
| Sample encoders, motor current and foot sensors on the sync edge | 1–10 kHz | Leg MCU | Hardware timers and DMA give exact sample times |
| Filtering and velocity estimation | Every sample | Leg MCU | Computationally inexpensive with CMSIS-DSP; the packet carries filtered values, not raw samples |
| Foot contact detection | 1 kHz | Leg MCU | Needs only that leg's data; reacts within one cycle |
| Forward kinematics and foot Jacobian | 1 kHz | Leg MCU | A few microseconds for a 3-joint leg at 600 MHz; lets the leg report foot position and force |
| Joint impedance control, τ = kp(q_des − q) + kd(q̇_des − q̇) + τ_ff | 1–2 kHz | Leg MCU | Keeps the leg stiff and stable between computer commands |
| Torque and temperature limits, link watchdog | 1 kHz | Leg MCU | Must still work if the computer or a cable fails; after a few missed packets the leg switches to damping only |
| Body IMU, battery, e-stop, sync pulse | 1–4 kHz | Hub MCU | One place for body-level sensors and the clock |
| State estimation and balance / whole-body control | 0.5–1 kHz | Computer, real-time thread | Needs all four legs and the IMU together |
| Gait MPC | 30–200 Hz | Computer, separate thread | Heavy solver; its output is targets, not torques |
| Perception, SLAM, neural networks | 1–30 Hz | Computer, ordinary threads or GPU | Can arrive late without destabilizing the robot |

### 8.2 Packets

Each leg exchanges one fixed-size binary struct per cycle in each direction. The Teensy and the computer's ARM or x86 CPU are all little-endian, so the same header compiles on both ends. The command format (position, velocity, stiffness, damping, feed-forward torque) matches the "MIT mode" many actuators accept, so the leg can pass it straight on or interpolate it.

```cpp
#include <cstdint>

#pragma pack(push, 1)
struct JointState {                  // 9 bytes
    int32_t pos;                     // µrad
    int16_t vel;                     // 0.01 rad/s
    int16_t torque;                  // 0.01 N·m
    int8_t  temp;                    // °C
};

struct LegState {                    // leg -> computer, 55 bytes
    uint8_t    type;                 // packet type and format version
    uint8_t    seq;                  // increments every packet; gaps = lost packets
    uint32_t   tick;                 // number of the sync pulse these samples belong to
    JointState joint[3];
    int16_t    leg_current;          // mA
    int16_t    accel[3], gyro[3];    // leg IMU, raw counts
    uint16_t   foot[2];              // two extra sensors, e.g. foot force
    uint16_t   flags;                // contact, faults, watchdog state
    uint16_t   crc;                  // needed on RS-485; Ethernet frames are already checked
};

struct JointCmd {                    // 10 bytes
    int16_t q_des;                   // 0.1 mrad (±3.27 rad)
    int16_t qd_des;                  // 0.01 rad/s
    int16_t kp;                      // 0.01 N·m/rad
    int16_t kd;                      // 0.001 N·m·s/rad
    int16_t tau_ff;                  // 0.01 N·m
};

struct LegCmd {                      // computer -> leg, 40 bytes
    uint8_t  type;
    uint8_t  seq;
    uint32_t tick;                   // sync pulse whose samples produced this command
    JointCmd joint[3];
    uint16_t flags;                  // mode, enable
    uint16_t crc;
};
#pragma pack(pop)

static_assert(sizeof(JointState) == 9 && sizeof(JointCmd) == 10);
static_assert(sizeof(LegState) == 55 && sizeof(LegCmd) == 40);
```

The hub sends a similar packet with the body IMU, battery and e-stop state. The computer groups the five incoming packets by `tick`, and each leg can tell from the `tick` in a command how many pulses old it is. At 1 kHz, one 55-byte state and one 40-byte command come to about 1 Mbit/s each way per leg, roughly 1% of a 100 Mbit link. This header resides in a single shared folder used by both the Teensy and computer builds (section 10.3).

### 8.3 Link options

The candidate links fall into three families. Point-to-point serial links such as RS-485 give each leg a dedicated pair of wires. Shared buses such as CAN connect all nodes to one pair of wires and arbitrate access by message priority. Packet networks such as Ethernet and EtherCAT carry larger frames at higher bit rates through a switch or a chain of nodes; USB, SPI and wireless links are included for completeness. The key figure of merit is whether all nine packets of a control cycle (five states up, four commands down) fit within 1 ms with margin, together with hardware cost and robustness to motor noise. In Table XV, transfer times are for one 55-byte leg state at the rates shown.

**TABLE XV: Link options between the leg boards and the computer**

| Link | Hardware cost (5 boards + computer side) | Bandwidth | Time for one 55-byte state | Fits 1 kHz with these packets? | Rating |
| --- | --- | --- | --- | --- | --- |
| 100 Mbit Ethernet + UDP through a switch | $44.49 plus cables | 100 Mbit/s per leg, full duplex | 9.7 µs on the wire | Yes; about 1% of each link | ●●● |
| Full-duplex RS-485, one link per leg to the hub | ~$25–50 in transceiver chips and small boards, plus a hub-to-computer link | 5 Mbit/s per leg (Teensy UART limit [98]) | 110 µs at 5 Mbaud | Yes; 0.19 ms of each 1 ms on the wire | ●●○ fallback |
| Half-duplex RS-485, one shared bus | 5 transceivers: $1–3 as chips, $12.50 as SparkFun breakouts | 5 Mbit/s shared | 110 µs | Barely; polling four legs takes ~0.84 ms | ●○○ |
| CAN-FD, one shared bus | 5 × $3.95 Adafruit CAN Pal, plus a computer adapter at $35–347 | 1 Mbit/s arbitration, 5 Mbit/s data, shared | 140–170 µs (64-byte frame) | No; 1.15–1.39 ms per cycle. Fits 500 Hz at 58–69% load | ●○○ at 1 kHz, ●●○ at 500 Hz |
| Classic CAN, one shared bus | Same as CAN-FD | 1 Mbit/s shared | 0.78–0.95 ms (7 frames) | No; 5.9–7.2 ms per cycle, so about 140–170 Hz | ✗ |
| USB from each Teensy to the computer | Powered 7-port USB 3 hub, $45 list (seen at $29.99), plus cables | 480 Mbit/s per device | Waits for the next 125 µs USB microframe, plus driver time | Yes, but harder to bound | ●●○ to start on the bench |
| EtherCAT | EasyCAT (LAN9252) boards at ≈$66 ex VAT (€59.50), ≈$332–402 for 5; SOEM master free under GPLv3 | 100 Mbit/s, one frame passes through every node | ~40 µs for one frame carrying every board's data | Yes, easily; 100 servo axes can run at up to 10 kHz [99] | ●○○ for a research prototype, ●●● for a product |
| SPI | ~$0 in wires; line drivers for longer runs | 10–30 Mbit/s | 15–44 µs | Yes, on short wires | ●○○ |
| Wi-Fi or Bluetooth | ~$12–32 per ESP32 board | Varies | Milliseconds, with spikes | No | ✗ |

### 8.4 Advantages and disadvantages of each link

This section expands Table XV with the cost, advantages and disadvantages of each link, in the same order.

#### 100 Mbit Ethernet with UDP through a switch (recommended) — ●●●

**Cost:** $19.50 for five PJRC jack kits plus $24.99 for the switch, $44.49 in all before cables. The computer uses its built-in port.

Advantages:

- Shortest wire time of the low-cost options: about 10 µs per packet, against 110 µs on RS-485 and 140–170 µs on CAN-FD.
- Each leg has its own full-duplex port, so legs never wait for each other and there is no bus arbitration.
- Each leg talks straight to the computer, so the hub is not a relay: no extra hop, no merge code, and about 0.23 ms less round trip than RS-485 through the hub (section 8.5).
- Huge headroom: the 1 kHz traffic uses about 1% of each link, leaving room for 2 kHz loops, bigger packets, logging and debug streams.
- The Teensy 4.1 already includes the Ethernet PHY; only a $3.90 jack kit is added.
- The jacks contain isolation transformers and the pairs are differential, so the link tolerates motor noise and ground offsets.
- Plain UDP sockets on the computer: no special drivers, the same code on Jetson, Raspberry Pi or an x86 laptop, and nearly the same on Windows, whose Winsock interface follows the BSD socket model.
- Wireshark and `tcpdump` show every packet with timestamps, which makes debugging much easier than on a serial bus.
- The lidar and a development laptop share the same switch; the spare port allows traffic to be monitored or recorded.
- Readily extensible: a tail, an arm or an additional sensor board requires only one more port.
- Two upgrade paths without new hardware: Zephyr's packet sockets (and QNEthernet on bare metal) can send raw Ethernet frames, skipping IP and UDP, and the Teensy's Ethernet MAC has IEEE 1588 timestamp hardware for PTP.
- Commodity parts: a replacement switch or cable is available almost anywhere.
- Zephyr's network stack is licensed Apache 2.0, so the firmware avoids the AGPL-3.0 obligations of QNEthernet, the usual bare-metal Teensy stack; this matters if the robot becomes a closed-source product.

Disadvantages:

- Software, not the wire, sets the latency: the Teensy's network stack and Linux receive path take tens of µs and need tuning (section 8.5).
- The switch is one more box that needs power (a DC-DC converter from the battery) and space, and it is a single point of failure for all legs. Each leg must fall back to damping when packets stop.
- A store-and-forward switch adds a few µs and some jitter. Low-cost unmanaged switches have no traffic priority, so a 1,500-byte lidar frame can hold the computer's port for about 12 µs.
- RJ45 plugs are bulky and can work loose under vibration; latching cables and strain relief, or industrial M12 connectors at extra cost, are recommended.
- UDP does not guarantee delivery, so sequence numbers, timeouts and a lost-packet policy are required (reuse the last command once, then damp).
- Nothing in Ethernet itself aligns the legs' sampling; that is what the sync wire (or PTP) is for.
- The Teensy port is 100 Mbit only, and running Ethernet adds some power draw and a jack to mount on every leg.
- The send and receive times of Zephyr's network stack on the Teensy have not been measured and may differ from those of QNEthernet.
- Cat5e cable is thicker and stiffer than a 2- or 4-wire bus harness, which matters where cables cross moving joints.

#### Full-duplex RS-485, one link per leg to the hub (fallback) — ●●○

**Cost:** 8 full-duplex transceiver chips such as the 10 Mbps MAX3491 [100] ($2.96 each at 1,000-unit list price, more for a few) on custom boards, about $25–50 in all. Pairs of $12.50 half-duplex SparkFun breakouts also work but cost about $200 for 16. The hub still needs its own link to the computer, such as one more $3.90 Ethernet kit.

Advantages:

- Each leg has its own two wire pairs, so there is no arbitration and the timing is identical every cycle.
- The Teensy's hardware UART and DMA move the bytes; no network stack, so software latency is a few µs and very predictable.
- Thin, light cabling: two twisted pairs plus ground per leg.
- Differential signaling tolerates motor noise over several metres.
- Teensy 4.1 has 8 UARTs, so the hub can serve four legs with ports to spare.
- Low-cost transceiver chips; a USB-to-RS-485 adapter allows a laptop to monitor the bus.
- Full duplex: the hub can send commands while legs send state.
- No switch to power, buy or fail.

Disadvantages:

- Over ten times slower on the wire than Ethernet: 110 µs per state packet at 5 Mbaud, and the round trip is about 0.23 ms longer.
- 5 Mbaud is near the Teensy's UART ceiling (6 Mbaud is marginal), so there is little room for bigger packets or a 2 kHz loop.
- The hub becomes a relay: an extra hop, merge and split code to write, and a single point of failure in software as well as hardware.
- Common MAX485 modules are half-duplex and rated at 2.5 Mbit/s, so fast full-duplex chips on custom boards are likely required.
- Needs termination resistors, fail-safe biasing and a shared ground reference; mistakes cause intermittent errors.
- Framing, CRC checks and error resynchronization must be implemented by hand.
- Star wiring from the hub means four cable runs converging on one board.

#### Half-duplex RS-485, one shared bus — ●○○

**Cost:** 5 transceivers, $1–3 each as chips or $12.50 each as SparkFun breakouts ($62.50).

Advantages:

- Fewest wires: one twisted pair daisy-chained through the body.
- Lowest hardware cost; the same bus style as Dynamixel and Unitree actuators.
- Simple master-slave polling from the hub; straightforward to analyze.

Disadvantages:

- Polling four legs (command, reply and two turnarounds each) takes about 0.84 ms of every 1 ms cycle at 5 Mbaud.
- Legs are served one after another, so without the sync wire they also sample at different times.
- Bus turnaround timing (driver enable and disable) is difficult to tune at high baud rates.
- One stuck transmitter or broken wire takes down every leg at once.
- Termination and biasing still required.

#### CAN-FD, one shared bus — ●○○ at 1 kHz, ●●○ at 500 Hz

**Cost:** 5 × $3.95 Adafruit CAN Pal transceivers ($19.75, 5 Mbit/s data phase), plus a computer adapter: $54.95 Waveshare isolated 2-channel CAN-FD HAT [101] for a Pi, $35 CANable 2.0 [102] (CAN-FD support still in beta), or $347 PEAK PCAN-USB FD [103].

Advantages:

- Arbitration, CRC, automatic retransmission, error counters and bus-off handling are all in hardware.
- Multi-drop: one twisted pair through every node.
- Very noise-tolerant and proven in cars and industrial machines.
- The Teensy's FlexCAN hardware has receive mailboxes, a FIFO and a timestamp on every frame.
- Same skills and tools (`candump`, SocketCAN) as CAN actuators, so one bus type for the whole robot.
- SocketCAN on Linux is standard and simple to use from C++.
- Message IDs set priority, so an e-stop frame always wins arbitration.
- Hardware filters keep unwanted frames off the CPU.

Disadvantages:

- Shared bandwidth: the nine packets need 1.15–1.39 ms per cycle at 1 Mbit/s arbitration and 5 Mbit/s data, so 1 kHz does not fit; 500 Hz uses 58–69% of the bus.
- Only one of the Teensy's three CAN ports (CAN3) supports CAN-FD, and CAN actuators may need the other two.
- Frame sizes jump in steps (48, 64 bytes), so a 55-byte state uses a 64-byte frame.
- The computer needs an adapter. USB adapters add USB polling and driver delay, and the well-supported CAN-FD ones are expensive.
- Data rates above 5 Mbit/s need better transceivers and short, careful stubs.
- Bit timing, sample points and termination take tuning.
- Under load, lower-priority nodes wait for the bus, so jitter grows with traffic.

#### Classic CAN, one shared bus — ✗ at 1 kHz

**Cost:** same transceivers ($3.95 each) and adapters as CAN-FD; the $35 CANable 2.0 handles classic CAN at up to 1 Mbit/s.

Advantages:

- All of CAN's robustness, the least expensive adapters and the widest tool support.
- Fine for slow traffic such as battery, temperature and fault messages.

Disadvantages:

- Only 8 bytes per frame: one 55-byte state needs 7 frames, and all nine packets need 5.9–7.2 ms per cycle, so the bus tops out around 140–170 Hz.
- No room to grow; even 500 Hz does not fit.

#### USB from each Teensy to the computer — ●●○ to start on the bench

**Cost:** a powered 7-port USB 3 hub ($45 list, seen at $29.99 [104]) plus cables; no extra parts on the Teensy.

Advantages:

- No extra hardware: the Teensy's native 480 Mbit/s USB port is already there.
- Fastest path to initial development; each board appears as `/dev/ttyACM*` or a raw HID device.
- High bandwidth for streaming debug data and logs.
- Power and data on one cable during bench tests.
- Firmware uploads over the same cable.

Disadvantages:

- USB is polled by the computer: each transfer waits for the next 125 µs microframe, then passes through the Linux USB and serial drivers, so delay and jitter are harder to bound than on Ethernet.
- USB connectors are not built for vibration, and motor noise or static can cause a disconnect and re-enumeration in the middle of a stride.
- Not isolated: USB ties every leg's ground to the computer's ground, inviting ground loops with the motor supply.
- Usually shares the computer's USB controller and bandwidth with the depth camera.
- Needs udev rules so each leg keeps the same device name.
- No time synchronization of its own; the sync wire is still required.

#### EtherCAT — ●○○ for a research prototype, ●●● for a product

**Cost:** one LAN9252-based slave board per node, such as EasyCAT [105] at ≈$66 ex VAT (€59.50; ≈$80 or €72 incl. VAT), about $332–402 for five. The SOEM [106] master is free under GPLv3 for evaluation; its commercial license starts at ≈$547 (€490) per year plus a ≈$3,351 (€3,000) sign-up fee. The computer's Ethernet port becomes dedicated to EtherCAT, so the lidar needs a second port.

Advantages:

- Built for exactly this job: industrial motion control with hard real-time cycles; 1,000 digital I/O in about 30 µs, 100 servo axes at up to 10 kHz.
- Distributed clocks keep every node within well under 1 µs of each other, with no extra sync wire.
- Line topology: one cable daisy-chains through the legs, no switch.
- Each node reads and writes its data as the frame passes through, in hardware.
- Built-in diagnostics: the working counter in every frame flags any cycle in which a node missed its data.
- Many commercial servo drives speak EtherCAT, so it opens a path to industrial actuators.
- The master is software on a normal Ethernet port.

Disadvantages:

- About $66–80 per node (€59.50–72), or $332–402 for five, against $44.49 for the Ethernet jack kits and switch together.
- The Teensy has no EtherCAT controller; it talks to the LAN9252 over SPI, adding code and latency, and the EasyCAT is an Arduino-shield board that must be wired to a Teensy by hand.
- Steep learning curve: ESI device-description files, the INIT/PRE-OP/SAFE-OP/OP state machine, process-data mapping and EEPROM setup.
- SOEM's free version is GPLv3 and meant for evaluation; a product needs the paid license or another master.
- A dedicated network port for EtherCAT, so the lidar needs another (a ~$11–15 USB 3 gigabit adapter).
- Small hobbyist community compared with UDP.

#### SPI — ●○○

**Cost:** wires only for short runs; line drivers (for example RS-422 chips) for anything longer.

Advantages:

- Fast and simple: 10–30 MHz clocks move 55 bytes in 15–44 µs, full duplex, with DMA on both ends.
- Deterministic, because the master sets the clock.
- No protocol stack at all.

Disadvantages:

- Single-ended and meant for a few centimetres on one circuit board; motor noise corrupts it on cables.
- The Teensy has little library support as an SPI slave.
- From Linux user space, each `spidev` transfer costs tens of µs of overhead, and the SPI pins must be enabled in the device tree.
- One chip-select line per leg, and no error checking unless a CRC is added.

#### Wi-Fi or Bluetooth — ✗ for control

**Cost:** about $12–32 for an ESP32 board.

Advantages:

- No cables; fine for teleoperation, telemetry and a handheld remote.

Disadvantages:

- Delays of milliseconds with spikes of tens of ms and occasional dropouts.
- Shares the air with every other device; interference changes from room to room.
- Unsuitable for closing any control loop.

### 8.5 Latency budget

A latency budget allocates the time available in one control period among the steps of a round trip, so that the total can be checked against the period before hardware is built. Here the round trip runs from the sync edge, when the legs sample their sensors, to the moment each leg applies the new command computed from those samples. If the round trip is shorter than one period, the controller always acts on data that is at most one cycle old. Table XVI compares the recommended link with the RS-485 fallback. Wire times are calculated from frame sizes and bit rates; software times are estimates for a tuned PREEMPT_RT system. Teensy-side software times are estimates for a bare-metal network stack and should be re-measured under Zephyr. The actuator bus inside each leg is the same for both and is not included.

**TABLE XVI: Round-trip latency budget for one control cycle**

| Step | Ethernet, leg straight to computer (recommended) | RS-485 through the hub |
| --- | --- | --- |
| Sample sensors on the sync edge, take latest actuator replies | 20 µs | 20 µs |
| Pack and send on the Teensy | 10 µs | 10 µs |
| Leg → next stop on the wire | 15 µs (switch included) | 110 µs (to the hub) |
| Hub merges four legs and the IMU | — | 10 µs |
| Hub → computer | — | 30 µs |
| Linux receives and wakes the control thread | 20–50 µs | 20–50 µs |
| Estimator + balance controller | 100–300 µs | 100–300 µs |
| Linux sends commands | 10–30 µs | 10–30 µs |
| Computer → hub | — | 20 µs |
| Hub splits commands | — | 10 µs |
| Wire to the leg | 12 µs (switch included) | 80 µs |
| Leg unpacks and applies | 10 µs | 10 µs |
| **Round trip** | **197–447 µs** | **430–680 µs** |
| Spare time in a 1 ms cycle | 553–803 µs | 320–570 µs |

Both fit a 1 kHz loop with one cycle of delay. Ethernet saves about 0.23 ms per cycle, which is room for a heavier controller. A 2 kHz loop needs the whole round trip under 0.5 ms: Ethernet leaves about 350 µs for the controller, RS-485 only about 120 µs. The actual value should be measured by toggling a pin on a leg at the sync edge and again when the command is applied, and reading the interval on an oscilloscope.

**Recommended Ethernet tuning:**

- Static IP addresses and permanent ARP entries (`ip neigh add <ip> lladdr <mac> dev eth0 nud permanent`) should be configured, so that no packet waits for address resolution.
- Interrupt coalescing should be disabled on the computer's network port (`ethtool -C eth0 rx-usecs 0`, where the driver allows it), since coalescing can hold packets for tens of µs.
- On PREEMPT_RT, the network interrupt thread should run at a real-time priority above the control thread and be kept off other busy cores.
- All five packets should be read with one `recvmmsg` call; the controller waits until all five arrive or a deadline passes, then runs with the newest data available.
- Energy-Efficient Ethernet should be disabled where the hardware allows it (`ethtool --set-eee eth0 eee off`), since link wake-up adds delay.
- The lidar should send unicast to the computer's address, since broadcast traffic would flood every Teensy port.
- If lidar bursts add measurable jitter, the lidar should move to a USB 3 gigabit adapter (~$11–15), or a managed switch with traffic priority should be used.
- On the Teensy, a static IP should be used and the network stack should never be called from inside an interrupt; the sync interrupt should wake a high-priority Zephyr thread, for example through a semaphore, and that thread sends the packet.

### 8.6 Time synchronization

Each processor keeps time with its own quartz crystal oscillator, and no two crystals run at exactly the same frequency; a typical tolerance is about ±20 parts per million (ppm). Two boards that never re-synchronize can therefore drift apart by up to 40 µs every second, which would misalign the legs' measurements within seconds. A time-synchronization method corrects this drift, either by distributing a common timing signal or by exchanging timestamped messages and estimating each clock's offset. Methods differ in accuracy, hardware cost, and whether they provide absolute world time (UTC) or only agreement between boards. The robot requires its boards to agree with each other, not with absolute world time; a pulse every millisecond limits drift to about 40 ns between pulses. Table XVII compares the methods.

The recommended method is the hub's 1 kHz sync wire, with the pulse number (`tick`) carried in every packet. PTP can be added later to eliminate the wire or to place the lidar on the same clock.

**TABLE XVII: Time-synchronization methods**

| Method | Cost | Agreement between boards | Gives world time? | Rating |
| --- | --- | --- | --- | --- |
| Sync wire from the hub | ~$0 | Tens of ns (6.7 ns timer steps plus about 5 ns of cable delay per metre) | No | ●●● |
| PTP (IEEE 1588) over the leg Ethernet | $0 in parts; requires implementation effort | Sub-µs with hardware timestamps; worse through a switch that does not support PTP | Optional | ●●○ |
| Software timestamps over UDP (NTP-style ping-pong) | $0 | Tens of µs (estimate), limited by software jitter | No | ●●○ for logs |
| NTP or chrony to a development laptop | $0 | Around a millisecond over Wi-Fi | Yes | ●●○ for logs |
| GPS pulse-per-second | $76.50 [107] (SparkFun NEO-M9N, 30 ns pulse accuracy) | ~30 ns to UTC, outdoors only | Yes | ●○○ |
| GPS-disciplined oscillator | ≈$173–446 net (€155–399) [108] (Leo Bodnar; 1 PPS output from ≈$251) | Lab-grade reference | Yes | ✗ |
| Chip-scale atomic clock | Microchip SA65 [109], quote only; the first such clock launched at about $1,500 in 2011 [110] | Drifts less than 0.9 ppb per month; under 295 mW [111] | Holds time for days without GPS | ✗ |

**Sync-wire operation:**

1. The hub's timer toggles an output pin every 1 ms by output compare, with no software in the timing path.
2. Each leg's timer captures the edge by input capture and starts its sensor reads with DMA or a top-priority interrupt.
3. Each leg counts pulses and puts the count in the `tick` field of every packet, so the computer groups packets by tick.
4. If pulses stop for 3–5 ms, the legs fall back to their own timers, switch to damping and set a fault flag.
5. The hub sends its tick with the IMU packet. The computer fits a running line between tick and its own clock, which puts camera and lidar timestamps on the same time base.

The sync signal should run on a twisted pair with its ground, or be driven differentially with an RS-485 transceiver at each end, so that motor noise cannot produce a false edge. Input-pin hysteresis should be enabled.

#### Sync wire (recommended) — ●●●

Advantages:

- Costs nothing but one wire.
- Hardware does the work (output compare at the hub, input capture at each leg), so software delays never touch the timing.
- Every leg samples at the same instant, which is the property the estimator requires.
- Works with any link (Ethernet, RS-485, CAN, USB) and on any microcontroller with a timer.
- Doubles as a heartbeat: no pulses means the hub or wiring failed.
- Not affected by network load.

Disadvantages:

- One more wire to route to each leg, and a single-ended wire is susceptible to motor noise.
- Gives a shared tick, not absolute time; the computer maps ticks to its clock in software.
- The computer is not on the wire, so its own timestamps are only as good as that mapping (tens of µs).
- The hub is a single point of failure for timing (legs fall back to their own timers).

#### PTP (IEEE 1588) — ●●○

Advantages:

- No extra wires; runs over the existing Ethernet.
- A true shared clock with absolute time, not merely a tick.
- Hardware timestamps on the Teensy's Ethernet MAC and on STM32H7 chips; MCU stacks such as flexPTP [112] report better than 100 ns.
- Standard on Linux (`ptp4l`), and the Livox Mid-360 accepts PTP, so the lidar can share the clock.

Disadvantages:

- No maintained, ready-made PTP library for the Teensy; QNEthernet's IEEE 1588 API has not been released [113], and Zephyr's PTP support has not been evaluated with the Teensy's Ethernet driver, so PTP may have to be written against the hardware.
- Low-cost switches are not PTP-aware, and their queueing delays reduce accuracy.
- The computer's network port needs hardware timestamping for good results (check with `ethtool -T`).
- Synchronizes clocks but not sampling; each sample must still be scheduled from the synchronized clock.
- More moving parts: a clock-servo loop, path-delay measurement and master selection.

#### Software timestamps and NTP — ●●○ for logs

Advantages:

- Free, no hardware, works over any link including Wi-Fi.
- Sufficient to align logs from the robot and a development laptop.

Disadvantages:

- Limited by software jitter: tens of µs on a wired link, about a millisecond over Wi-Fi.
- Not good enough to align samples across legs.

#### GPS pulse-per-second — ●○○

Advantages:

- World time (UTC) to about 30 ns outdoors, for $76.50.
- Lines up logs between several robots or with external recordings.
- The Livox Mid-360 accepts GPS time [114].

Disadvantages:

- Requires open sky; unusable indoors, where most testing takes place.
- The antenna must be mounted on top of the robot with a clear view of the sky.
- Adds nothing to leg-to-leg agreement that the sync wire does not already give.

#### GPS-disciplined oscillator and chip-scale atomic clock — ✗

Advantages:

- A GPSDO is an excellent bench reference for testing other clocks.
- A chip-scale atomic clock keeps absolute time for days without GPS; it is built for satellites, military radios and underwater gear.

Disadvantages:

- About $173–446 (€155–399) for a GPSDO; the atomic clock is quote-only and costs far more.
- Both solve a problem this robot does not have: its boards need to agree with each other, which the sync wire achieves at no cost.

### 8.7 Timing hardware in the microcontrollers

A microcontroller measures time with hardware counters clocked from its oscillator, and the counter clock sets the timing resolution: a 150 MHz timer advances every 6.7 ns. Precise timing therefore comes from these hardware timers, not from software speed. A timer can record the count at which an input edge arrives (input capture) or switch an output pin when the count reaches a set value (output compare), with no CPU involvement, so interrupt latency does not affect the result. Some MCUs also timestamp Ethernet frames in hardware, which enables network clock synchronization with IEEE 1588 (PTP). Table XVIII compares these features across the candidate boards.

**TABLE XVIII: Timing hardware in the candidate microcontrollers**

| Board | Core clock (cycle counter step) | Finest timer step | Capture / compare | Ethernet timestamps | Notes | Rating |
| --- | --- | --- | --- | --- | --- | --- |
| Teensy 4.1 | 600 MHz (1.67 ns; `ARM_DWT_CYCCNT` wraps every 7.16 s) | 6.7 ns (150 MHz timers) | Yes: QuadTimer, FlexPWM, GPT; XBAR routes signals between peripherals; DMA on timer events | IEEE 1588 timer in the Ethernet MAC; no ready-made PTP library | FlexCAN timestamps every frame | ●●● |
| STM32 Nucleo-H753ZI | 480 MHz (2.1 ns) | 2.1 ns (high-resolution timer); 4.2 ns on general timers | Yes | Yes, with PTP stacks such as flexPTP | On-board debugger | ●●● |
| STM32 Nucleo-G474RE | 170 MHz (5.9 ns) | 184 ps (high-resolution timer) | Yes | No Ethernet | Best for motor-drive PWM | ●●○ |
| Raspberry Pi Pico 2 (RP2350) | 150 MHz (6.7 ns) | 6.7 ns (PIO reads pins every cycle) | Through PIO and PWM | No Ethernet | PIO can implement custom sync and serial links | ●●○ |
| ESP32-S3 | 240 MHz (4.2 ns) | 12.5 ns (80 MHz timers) | Yes (MCPWM capture) | No Ethernet controller | Wi-Fi interrupts add jitter | ●○○ |
| ATmega328P (Arduino Uno) | 16 MHz (62.5 ns) | 62.5 ns | Yes (Timer1 input capture) | No | Even this can follow a 1 kHz sync wire | ●○○ |

The Cortex-M7 enters an interrupt in 12 cycles, about 20 ns at 600 MHz; on the Teensy, peripheral bus delays and application code add more, so latency should be measured with a GPIO pin and an oscilloscope.

**Applicability to other microcontrollers:** any board with input capture and output compare can run the sync wire, down to a $5 Pico 2 or an Arduino Uno. The Teensy's advantages are the 600 MHz core for the leg math, Ethernet with timestamp hardware, and three CAN ports on one $31.50 board.

### 8.8 Required timing resolution

Timing requirements in the robot span about six orders of magnitude, from nanoseconds for signal edges to milliseconds for perception, and each level is delivered by a different mechanism. Hardware peripherals act within nanoseconds without software involvement; interrupt handlers on a microcontroller respond within microseconds; a real-time Linux thread meets deadlines within tens of microseconds; and ordinary software runs at millisecond scale. Matching each function to the least expensive mechanism that meets its requirement avoids paying for precision the robot cannot use. Table XIX summarizes the levels, what provides them and where the robot uses each.

**TABLE XIX: Timing levels and their uses on the robot**

| Timing level | Typical jitter | What delivers it | Extra cost | Use on the robot |
| --- | --- | --- | --- | --- |
| Nanoseconds | 1–100 ns | Timer capture and compare, DMA, PWM hardware, the sync wire, FPGA logic | $0 in every MCU here; FPGA boards $129–349 | Sample alignment, PWM, encoder edges |
| Below a few µs | ~0.02–5 µs | Interrupts on the Teensy, under Zephyr or bare metal | $0 | Leg control loop at 1–2 kHz |
| Tens of µs | 10–100 µs | PREEMPT_RT Linux thread; Xenomai 4 measured 7.7 µs worst case | $0 | Balance loop on the computer |
| Milliseconds | 1 ms and worse | Stock Linux, USB, Wi-Fi, neural-network inference | $0 | Perception, planning, telemetry |

**Value of nanosecond-level timing on the central computer:** none. No operating system provides nanosecond control loops on a general-purpose computer, and the robot could not exploit one: actuator buses take tens to hundreds of µs per frame, sensors sample at kilohertz rates, and the legs respond mechanically in milliseconds. Nanosecond resolution matters only for when data are sampled and timestamped, and every microcontroller evaluated already provides that in hardware at no cost. The budget is better spent on actuators; a faster computer increases perception throughput but does not reduce control latency.

### 8.9 Keeping ML and DSP off the control path

- The 1 kHz control thread never waits for neural networks, perception or logging. It takes the newest result if there is one and otherwise keeps using the last.
- Neural networks output targets (footholds, a terrain height map, a velocity command), never motor torques.
- Every result carries the timestamp of the sensor data it came from. The control thread ignores results older than a limit, such as 200 ms, and falls back to a blind gait at reduced speed.
- Perception and neural networks run at normal priority, on cores outside the isolated control cores, and on the GPU where possible.
- Small results pass through a lock-free latest-value mailbox (below), and images and point clouds pass between processes through iceoryx2 (section 7.4).
- DSP that one leg needs (filters, velocity estimates, contact detection, small FFTs on motor current) runs on that leg's MCU with CMSIS-DSP. Body-wide or heavy DSP, such as sound direction finding, runs in an ordinary computer thread.

```cpp
#include <atomic>
#include <cstdint>

// Triple buffer: one writer thread (e.g. neural network), one reader thread (control).
// Neither side ever blocks; the reader always gets the newest complete value.
template <typename T>
class LatestValue {
public:
    void write(const T& value) {                     // writer thread only
        buf_[back_] = value;
        const uint8_t old = mid_.exchange(back_ | kFresh, std::memory_order_acq_rel);
        back_ = old & kIndex;
    }

    bool read(T& out) {                              // reader thread only
        if (!(mid_.load(std::memory_order_relaxed) & kFresh)) return false;  // nothing new
        const uint8_t old = mid_.exchange(front_, std::memory_order_acq_rel);
        front_ = old & kIndex;
        out = buf_[front_];
        return true;
    }

private:
    static constexpr uint8_t kIndex = 0x3, kFresh = 0x4;
    T buf_[3]{};
    uint8_t back_ = 0, front_ = 1;                   // owned by writer / reader
    std::atomic<uint8_t> mid_{2};                    // shared slot
};
```

---

## 9. Perception sensors

### 9.1 Depth cameras

A depth camera measures the distance to every pixel in its view and outputs a depth image, which the robot uses to find footholds and obstacles. Three principles are common. Stereo cameras match features between two offset images and compute distance by triangulation; active stereo adds an infrared pattern projector so that featureless surfaces still produce matches. Time-of-flight (ToF) cameras measure the travel time of modulated infrared light, giving dense depth at short range but often performing poorly in direct sunlight. Neural stereo, used by the ZED cameras, estimates depth with a neural network and requires a GPU. Table XX compares the candidates by cost, method, range, resolution, built-in IMU and software support.

The RealSense D435i is the recommended camera: a low-risk choice with the largest user community and an open-source C++ SDK. The Orbbec Gemini 335 offers better value: lower cost, longer range, and suitability for indoor and outdoor use. Both include an IMU and global-shutter depth sensors, which matter on a robot that vibrates as it walks.

**TABLE XX: Depth cameras**

| Camera | Cost | Depth method | Range | Depth resolution | IMU | Interface and C++ SDK | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Orbbec Gemini 335 [115] | $264 list; $304 incl. US tariffs [116] | Active + passive stereo | 0.1–20 m | 1280×800 @ 30 fps | Yes | USB 3, Orbbec SDK | Lowest cost of the leading options; long range; works in sunlight; dust-rated; light (97 g) | Smaller user community than RealSense; price rises with US tariffs | ●●● |
| RealSense D435i [117] | $351.11 (in stock); resellers up to $550 [118] | Active IR stereo | ~0.2–10 m, best under 3 m | 848×480 @ 90 fps, 1280×720 @ 30 fps | Yes | USB 3, librealsense (open source) | Largest body of examples and drivers; open-source SDK; 90 fps mode | Best accuracy only under 3 m; supplier changed when RealSense became independent of Intel in July 2025 [119] | ●●● |
| Orbbec Gemini 335L [120] | $359 list | Active + passive stereo, 95 mm baseline | Longer than the 335 | 1280×800 @ 30 fps | Yes | USB 3, Orbbec SDK | IP65; global-shutter color; better at 2–6 m | Higher cost than the 335 | ●●○ |
| Luxonis OAK-D Pro W | $449 [121] | Active stereo + IR night light | Medium | 1280×800 | Yes | USB 3, DepthAI (C++ and Python) | Runs neural networks on the camera, so a smaller computer can cope; very wide view; IR illumination | Higher cost; medium range | ●●○ |
| Stereolabs ZED 2i [122] | $499 | Passive stereo + neural depth | Up to 20 m | Up to 2208×1242 | Yes, plus magnetometer and barometer | USB 3, ZED SDK needs an NVIDIA GPU | IP66; excellent outdoors; extra magnetometer and barometer | ZED SDK requires an NVIDIA GPU, so Jetson only | ●●○ with Jetson |
| Stereolabs ZED Mini [122] | $399 | Passive stereo | 0.1–15 m [123] | 2208×1242 @ 15 fps | Yes | USB-C, NVIDIA GPU required | Lightest ZED (63 g) | Requires an NVIDIA GPU; 15 fps at full resolution | ●●○ with Jetson |
| Stereolabs ZED X Mini | from $549 [124] + capture card | Global-shutter stereo | 0.08–12.5 m | 1920×1200 | Yes | GMSL2, Jetson only | Most vibration-proof; global-shutter stereo | GMSL2 needs a capture card and extra cabling; Jetson only | ●○○ |
| Luxonis OAK-D Lite | $149.95 list [125] (discontinued at SparkFun) | Passive stereo + on-camera AI | Short to medium | 640×480 | Varies | USB-C, DepthAI | Lowest-cost stereo option; on-camera AI | Struggles on blank walls and floors; low resolution; discontinued at SparkFun | ●○○ |
| Orbbec Femto Bolt [126] | $418 | Time of flight | 0.25–5.5 m | 1024×1024 @ 15 fps | Yes | USB-C, Orbbec SDK | Dense time-of-flight depth | Indoor only; heavy (335 g) | ✗ |
| Arducam ToF [127] | $49.99 | Time of flight | 2 m or 4 m modes | 240×180 @ 30 fps | No | MIPI CSI (Raspberry Pi, Jetson) | Low-cost close-range foothold or obstacle sensor | No IMU; low resolution; short range | ●○○ as a second sensor |

Also in the RealSense family: the D457 (GMSL2, IP65, $499 list [128]) and the D405 for 7–50 cm close range.

### 9.2 Lidar operating principles and types

A lidar (light detection and ranging) measures range by emitting near-infrared laser light and timing its return, either as a short pulse (pulsed time of flight) or as a frequency-modulated continuous wave (FMCW), whose returning signal also encodes the target's velocity [129]. Lidars are further classified by how they steer the beam across the scene: mechanical spinning heads, rotating mirrors, microelectromechanical (MEMS) mirrors, flash illumination without scanning, and optical phased arrays (OPA) that steer the beam electronically [129][130]. The steering method sets the field of view, the point pattern, the number of moving parts and the cost: spinning units cover 360° horizontally with a high signal-to-noise ratio but wear and are larger, whereas solid-state designs are smaller and less costly to produce but cover a narrower field [130]. Most low-cost lidars operate at 905 nm, where inexpensive silicon detectors work, while 1550 nm lidars need indium gallium arsenide (InGaAs) detectors but may emit about 20 times more power within eye-safety limits, which extends their range [129][130]. Livox lidars scan in a non-repetitive pattern that covers more of the field of view the longer points are accumulated, whereas multi-line spinning lidars leave fixed gaps between their scan lines however long they scan [131]. Table XXI compares these types for localization on a walking robot.

A 3D lidar with a wide vertical field of view and a built-in IMU should be used, in one of two architectures: a rotating-mirror hemispherical scanner such as the Unitree L2, or a non-repetitive scanner such as the Livox Mid-360. Both are Class 1 eye-safe units costing $419–979 (section 9.4), and both cover 360° horizontally, which gives scan matching structure on every side of the robot. Multi-beam spinning lidars are the runner-up: mature and supported by every mapping package, but heavier, more power-hungry and, at research grade, sold by quotation. A 2D lidar is unsuitable as the main sensor because its single scan plane tilts with the body. The remaining types also fall short for this robot: MEMS and flash lidars have limited fields of view and range, OPA lidars are not yet commercially available, and FMCW lidars depend on high-quality lasers with a long coherence length [129].

**TABLE XXI: Lidar types**

| Type | Typical cost | Beam steering | Field of view | Point pattern | Advantages | Disadvantages | Examples in this study | Rating for this robot |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2D triangulation | ~$116 | Spinning head; range from the position of the returned spot on an image sensor | 360° in one plane | One fixed scan line | Lowest cost; simple serial output | Range error grows with distance; 12 m class range; the single plane tilts with the body | RPLIDAR A1M8 | ●○○ |
| 2D time of flight | ≈$148–770 | Spinning head; pulsed time of flight | 360° in one plane | One fixed scan line | Longer range than triangulation (30–40 m for the RPLIDAR S2 and S3); some are read through a plain UART | The single plane tilts with the body; 4,500–32,000 points/s | LD19, RPLIDAR S2 and S3 | ●○○ |
| 3D multi-beam spinning | Quote only; used research-grade units ~$2,200–6,000 | Rotating head carrying 32–128 laser channels [132] | 360° × 90° for the Ouster OS0 | Fixed lines repeated every rotation | Mature; high signal-to-noise ratio over a wide field [129]; supported by every lidar mapping package | Moving parts wear and limit life; larger and costlier [130]; fixed gaps between lines; 14–20 W and at least 430 g for the Ouster OS0 [132] | Ouster OS0 | ●●○ |
| Rotating-mirror hemispherical | $419 | Brushless rotating-mirror scanning with time-of-flight ranging [133] | 360° × 96° | Hemispherical sweep | Lowest cost and widest vertical field of the 3D lidars evaluated; 0.05 m blind zone; built-in IMU [133] | 64,000 effective points/s, so scans are sparse at range; 15 m range at 10% reflectivity; covers the hemisphere above its base, so it is tilted forward to see the ground ahead | Unitree L2 | ●●● |
| Non-repetitive scanning (hybrid solid-state) | ≈$825–979 | Livox scanning optics with a pattern that does not repeat between frames [131] | 360° × 44–59° | Coverage grows with accumulation time [131] | No fixed gaps as points accumulate; 200,000 points/s, 40 m at 10% reflectivity, IP67 and PTP for the Mid-360 [134] | A single 100 ms frame is sparse and irregular; some mapping packages, such as LIO-SAM, support only mechanical spinning lidars [135] | Livox Mid-360 and Mid-360L | ●●● |
| MEMS mirror | Not evaluated | A microelectromechanical mirror steers the beam; the scan path can be changed in operation [129] | Limited [130] | Programmable raster | Near-solid-state; small and low cost in volume [130] | Limited field of view and range [130]; still has moving parts [129] | None | ●○○ |
| Flash | Not evaluated | No scanning: one diffused laser pulse lights the whole scene, imaged by a detector array [129] | Limited [129] | Whole frame at once | Truly solid-state; no motion distortion within a frame [129]; very small and low cost [130] | Range usually below 100 m and suited to indoor or mid-distance use, because eye-safety limits spread one pulse over the whole scene [129][130] | None | ●○○ |
| Optical phased array (OPA) | Not available | Electronic beam steering with no moving parts [129] | — | — | Fully solid-state | Still experimental, with no commercial product at the time of the cited reviews [129][130] | None | ✗ |
| FMCW (coherent) | Not evaluated | Coherent ranging, combined with any steering method | Varies | Varies | Measures the range and radial velocity of every point; resists sunlight and interference from other lidars; needs less emitted power [129] | Requires high-quality lasers with a long coherence length [129] | None | ✗ for now |

### 9.3 Lidar requirements for localization and mapping

Localization is the estimation of the robot's position and orientation in a map, and lidar supports it in two ways: lidar odometry, which aligns each new scan with recent scans to track motion, and map-based localization, which aligns scans with a map built earlier. Both rely on scan registration, typically a variant of the iterative closest point (ICP) algorithm, which succeeds only if each scan contains enough well-distributed structure, such as walls, poles and ground, measured at known times. A walking robot adds two difficulties: the body pitches and rolls with every step, and each scan is collected over tens of milliseconds while the sensor moves, so every point must be corrected to a common instant, a step called deskewing, using an IMU or a motion model [136][137]. At an assumed body rotation rate of 1 rad/s, a 10 Hz scan rotates 0.1 rad between its first and last points, which displaces points 10 m away by up to 1 m if they are not deskewed (calculated). The minimum values below follow from these needs; they are engineering estimates for indoor and campus-scale operation, not vendor specifications. Table XXII compares each requirement, its purpose and its effect on cost with what the two leading lidars provide.

The Unitree L2 meets most of the minimum requirements at the lowest cost, $419, with three gaps: it publishes no IP rating or IMU rate, it synchronizes its clock to the host only in software through its SDK rather than through PTP, and its C++ SDK is supplied as precompiled libraries for Linux on x86-64 and Arm64 only, so lidar code cannot be run against the live sensor on Windows [138]. The Livox Mid-360, the runner-up, meets every requirement with margin, including PTP time synchronization, a configurable IMU rate of 50–500 Hz, IP67 sealing and an MIT-licensed SDK for Linux and Windows [139][140]. The L2 is adequate for indoor development, where its lower point rate and range matter least; the Mid-360 should replace it once the robot works outdoors or the lidar must share the PTP clock of section 8.6.

**TABLE XXII: Lidar requirements for localization and mapping, with the two leading lidars**

| Requirement | Minimum for this robot (estimate) | Why it matters | Cost impact | Unitree L2 | Livox Mid-360 |
| --- | --- | --- | --- | --- | --- |
| Dimensions and horizontal field | 3D, 360° | Registration needs structure on every side to fix position and heading; a 2D plane tilts with the body | The lowest-cost 3D lidar costs $320 more than the lowest-cost 2D lidar (section 9.4) | 360° × 96° [133] | 360° × 59° [134] |
| Vertical field | 40° or more, reaching below the horizontal | Ground points constrain height, pitch and roll; upper points capture ceilings and building edges | Wider fields need more channels or a hemispherical scanner | 96°, including 6° in its negative-angle mode [133] | −7° to 52° [134] |
| Range at 10% reflectivity | 15 m indoors; 30 m outdoors | Dark or distant surfaces return weak signals, and open areas need range to find structure | Range costs laser power, detector sensitivity or 1550 nm optics [129] | 15 m; 30 m at 90% [133] | 40 m; 70 m at 80% [134] |
| Minimum range (blind zone) | 0.1 m or less | Nearby obstacles must be measured, and points on the robot's own legs must be detected so that they can be removed | Small | 0.05 m [133] | 0.1 m [134] |
| Point rate | 50,000 points/s or more | Gives at least 5,000 points per 0.1 s scan for registration after filtering | Rises with channel count and price | 64,000 effective, 128,000 sampled [133] | 200,000 [134] |
| Range precision | 3 cm (1σ) or better | Registration error and map thickness grow with range noise | Small among current sensors | ≤ 2.0 cm accuracy [133] | ≤ 2 cm (1σ) at 10 m [134] |
| Per-point timestamps | Required | Deskewing needs the capture time of every point | None; software support matters more | Time step between points in every packet [138] | Packet timestamp and point interval in every packet [139] |
| Built-in IMU | Required, fixed to the optics | Lidar–inertial odometry fuses the two, and a shared housing removes most extrinsic calibration | Small | 3-axis accelerometer and gyroscope, rate not published [133]; fixed offset to the lidar given in the SDK [138] | ICM-40609, 50–500 Hz [134][139] |
| Time synchronization | Hardware synchronization to the robot clock (PTP or PPS) | Lidar, camera, IMU and leg data must share one time base (section 8.6) | PTP-capable units cost more | Software synchronization to the host clock through the SDK [138] | IEEE 1588 PTPv2, gPTP and GPS [134][139] |
| Interface and data rate | 100 Mbit/s Ethernet with UDP | Fits the robot's switch (section 8) | None | Ethernet UDP or UART; ≈1.8–3.5 Mbit/s (section 9.5) | 100BASE-TX; ≈23 Mbit/s (section 9.5) |
| Power and supply | 10 W or less from the battery bus | The lidar shares the battery with twelve motors | Small | 10 W; 13 W peak while self-heating; voltage not published [133] | 6.5 W average; 9–27 V [134] |
| Mass | 300 g or less | Mass on top of the body raises the center of mass | Small | 230 g [133] | 265 g [134] |
| Environment | Rated for 100 klx sunlight; IP65 or better outdoors | Outdoor work, dust and rain | Sealing adds cost | Anti-glare above 100 klx; IP rating not published [133] | Specified at 100 klx; IP67 [134] |
| Eye safety | Class 1 (IEC 60825-1) | Safe around people without access controls | None at these power levels | Class 1 [133] | Class 1, 905 nm [134] |
| Host software | Documented C++ SDK without ROS, on Linux and preferably Windows | Plain C++ in VS Code on both systems (section 10) | None; both SDKs are free | C++ SDK, BSD-3; precompiled for Linux x86-64 and Arm64 only [138] | Livox-SDK2, MIT; Linux and Windows 10/11 [140] |

### 9.4 Lidar products

The lidars in Table XXIII are commercially available units suited to a robot of this size, covering the types in section 9.2 from 2D time-of-flight scanners to research-grade spinning lidars. A 2D lidar scans a single plane, while a 3D lidar scans many planes or a non-repetitive pattern to cover a vertical field of view. The units differ in field of view, range at a given surface reflectivity, point rate, minimum range and whether an IMU is built in for motion compensation. Point rate sets the density of the map, and the vertical field of view determines whether the ground near the robot is visible. Table XXIII compares 2D and 3D lidars for a walking robot against the requirements in section 9.3.

A 3D lidar with a built-in IMU is required, and the Unitree L2 is recommended. A walking quadruped pitches and rolls with every step, so a 2D lidar's single scan plane repeatedly tilts into the floor or the sky and its maps smear. The Unitree L2 at $419 offers the best value; the Livox Mid-360 at $979 is the common choice on legged robots, with more range and points, and it should replace the L2 for outdoor work or when PTP time synchronization is needed (section 9.3).

**TABLE XXIII: Lidars**

| Lidar | Cost | Type | Field of view | Range | Points / s | Built-in IMU | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Unitree 4D LiDAR L2 [133] | $419; $477.80 incl. US tariffs [141] | 3D, hemispherical | 360° × 96° | 30 m at 90% reflectivity, 15 m at 10% | 64,000 effective (128,000 sampled) | Yes | Lowest-cost 3D option; wide vertical field; 0.05 m blind zone; Ethernet (UDP) and TTL UART, so a Teensy can read it too | Shorter range on dark surfaces; 10 W; price rises with US tariffs | ●●● |
| Livox Mid-360 [142] | $979 list | 3D, hybrid solid-state | 360° × 59° | 40 m at 10%, 70 m at 80% [143] | 200,000 | Yes | Common on legged robots; 200,000 points/s; 40 m range on dark surfaces; accepts PTP (IEEE 1588) and GPS time [134] | More than twice the cost of the L2; 0.1 m minimum range | ●●● |
| Livox Mid-360L [144] | Not published by Livox; ≈$825 (€739) at one reseller | 3D, hybrid solid-state | 360° × 44° | 45 m at 10% | 100,000 | Not listed | Lower-cost Mid-360 variant | Half the points and less upward view; no official price | ●●○ |
| Hesai JT16 [145] | $559 on sale, $863.99 regular [146] | 3D, 16-channel | 360° × 40° (0° to 40°, upward only) | 30 m at 10% reflectivity; 0.15 m minimum | 48,000 | Not listed | Very small (200 g, 4.3 W); shipped in high volume on robot lawn mowers | Field of view points upward only, so it must be tilted to see the ground; lower point rate | ●●○ |
| RoboSense Airy [147] | $1,099 | 3D, 96 beams, hemispherical | 360° × 90° | 30 m at 10% | Not listed | Not listed | IP67; ±1 cm accuracy; lists quadruped robots as a target use | Highest list price of the compact 3D options | ●●○ |
| RoboSense Airy Lite [148] | $779 (backorder) | 3D, compact | 360° × 45° | 30 m at 10% | Not listed | Not listed | IP67; compact (235 g) | Narrower vertical field; backordered | ●○○ |
| Ouster OS0-32 / OS0-128 [132] | Quote only; used units ~$2,200 [149] to ~$6,000 [150] | 3D, digital spinning, 32–128 channels | 360° × 90° | Short range | Up to 5,242,880 (128 channels) | Yes, 100 Hz | Research-grade; wide vertical field; built-in IMU; PTP | Quote-only pricing; 14–20 W and at least 430 g; up to 254 Mbit/s, so it needs gigabit Ethernet | ✗ |
| Slamtec RPLIDAR C1 [151] | $99 | 2D | 360° | 12 m | Not listed | No | Lowest-cost option; adequate for a flat-floor test cart | 2D scan plane tilts as the robot walks | ●○○ |
| Slamtec RPLIDAR A1M8 [152] | ~$116 | 2D, triangulation | 360° | 12 m | 8,000 | No | Low cost | 2D; older triangulation design | ●○○ |
| LDROBOT LD19 / STL-19P [153] | ≈$148 (A$209.95) | 2D, time of flight | 360° | 12 m | 4,500 | No | Plain 230,400-baud UART: a Teensy can read it directly | 2D; low point rate | ●○○ |
| Slamtec RPLIDAR S2 [152] | ~$584 | 2D, time of flight | 360° | 30 m | 32,000 | No | Long-range 2D | Still has the 2D tilt problem | ●○○ |
| Slamtec RPLIDAR S3 [152] | ~$770 | 2D, time of flight | 360° | 40 m | 32,000 | No | IP65 outdoor 2D; longest 2D range | Still has the 2D tilt problem; highest 2D cost | ●○○ |

**Mounting guidelines:**

- The depth camera is mounted low on the nose, tilted down about 30°, so it views the ground 0.3–2 m ahead for foot placement.
- The 3D lidar is mounted on top of the body, toward the front, with nothing above its window. A lidar whose field ends 7° below the horizontal, such as the Mid-360, mounted level at an assumed height of 0.35 m sees the ground only beyond about 2.9 m (calculated); tilting it forward brings the ground closer at the cost of view behind the robot. A hemispherical lidar such as the L2 is tilted forward for the same reason.
- Points that fall on the robot's own legs and body are removed with a crop box before registration, and the lidar-to-body transform is measured once and stored with the calibration.
- Sensor choice depends on the computer: ZED cameras require an NVIDIA GPU, and the PYNQ-Z2 offers only USB 2.0, which cannot supply the bandwidth of any USB 3 depth camera evaluated.
- Every camera frame, point cloud and IMU sample is timestamped against one clock (section 8.6), and the sensor IMUs and the body IMU feed the same estimator.

### 9.5 Lidar data rates and resolution

A lidar's output is described by its point rate, the number of range measurements per second, and by the format in which each point travels over the network. Together they set the bandwidth the link must carry, the storage needed to record data for later testing, and the computing load of filtering and registration on the central computer. Angular resolution, the angle between neighboring points, sets the smallest feature a scan can resolve: points spaced 1° apart are 17 cm apart on a surface 10 m away (calculated). In a multi-beam spinning lidar the vertical spacing is fixed by the number of channels, whereas a non-repetitive scanner fills its field more densely the longer points are accumulated [131]. Table XXIV compares the candidates by data rate, recorded volume and average point spacing, all calculated from each vendor's packet format or published data rate; the spacing assumes that points spread evenly over the field of view, which no real pattern does exactly, so it indicates scale rather than guaranteed resolution.

Data volume does not constrain the choice between the two leading lidars, and handling it adds no cost: the L2 needs about 2–4 Mbit/s and the Mid-360 about 23 Mbit/s, well within one 100 Mbit/s switch port and the computer's gigabit link, and an hour of recording occupies about 1–10 GB. The Mid-360 should use its default 32-bit Cartesian format, with millimetre resolution; its 16-bit format, with centimetre resolution, cuts the data rate to 13.4 Mbit/s if recording space becomes scarce. A research-grade 128-channel spinning lidar, by contrast, produces up to 254 Mbit/s and requires a gigabit port of its own [132].

**TABLE XXIV: Lidar data rates, recorded volume and point spacing (calculated)**

| Lidar | Cost | Points / s | Network format | Data rate | Recorded per hour | Points per 0.1 s frame | Average spacing at 10 m in one frame | Rating (data load) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| LDROBOT LD19 (2D) [153] | ≈$148 | 4,500 | Serial bytes on a 230,400-baud UART | ≤0.23 Mbit/s (line rate) | ≤0.08 GB | 450 | 14 cm along its single plane | ●●● |
| Unitree L2 [133] | $419 | 64,000 effective; 128,000 sampled | 1,036-byte UDP packets, each with up to 300 points of 16-bit range and 8-bit intensity [138] | 1.8–3.5 Mbit/s | 0.8–1.6 GB | 6,400 | 33 cm | ●●● |
| Livox Mid-360L [142] | ≈$825 | 100,000 | As for the Mid-360 | 11.5 Mbit/s | 5.2 GB | 10,000 | Not calculated; vertical angles not published | ●●● |
| Livox Mid-360 [134] | $979 | 200,000 | UDP packets of 96 points: 14 bytes per point (32-bit x, y and z in millimetres, reflectivity and a tag) plus a 36-byte header; 8 bytes per point in the 16-bit format [139][140] | 23.0 Mbit/s; 13.4 Mbit/s in the 16-bit format | 10.3 GB; 6.0 GB in the 16-bit format | 20,000 | 17 cm; 5 cm after accumulating 1 s | ●●● |
| Ouster OS0-128 [132] | Quote only | 2,621,440 single return at 2,048 × 10 Hz (calculated); up to 5,242,880 | Vendor packet format; gigabit Ethernet | Up to 254.3 Mbit/s single return; 86.6 Mbit/s in low-data-rate mode [132] | Up to 114 GB | 262,144 | 6 cm | ●○○ |

Data rates are UDP payloads; Ethernet, IP and UDP headers add about 5% for the Mid-360 packets (calculated). The L2 range assumes full 300-point packets at the effective and sampled point rates. The average spacing assumes that the L2 field spans −6° to 90°, the Mid-360 field −7° to 52° and the OS0 field ±45°; the Mid-360 figure after 1 s applies only because its pattern does not repeat.

### 9.6 Lidar localization and mapping software

Lidar localization software is built in three stages. Odometry registers each deskewed scan against a local map of recent scans and outputs the robot's motion at the scan rate; lidar–inertial odometry fuses IMU measurements in the same estimator, which keeps tracking through fast rotations [137]. Mapping adds loop closure, which recognizes previously visited places and corrects the accumulated drift, usually by optimizing a pose graph with a factor-graph library such as GTSAM [83]. Map-based localization then registers live scans against the saved map, for example with normal distributions transform (NDT) matching inside an unscented Kalman filter [154]. Most published lidar–inertial packages are written as ROS nodes, so each package is judged here on whether its core builds as plain C++, its license, its support for non-repetitive and hemispherical lidars, and whether it builds on both Linux and Windows. Table XXV compares these packages.

The localization stack should start with KISS-ICP for lidar odometry and small_gicp for registration against a saved map: both are free under the MIT license, need no ROS, and build on Linux and Windows. Their poses enter the robot's state estimator alongside leg odometry and the body IMU, with GTSAM [83] adding loop closure when larger areas are mapped. Because KISS-ICP's constant-velocity deskewing assumes smooth motion within a scan [136], its accuracy on the walking robot should be measured against a ground-truth reference; if stepping degrades it, IMU-based deskewing, for which the KISS-ICP paper reports similar accuracy [136], should replace the constant-velocity model. GLIM is the runner-up, as a complete lidar–inertial mapping system tested on Jetson Orin computers, with optional ROS integration [155]. FAST-LIO2 and Point-LIO remain references for tightly coupled lidar–inertial odometry; Point-LIO targets fast motion and severe vibration [156], which suits a walking robot, but both are ROS 1 packages, and FAST-LIO2's GPL-2.0 license would require releasing the robot's source code if the software were distributed.

**TABLE XXV: Lidar localization and mapping software**

| Package | Cost and license | Function | IMU | ROS required | Windows | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| KISS-ICP [84][136] | $0, MIT | Lidar odometry: point-to-point ICP with an adaptive threshold and a voxel map | Not required; optional for deskewing [136] | No; C++ core with an optional ROS 2 wrapper | Listed as supported | Few parameters; 38–51 Hz on the KITTI dataset in the paper [136]; demonstrated with spinning and Livox lidars | Odometry only, without loop closure; constant-velocity deskewing assumes smooth motion within a scan | ●●● for odometry |
| small_gicp [157] | $0, MIT | Registration library: ICP, point-to-plane ICP, GICP and VGICP | No | No; header-only C++17 | Yes; built in Linux, macOS and Windows CI | Requires only Eigen; parallel preprocessing and registration; suits scan-to-map localization | A library only: odometry, map management and filtering are written by the developer | ●●● as a building block |
| GLIM [155] | $0, MIT | Complete lidar–inertial mapping on a factor graph, with optional GPU acceleration | Yes | No; ROS 2 integration optional | Not stated; tested on Ubuntu | Works with spinning, non-repetitive (Mid-360) and solid-state sensors; tested on Jetson Orin; interactive map correction | Depends on specific GTSAM and gtsam_points versions; GPU acceleration requires CUDA | ●●○ |
| PCL [158] | $0, BSD | Point-cloud library: filters, ICP, NDT and GICP | No | No | Yes; MSVC builds in CI | Standard library with many filters and file formats | Large dependency; registration only, with no odometry pipeline | ●●○ |
| libpointmatcher [159] | $0, BSD-3 | Modular ICP library with configurable filter chains | No | No | Partially supported | Configurable filters and outlier rejection | Windows support partial; a library only | ●●○ |
| FAST-LIO2 [137][160] | $0, GPL-2.0 | Tightly coupled lidar–inertial odometry with an iterated Kalman filter and an incremental k-d tree | Required | Yes; ROS 1 build | No (Ubuntu and ROS) | Up to 100 Hz in the paper, and 10 Hz on an Arm board; works with spinning and Livox lidars [137] | The ROS 1 build must be ported; GPL-2.0 terms apply on distribution | ●○○ |
| Point-LIO [156] | $0, BSD-style | Lidar–inertial odometry that updates the state at each point's sampling time | Required | Yes; ROS 1 | No (Ubuntu and ROS) | Designed for fast motion and severe vibration; Unitree publishes a version for the L2 [133] | The ROS 1 build must be ported; lidar and IMU must be synchronized | ●○○ |
| hdl_localization [154] | $0, BSD-2 | Localization in a prior map: unscented Kalman filter with NDT matching | Optional | Yes; ROS | No (ROS) | Purpose-built for real-time map-based localization | A ROS package; last updated July 2024 | ●○○ |
| Cartographer [161] | $0, Apache 2.0 | Real-time 2D and 3D SLAM | Yes, in 3D | No for the core library; ROS integration is a separate package | Not stated | Mature real-time SLAM with loop closure | Last updated January 2024 | ●○○ |
| LIO-SAM [135] | $0, BSD-3 | Lidar–inertial odometry and mapping on factor graphs | Required | Yes; ROS 1 | No (ROS 1) | Loop closure; IMU bias estimation | Supports only mechanical spinning lidars, so neither the L2 nor the Mid-360; last updated April 2023 | ✗ |

---

## 10. Development environment and toolchain

### 10.1 Purpose of this section

This section was created to define a single development environment for all of the robot's software before the code base grows. The project requires that every program be edited, built, debugged and loaded from Visual Studio Code (VS Code) on either Linux or Windows, so that developers can work on either system without maintaining two sets of project files. The computer code is compiled by each system's native compiler, GCC on Linux and MSVC on Windows, and the leg and hub firmware by the compiler in the Zephyr SDK, which is the same on both systems. Because the firmware and the computer exchange the packet structs of section 8.2, both must compile the same shared headers, and the language standards must be chosen so that those headers compile identically in every build.

A build system turns source code into executables by invoking the compiler and linker in the correct order and rebuilding only what has changed since the last build. CMake does not compile code itself. The build is described once in `CMakeLists.txt`; CMake translates it into build files for a back end such as Ninja or Make, and the back end runs the compiler. The choice between Ninja and Make is therefore made under CMake, whereas Meson or Bazel would replace CMake. CMake 4.x is current, and 4.4 appeared around July 2026 [162]. CMake 4.0 removed support for projects that declare a minimum version below 3.5 [163], so new files should declare `cmake_minimum_required(VERSION 3.28)` or newer; 3.28 is the first release with C++20 module support [164].

The environment must meet the following requirements:

- **Editor:** VS Code on Linux and Windows, with one set of project files stored in the repository.
- **Build:** CMake with the Ninja back end for every target, selected through CMake presets.
- **Computer code:** C++20, compiled natively with GCC on Linux and MSVC on Windows.
- **Firmware:** the Zephyr RTOS with C++23, compiled with the Zephyr SDK and flashed to the Teensy 4.1 boards from VS Code.
- **Shared code:** the packet headers in `common/` compile unchanged in every build.
- **Cost:** free for an individual developer or a small team.

The section is organized in two parts. Sections 10.2 and 10.3 present the selected configuration: the toolchain, and the VS Code project files that were tested. Sections 10.4–10.9 present the alternatives that were considered, beginning with the C++ language standards, and the reasons they were not selected. Choices outside this environment, such as the performance add-ons in section 7.6, are evaluated in their own sections.

### 10.2 Selected toolchain

A toolchain is the set of programs that turns source code into a running program: an editor, a build description tool, a build back end, a compiler with its standard library and, for a microcontroller, a loader that transfers the program to the board. The robot needs two compiler toolchains in one workspace, because the computer and the Teensy boards use different processors and operating systems. The computer code is compiled natively by each system's own compiler, so that libraries and debuggers behave as in any other project on that system. The firmware is cross-compiled, that is, compiled on the development computer for the Teensy's Arm Cortex-M7, by the GCC compiler in the Zephyr SDK, which is the same version on Linux and Windows and therefore produces the same firmware on either system. CMake selects the toolchain through presets, named build configurations stored in the repository, and VS Code runs the presets through its CMake Tools extension. Table XXVI compares the selected tools by cost, role and version.

The selected toolchain costs nothing for an individual developer or a small team: every tool is free, and MSVC is obtained through Visual Studio Community 2026, which is free for individuals, academic use, open-source projects and non-enterprise organizations of up to five users [165]. Every tool in Table XXVI runs on both Linux and Windows except the native compilers, which are paired one per system. The runner-up environment is CLion with the same presets (section 10.8), which requires a paid license for commercial use.

**TABLE XXVI: Selected development toolchain (October 31, 2026)**

| Tool | Cost | Role | Version | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- |
| VS Code with CMake Tools [166] | $0 | Editor, and front end for building and debugging on both systems | Current release | One set of project files for Linux and Windows; selects presets, builds, and starts the debugger on the built program; runs flashing as a task | Extensions must be installed on each machine; the debugger differs by system, GDB on Linux and the Visual Studio debugger on Windows [167] | ●●● |
| CMake [168] | $0 (BSD-3-Clause) | Build description and presets | 4.x current [162]; 3.28 or newer required; tested with 3.28.3 | Presets select the compiler, back end and target; a preset's `condition` hides it on systems where it does not apply; Zephyr builds through CMake directly | Unintuitive language (section 10.6) | ●●● |
| Ninja [169] | $0 (Apache 2.0) | Build back end for every preset | 1.11 or newer; tested with 1.11.1 | Fastest back end (section 10.5); the same back end for the computer and the firmware on both systems | Separate installation on each system; parallel jobs should be limited on the 8 GB Jetson | ●●● |
| GCC [170] | $0 (GPL-3.0 with runtime exception) | C++20 compiler for the computer on Linux | GCC 13 on Ubuntu 24.04, the base of JetPack 7.2 [171]; tested with 13.3.0 | Native compiler of the Jetson's operating system; complete C++20 support apart from modules | Some C++23 library features, such as `std::print`, require GCC 14 | ●●● |
| MSVC [172] | $0 under Visual Studio Community terms [165]; paid Visual Studio license for enterprises | C++20 compiler and debugger for the computer on Windows | 14.51 in Visual Studio 2026 18.6; 14.52 release candidate on October 27, 2026 [173] | Native Windows compiler with the integrated Visual Studio debugger; `/std:c++20` is a stable mode | Options and warnings differ from GCC, so compiler flags are set per preset; the C++23 mode is still a preview in 14.51 | ●●● |
| Zephyr [34] | $0 (Apache 2.0) | RTOS and firmware build system | 4.5.0, released October 28, 2026; long-term-support release 4.6 planned for April 2027 | Builds with plain CMake through `find_package(Zephyr)`, so the firmware presets sit beside the computer presets [174]; drivers, threads, logging and networking (section 6.3) | Needs its Python packages and the `ZEPHYR_BASE` environment variable; Kconfig and devicetree must be learned | ●●● |
| Zephyr SDK [39] | $0 | Cross-compiler and C++ standard library for the Teensy's Cortex-M7 | 1.0.1: GCC 14.3.0 and LLVM 19.1.7; Linux, macOS and Windows hosts | The same compiler version on both systems; registers itself with CMake, so the project contains no compiler path | 172 MB to download for the minimal SDK and the Arm toolchain on Linux (measured); only the `arm-zephyr-eabi` toolchain is needed | ●●● |
| west and teensy_loader_cli [175] | $0 (Apache 2.0 and GPL-3.0) | Flashing the leg and hub boards over USB: west is Zephyr's command-line tool, and teensy_loader_cli is PJRC's command-line loader | west 1.5.0; teensy_loader_cli 2.3 | `west flash` rebuilds the image if needed and calls teensy_loader_cli through Zephyr's runner, started from a VS Code task | The board's program button must be pressed before each flash; no debugger support for this board [41] | ●●● |
| C++23 for the firmware [37] | $0 | Language standard of the leg and hub firmware | `CONFIG_STD_CPP23=y` with the full GNU C++ library | `std::expected` for error handling without exceptions and `std::byteswap` for byte order, both compiled in the test | Shared headers must avoid C++23 features, because the computer code uses C++20 | ●●● |
| C++20 for the computer and shared code | $0 | Language standard of the computer program and of `common/` | `cxx_std_20` in CMake | Stable in GCC 13 and MSVC 14.51; `std::span` and `std::bit_cast` suit packet handling | C++23 library additions unavailable until MSVC 14.52 is adopted (section 10.4) | ●●● |

### 10.3 VS Code environment

VS Code is a free source-code editor whose language support, build integration and debugging come from extensions. Three extensions make it a complete C++ environment for this project. CMake Tools reads `CMakePresets.json`, offers only the presets whose condition matches the current system, configures and builds the selected preset with Ninja, and passes the path of the built program to the debugger [166]. On Windows it also loads the MSVC environment before configuring a preset that sets the `architecture` and `toolset` fields with the `external` strategy [166], so VS Code need not be started from a Visual Studio developer prompt. The clangd language server, a background program built on the Clang compiler front end that analyzes code for the editor, provides navigation, completion and error checking from the `compile_commands.json` file that CMake writes for each build, so it follows the exact options of the active preset, including the firmware's; the Microsoft C/C++ extension supplies the debuggers. Table XXVII compares these extensions.

All three extensions are free. CMake Tools and clangd should be installed together with the C/C++ extension, whose IntelliSense engine, its own code analyzer, should be disabled so that clangd alone analyzes the code. A current clangd should be used: the clangd 18 packaged with Ubuntu 24.04 did not recognize `std::expected` in the firmware's GCC 14 library, while clangd 22.1.1 analyzed the firmware and computer sources without errors. The runner-up is the C/C++ extension's own IntelliSense, which is re-enabled by removing one line from `settings.json`.

**TABLE XXVII: VS Code extensions**

| Extension | Cost | Role | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| CMake Tools (`ms-vscode.cmake-tools`) [166] | $0 | Presets, configuration, building and the launch target | Reads `CMakePresets.json` directly; hides presets whose condition fails; loads the MSVC environment on Windows; supplies the built program's path to `launch.json` | Flashing is outside its scope and runs as a task | ●●● |
| clangd (`llvm-vs-code-extensions.vscode-clangd`) | $0 | Navigation, completion and diagnostics | Uses the `compile_commands.json` of the active preset, so firmware and computer code are analyzed with their own options; the same analyzer on Linux and Windows; can download the clangd program itself | Needs `--query-driver` to read the Zephyr compiler's built-in header paths, and a `.clangd` file that removes two GCC-only options (both tested); conflicts with the C/C++ extension's IntelliSense, which must be disabled | ●●● |
| C/C++ (`ms-vscode.cpptools`) [167] | $0 | Debugging the computer program | One `launch.json` serves both systems: `cppdbg` with GDB on Linux and `cppvsdbg` on Windows | Its IntelliSense duplicates clangd and is disabled; the Teensy firmware cannot be debugged, because the board has no debug probe | ●●● |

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
├── common/packets.hpp       # structs from section 8.2, used by both sides
├── firmware/
│   ├── leg/prj.conf         # Zephyr options: C++23, full C++ library, logging
│   ├── leg/src/main.cpp
│   ├── hub/prj.conf
│   └── hub/src/main.cpp
└── pc/
    ├── CMakeLists.txt
    └── main.cpp             # estimator, controller, perception
```

`CMakePresets.json` defines one computer preset per system and one firmware preset per board role. The `condition` field shows `linux-gcc` only on Linux and `windows-msvc` only on Windows, while the firmware presets appear on both. The `external` strategy for `architecture` and `toolset` tells CMake Tools to load the 64-bit MSVC environment before configuring [166][168].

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

The top-level `CMakeLists.txt` builds either the computer program or a Zephyr firmware image, depending on whether the preset defines `BOARD`. Building Zephyr through `find_package(Zephyr)` in plain CMake is a documented alternative to `west build` [174], and it lets one preset file drive both kinds of build.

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

`.vscode/launch.json` starts the computer program built by the active preset, with GDB on Linux or the Visual Studio debugger on Windows [167]:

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
3. Zephyr's host tools and Python packages should be installed as described in the Zephyr getting-started guide, which uses `apt` on Ubuntu and `winget` on Windows and places west in a Python virtual environment [176]. CMake and the flashing tasks both need that environment, so it should be activated before VS Code is started, or its scripts folder added to `PATH`.
4. Zephyr 4.5.0 should be fetched with west. The Teensy needs only the NXP hardware layer and the CMSIS modules, which a project filter selects before the download:

   ```sh
   git clone --branch v4.5.0 https://github.com/zephyrproject-rtos/zephyr zephyrproject/zephyr
   cd zephyrproject
   west init -l zephyr
   west config manifest.project-filter -- "-.*,+hal_nxp,+cmsis_6,+cmsis"
   west update
   pip install -r zephyr/scripts/requirements-base.txt
   ```

5. The Zephyr SDK 1.0.1 should be installed with its Arm toolchain and registered with CMake. `west sdk install` performs both steps [176]; alternatively, the downloaded SDK's setup script installs the toolchain with `-t arm-zephyr-eabi` and registers the SDK with `-c` on Linux (`setup.sh`), or with `/t arm-zephyr-eabi` and `/c` on Windows (`setup.cmd`) [177].
6. The `ZEPHYR_BASE` environment variable should point at the `zephyr` folder, as a user environment variable on Windows or in the shell profile on Linux, so that CMake Tools finds Zephyr.
7. The teensy_loader_cli program should be on `PATH`: built from source on Linux, together with PJRC's udev rules (device-permission rules) so that the board can be flashed without administrator rights, and on Windows from the package for MSYS2, a distribution of Unix tools for Windows [175].

**Routine use in VS Code:**

1. A configure preset is selected with the CMake Tools command *CMake: Select Configure Preset*: `PC, Linux, GCC` on Linux, `PC, Windows, MSVC` on Windows, or one of the firmware presets on either system.
2. *CMake: Build* builds it. The active preset's `compile_commands.json` is copied to the top folder, and clangd switches to its options.
3. The computer program is debugged with the matching configuration in *Run and Debug*.
4. A board is flashed by pressing its program button and then running *Tasks: Run Task* with *Flash leg firmware* or *Flash hub firmware*.
5. Log output from the firmware appears on the UART at pins 0 and 1, which the board's devicetree assigns to Zephyr's console [35], and is read through a 3.3 V USB-serial adapter; the USB port serves only for flashing unless a USB console is configured.

The same builds run from a terminal:

```sh
cmake --preset linux-gcc    && cmake --build --preset linux-gcc       # computer, Linux
cmake --preset windows-msvc && cmake --build --preset windows-msvc    # computer, Windows
cmake --preset teensy41-leg && cmake --build --preset teensy41-leg    # leg firmware, either system
west flash -d build/teensy41-leg                                      # after pressing the program button
```

Outside VS Code, the Windows computer preset must be configured from a Visual Studio developer command prompt, which provides the MSVC environment that CMake Tools otherwise loads.

These files were tested on October 31, 2026, on Ubuntu 24.04.5 with GCC 13.3.0, CMake 3.28.3, Ninja 1.11.1, Zephyr 4.5.0, Zephyr SDK 1.0.1 (GCC 14.3.0) and west 1.5.0. The Linux computer preset built and ran, printing C++ version 202002 and the 55-byte state packet size. Both firmware presets built `zephyr.hex` with `-std=c++23`, the picolibc C library and the GNU C++ standard library; each image used 42,852 bytes of flash (0.51% of 8 MB) and 6,656 bytes of the 256 KB region that the linker reports as RAM. `west flash` invoked teensy_loader_cli through Zephyr's runner, which stopped because no board was attached. Version 22.1.1 of clangd analyzed the firmware and computer sources without errors using these settings. The Windows preset, the VS Code extensions themselves and flashing a real board were not tested, because no Windows system, VS Code installation or Teensy board was available.

### 10.4 Alternatives considered: C++ language standards

The C++ language is revised by the ISO C++ committee (WG21) every three years, and each revision, identified by its year, adds language features and standard-library components while keeping almost all earlier code valid. Compilers implement each revision gradually, so a new standard is usable only once every compiler in the project supports the features the code relies on. This project compiles the same shared headers with three compilers, GCC on Linux, MSVC on Windows and the Zephyr SDK's GCC 14.3 for the firmware, so the computer code is limited by the less capable of the first two, and the firmware by the C++ configuration that Zephyr offers. Zephyr 4.5.0 lets the firmware select any standard from C++98 to C++26, with C++11 as its default [37], and supports classes, exceptions, run-time type information and the standard library, but not the standard library's threads and mutexes [38]. The choice of standard determines which features are available, not the speed of code that uses the same features. Table XXVIII compares the standards from C++11 to C++26 for the firmware and both computer compilers.

The firmware should use C++23 and the computer and shared code C++20, at no cost. Zephyr enables C++23 with one configuration option, and the firmware test compiled `std::expected` and `std::byteswap` with the SDK's GCC 14.3, so the firmware gains error handling without exceptions. MSVC 14.51 still labels its C++23 mode a preview [172], so the computer code should remain at C++20, which GCC 16.1 has also adopted as its default [178], until MSVC 14.52, reported on October 27, 2026 to make C++23 production-ready [173], is released and adopted. Headers in `common/` should use only C++20 features so that they compile identically in both builds. C++20 for both the firmware and the computer is the runner-up, and C++26 should not be used until all three compilers support it outside experimental modes.

**TABLE XXVIII: C++ language standards for the firmware and the computer**

| Standard | Cost | Main additions | Zephyr 4.5 firmware (SDK GCC 14.3) | Linux computer (GCC 13) | Windows computer (MSVC 14.51) | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C++11 | $0 | `auto`, lambdas, move semantics, `constexpr`, `std::atomic` | Zephyr's default (`CONFIG_STD_CPP11`) [37] | Supported | No C++11 mode; `/std:c++14` is the oldest | Widest compatibility with older libraries | No `std::optional`, `std::span` or concepts; dated style | ●○○ |
| C++14 | $0 | Generic lambdas, relaxed `constexpr`, `std::make_unique` | Supported | Supported | Supported; MSVC's default mode | Small step beyond C++11 | Same gaps as C++11 | ●○○ |
| C++17 | $0 | `std::optional`, `std::variant`, `std::string_view`, `if constexpr`, structured bindings | Supported | Supported | Supported (`/std:c++17`) | Mature and widely used in embedded C++ | No concepts, `std::span` or designated initializers | ●●○ |
| C++20 | $0 | Concepts, `std::span`, `std::bit_cast`, designated initializers, `consteval`, coroutines, modules | Supported (`CONFIG_STD_CPP20`) | Supported, except modules: CMake scans modules only with GCC 14 or newer [169] | Supported (`/std:c++20`) | Stable in all three compilers; `std::span` and `std::bit_cast` suit packet handling | Modules are not usable across the three builds | ●●● for the computer and shared code |
| C++23 | $0 | `std::expected`, `std::print`, `std::byteswap`, deducing `this` | Supported (`CONFIG_STD_CPP23`); `std::expected` and `std::byteswap` compiled in the test | Partly supported; `std::print` and other library features need GCC 14 | Preview (`/std:c++23preview`) in 14.51 [172]; the 14.52 release candidate is reported production-ready [173] | `std::expected` handles errors without exceptions; `std::byteswap` handles byte order | Not yet stable in MSVC 14.51; library gaps in GCC 13 | ●●● for the firmware; ●●○ for the computer until MSVC 14.52 is adopted |
| C++26 | $0 | Static reflection, contracts, `std::execution` | Selectable (`CONFIG_STD_CPP26`) [37], but the SDK's GCC 14.3 lacks reflection and contracts | GCC 16.1 offers reflection and contracts as experimental features [178]; GCC 13 has neither | Only through `/std:c++latest`, with no documented C++26 support [172] | Reflection could generate packet serialization and logging code from struct definitions | Completed by WG21 in March 2026 [179]; no compiler in this project supports it fully | ✗ for now |

Bare-metal firmware built with Teensyduino 1.62 uses GCC 11.3.1 [180], so on that path the C++23 features in Table XXVIII would be only partly available.

### 10.5 Alternatives considered: build back ends

A build back end reads a dependency graph of source files and outputs, and runs the compiler only for outputs whose inputs have changed. CMake calls these back ends generators and delegates compilation to one of them, selected with `-G` or the `generator` field in a preset. Back ends differ in speed, parallelism, platform support and support for C++20 modules, which require the build tool to scan sources for dependencies before compiling. Table XXIX compares those back ends to show why Ninja is the recommended choice and what the alternatives would gain or lose. The `CMakeLists.txt` files are unchanged whichever back end is selected, so this choice is inexpensive to revisit.

**TABLE XXIX: Back ends that CMake can drive**

| Back end (`-G`) | Cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- |
| Ninja | Free (Apache 2.0) | Fastest builds, and fastest at checking that nothing changed. Uses all cores by default. One of the few back ends with C++20 module support (Ninja 1.11 or newer) [169]. Short, clean output. Since 2025 it can share build jobs with Make-based sub-builds [181] | Extra install (`apt install ninja-build`). `build.ninja` is not meant to be read or edited. Using every core can run an 8 GB Jetson out of memory on heavy code like Eigen or Pinocchio, so parallelism should be limited with `-j4` | ●●● |
| Ninja Multi-Config | Free | Debug and Release builds in one folder. Also supports modules | `CMAKE_BUILD_TYPE` is ignored and `--config` must be passed on every build. Slightly steeper learning curve | ●●○ |
| Unix Makefiles (GNU Make) | Free (GPL-3.0) | Installed everywhere. Familiar. Allows building from any subfolder | Slower, especially when checking for changes. Parallel builds require `-j`. No C++20 module support. Noisy output | ●●○ |
| Visual Studio 2022 / 2026 (MSBuild) | Community edition free for individuals; paid editions for companies | Best Windows debugger. Debug and Release in one solution. Supports modules | Windows only, so Linux and Windows would use different back ends. Does not fit Jetson or Teensy builds. Slower than Ninja | ●○○ |
| FASTBuild (new in CMake 4.2 [182]) | Free | Built-in caching and builds spread across several machines | Newly added to CMake. Small Linux user base | ●○○ |
| Xcode | Free, macOS only | Native on macOS | Mac only. Not applicable to Jetson or Teensy builds | ✗ |
| Windows Make variants (MinGW, MSYS, NMake, JOM, Watcom) | Free | Work with older Windows toolchains | Slow. Legacy. Ninja does the same job better on Windows | ✗ |
| Green Hills MULTI | Commercial, quote only | Certified commercial embedded toolchain | Expensive. Nothing on the robot needs it | ✗ |
| "Extra" IDE generators (CodeBlocks, Eclipse CDT4, CodeLite, Kate, Sublime) | Free (part of CMake) | Generate project files for those editors | Deprecated. Use `compile_commands.json` instead, which every editor reads | ✗ |

The `ninja` program can also be replaced by others that read the same files: samurai (a small C rewrite), n2 (Rust, by Ninja's original author) or siso (Google's, built for remote execution). None offers a significant benefit here.

### 10.6 Alternatives considered: CMake and the tools that could replace it

A build description tool, sometimes called a meta-build system, records how a project is built (its sources, libraries, compiler options and dependencies) in a language independent of any one compiler or back end. Such tools differ in their language, how they locate third-party libraries, their support for cross-compilation, and the size of their ecosystem, which determines how many libraries already ship build files for them. Table XXX compares CMake with the tools that could replace it. Each row is the build description that would be written in place of `CMakeLists.txt`, with CMake in the first row as the baseline, to show what switching would gain or cost. CMake remains the recommended tool, because nearly every library in the software stack already ships CMake support. Unlike the back-end choice, switching here later would require rewriting every build file.

**TABLE XXX: CMake and alternative build tools**

| Tool | Build description language | License and cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| CMake | CMake language (`CMakeLists.txt`) | BSD-3-Clause, $0 | The standard for C++. Eigen, OSQP, Pinocchio, librealsense and OpenCV all ship CMake packages, so `find_package` locates them directly. Drives every back end in section 10.5. Cross-compiles with toolchain files for both the Teensy and the Jetson. Presets, tests (CTest) and packaging (CPack) built in. Supported by every C++ editor. Zephyr, ESP-IDF and the Pico SDK use it too | The language is unintuitive: every value is a string, scoping is confusing, and generator expressions are hard to read. Many tutorials teach the outdated global-variable style instead of modern per-target settings. Error messages can be cryptic. Two steps (configure, then build). One compiler per build folder. No package manager of its own. Old projects break as versions move on (4.0 dropped minimum versions below 3.5) | ●●● |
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

### 10.7 Alternatives considered: building and flashing the firmware

Microcontroller firmware is built by cross-compilation, as described in section 10.2. The build must also compile the board's support code, link the program at the memory addresses defined by a linker script, convert the result to a file format the bootloader accepts, and transfer it to the board. With Zephyr, the SDK compiler and Zephyr's board files supply these steps; for bare-metal or FreeRTOS firmware, they come from `arm-none-eabi-gcc` and PJRC's Teensy core library, which is packaged for the Arduino IDE rather than for CMake. Table XXXI compares the ways to build and flash the firmware. Each option is judged mainly on how well it integrates with the CMake project for the computer, so both sides can share the same packet headers.

Zephyr's own CMake build, flashed with `west flash`, is recommended at no cost, because it belongs to the selected RTOS and runs from the same presets as the computer code (section 10.3). For bare-metal or FreeRTOS firmware, the runner-up is a CMake toolchain file with teensy-cmake-macros, whose tested files are kept in section 10.9.

**TABLE XXXI: Options for building and flashing the Teensy firmware**

| Option | Build system inside | License and cost | Advantages | Disadvantages | Rating with CMake |
| --- | --- | --- | --- | --- | --- |
| Zephyr CMake build [174], flashed with `west flash` and teensy_loader_cli [175] | CMake + Ninja | Apache 2.0 and GPL-3.0, $0 | Same presets, back end and editor as the computer code. Builds without west through `find_package(Zephyr)`. The SDK compiler runs on Linux and Windows [39]. Shares `packets.hpp` directly. Tested October 31, 2026 | Requires `ZEPHYR_BASE` and Zephyr's Python packages. Teensyduino libraries unavailable. The program button must be pressed before each flash | ●●● |
| CMake toolchain file + teensy-cmake-macros [183], flashed with teensy_loader_cli [175] | CMake + Ninja | MIT and GPL-3.0, $0 | Same tools and editor as the computer. Shares `packets.hpp` directly. Straightforward to automate. Tested on Teensy 4.1; needs CMake 3.24 or newer. Generates the `.hex` file | Community-maintained. By default it builds a pinned fork of the Teensy core (`newdigate/teensy-cores`), so core versions must be tracked manually. Arduino libraries are imported one by one. No upload step, so a `teensy_loader_cli` target is added (section 10.9) | ●●● for bare metal or FreeRTOS |
| PlatformIO | SCons | Apache 2.0, $0 | Supports Teensy 4.1 [184]. Downloads the compiler automatically. Library manager and unit tests | A second build system next to CMake: the Teensy code builds with `pio`, not `cmake`, so the two sides do not share one build | ●●○ |
| Arduino IDE 2 / arduino-cli + Teensyduino | Arduino builder | AGPL-3.0 / GPL-3.0, $0 | Official path. Every Teensy library works. Easiest start | Sketch-folder layout. Hard to share code with the computer project. Weak for tests | ●○○ |
| PJRC's Makefile in the Teensy core | Make | Free | Official. Simple. Used as the base for scripted Teensy builds [185] | Not CMake. Libraries are managed by hand | ●○○ |
| NuttX | Make | Apache 2.0, $0 | Full Teensy port with CAN [43] | Its own build environment, separate from the main project | ●○○ |

### 10.8 Alternatives considered: tools that plug into CMake

Beyond the build tool itself, several supporting tools shorten the edit-compile-test cycle. Compiler caches reuse earlier results when the same source is compiled again; faster linkers shorten the final link step; dependency managers download third-party libraries at pinned versions; and editor integrations use the compiler's own command lines to provide accurate code navigation. These are not build systems but add-ons that make a CMake project faster to build, easier to navigate and easier to test. Table XXXII shows what each adds, to identify the few worth enabling from the start.

Three of these are used from the start at no cost: presets, `compile_commands.json` with clangd, and CTest, all within VS Code (section 10.3). The ccache compiler cache should be added to the computer presets once it is installed on each machine, with embedded debug information on Windows, and mold may shorten links on Linux. CLion is the runner-up editor.

**TABLE XXXII: Supporting tools for CMake**

| Tool | What it does | License and cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| ccache / sccache | Cache compiler output | GPL-3.0 / Apache 2.0, $0 | Rebuilds after a clean drop from minutes to seconds. Turn on with `CMAKE_CXX_COMPILER_LAUNCHER=ccache`. Supports GCC and MSVC [186] | Uses disk space. The build fails if the preset names ccache and it is not installed. With MSVC, debug information must be embedded in the object files (`/Z7`), set with `CMAKE_MSVC_DEBUG_INFORMATION_FORMAT=Embedded` in CMake 3.25 or newer [187] | ●●● |
| mold / lld | Faster linkers | MIT / Apache 2.0, $0 | Much faster links on the computer | mold does not link MSVC builds. Not used for the firmware, which keeps GNU ld and its linker script | ●●○ |
| CMakePresets.json | Saved configurations | Part of CMake, $0 | One command per target. Read by VS Code, CLion and CI | Another file to keep current | ●●● |
| FetchContent / CPM.cmake | Download dependencies at configure time | Part of CMake / MIT, $0 | Built in (CPM is a thin wrapper). Versions pinned in the repository | Slower first configure. Needs network access the first time | ●●○ |
| vcpkg / Conan | Package managers | MIT, $0 | Prebuilt binaries for many libraries | Extra tool. Embedded support is weaker | ●○○ |
| `compile_commands.json` + clangd | Code navigation | Part of CMake / Apache 2.0, $0 | Works in any editor. Turn on with `CMAKE_EXPORT_COMPILE_COMMANDS=ON` | None worth mentioning | ●●● |
| CTest | Test runner built into CMake | Part of CMake, $0 | Runs unit tests for the controller math on the computer | Hardware tests still require a dedicated setup | ●●● |
| Editors: VS Code + CMake Tools, CLion, Qt Creator | Code editing and debugging | VS Code and Qt Creator $0; CLion free for non-commercial use since May 2025 [188], paid for commercial use | All three read CMake projects and presets directly; VS Code is selected (section 10.3) | CLion needs a paid license if this becomes a product | ●●● |

### 10.9 Alternatives considered: bare-metal firmware build files

Before Zephyr was selected, the bare-metal firmware path was set up with teensy-cmake-macros. Its toolchain file and firmware build file are kept below as tested references for bare-metal or FreeRTOS firmware; the presets and top-level files of that version are superseded by section 10.3. In that setup, a `teensy` preset pointed its `toolchainFile` at `cmake/teensy41.cmake`, and the top-level `CMakeLists.txt` defined the `common` interface target for both builds.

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

## 11. Hardware builds and budget

Table XXXIII itemizes three complete hardware configurations at different price points. The budget build uses low-cost serial-bus servos and omits the lidar, which suits a desktop-scale prototype for software development. The recommended build uses the components selected in sections 5–9. The premium build substitutes the actuators used in Unitree's own quadrupeds, an industrial-grade IMU and higher-end perception sensors. All three share the same microcontrollers, network and software, so code developed on one build carries over to the others.

**TABLE XXXIII: Hardware builds and budget**

| Part | Budget (desktop-scale robot) | Recommended | Premium |
| --- | --- | --- | --- |
| Actuators (×12) | Feetech STS3215 — $590.64 | SteadyWin GIM8108-8 + driver — ~$2,567.88 | Unitree GO-M8010-6 — $4,428.00 |
| Leg + hub MCUs (×5) | Teensy 4.1 — $157.50 | Teensy 4.1 — $157.50 | Teensy 4.1 — $157.50 |
| Network (5 Ethernet jack kits + 8-port switch) | $44.49 | $44.49 | $44.49 |
| Body IMU | Adafruit BNO085 — $29.50 | TDK ICM-42688-P breakout — $88.00 | Xsens MTi-3 dev kit — ≈$546.12 |
| Central computer | Raspberry Pi 5 8 GB — $180.00 | Jetson Orin Nano Super — $399.00 | Jetson Orin Nano Super — $399.00 |
| Depth camera | Orbbec Gemini 335 — $264.00 | RealSense D435i — $351.11 | Stereolabs ZED 2i — $499.00 |
| Lidar | None at first — $0 | Unitree L2 — $419.00 | Livox Mid-360 — $979.00 |
| Software | $0 | $0 | $0 |
| **Total** | **$1,266.13** | **$4,026.98** | **≈$7,053.11** |

Not included: battery, frame, feet and foot-contact sensors, actuator-bus transceivers (about $4–13 each, 4–8 per robot), Ethernet patch cables, a DC-DC supply for the switch, connectors and wiring. The premium IMU is converted from £407.55 at $1.34 per pound.

All software in this plan is free for a research team: Zephyr and its SDK on the microcontrollers; PREEMPT_RT Linux, GCC, the sensor SDKs and the libraries in sections 7.5 and 7.6 on the computer; and VS Code, CMake, Ninja and the other tools in section 10. MSVC is free through Visual Studio Community for individuals, academic and open-source work, and non-enterprise organizations of up to five users; Microsoft defines an enterprise as an organization with more than 250 PCs or more than $1 million in annual revenue, and such an organization needs a paid Visual Studio license [165]. CLion, the runner-up editor, needs a paid license for commercial use.

---

## 12. Sources

Numbers in square brackets throughout this study, such as [1], refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Prices were checked on October 29–31, 2026, and software versions on October 30–31, 2026.

### 12.1 Prices and exchange rates

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Euro-U.S. dollar history, 2026 (Pound Sterling Live) | €1 = $1.117, close of October 27, 2026 | https://www.poundsterlinglive.com/history/EUR-USD-2026 |
| 2 | Pound sterling to U.S. dollar (MoneyExchangeRate.org) | £1 = $1.34, October 30, 2026 | https://moneyexchangerate.org/currencyexchange/gbp/usd/1 |
| 3 | Australian dollar-U.S. dollar history, 2026 (Pound Sterling Live) | A$1 = $0.7029, close of October 26, 2026 | https://www.poundsterlinglive.com/history/AUD-USD-2026 |

### 12.2 Actuators and motor drivers

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 4 | GIM8108-8 gearmotor (OpenELAB) | SteadyWin price, torque, mass and gearing | https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics |
| 5 | SteadyWin GIM8108-8 listing (AIFITLAB) | From $85 motor-only | https://aifitlab.com/products/steadywin-gim8108-8-planetary-reducer-servo-motor |
| 6 | GO-M8010-6 store page (Unitree) | $369 price, backordered | https://shop.unitree.com/products/go1-motor |
| 7 | GO-M8010-6 specs (ServoDatabase) | 23.7 N·m peak torque | https://servodatabase.com/servo/unitree/go-m8010-6 |
| 8 | Robot-dog motors (CubeMars) | AK-series prices, peak torque and mass | https://www.cubemars.com/categorys/robot-dog-motor |
| 9 | MyActuator RMD-X8 V3 (RobotShop) | $425 price, 6 N·m rated, 660 g | https://www.robotshop.com/products/myactuator-myactuator-rmd-x8-v3-can-bus-reduction-ratio-16-helical-gear-w-new-driver-mc-x-500-o |
| 10 | Feetech STS3215 (RobotShop) | $49.22 incl. US tariffs, 30 kg·cm at 12 V | https://robotshop.com/products/feetech-12v-30kgcm-magnetic-encoding-servo-sts3215 |
| 11 | Dynamixel XM430-W350-T (Generation Robots) | €264.50 ex VAT, 4.1 N·m at 12 V | https://www.generationrobots.com/en/402710-dynamixel-xm430-w350-t-servo.html |
| 12 | DS3225 servo (RCDrone) | $17.88 price | https://rcdrone.top/products/dsservo-ds3225-update-servo |
| 13 | moteus r4.11 (mjbots store) | $59 sale price, supply range and current | https://m.reach.dog/shop/mjbots-robotic-systems/products/moteus-r4-11 |
| 14 | ODrive S1 (ODrive Robotics) | $149 price, supply range and current | https://shop.odriverobotics.com/products/odrive-s1 |

### 12.3 Microcontrollers and IMUs

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 15 | Teensy 4.1 thread (time-nuts mailing list) | IEEE 1588 timestamping on Teensy 4.1 | https://lists.febo.com/pipermail/time-nuts_lists.febo.com/2020-May/100339.html |
| 16 | Teensy 4.1 (PJRC) | Teensy 4.1 specs: CAN, UARTs, Ethernet | https://www.pjrc.com/store/teensy41.html |
| 17 | Teensy 4.1 without pins (RobotShop) | $31.50 price | https://robotshop.com/products/teensy-41-usb-microcontroller-development-board-no-pins |
| 18 | Teensy 4.1 with pins (PJRC) | $35.50 price | https://pjrc.com/store/teensy41_pins.html |
| 19 | Teensy 4.0 (RobotShop) | $23.80 price | https://www.robotshop.com/products/teensy-40-usb-microcontroller-development-board |
| 20 | Nucleo-H753ZI (STMicroelectronics) | $27.59 price | https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html |
| 21 | Nucleo-G474RE (TME) | $21.40 price | https://www.tme.com/in/en/katalog/stm-development-kits_113434/p,stmicroelectronics_35/ |
| 22 | ESP32-S3-DevKitC-1 N8R8 (Jameco) | $31.55 price | https://www.jameco.com/z/5336-Adafruit-Industries-Esp32-S3-Devkitc-1-N8R8-Esp32-S3-Wroom-1-8MB-Flash-8MB-PSRAM_2524143.html |
| 23 | Raspberry Pi Pico 2 launch (CNX Software) | $5 price, RP2350 cores | https://www.cnx-software.com/2024/08/08/raspberry-pi-pico-2-raspberry-pi-rp2350-dual-core-risc-v-or-arm-cortex-m33-microcontroller/ |
| 24 | Arduino Portenta H7 (Switch Science) | About $114 list price | https://www.switch-science.com/collections/arduino/products/9001 |
| 25 | MIMXRT1170-EVK (NXP) | $182.85 price | https://www.nxp.jp/MIMXRT1170-EVK |
| 26 | nRF5340 DK (DigiKey) | $47.53 price | https://www.digikey.com/en/videos/n/nordic-semiconductor/introducing-the-nrf5340-dk |
| 27 | CAN Pal (Adafruit) | $3.95 transceiver, CAN-FD to 5 Mbit/s | https://www.adafruit.com/product/5708 |
| 28 | Transceiver Breakout - RS-485 (SparkFun) | $12.50 half-duplex board | https://www.sparkfun.com/sparkfun-transceiver-breakout-rs-485.html |
| 29 | ICM-42688-P breakout (Elecrow) | $88 price, output up to 32 kHz | https://www.elecrow.com/icm-42688-p-ultra-low-power-imu-breakout.html |
| 30 | BMI088 I2C breakout (Tindie) | $51 price | https://www.tindie.com/products/bobbiebots/bmi088-i2c-breakout-castellated-pin-version/ |
| 31 | BNO085 breakout (Adafruit) | $29.50 price | https://www.adafruit.com/products/4754 |
| 32 | MTi-3 development kit (RS Components) | £407.55 price | https://uk.rs-online.com/web/p/sensor-development-tools/2614472 |
| 33 | MTi-630 development kit (Cytech Systems) | About $1,619 reference price | https://www.cytechsystems.com/de/product/mti-630-dk |

### 12.4 Microcontroller RTOS

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 34 | Releases (Zephyr Project) | Zephyr 4.5.0 released October 28, 2026; long-term-support release 4.6 planned for April 2027 | https://docs.zephyrproject.org/latest/releases/index.html |
| 35 | Teensy 4 board files, v4.5.0 (GitHub, Zephyr Project) | FlexCAN1–3 and Ethernet enabled; console on LPUART6 (pins 0 and 1); teensy runner with `--mcu=TEENSY41` | https://github.com/zephyrproject-rtos/zephyr/tree/v4.5.0/boards/pjrc/teensy4 |
| 36 | BSD sockets (Zephyr Project) | Socket API for UDP, TCP and packet sockets | https://docs.zephyrproject.org/latest/services/connectivity/networking/api/sockets.html |
| 37 | C++ library Kconfig, v4.5.0 (GitHub, Zephyr Project) | Language standards C++98 to C++26 selectable; C++11 is the default | https://github.com/zephyrproject-rtos/zephyr/blob/v4.5.0/lib/cpp/Kconfig |
| 38 | C++ language support (Zephyr Project) | Supported C++ features and standard-library options; unsupported features | https://docs.zephyrproject.org/latest/develop/languages/cpp/index.html |
| 39 | Zephyr SDK 1.0.1 release (NewReleases) | GCC 14.3.0 and LLVM 19.1.7; Linux, macOS and Windows hosts | https://newreleases.io/project/github/zephyrproject-rtos/sdk-ng/release/v1.0.1 |
| 40 | Zephyr vs FreeRTOS in 2026 (Hubble) | Ecosystem and learning-curve comparison | https://hubble.com/community/comparisons/zephyr-vs-freertos-for-iot-in-2026-memory-footprint-ecosystem-and-devex-compared/ |
| 41 | Teensy 4 board, version 4.1 documentation (Zephyr Project) | Supported peripherals; flashing with `west flash`; debugging not supported | https://docs.zephyrproject.org/4.1.0/boards/pjrc/teensy4/doc/index.html |
| 42 | freertos-teensy (GitHub) | FreeRTOS port for Teensy | https://www.github.com/tsandmann/freertos-teensy |
| 43 | Teensy 4.x board docs (Apache NuttX) | Board configs, CAN on all 3 ports, 10 µs tickless mode | https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html |
| 44 | ThreadX FAQ (Eclipse Foundation) | MIT license | https://threadx.io/faq/ |
| 45 | ChibiOS home page (ChibiOS) | ChibiOS/RT kernel and HAL | https://chibios.sourceforge.net |
| 46 | License header (chlicense.h) (ChibiOS) | Zero-cost license for up to 500 cores | https://chibios.sourceforge.net/docs/19.1/rt/chlicense_8h_source.html |
| 47 | embOS price list (SEGGER) | $4,980 and $7,480 per core and compiler | https://www.segger.com/pricelist-embos.html |
| 48 | Mbed (Wikipedia) | End of life in July 2026 | https://en.wikipedia.org/wiki/Mbed |

### 12.5 Central computers

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 49 | Jetson price increases (Notebookcheck) | Jetson prices since July 2026 | https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html |
| 50 | Jetson Orin Nano Super (Microcontrollers Lab) | 7–25 W power range | https://microcontrollerslab.com/?p=44315 |
| 51 | Orin Nano 2 announcement (RTTNews) | Orin Nano 2 ships in the first half of 2027 | https://www.rttnews.com/3684264/nvidia-unveils-jetson-orin-nano-2-for-edge-ai-robotics |
| 52 | Raspberry Pi price changes (Phoronix) | Pi 5 prices as of October 1, 2026 | https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50 |
| 53 | Enable real-time Ubuntu (Canonical) | Real-time kernel for Raspberry Pi | https://ubuntu.com/blog/enable-real-time-ubuntu |
| 54 | Orange Pi 5 Max vs ROCK 5B (DEV Community) | ROCK 5B+ price, mid-2026 | https://dev.to/revenueclaw/orange-pi-5-max-vs-rock-5b-the-32gb-sbc-battle-in-2026-3ho0 |
| 55 | LattePanda IOTA (DFRobot) | $339 and $459 prices, availability | https://www.dfrobot.com/product-2989.html |
| 56 | LattePanda Mu search (DFRobot) | Mu module and carrier prices | https://www.dfrobot.com/search-lattepanda-mu.html |
| 57 | LattePanda search (DFRobot) | LattePanda prices and stock | https://www.dfrobot.com/search-Lattepanda.html |
| 58 | LattePanda Sigma (Pakronics) | Up to 44 W power draw | https://www.pakronics.com.au/products/lattepanda-sigma-x86-windows-linux-single-board-computer-server-df-dfr1091 |
| 59 | Kria KR260 starter kit (AMD) | KR260 price and cores | https://www.amd.com/en/products/system-on-modules/kria/k26/kr260-robotics-starter-kit.html |
| 60 | PYNQ-Z2 (AMD) | PYNQ-Z2 board | https://amd.com/en/corporate/university-program/aup-boards/pynq-z2.html |
| 61 | PYNQ-Z2 overview (Notebookcheck) | Two Cortex-A9 cores at 650 MHz, Zynq-7020 | https://www.notebookcheck.net/TUL-PYNQ-Z2-An-Arduino-and-Raspberry-Pi-compatible-Xilinx-Zynq-C7Z020-based-PYNQ-development-board.426529.0.html |
| 62 | Jetson AGX Thor dev kit (Electronics-Lab) | 40–130 W power range | https://www.electronics-lab.com/get-nvidia-jetson-agx-thor-developer-kit-at-just-3499-with-2070-tflops-ai-performance-for-edge-ai-and-robotics/ |

### 12.6 Real-time software and libraries

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 63 | Real-time officially comes to Linux (eeNews Europe) | PREEMPT_RT in mainline Linux since 6.12 | https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/ |
| 64 | Real-time Ubuntu (Canonical) | `apt install ubuntu-realtime` on Ubuntu 26.04 | https://ubuntu.com/real-time?format=md |
| 65 | Real-time Ubuntu 24.04 (Phoronix) | Free Ubuntu Pro on up to 5 machines | https://www.phoronix.com/news/Ubuntu-24.04-LTS-Real-Time |
| 66 | Xenomai 4 overview (Xenomai project) | EVL dual-kernel design | https://v4.xenomai.org/overview/ |
| 67 | Xenomai 4 on Edge2 (Khadas forum) | 7.7 µs worst-case latency on an RK3588 board | https://forum.khadas.com/t/xenomai-4-realtime-kernel-for-edge2-ubuntu-24-04-development-test-release/24912 |
| 68 | PREEMPT_RT on Jetson (Seeed Studio wiki) | Prebuilt real-time kernel packages | https://wiki.seeedstudio.com/flash_preempt_rt_kernel_on_recomputer_jetson_jetpack_6_2_1/ |
| 69 | QNX Everywhere (BlackBerry QNX) | Free QNX for non-commercial use | https://blackberry.qnx.com/en/products/qnx-everywhere |
| 70 | IntervalZero RTX64 (embedded world) | RTX64 product listing | https://embedded-world.de/en/exhibitors-products/i/intervalzero/rtx64 |
| 71 | INtime RTOS datasheet (TenAsys) | INtime features | https://tenasys.com/wp-content/uploads/2021/08/TenAsys-INtime-RTOS-datasheet-07022024.pdf |
| 72 | iceoryx2 (docs.rs) | Zero-copy design; Apache 2.0 or MIT license | https://docs.rs/crate/iceoryx2/latest |
| 73 | LCM (GitHub) | LGPL 2.1 license, UDP multicast | https://github.com/lcm-proj/lcm |
| 74 | Eclipse Zenoh (GitHub) | EPL 2.0 or Apache 2.0 license | https://github.com/eclipse-zenoh/zenoh |
| 75 | eCAL (GitHub) | Apache 2.0 license, recorder and player | https://github.com/eclipse-ecal/ecal |
| 76 | libzmq (GitHub) | MPL 2.0 license | https://github.com/zeromq/libzmq |
| 77 | Eigen (GitLab) | MPL 2.0 license, header-only | https://gitlab.com/libeigen/eigen |
| 78 | Pinocchio (GitHub) | BSD-2 license | https://github.com/stack-of-tasks/pinocchio |
| 79 | OSQP (GitHub) | Apache 2.0 license | https://github.com/osqp/osqp |
| 80 | qpOASES (GitHub) | LGPL 2.1 license | https://github.com/coin-or/qpOASES |
| 81 | acados (GitHub) | BSD-2 license | https://github.com/acados/acados |
| 82 | CasADi (GitHub) | LGPL 3.0 license | https://github.com/casadi/casadi |
| 83 | GTSAM (GitHub) | BSD license | https://github.com/borglab/gtsam |
| 84 | KISS-ICP (GitHub) | MIT license, C++ core without ROS | https://github.com/PRBonn/kiss-icp |
| 85 | OpenCV (GitHub) | Apache 2.0 license | https://github.com/opencv/opencv |
| 86 | Open3D (GitHub) | MIT license | https://github.com/isl-org/Open3D |
| 87 | mujoco (PyPI) | Apache 2.0 license | https://pypi.org/project/mujoco/ |
| 88 | Cheetah-Software (GitHub (MIT Biomimetics)) | Reference quadruped controller in C++ | https://github.com/mit-biomimetics/Cheetah-Software |
| 89 | Installation (acados documentation) | Native MSVC build preliminary and not thoroughly tested; WSL or MinGW recommended on Windows | https://docs.acados.org/installation |
| 90 | Build from sources (OSQP) | Windows build documented with MinGW (TDM-GCC); Visual Studio projects generated by CMake | https://osqp.org/docs/get_started/sources.html |
| 91 | make_windows.mk (GitHub, qpOASES) | Makefile for compiling with Visual Studio (`cl`) under Windows | https://github.com/coin-or/qpOASES/blob/master/make_windows.mk |
| 92 | pinocchio (prefix.dev, conda-forge) | Version 4.1.0 packages for win-64, linux-64 and linux-aarch64 | https://prefix.dev/channels/conda-forge/packages/pinocchio |
| 93 | iceoryx2 0.9.3 (PyPI) | Linux and Windows listed as tier 2 platforms | https://pypi.org/project/iceoryx2/0.9.3/ |

### 12.7 Communication links

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 94 | Ethernet Kit for Teensy 4.1 (PJRC) | $3.90 jack kit | https://pjrc.com/store/ethernet_kit.html |
| 95 | Ethernet Kit for Teensy 4.1 (SparkFun) | $9.95 alternative, in stock | https://www.sparkfun.com/ethernet-kit-for-teensy-4-1.html |
| 96 | TL-SG108S deal (Slickdeals) | $24.99 list, $17.49 on sale | https://slickdeals.net/f/19058596-17-49-tp-link-tl-sg108s-8-port-gigabit-ethernet-switch-at-amazon |
| 97 | QNEthernet (GitHub) | Raw Ethernet frames; AGPL-3.0 license | https://github.com/ssilverman/QNEthernet |
| 98 | Raspberry Pi to Teensy serial guide (Industrial Monitor Direct) | Teensy 4.x UARTs: 5 Mbaud reliable, 6 Mbaud marginal | https://industrialmonitordirect.com/de/blogs/knowledgebase/raspberry-pi-to-teensy-serial-high-speed-data-transfer-guide |
| 99 | EtherCAT (Wikipedia) | Cycle times and clock-sync jitter | https://en.wikipedia.org/wiki/EtherCAT |
| 100 | MAX3491 (Analog Devices) | 10 Mbps RS-485 transceiver, $2.96 at 1,000 units | https://www.analog.com/en/products/max3491.html |
| 101 | 2-channel CAN-FD HAT (PiShop.us) | $54.95 Waveshare HAT | https://www.pishop.us/product/2-channel-isolated-can-fd-expansion-hat-for-raspberry-pi-multi-protections/ |
| 102 | CANable 2.0 (Openlight Labs store) | $35 USB adapter; CAN-FD in beta | https://acceptance.reach.dog/shop/openlight-labs/products/canable-2-0 |
| 103 | PCAN-USB FD (PHYTools store) | $347 USB adapter | https://m.reach.dog/shop/phytools/products/pcan-usb-fd-adapter |
| 104 | Sabrent 7-port hub deal (Slickdeals) | $45 list, $29.99 on sale | https://slickdeals.net/f/18341611-prime-members-sabrent-7-port-usb-3-0-hub-36w-30-more-free-shipping |
| 105 | EasyCAT shield (TinyTronics) | €59.50 ex VAT, €72 incl. VAT | https://www.tinytronics.nl/en/communication-and-signals/ethernet/modules/easycat-shield-arduino-ethercat-shield |
| 106 | SOEM (RT-Labs) | GPLv3 and commercial license terms | https://rt-labs.com/product/soem/ |

### 12.8 Time synchronization

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 107 | GPS Breakout - NEO-M9N (SparkFun) | $76.50 price, 30 ns pulse accuracy | https://www.sparkfun.com/sparkfun-gps-breakout-neo-m9n-chip-antenna-qwiic.html |
| 108 | GPSDO price list (Batronix) | Leo Bodnar GPSDOs, €155–399 net | https://www.batronix.com/shop/frequency-references/GPSDO/index.html |
| 109 | CSAC SA65 (Microchip) | Chip-scale atomic clock, quote only | https://www.microchip.com/en-us/product/csac-sa65 |
| 110 | Atomic clock on a chip, only $1500 (time-nuts mailing list) | First chip-scale atomic clock price, 2011 | https://www.febo.com/pipermail/time-nuts/2011-June/057595.html |
| 111 | Low-noise chip-scale atomic clock (GPS World) | SA65 drift and power draw | https://www.gpsworld.com/microchip-technology-unveils-low-noise-chip-scale-atomic-clock/ |
| 112 | flexPTP (GitHub) | Microcontroller PTP better than 100 ns | https://www.github.com/epagris/flexPTP |
| 113 | IEEE1588 (PTP) features (GitHub) | QNEthernet's IEEE 1588 API is unreleased | https://github.com/ssilverman/QNEthernet/discussions/71 |
| 114 | Time synchronization guide (Livox wiki) | GPS pulse-per-second wiring | https://livox-wiki-en.readthedocs.io/en/latest/tutorials/new_product/common/time_sync.html |

### 12.9 Depth cameras

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 115 | Orbbec Gemini 335 (Switch Science) | $264 list price | https://www.switch-science.com/collections/%E5%85%A8%E5%95%86%E5%93%81/products/9994 |
| 116 | Orbbec Gemini 335 (RobotShop) | $304 incl. US tariffs | https://www.robotshop.com/products/orbbec-gemini-335-camera |
| 117 | RealSense D435i (CDW-G) | $351.11 price, in stock | https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174 |
| 118 | RealSense D435i (Robotics Center) | Reseller price up to $550 | https://www.roboticscenter.ai/ar/store/product/intel-realsense-d435i |
| 119 | Intel completes RealSense spinoff (Vision Systems Design) | RealSense independent of Intel since July 2025 | https://vision-systems.com/embedded/article/55303384/intel-completes-realsense-spinoff |
| 120 | Orbbec Gemini 335L (Switch Science) | $359 list price | https://www.switch-science.com/collections/%E5%A3%B2%E4%B8%8A%E3%83%A9%E3%83%B3%E3%82%AD%E3%83%B3%E3%82%B0/products/9995 |
| 121 | OAK-D Pro W (Streakwave) | $449 price | https://streakwave.focuspointsap.com/luxonis-oak-d-pro-w-12mp-imx378-wide-fixed-2xov9282-ir |
| 122 | Camera store (Stereolabs) | ZED 2i and ZED Mini prices | https://www.stereolabs.com/en-pe/store/collections/cameras |
| 123 | Best depth cameras for robotics (Robotics Center) | ZED Mini range, 0.1–15 m | https://www.roboticscenter.ai/de/blog/best-depth-cameras-robotics |
| 124 | ZED X launch (Generation NT) | ZED X Mini from $549 | https://www.generation-nt.com/communiques-presse/stereolabs-eur-rugged-zed-x-is-the-first-3d-robot-camera-optimized-for-2031528 |
| 125 | Imaging sensors (SparkFun) | OAK-D Lite $149.95 list, discontinued | https://www.sparkfun.com/sensors/imaging.html?p=2 |
| 126 | Femto Bolt (Orbbec) | $418 price | https://store.orbbec.com/products/Femto-Bolt |
| 127 | Arducam ToF camera (Arducam) | $49.99 price, 240×180 depth | https://www.arducam.com/blog/?p=88487 |
| 128 | RealSense D457 (Switch Science) | $499 list price | https://www.switch-science.com/collections/intel/products/8712 |

### 12.10 Lidars

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 129 | Lidar for autonomous driving: the principles, challenges, and trends for automotive lidar and perception systems (arXiv) | Pulsed ToF and FMCW ranging; 905 nm silicon and 1550 nm InGaAs detectors; spinning, MEMS, flash and OPA steering; flash range usually below 100 m | https://arxiv.org/pdf/2004.08467 |
| 130 | 3D ToF LiDAR in mobile robotics: a review (arXiv) | Four scanning categories with advantages and disadvantages; about 20 times more power allowed at 1550 nm than at 905 nm; OPA still experimental | https://arxiv.org/pdf/2202.11025 |
| 131 | Introduction to Livox scanning features (Livox Wiki) | Non-repetitive scanning: coverage grows with integration time; spinning lidars keep fixed blind spots | https://livox-wiki-en.readthedocs.io/en/latest/introduction/livox_scanning_pattern.html |
| 132 | OS0 Rev7 datasheet (AutonomouStuff) | 32–128 channels; up to 5,242,880 points/s; up to 254.3 Mbit/s single return; 14–20 W; 430 g; 100 Hz IMU; gigabit Ethernet; PTP | https://autonomoustuff.com/-/media/Images/Hexagon/Hexagon-Core/autonomousstuff/pdf/ouster-os0-rev7-datasheet.ashx |
| 133 | 4D LiDAR L2 (Unitree) | L2 field of view, range, point rate, 0.05 m blind zone, rotating-mirror scanning, Class 1, 10 W, 230 g | https://unitree.com/L2/ |
| 134 | Mid-360 specs (Livox) | 905 nm, Class 1; −7° to 52° vertical field; 0.1 m blind zone; 200,000 points/s; ICM-40609 IMU; 6.5 W, 9–27 V, 265 g, IP67; PTPv2 and GPS time sync | https://www.livoxtech.com/jp/mid-360/specs |
| 135 | LIO-SAM (GitHub) | BSD-3 license; ROS 1; only mechanical lidars supported; IMU bias estimation; last commit April 2023 | https://github.com/TixiaoShan/LIO-SAM |
| 136 | KISS-ICP: in defense of point-to-point ICP (arXiv) | Constant-velocity deskewing without an IMU; IMU deskewing gives similar results; 38–51 Hz on KITTI | https://arxiv.org/pdf/2209.15397 |
| 137 | FAST-LIO2: fast direct LiDAR-inertial odometry (arXiv) | Iterated Kalman filter with an incremental k-d tree; IMU-based motion compensation; up to 100 Hz; 10 Hz on an Arm board | https://arxiv.org/pdf/2107.06829 |
| 138 | unilidar_sdk2 (GitHub, Unitree) | BSD-3 C++ SDK for the L2, precompiled for Linux x86-64 and Arm64; 1,036-byte packets of up to 300 points; per-point time step; software time sync; lidar-to-IMU offset | https://github.com/unitreerobotics/unilidar_sdk2 |
| 139 | Livox LiDAR communication protocol, Mid360 (Livox Wiki) | 96 points per packet; 36-byte header; IMU at 50–500 Hz; PTP, gPTP and GPS timestamps | https://livox-wiki-en.readthedocs.io/en/latest/tutorials/new_product/mid360/livox_eth_protocol_mid360.html |
| 140 | Livox-SDK2 (GitHub) | MIT license; Linux and Windows 10/11; 14-byte and 8-byte Cartesian point formats | https://github.com/Livox-SDK/Livox-SDK2 |
| 141 | Unitree L2 (RobotShop) | $477.80 incl. US tariffs | https://www.robotshop.com/products/unitree-4d-lidar-l2 |
| 142 | Livox Mid-360L launch (DroneXL) | Mid-360 and Mid-360L prices and specs | https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/ |
| 143 | Mid-360 (Livox) | 40 m at 10%, 70 m at 80% reflectivity | https://www.livoxtech.com/jp/mid-360 |
| 144 | Livox Mid-360L (OpenELAB) | €739 reseller price | https://openelab.io/fr/products/livox-mid-360l-3d-lidar |
| 145 | JT16 (Hesai) | JT16 field of view, weight and power | https://www.hesaitech.com/product/jt16/ |
| 146 | JT16 Mini 3D LiDAR (OpenELAB) | $559 sale price, 30 m range at 10% reflectivity | https://openelab.com/products/hesai-jt16-mini-3d-lidarfor |
| 147 | RoboSense Airy (AIFITLAB) | $1,099 price | https://aifitlab.com/collections/robot-lidar/products/robosense-airy-lidar |
| 148 | RoboSense Airy Lite (Robotics Center) | $779 price, backorder | https://www.roboticscenter.ai/store/product/robosense-airy-lite |
| 149 | Used Ouster OS0 (eBay) | Used price, about $2,200 | https://www.ebay.com/itm/376113952535 |
| 150 | Used Ouster OS0 (eBay Germany) | Used price, about $6,000 | https://www.ebay.de/itm/376027752274 |
| 151 | RPLIDAR C1 (Yahboom) | $99 price | https://category.yahboom.net/products/rplidar_slamtec |
| 152 | Slamtec brand page (OpenELAB) | RPLIDAR A1M8, S2 and S3 prices | https://openelab.com/collections/brands-slamtec |
| 153 | LD19 lidar kit (Core Electronics) | A$209.95 price, 12 m range | https://core-electronics.com.au/dtof-ld19-laser-lidar-sensor-kit-12m.html.plain.md |
| 154 | hdl_localization (GitHub) | BSD-2 license; ROS package; unscented Kalman filter with NDT matching against a global map; last commit July 2024 | https://github.com/koide3/hdl_localization |
| 155 | glim (GitHub) | MIT license; ROS optional; spinning, non-repetitive and solid-state sensors; tested on Jetson Orin | https://github.com/koide3/glim |
| 156 | Point-LIO (GitHub) | BSD-style license; ROS; designed for fast motion and severe vibration | https://github.com/hku-mars/Point-LIO |
| 157 | small_gicp (GitHub) | MIT license; header-only C++17 ICP, GICP and VGICP; Linux, macOS and Windows builds | https://github.com/koide3/small_gicp |
| 158 | Point Cloud Library (GitHub) | BSD license; MSVC builds on Windows | https://github.com/PointCloudLibrary/pcl |
| 159 | libpointmatcher (GitHub) | BSD-3 license; Windows partially supported | https://github.com/ethz-asl/libpointmatcher |
| 160 | FAST_LIO (GitHub) | GPL-2.0 license; ROS catkin build | https://github.com/hku-mars/FAST_LIO |
| 161 | cartographer (GitHub) | Apache 2.0 license; real-time 2D and 3D SLAM; last commit January 2024 | https://github.com/cartographer-project/cartographer |

### 12.11 Development environment and toolchain

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 162 | CMake 4.4.0 release tracking (Red Hat Bugzilla) | CMake 4.4.0 released, July 2026 | https://bugzilla.redhat.com/show_bug.cgi?id=2452239 |
| 163 | CMake 4.0.0 announcement (CMake Discourse) | Minimum versions below 3.5 no longer supported, March 2025 | https://discourse.cmake.org/t/cmake-4-0-0-available-for-download/13846 |
| 164 | CMake 3.28.0 announcement (Kitware) | C++20 modules supported from 3.28 with Ninja and Visual Studio | https://www.kitware.com/cmake-3-28-0-available-for-download/ |
| 165 | Visual Studio Community (Microsoft) | Free for individuals, academic and open-source use, and up to 5 users in non-enterprise organizations; enterprise defined as more than 250 PCs or $1 million in revenue | https://visualstudio.microsoft.com/vs/community/ |
| 166 | CMake presets in CMake Tools (GitHub, Microsoft) | Preset support, preset conditions, MSVC environment for the `external` strategy | https://github.com/microsoft/vscode-cmake-tools/blob/903aad3/docs/cmake-presets.md |
| 167 | Configure launch.json for C/C++ debugging (Visual Studio Code) | `cppdbg` and `cppvsdbg` debugger types | https://code.visualstudio.com/docs/cpp/launch-json-reference |
| 168 | cmake-presets(7) (CMake) | `condition`, `hidden`, `inherits`, `architecture` and `toolset` fields | https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html |
| 169 | cmake-cxxmodules manual (CMake) | Generators and compilers that support modules; Ninja 1.11 or newer; GCC 14 or newer for module scanning | https://cmake.org/cmake/help/git-stage/_sources/manual/cmake-cxxmodules.7.rst.txt |
| 170 | g++ package in Ubuntu 24.04 (Ubuntu Packages) | GCC 13 is the default C++ compiler on Ubuntu 24.04 | https://packages.ubuntu.com/noble/g++ |
| 171 | Setting up the Jetson Orin Nano Super dev kit on JetPack 7.2 (NVIDIA Developer Forums) | JetPack 7.2 is based on Ubuntu 24.04 | https://forums.developer.nvidia.com/t/setting-up-the-nvidia-jetson-orin-nano-super-dev-kit-on-jetpack-7-2-a-practical-guide-june-2026/372490 |
| 172 | What's new for MSVC (Microsoft Learn) | MSVC 14.51 in Visual Studio 2026 18.6; `/std:c++20`, `/std:c++23preview` and `/std:c++latest` | https://learn.microsoft.com/en-us/cpp/overview/what-s-new-for-msvc |
| 173 | MSVC 14.52 release candidate makes C++23 production-ready (Visual Studio Magazine) | MSVC 14.52 release candidate, October 27, 2026 | https://visualstudiomagazine.com/articles/2026/10/27/msvc-14-52-release-candidate-makes-cpp-23-production-ready.aspx |
| 174 | Using Zephyr without west (Zephyr Project) | Building a Zephyr application with plain CMake and `find_package(Zephyr)` | https://docs.zephyrproject.org/latest/develop/west/without-west.html |
| 175 | teensy-loader-cli package (MSYS2) | GPL-3.0 license, version 2.3, PJRC upstream; Windows package | https://packages.msys2.org/base/mingw-w64-teensy-loader-cli |
| 176 | Getting started guide (Zephyr Project) | Host tools through `apt` and `winget`; Python virtual environment for west; `west sdk install` | https://docs.zephyrproject.org/latest/develop/getting_started/index.html |
| 177 | template_setup_win, v1.0.1 (GitHub, Zephyr Project) | Windows setup script options `/t` (install a toolchain) and `/c` (register the CMake package) | https://github.com/zephyrproject-rtos/sdk-ng/blob/v1.0.1/scripts/template_setup_win |
| 178 | GCC 16.1 released (GCC announce mailing list) | GCC 16.1, April 30, 2026; C++20 by default; experimental reflection and contracts | https://gcc.gnu.org/pipermail/gcc-announce/2026/000190.html |
| 179 | C++26 (Wikipedia) | Standard completed by WG21 in March 2026 | https://en.wikipedia.org/wiki/C%2B%2B26 |
| 180 | Teensyduino download (PJRC) | Teensyduino 1.62 with GCC 11.3.1 | https://www.pjrc.com/teensy/td_download.html |
| 181 | Ninja merges jobserver support (TheBrokenRail) | Ninja shares build jobs with Make, 2025 | https://thebrokenrail.com/2025/06/30/ninja-jobserver.html |
| 182 | CMake 4.2 release notes (CMake) | FASTBuild and Visual Studio 2026 generators added | https://cmake.org/cmake/help/v4.2/release/4.2.html |
| 183 | teensy-cmake-macros (GitHub) | MIT license, tested on Teensy 4.1, CMake 3.24 or newer | https://www.github.com/newdigate/teensy-cmake-macros |
| 184 | Teensy 4.1 board (PlatformIO docs) | PlatformIO supports Teensy 4.1 | https://docs.platformio.org/en/latest/boards/teensy/teensy41.html |
| 185 | Reproducible development environment for Teensy (kummerlaender.eu) | Make-based Teensy core build and command-line flashing | https://blog.kummerlaender.eu/article/reproducible_development_environment_teensy/ |
| 186 | Supported platforms, compilers and languages (ccache) | GCC and MSVC support | https://ccache.dev/platform-compiler-language-support.html |
| 187 | MS Visual Studio (GitHub, ccache wiki) | Embedded debug information (`/Z7`) required with MSVC | https://github.com/ccache/ccache/wiki/MS-Visual-Studio |
| 188 | CLion is now free for non-commercial use (JetBrains) | CLion free for non-commercial use, May 2025 | https://blog.jetbrains.com/clion/2025/05/clion-is-now-free-for-non-commercial-use/ |
