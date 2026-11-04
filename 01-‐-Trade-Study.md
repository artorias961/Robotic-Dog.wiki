# Trade Study: Hardware and Software for a Quadruped Robot

This study selects the actuators, microcontrollers, real-time software, central computer, communication links and time synchronization for the first milestone of the quadruped robot: standing, walking statically and trotting indoors on a gantry, with power and commands carried by a tether (Home page). Each choice is compared with its main alternatives and the reasons they were rejected. The development environment will be described on the Development Environment page.

**As of:** November 3, 2026

**Prices:** USD, list or typical US retail, excluding shipping and sales tax, checked October 29 to November 1, 2026. Memory shortages raised many board prices sharply in 2026, so prices should be confirmed before purchase. The one price in euros is converted at €1 = $1.117 [1].

**Ratings:** ●●● strong · ●●○ adequate · ●○○ weak · ✗ not recommended, judged for this quadruped as defined in section 2.

**Scope:** perception sensors (depth camera and lidar), localization and battery operation are outside the first milestone. Section 9 records the earlier choices so that the work can resume later; the full October 31 comparison remains in the wiki history.

## Contents

1. [Summary](#1-summary)
2. [Evaluation method](#2-evaluation-method)
3. [System architecture](#3-system-architecture)
4. [Timing requirements and the actuator bus](#4-timing-requirements-and-the-actuator-bus)
5. [Actuators](#5-actuators)
6. [Microcontrollers and RTOS](#6-microcontrollers-and-rtos)
    - [6.1 Microcontroller boards](#61-microcontroller-boards)
    - [6.2 Body IMU](#62-body-imu)
    - [6.3 RTOS for the microcontrollers](#63-rtos-for-the-microcontrollers)
7. [Central computer and real-time software](#7-central-computer-and-real-time-software)
    - [7.1 Central computer](#71-central-computer)
    - [7.2 Real-time operating system](#72-real-time-operating-system)
    - [7.3 Framework-free C++ building blocks](#73-framework-free-c-building-blocks)
    - [7.4 C++ libraries](#74-c-libraries)
8. [Communication and time sync](#8-communication-and-time-sync)
    - [8.1 What each board computes](#81-what-each-board-computes)
    - [8.2 Packets](#82-packets)
    - [8.3 Link options](#83-link-options)
    - [8.4 Latency budget](#84-latency-budget)
    - [8.5 Time synchronization](#85-time-synchronization)
9. [Perception sensors (deferred)](#9-perception-sensors-deferred)
10. [Bill of materials](#10-bill-of-materials)
11. [Decision log](#11-decision-log)
12. [Sources](#12-sources)

---

## 1. Summary

The robot uses one Teensy 4.1 microcontroller per leg plus a fifth as a hub, and a central computer running real-time Linux with plain C++. All five Teensy boards communicate with the computer over 100 Mb/s Ethernet (UDP) through a small switch, and the hub distributes a 1 kHz pulse on a dedicated sync wire so that every leg samples at the same instant. Each leg drives its three actuators over classic CAN, one actuator per CAN port, because the actuator bus, not Ethernet, is the tightest part of the 1 kHz cycle (section 4). The firmware runs on the Zephyr real-time operating system (RTOS) and is written in C++20; the computer code is written in C++20.

Table I lists the selected component for each layer, its cost and its runner-up, which is the option to adopt if the primary choice becomes unavailable or too expensive.

**TABLE I: Selected components, costs and runners-up**

| Layer | Selected | Cost | Runner-up |
| --- | --- | --- | --- |
| Actuators (×12) | SteadyWin GIM8108-8 with GDS68 CAN driver | $229.99 each regular, $213.99 on sale; $2,759.88 for 12 at the regular price | Unitree GO-M8010-6 ($369 each, backordered) |
| Leg and hub MCUs (×5) | Teensy 4.1 | $31.50 each, $157.50 for 5 | STM32 Nucleo-H753ZI ($27.59) |
| Actuator bus | Classic CAN at 1 Mb/s, one actuator per Teensy CAN port | $3.95 per transceiver, 12 needed | Two actuators on one port with joint commands at 500 Hz |
| MCU software | Zephyr RTOS 4.4.0, firmware in C++20 | $0 | Bare-metal Teensyduino core |
| Link to the computer | 100 Mb/s Ethernet with UDP through an 8-port gigabit switch | $44.49 | Full-duplex RS-485 through the hub |
| Time sync | 1 kHz sync wire from the hub to each leg | ~$0 | PTP (IEEE 1588) over the same Ethernet |
| Body IMU | TDK ICM-42688-P on SPI | $88 breakout | Bosch BMI088 ($51) |
| Central computer | NVIDIA Jetson Orin Nano Super, or an x86 laptop on the tether for the first milestone | $399 (laptop: existing) | Raspberry Pi 5 8 GB ($180) |
| Computer software | PREEMPT_RT Linux and plain C++20 | $0 | Xenomai 4 |
| Development environment | VS Code, CMake presets, Ninja, GCC, Zephyr SDK | $0 | CLion with the same presets |

Listed hardware for the first milestone: **$3,496.27** with the Jetson (Table XV), before the frame, boards, power parts and test fixtures.

---

## 2. Evaluation method

Each candidate is judged on five criteria, chosen for a research quadruped built by a small team with custom C++ software and no robotics framework:

1. **Performance:** the capability that matters for the component's role, such as peak torque, core speed or link latency.
2. **Timing determinism:** whether the component meets its rate and jitter budget in Table II.
3. **Integration and software support:** C++ interfaces, drivers, documentation and community, and compatibility with PREEMPT_RT Linux, Zephyr and CMake without ROS.
4. **Cost:** the unit price and the total for the quantity required.
5. **Availability and risk:** stock status, supplier continuity, license terms and maturity.

The criteria are weighed qualitatively, and the paragraph above each table states which dominate. A rating with a qualifier, such as "●●○ fallback", applies only under the stated condition. Specifications come from manufacturer data sheets and retailer listings, cited by number in square brackets. Software latency figures are engineering estimates and are labeled as such; wire times and bus loads are calculated.

---

## 3. System architecture

A legged robot is controlled by a hierarchy of feedback loops. Fast inner loops regulate motor current and joint position from local measurements, while slower outer loops plan body motion from the state of the whole robot. Placing each loop on the processor closest to its sensors and actuators keeps the fast loops short and deterministic. Fig. 1 shows this hierarchy for the first milestone, with the update rate of each layer and the link that connects it to the next.

```mermaid
flowchart TB
    OP["Operator<br/>gamepad · telemetry"]
    PC["Central computer<br/>Real-time Linux + C++<br/>Estimator + balance 0.5–1 kHz<br/>Gait 50–200 Hz"]
    SW["Gigabit Ethernet switch<br/>8 ports"]
    HUB["Hub MCU · Teensy 4.1<br/>IMU 1–4 kHz<br/>Bus voltage · e-stop<br/>Sync pulse 1 kHz"]
    L1["Leg 1 MCU · Teensy 4.1<br/>Joint control 1 kHz"]
    L2["Leg 2 MCU · Teensy 4.1<br/>Joint control 1 kHz"]
    L3["Leg 3 MCU · Teensy 4.1<br/>Joint control 1 kHz"]
    L4["Leg 4 MCU · Teensy 4.1<br/>Joint control 1 kHz"]
    A1["3 actuators<br/>one per CAN port"]
    A2["3 actuators<br/>one per CAN port"]
    A3["3 actuators<br/>one per CAN port"]
    A4["3 actuators<br/>one per CAN port"]
    OP -->|Wi-Fi or tether| PC
    PC <-->|"1 Gb/s"| SW
    SW <-->|"UDP · 1 kHz"| HUB
    SW <-->|"UDP · 1 kHz"| L1
    SW <-->|"UDP · 1 kHz"| L2
    SW <-->|"UDP · 1 kHz"| L3
    SW <-->|"UDP · 1 kHz"| L4
    HUB -.->|sync wire| L1
    HUB -.-> L2
    HUB -.-> L3
    HUB -.-> L4
    L1 <-->|"CAN × 3"| A1
    L2 <-->|"CAN × 3"| A2
    L3 <-->|"CAN × 3"| A3
    L4 <-->|"CAN × 3"| A4
```

**Fig. 1.** System architecture for the first milestone. Solid arrows are data links labeled with their bus and rate; dotted arrows are the 1 kHz sync wire.

- **Actuators** contain their own field-oriented-control (FOC) driver, which closes the current loop.
- **Leg MCUs** run joint impedance control, enforce limits and exchange one small UDP packet with the computer every millisecond.
- **The hub** reads the IMU, the motor-bus voltage and the e-stop state, and drives the sync wire that defines when every leg samples.
- **The switch** connects the five Teensy boards and the computer, leaving two ports for a laptop and a later lidar.
- **The central computer** runs state estimation, balance and gait.

> [!NOTE]
> **Under review:** the number of Teensy boards per leg, one as shown here or four. Four per leg needs each board's role defined first, and changes the switch ports, the sync wiring, the latency budget (section 8.4) and the parts list (section 10). Until that is decided, this page assumes one board per leg.

---

## 4. Timing requirements and the actuator bus

A control loop reads sensors, computes a command and applies it at a fixed rate. Its jitter, the variation in the instant at which each iteration runs, acts as a random delay inside the loop; a common rule of thumb keeps jitter below about 5% of the period. Budgets below about 10 µs require a timer interrupt or a motor driver, 10–100 µs suit an RTOS task or a tuned real-time Linux thread, and millisecond budgets are met by ordinary threads. Table II lists the functions of the first milestone.

**TABLE II: Timing requirements by function**

| Function | Typical rate | Jitter budget | Runs on |
| --- | --- | --- | --- |
| Motor current loop (FOC) | 10–40 kHz | < 1 µs | Actuator driver |
| Sync pulse | 1 kHz | < 1 µs skew between legs | Hub timer output → leg edge timestamp in a top-priority interrupt (section 8.5) |
| Joint impedance control | 1 kHz | < 50 µs | Leg MCU, highest-priority task |
| Actuator bus exchange | 1 kHz | < 50 µs | Leg MCU ↔ its 3 actuators |
| Leg ↔ computer packets | 1 kHz | < 50 µs | Ethernet UDP (section 8) |
| IMU sampling | 1–4 kHz | < 10 µs timestamp | Hub MCU, SPI + DMA |
| State estimator | 500 Hz–1 kHz | < 100 µs | Computer real-time thread |
| Balance controller | 500 Hz–1 kHz | < 100 µs | Computer real-time thread |
| Gait (static walk, heuristic trot) | 50–200 Hz | < 1 ms | Computer |
| Teleoperation and telemetry | 10–50 Hz | best effort | Computer |
| Bus voltage and temperature monitoring | 1–10 Hz | best effort | Hub MCU |

**Actuator bus check.** Each joint needs a command frame and a reply frame every cycle. An eight-byte classic CAN frame at 1 Mb/s is 111–135 bits long, including stuff bits and the interframe space, so one frame takes 111–135 µs (calculated). Three actuators on one bus need 6,000 frames/s, a 67–81% load, and 0.67–0.81 ms of every 1 ms cycle. The Teensy 4.1 has three CAN controllers and the Ethernet does not use them, so one actuator per port cuts the exchange to 0.22–0.27 ms at a 22–27% load; this is the selected arrangement. The GIM8108-8 protocol has not been published (section 5), so the frame size is an assumption to be confirmed before the carrier board is drawn.

---

## 5. Actuators

Actuators are selected first because they set the robot's size and dominate its cost. Because every controller is custom, the actuator must include a field-oriented-control driver that accepts torque, position and gain commands and reports position, velocity and torque. A low gear ratio keeps the joint back-drivable, so the leg absorbs impacts and contact forces can be estimated from motor current. The ratings weigh torque per dollar against back-drivability.

The selected actuator is the SteadyWin GIM8108-8 with its GDS68 CAN driver: 22 N·m at stall, 7.5 N·m rated, 396 g and an 8:1 planetary gear [2]. At the regular price of $229.99 it costs about $10.45 per newton-meter of peak torque, the lowest of the back-drivable actuators evaluated [3]. Three facts must be settled before twelve are ordered. The seller lists its driver variants as sold out, with pre-orders shipped from China in 8–15 business days [3]. The GDS68 accepts 12–56 V [2], which sets the motor-bus voltage; the bench supply stays at or below 48 V (section 11). No CAN protocol document has been found; one user configures the motor with ODrive's odrivetool and an "MIT control" input mode [4], so the command format in section 8.2 is an assumption until the seller's manual is obtained. A dual-encoder option is sold [3]; whether it reports the absolute joint angle at power-up decides whether the robot needs a homing routine.

**TABLE III: Integrated actuators**

| Actuator | Cost each | Cost for 12 | Peak torque | Mass | Bus | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SteadyWin GIM8108-8 + GDS68 [2] | $229.99 regular, $213.99 sale; from $85 motor-only [3] | $2,759.88 | 22 N·m stall, 7.5 N·m rated | 396 g with driver | CAN | Lowest cost per N·m of the back-drivable options; 8:1 ratio; 12–56 V; RS-485 on other driver variants | Protocol not published; driver variants sold out at the last check; rated torque about one third of stall | ●●● |
| Unitree GO-M8010-6 [5] | $369 (backordered) | $4,428 | 23.7 N·m [6] | ~530 g | RS-485, 4 Mb/s | Proven in Unitree's quadrupeds; absolute encoder; temperature sensor | 1.6× the cost; backordered; 12–30 V supply | ●●● |
| CubeMars AK70-10 [7] | $398.90–498.90 | $4,787–5,987 | 24.8 N·m | 621 g | CAN | Highest torque evaluated; "MIT mode" for impedance control | Heaviest CubeMars option; about 1.7× the cost | ●●○ |
| CubeMars AK80-9 V3.0 [7] | $479.90–579.90 | $5,759–6,959 | 22 N·m | 490 g | CAN | Lighter than the AK70-10; "MIT mode" | About twice the cost | ●●○ |
| MyActuator RMD-X8 V3, 6:1 [8] | $425 | $5,100 | 6 N·m rated, ~3× overload | 660 g | CAN, 1 Mb/s | Low ratio; 48 V supply | Low rated torque; heaviest unit | ●●○ |

CubeMars "MIT mode" takes position, velocity, stiffness, damping and feed-forward torque in one CAN frame, which suits impedance control. Also considered and rejected: the CubeMars AK60-6 (too little torque for 12 kg), the AK45-36 (a 36:1 gear that back-drives poorly), hobby and serial-bus servos (Feetech, Dynamixel, PWM servos, all below 5 N·m), and standalone drivers such as the mjbots moteus and ODrive S1, which suit a custom actuator that this design does not need.

---

## 6. Microcontrollers and RTOS

### 6.1 Microcontroller boards

One microcontroller (MCU) per leg samples the joint data, runs the impedance controller, enforces limits and exchanges a packet with the computer every millisecond. The relevant criteria are processor speed and floating-point support, the number of CAN ports, an Ethernet link and debugging tools.

The Teensy 4.1 is selected for the four legs and the hub. It has a 600 MHz Arm Cortex-M7 with a double-precision floating-point unit, three CAN controllers (one with CAN FD), eight UARTs and a 100 Mb/s Ethernet physical-layer chip (PHY) that needs an external jack [9]. Its Ethernet controller timestamps frames in hardware for IEEE 1588 [10]. The principal limitation is the lack of an on-board debug probe, so firmware is verified through serial logging, timing pins and an oscilloscope. SparkFun has been the sole manufacturer since March 2025 and lists the board at $31.50 [11], but one large reseller shows it as unavailable [12], so the five boards and a spare should be ordered early.

**TABLE IV: Microcontroller boards**

| Board | Cost | CPU | RAM / flash | CAN | Other I/O | On-board debugger | Rating for a leg |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Teensy 4.1 [9] | $31.50 [11] | Cortex-M7 600 MHz, 64- and 32-bit FPU | 1 MB / 8 MB | 3 (1 is CAN FD) | 100 Mb/s Ethernet PHY, 8 UARTs, 3 SPI, SD | No | ●●● |
| Teensy 4.0 [13] | $23.80 | Same chip | 1 MB / 2 MB | 3 (CAN FD pins are bottom pads) | No Ethernet or SD | No | ●●○ |
| STM32 Nucleo-H753ZI [14] | $27.59 | Cortex-M7 480 MHz | 1 MB / 2 MB | 2 CAN FD | Ethernet, USB | Yes (ST-LINK) | ●●○ (large board) |

Also considered: the Nucleo-G474RE, ESP32-S3, Raspberry Pi Pico 2, Arduino Portenta H7, NXP RT1170 evaluation kit and nRF5340 DK, rejected for lacking Ethernet or hardware CAN, for slower cores, or for price and size. Each CAN port needs an external transceiver, such as the $3.95 Adafruit CAN Pal [15].

### 6.2 Body IMU

An inertial measurement unit (IMU) measures acceleration and angular rate. The state estimator uses it for the body's orientation, so its noise, bias stability and sampling rate affect balance. A raw 6-axis sensor on the hub's SPI bus, sampled at 1–4 kHz, is selected: the TDK ICM-42688-P, whose output data rate reaches 32 kHz [16], on an $88 breakout [17]. The IMU is mounted rigidly near the body's center of mass.

**TABLE V: Body IMU options**

| IMU | Cost | Type | Interface | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- |
| TDK ICM-42688-P breakout [17] | $88 | 6-axis raw | SPI or I2C | Low noise; up to 32 kHz [16] | Breakout costs far more than the chip | ●●● |
| Bosch BMI088 breakout [18] | $51 | 6-axis raw | I2C on this breakout | Designed to resist vibration | Lower output rates; I2C only here | ●●● |
| Adafruit BNO085 [19] | $29.50 | 9-axis with on-chip fusion | I2C, SPI, UART | Ready-made orientation | Fusion is a black box; magnetometer disturbed by motors | ●●○ |

Industrial attitude modules such as the Xsens MTi series were also considered and rejected on cost.

### 6.3 RTOS for the microcontrollers

A real-time operating system (RTOS) guarantees bounded response times, so a 1 kHz joint controller is always dispatched within a known worst-case delay. Zephyr 4.4.0 is selected and pinned by the project's installer scripts; 4.5.0 was released on October 28, 2026, and the next long-term-support release, 4.6, is planned for April 2027 [20]. Its Teensy 4 board support includes the CAN controllers and the Ethernet controller, with no debugger support [21]. The board's default console UART shares its pins with the second CAN port (see the pin table in [21]), so the firmware sends its console to the USB port instead. It adds preemptive threads, logging, a shell, tracing and a BSD-socket network stack [22] under the Apache 2.0 license. The firmware can be written in C++20, selected with one configuration option [23], with exceptions, run-time type information and the standard library available but not std::thread or std::mutex [24]. The Zephyr software development kit (SDK) provides the cross-compiler on Linux, macOS and Windows [25].

The Teensy port of Zephyr is less widely used than PJRC's Teensyduino core, whose libraries do not run under Zephyr. The firmware therefore has a go/no-go gate: if test stage 0 cannot meet the jitter and network budgets after the first bring-up, the firmware moves to the bare-metal Teensyduino core.

**TABLE VI: RTOS options for the leg and hub microcontrollers**

| RTOS | License and cost | Teensy 4.1 support | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| Zephyr 4.4 [20] | Apache 2.0, free | Official board; CAN and Ethernet supported; no debugger [21] | Threads, logging, shell, tracing, CAN and socket APIs; C++20 | Steep learning curve (Kconfig, devicetree, west); less-used port; Teensyduino libraries unavailable | ●●● |
| Bare metal (Teensyduino core) | Free | Native; every Teensy library works | Lowest jitter; best-known path on this board | All scheduling designed by hand; QNEthernet stack is AGPL-3.0 [26] | ●●○ fallback |
| FreeRTOS [27] | MIT, free | Community port | Small, well-documented kernel; runs beside the Teensyduino libraries | Port lacks thread-safe Teensy drivers; no logging or networking of its own | ●●○ |
| Apache NuttX [28] | Apache 2.0, free | Official board; CAN on all 3 ports | POSIX threads; used by PX4 | Separate Unix-style build, outside the CMake presets | ●●○ |

ThreadX, ChibiOS, QP, RTEMS, RT-Thread, µC/OS-III, embOS, Mbed OS and certified commercial kernels were also considered and rejected for lacking a Teensy port, for license terms, or for cost.

Whatever the kernel, the firmware should drive the control loop from a hardware timer, allocate memory statically, notify tasks quickly from CAN and IMU interrupts, save floating-point context in every task (in Zephyr, `CONFIG_FPU` and `CONFIG_FPU_SHARING`, because the Teensy 4.1 board does not enable the floating-point unit by default), and put the motors into a safe state from a watchdog and a fault handler.

---

## 7. Central computer and real-time software

### 7.1 Central computer

The central computer runs state estimation, balance and gait for the first milestone, and perception later. The Jetson Orin Nano Super ($399 since July 2026, up from $249 [29]) is selected for the robot because it can later run neural-network perception, and it draws 7–25 W [30]. It runs JetPack 7.2: Jetson Linux 39.2 on Ubuntu 24.04 with a 6.8 kernel, flashed from an ISO image rather than an SD card [31]. NVIDIA announced the Orin Nano 2 on August 25, 2026, with up to twice the inference performance [32], so the purchase can wait until perception starts. For the tethered milestone, an x86 laptop with a real-time kernel runs the same code and avoids buying the Jetson early.

**TABLE VII: Central computer options**

| Computer | Cost | CPU | RAM | Accelerator | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NVIDIA Jetson Orin Nano Super dev kit [29] | $399 | 6-core Cortex-A78AE | 8 GB | GPU with CUDA | Onboard computer with a path to perception | Price rose 60% in July 2026; successor announced [32]; vendor kernel | ●●● for the robot |
| x86 laptop with a real-time kernel | Existing hardware | x86 | 8 GB or more | — | No purchase; fastest development; Ubuntu 26.04 real-time is free | Tether only | ●●● for the first milestone |
| Raspberry Pi 5 8 GB [33] | $180 | 4× Cortex-A76, 2.4 GHz | 8 GB | None | Large community; real-time Ubuntu available | No accelerator; price more than doubled since launch | ●●○ |

Also considered: Radxa ROCK 5B+, LattePanda boards, AMD Kria KR260, PYNQ-Z2 and the larger Jetson modules, rejected for weaker Linux support, price, power draw or a weak CPU. Plain C++ and POSIX threads port unchanged between x86 and Arm.

### 7.2 Real-time operating system

A standard Linux kernel can delay a waiting high-priority thread by several milliseconds. PREEMPT_RT bounds this latency by making nearly all kernel code preemptible, and it has been part of the mainline kernel since Linux 6.12 on x86, ARM64 and RISC-V [34]. JetPack 7.2's 6.8 kernel predates that, so the Jetson needs NVIDIA's real-time kernel build or Seeed Studio's prebuilt PREEMPT_RT package for JetPack 7.2, which was tested on an Orin Nano Super [35]. On an x86 laptop, Ubuntu 26.04 installs its real-time kernel free with `sudo apt install ubuntu-realtime` [36]. In both cases one or two CPU cores are isolated for the control threads, and loops faster than 1 kHz stay on the Teensy boards.

**TABLE VIII: Real-time options for the central computer**

| Option | Cost | Worst-case latency (typical) | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| PREEMPT_RT on the Jetson (JetPack 7.2) [35] | Free | Tens of µs (estimate) | GPU and real-time control on one board | Vendor kernel; package from a third party or a kernel build | ●●● on the Jetson |
| PREEMPT_RT on x86, Ubuntu 26.04 [36] | Free | Tens of µs on tuned hardware (estimate) | One apt command; all Linux drivers and tools | BIOS, frequency and core isolation must be tuned | ●●● on a laptop |
| Stock Linux | Free | Usually under 100 µs, occasional multi-ms spikes | Zero setup | Not trustworthy for a 1 kHz balance loop | ●●○ bench only |
| Xenomai 4 (EVL) | Free | 7.674 µs measured under full CPU, memory and GPU load [37] | Lowest latency on Linux hardware | Patched kernel per board; real-time code uses its own API | ●●○ |

QNX, IntervalZero RTX64, TenAsys INtime and VxWorks were also considered and rejected for cost, Windows dependence or missing drivers.

### 7.3 Framework-free C++ building blocks

These building blocks replace an RTOS API on Linux:

- `SCHED_FIFO` priorities with `pthread_setschedparam`, and `pthread_setaffinity_np` to pin a thread to a core.
- Kernel boot options `isolcpus=`, `nohz_full=` and `rcu_nocbs=` to keep housekeeping off the control cores.
- `mlockall` at startup so the control thread never page-faults.
- `clock_nanosleep` with `TIMER_ABSTIME` for a drift-free periodic loop.
- Lock-free single-producer, single-consumer buffers (`std::atomic`) between threads.
- `cyclictest` to measure the latency actually achieved.

A minimal control thread, with the period read from the configuration rather than written as a constant:

```cpp
#include <pthread.h>
#include <sched.h>
#include <sys/mman.h>
#include <time.h>

void control_loop(long period_ns) {                      // from the configuration file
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
        next.tv_nsec += period_ns;
        while (next.tv_nsec >= 1'000'000'000) {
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

With the sync wire in section 8.5, the loop can instead wake when the legs' packets for the current pulse arrive, so the computer follows the hub's clock rather than its own.

### 7.4 C++ libraries

The control path stays in one process, using threads and lock-free buffers, so no messaging middleware is needed for the first milestone. Table IX lists the libraries the milestone uses now and the ones that wait for a later controller.

**TABLE IX: C++ libraries**

| Library | Use | License | When |
| --- | --- | --- | --- |
| Eigen [38] | Linear algebra, fixed-size matrices | MPL 2.0 | Now; header-only, also runs on the Teensy |
| MuJoCo [39] | Physics simulation | Apache 2.0 | Now; test gaits before risking hardware |
| Cheetah-Software [40] | Reference quadruped controller | MIT | Now, as a reference for structure |
| OSQP [41] | Quadratic programs for model predictive control | Apache 2.0 | With the MPC trot |
| Pinocchio [42] | Rigid-body kinematics and dynamics | BSD-2 | With whole-body control |

The computer code should first rely on an optimized build type (`RelWithDebInfo`); further add-ons are worth adding only where profiling shows a bottleneck.

---

## 8. Communication and time sync

The leg controllers and the computer form a distributed control system: each leg samples locally, the computer combines all legs into one estimate, and commands return every cycle. Two properties decide whether this works: latency, the delay from measurement to command, and synchronization, which makes all legs sample at the same instant.

The selected link is 100 Mb/s Ethernet with UDP. Each of the five Teensy boards connects by its own cable to an 8-port gigabit switch, to which the computer also connects. A separate 1 kHz sync wire from the hub defines when every leg samples. Should Ethernet prove problematic, the fallback is full-duplex RS-485 from each leg to the hub. Table X lists the parts.

**TABLE X: Parts and cost of the network**

| Item | Part | Cost |
| --- | --- | --- |
| Ethernet jack kit ×5 | PJRC Ethernet Kit for Teensy 4.1, soldering required [43] (also $9.95 at SparkFun [44]) | $3.90 each, $19.50 |
| Switch | TP-Link TL-SG108S, 8-port gigabit, unmanaged | $24.99 list (seen at $17.49) [45] |
| Cables | 6 short Cat5e or Cat6 patch cables | Not priced |
| Sync wire | One twisted pair from the hub to each leg | ~$0 |
| Software | Zephyr BSD sockets on the Teensy; plain UDP sockets on the computer | $0 |
| **Total** | | **$44.49** plus cables |

### 8.1 What each board computes

Work that needs only one leg's data and must happen every cycle stays on that leg's MCU; work that needs the whole body goes to the computer's real-time thread. This keeps packets small and keeps each leg safe when a packet is late.

**TABLE XI: Division of computation between the boards**

| Job | Rate | Runs on | Why there |
| --- | --- | --- | --- |
| Read the latest actuator replies on the sync edge | 1 kHz | Leg MCU | Hardware timers give exact sample times |
| Contact estimate from joint torque and position | 1 kHz | Leg MCU | Needs only that leg's data |
| Forward kinematics and foot Jacobian | 1 kHz | Leg MCU | A few microseconds for a 3-joint leg; lets the leg report foot position and force |
| Joint impedance control, τ = kp(q_des − q) + kd(q̇_des − q̇) + τ_ff | 1 kHz | Leg MCU | Keeps the leg stiff and stable between computer commands |
| Torque and temperature limits, link watchdog | 1 kHz | Leg MCU | Must work if the computer or a cable fails; after 3 missed packets the leg switches to damping |
| Body IMU, bus voltage, e-stop, sync pulse | 1–4 kHz | Hub MCU | One place for body-level sensors and the clock |
| State estimation and balance | 0.5–1 kHz | Computer, real-time thread | Needs all four legs and the IMU together |
| Gait | 50–200 Hz | Computer, separate thread | Its output is targets, not torques |

### 8.2 Packets

Each leg exchanges one fixed-size binary struct per cycle in each direction. The Teensy and the computer's Arm or x86 CPU are all little-endian, so the same header compiles on both ends. The command format (position, velocity, stiffness, damping, feed-forward torque) matches the "MIT mode" of several actuators; whether the GIM8108-8 accepts it in one frame is open (section 5).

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

The hub sends a similar packet with the body IMU, bus voltage and e-stop state. The computer groups the five incoming packets by `tick`, and each leg can tell from the `tick` in a command how many pulses old it is. At 1 kHz, one 55-byte state and one 40-byte command come to about 1 Mb/s each way per leg on the wire, about 1% of a 100 Mb/s link (calculated). This header is meant to live in one shared folder compiled by both the Teensy and computer builds, so that a change cannot reach one side only; that folder does not exist in the code repository yet.

### 8.3 Link options

The key figure of merit is whether all nine packets of a control cycle (five states up, four commands down) fit within 1 ms with margin, together with cost and robustness to motor noise. In Table XII, transfer times are for one 55-byte leg state.

**TABLE XII: Link options between the leg boards and the computer**

| Link | Hardware cost (5 boards + computer side) | Bandwidth | Time for one 55-byte state | Fits 1 kHz with these packets? | Rating |
| --- | --- | --- | --- | --- | --- |
| 100 Mb/s Ethernet + UDP through a switch | $44.49 plus cables | 100 Mb/s per leg, full duplex | 9.7 µs on the wire | Yes; about 1% of each link | ●●● |
| Full-duplex RS-485, one link per leg to the hub | ~$25–50 in transceiver chips [46] and small boards, plus a hub-to-computer link | 5 Mb/s per leg (assumed UART limit, to be measured) | 110 µs at 5 MBd | Yes; 0.19 ms of each 1 ms on the wire | ●●○ fallback |
| Half-duplex RS-485, one shared bus | 5 transceivers | 5 Mb/s shared | 110 µs | Barely; polling four legs takes ~0.84 ms | ●○○ |
| CAN-FD, one shared bus | 5 × $3.95 transceivers plus a computer adapter | 1 Mb/s arbitration, 5 Mb/s data, shared | 140–170 µs (64-byte frame) | No; 1.16–1.40 ms per cycle; fits 500 Hz at 58–70% load | ●○○ |
| Classic CAN, one shared bus | Same as CAN-FD | 1 Mb/s shared | 0.77–0.94 ms (7 frames) | No; 6.1–7.4 ms per cycle, so 136–165 Hz | ✗ |
| USB from each Teensy to the computer | Powered 7-port USB 3 hub, $45 list [47] | 480 Mb/s per device | Waits for the next 125 µs microframe, plus driver time | Yes, but harder to bound | ●●○ bench only |
| EtherCAT | EasyCAT boards at ≈$66 ex VAT (€59.50) each [48], ≈$332–402 for 5; SOEM master free under GPLv3 [49] | 100 Mb/s, one frame through every node | ~40 µs for one frame carrying every board's data | Yes; 100 servo axes at up to 10 kHz [50] | ●○○ |
| SPI | ~$0 in wires; line drivers for longer runs | 10–30 Mb/s | 15–44 µs | Only on short wires | ●○○ |
| Wi-Fi or Bluetooth | An ESP32-class board | Varies | Milliseconds, with spikes | No | ✗ |

**Why the alternatives were rejected.** Full-duplex RS-485 makes the hub a relay with merge and split code and adds about 0.23 ms to the round trip (section 8.4); it remains the fallback because it needs no network stack. A shared CAN-FD or classic CAN bus cannot carry nine packets in 1 ms. USB is polled by the computer, ties every leg's ground to the computer's ground and can re-enumerate after a static discharge, so it suits only bench work. EtherCAT is built for this job but costs about eight times as much in boards and requires an SPI slave controller and a new toolchain on every leg. SPI is single-ended and corrupted by motor noise on cables, and Wi-Fi delays reach tens of milliseconds.

**Known disadvantages of the selected link.** The switch is one more powered box and a single point of failure, so every leg must fall back to damping when packets stop. UDP does not guarantee delivery: sequence numbers and a lost-packet policy are required (reuse the last command for at most two cycles, then damp after the third miss). RJ45 plugs can work loose under vibration, so latching cables and strain relief are needed. The send and receive times of Zephyr's network stack on the Teensy have not been measured. Zephyr's Apache 2.0 stack avoids the AGPL-3.0 terms of QNEthernet, the usual bare-metal stack [26], which matters only if the robot becomes a closed-source product.

### 8.4 Latency budget

The round trip runs from the sync edge, when the legs sample, to the moment each actuator has received the command computed from those samples and replied. Table XIII compares the recommended link with the RS-485 fallback. Wire times are calculated from frame sizes and bit rates; software times are estimates for a tuned PREEMPT_RT system, and Teensy-side times are estimates for a bare-metal stack that must be re-measured under Zephyr. The actuator rows assume one 8-byte classic CAN frame each way at 1 Mb/s, one actuator per CAN port, and an immediate reply; the driver's own delay is measured in test stage 1.

**TABLE XIII: Latency budget for one control cycle**

| Step | Ethernet, leg straight to computer (selected) | RS-485 through the hub |
| --- | --- | --- |
| Sample on the sync edge, take the latest actuator replies | 20 µs | 20 µs |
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
| Leg unpacks the command | 10 µs | 10 µs |
| **Network round trip** | **197–447 µs** | **430–680 µs** |
| Command frame to the actuator | 111–135 µs | 111–135 µs |
| Actuator reply back at the leg | 111–135 µs | 111–135 µs |
| **Sync edge to actuator reply** | **419–717 µs** | **652–950 µs** |
| Spare time in a 1 ms cycle | 283–581 µs | 50–348 µs |

Both fit a 1 kHz loop with one actuator per CAN port, although the RS-485 fallback can leave as little as 50 µs. Two actuators on one port push the Ethernet total to 641–987 µs, which leaves no margin. A 2 kHz computer loop does not fit with classic CAN actuators; a 2 kHz leg-local impedance loop would need only the 222–270 µs CAN exchange inside each 500 µs period. The actual value should be measured by toggling a pin on a leg at the sync edge and again when the actuator reply arrives.

**Recommended Ethernet tuning:**

- Static IP addresses and permanent ARP entries (`ip neigh add <ip> lladdr <mac> dev eth0 nud permanent`), so that no packet waits for address resolution.
- Interrupt coalescing disabled on the computer's port (`ethtool -C eth0 rx-usecs 0`, where the driver allows it).
- The network interrupt thread at a real-time priority above the control thread on PREEMPT_RT.
- All five packets read with one `recvmmsg` call; the controller runs when all five arrive or a deadline passes.
- Energy-Efficient Ethernet disabled (`ethtool --set-eee eth0 eee off`).
- On the Teensy, the network stack is never called from an interrupt; the sync interrupt wakes a high-priority thread, which sends the packet.

### 8.5 Time synchronization

Each processor keeps time with its own crystal, typically within about ±20 parts per million, so two boards can drift apart by 40 µs every second (calculated). The robot needs its boards to agree with each other, not with world time. A pulse every millisecond limits the drift to about 40 ns between pulses.

The selected method is the hub's 1 kHz sync wire, with the pulse number (`tick`) carried in every packet:

1. The hub's timer toggles an output pin every 1 ms by output compare, with no software in the timing path.
2. Each leg receives the edge as a top-priority interrupt, stamps it with its 600 MHz cycle counter and starts its cycle. Zephyr 4.4.0 has no timer-capture interface, so the edge is taken as a GPIO interrupt; Zephyr 4.5.0 adds an experimental one (`CONFIG_COUNTER_CAPTURE`) that would stamp the edge in hardware with a GPT timer.
3. Each leg counts pulses and puts the count in the `tick` field of every packet, so the computer groups packets by tick.
4. If pulses stop for 3–5 ms, the legs fall back to their own timers, switch to damping and set a fault flag.
5. The hub sends its tick with the IMU packet, and the computer fits a running line between tick and its own clock.

The sync signal runs on a twisted pair, driven differentially with an RS-485 transceiver at each end, and the input pin's hysteresis is enabled, so that motor noise cannot produce a false edge. The cycle counter steps every 1.7 ns, and the Cortex-M7 enters an interrupt in 12 cycles (20 ns at 600 MHz), so the expected skew between legs is tens of nanoseconds, provided no other interrupt delays the sync interrupt; Zephyr's devicetree gives most interrupts on this chip the same default priority, so the others are lowered. The requirement is below 1 µs, and the skew is measured in test stage 0.

**TABLE XIV: Time-synchronization methods**

| Method | Cost | Agreement between boards | Rating |
| --- | --- | --- | --- |
| Sync wire from the hub | ~$0 | Tens of ns (estimate) | ●●● |
| PTP (IEEE 1588) over the leg Ethernet | $0 in parts; implementation effort | Sub-µs with hardware timestamps [51]; worse through a switch without PTP support | ●●○ |
| Software timestamps over UDP | $0 | Tens of µs (estimate) | ●●○ for logs |

PTP would remove the wire and could later put a lidar on the same clock, but no ready-made PTP library exists for the Teensy: QNEthernet's IEEE 1588 interface is unreleased [52], and Zephyr's PTP support has not been evaluated with the Teensy's Ethernet driver. GPS pulse-per-second receivers, GPS-disciplined oscillators and chip-scale atomic clocks provide world time, which this robot does not need.

---

## 9. Perception sensors (deferred)

Perception is outside the first milestone. The October 31, 2026 study, kept in the wiki history, recommended the Unitree L2 lidar ($419 [53]) with a built-in IMU and the RealSense D435i depth camera ($351.11 [54]); the Livox Mid-360 ($979 [55]) was the runner-up for outdoor work or PTP time synchronization. Both lidars need less than 25 Mb/s, so they fit a spare port of the switch. Prices and products should be checked again when perception starts. Until then, the frame reserves a top-front mount and the power design reserves 15 W.

---

## 10. Bill of materials

Table XV lists the priced hardware of the first milestone. Items whose design is not yet chosen are listed below the table; their costs are still to be estimated.

**TABLE XV: Priced hardware for the first milestone**

| Part | Quantity | Unit price | Total |
| --- | --- | --- | --- |
| SteadyWin GIM8108-8 with GDS68 driver (regular price) | 12 | $229.99 | $2,759.88 |
| Teensy 4.1 | 5 | $31.50 | $157.50 |
| CAN transceiver (Adafruit CAN Pal) | 12 | $3.95 | $47.40 |
| PJRC Ethernet kit and TL-SG108S switch | 5 + 1 | — | $44.49 |
| TDK ICM-42688-P breakout | 1 | $88.00 | $88.00 |
| Jetson Orin Nano Super (or $0 with an existing laptop on the tether) | 1 | $399.00 | $399.00 |
| **Total** | | | **$3,496.27** |

Not included: frame, legs, belts and pulleys, feet, carrier circuit boards, sync transceivers, the power panel (fuses, contactor, DC-DC converters, current sensing), the bench supply and regeneration clamp, emergency-stop buttons and receiver, the gantry, cables, connectors and spares.

All software in this plan is free for a research team. MSVC is free through Visual Studio Community for individuals, academic and open-source work, and organizations of up to five users that are not enterprises; Microsoft defines an enterprise as an organization with more than 250 PCs or more than $1 million in annual revenue [56].

---

## 11. Decision log

Decisions are recorded here with the date and the reason, newest first. This log moved here from the removed Plan and Status page on November 3, 2026.

**TABLE XVI: Decision log**

| Date | Decision | Reason | Pages affected |
| --- | --- | --- | --- |
| November 3, 2026 | Plan and Status page removed; its open questions and checklist items moved to the TODO lists of the pages they belong to; pages other than Home and this one become TODO lists until the team reaches their stage | A three-person team keeps one place for each fact and writes each page when the work starts | All pages |
| November 3, 2026 | Firmware on Zephyr 4.4.0 in C++20, with the hardware floating-point unit enabled and the console on the USB port | Matches the installer scripts and the leg firmware; C++20 is shared with the computer code; the board leaves the floating-point unit off by default; the default console pins are shared with the second CAN port | Trade Study, Development Environment, Electronics, Software Architecture |
| November 3, 2026 | Sync edge taken as a top-priority GPIO interrupt and stamped with the cycle counter | Zephyr 4.4.0 has no timer-capture interface; 4.5.0 adds an experimental one | Trade Study, Electronics |
| November 1, 2026 | Proposed: wiki cut to the first milestone; Signal Processing merged into Software Architecture; perception, battery and advanced control deferred | Keep the wiki to what the first milestone needs, with one place for each fact | All pages |
| November 1, 2026 | Proposed: one actuator per Teensy CAN port | Three actuators on one 1 Mb/s bus take 0.67–0.81 ms of each 1 ms cycle | Trade Study, Electronics, Requirements |
| November 1, 2026 | Proposed: bench supply at or below 48 V | GDS68 driver rated 12–56 V; margin for regeneration | Power System, Requirements |
| October 31, 2026 | Wiki divided into separate pages | Keep each page focused | All pages |

---

## 12. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Prices were checked between October 29 and November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Euro-U.S. dollar history, 2026 (Pound Sterling Live) | €1 = $1.117, close of October 27, 2026 | https://www.poundsterlinglive.com/history/EUR-USD-2026 |
| 2 | SteadyWin GIM8108-8 listing (AIFITLAB) | GDS68 driver: 12–56 V, 7.5 N·m rated, 22 N·m stall, 396 g, 8:1; RS-485 on GDZ468 drivers; $85 motor-only | https://aifitlab.com/products/steadywin-gim8108-8-planetary-reducer-servo-motor |
| 3 | GIM8108-8 gearmotor (OpenELAB) | $229.99 regular, $213.99 sale; driver variants sold out; dual-encoder option; shipping from China in 8–15 business days | https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics |
| 4 | GIM8108-8 setup with odrivetool (zenn.dev) | User report: motor configured with odrivetool; "MIT control" input mode listed | https://zenn.dev/nutechr/articles/6eae2db2af93d8 |
| 5 | GO-M8010-6 store page (Unitree) | $369 price, backordered | https://shop.unitree.com/products/go1-motor |
| 6 | GO-M8010-6 specs (ServoDatabase) | 23.7 N·m peak torque | https://servodatabase.com/servo/unitree/go-m8010-6 |
| 7 | Robot-dog motors (CubeMars) | AK-series prices, peak torque and mass | https://www.cubemars.com/categorys/robot-dog-motor |
| 8 | MyActuator RMD-X8 V3 (RobotShop) | $425 price, 6 N·m rated, 660 g | https://www.robotshop.com/products/myactuator-myactuator-rmd-x8-v3-can-bus-reduction-ratio-16-helical-gear-w-new-driver-mc-x-500-o |
| 9 | Teensy 4.1 (PJRC) | Teensy 4.1 specifications: CAN, UARTs, Ethernet | https://www.pjrc.com/store/teensy41.html |
| 10 | Teensy 4.1 thread (time-nuts mailing list) | IEEE 1588 timestamping on the Teensy 4.1 Ethernet (secondary source) | https://lists.febo.com/pipermail/time-nuts_lists.febo.com/2020-May/100339.html |
| 11 | SparkFun Teensy press release (SparkFun) | Sole manufacturer since March 13, 2025; Teensy 4.1 $31.50 | https://www.sparkfun.com/sparkfun-teensy-press-release |
| 12 | Teensy 4.1 without pins (RobotShop) | $31.50; currently unavailable | https://robotshop.com/products/teensy-41-usb-microcontroller-development-board-no-pins |
| 13 | Teensy 4.0 (RobotShop) | $23.80 price | https://www.robotshop.com/products/teensy-40-usb-microcontroller-development-board |
| 14 | Nucleo-H753ZI (STMicroelectronics) | $27.59 price | https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html |
| 15 | CAN Pal (Adafruit) | $3.95 transceiver | https://www.adafruit.com/product/5708 |
| 16 | ICM-42688-P datasheet (TDK InvenSense, via Farnell) | Output data rate up to 32 kHz | https://www.farnell.com/datasheets/3045877.pdf |
| 17 | ICM-42688-P breakout (Elecrow) | $88 price | https://www.elecrow.com/icm-42688-p-ultra-low-power-imu-breakout.html |
| 18 | BMI088 I2C breakout (Tindie) | $51 price | https://www.tindie.com/products/bobbiebots/bmi088-i2c-breakout-castellated-pin-version/ |
| 19 | BNO085 breakout (Adafruit) | $29.50 price | https://www.adafruit.com/products/4754 |
| 20 | Releases (Zephyr Project) | Zephyr 4.5.0 released October 28, 2026; long-term-support release 4.6 planned for April 2027 | https://docs.zephyrproject.org/latest/releases/index.html |
| 21 | Teensy 4 board documentation (Zephyr Project) | FlexCAN and ENET supported; pin table, including the default console UART; flashing with west flash after pressing the button; debugging not supported | https://docs.zephyrproject.org/latest/boards/pjrc/teensy4/doc/index.html |
| 22 | BSD sockets (Zephyr Project) | Socket API for UDP, TCP and packet sockets | https://docs.zephyrproject.org/latest/services/connectivity/networking/api/sockets.html |
| 23 | C++ library Kconfig, v4.4.0 (GitHub, Zephyr Project) | Language standards C++98 to C++23 selectable; C++11 is the default | https://github.com/zephyrproject-rtos/zephyr/blob/v4.4.0/lib/cpp/Kconfig |
| 24 | C++ language support (Zephyr Project) | Exceptions, RTTI and the full standard library supported; std::thread and std::mutex not supported | https://docs.zephyrproject.org/latest/develop/languages/cpp/index.html |
| 25 | Zephyr SDK 1.0.1 release (NewReleases) | GCC 14.3.0 and LLVM 19.1.7; Linux, macOS (AArch64) and Windows hosts | https://newreleases.io/project/github/zephyrproject-rtos/sdk-ng/release/v1.0.1 |
| 26 | QNEthernet (GitHub) | Bare-metal Teensy network stack; AGPL-3.0 license | https://github.com/ssilverman/QNEthernet |
| 27 | freertos-teensy (GitHub) | FreeRTOS port for Teensy | https://www.github.com/tsandmann/freertos-teensy |
| 28 | Teensy 4.x board docs (Apache NuttX) | Board configurations, CAN on all 3 ports | https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html |
| 29 | Jetson price increases (CNX Software) | Orin Nano Super developer kit $399 since July 2026, previously $249 | https://cnx-software.com/2026/07/22/nvidia-increases-the-price-of-jetson-modules-and-devkits-by-up-to-101 |
| 30 | Jetson Orin Nano Super (Microcontrollers Lab) | 7–25 W power range | https://microcontrollerslab.com/?p=44315 |
| 31 | JetPack 7.2 downloads and notes (NVIDIA) | Jetson Linux 39.2, Ubuntu 24.04, kernel 6.8, Orin family support; ISO flashing for the Orin Nano developer kit | https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.md |
| 32 | Jetson Orin Nano 2 announcement (LinuxGizmos) | Announced August 25, 2026; up to twice the inference performance of the Orin Nano Super | https://linuxgizmos.com/upcoming-jetson-orin-nano-2-boosts-edge-ai-performance-to-78-tops/ |
| 33 | Raspberry Pi 5 2GB price increase (Phoronix) | Pi 5 8 GB $180 as of October 1, 2026 (other outlets report lower prices; confirm before ordering) | https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50 |
| 34 | Real-time officially comes to Linux (eeNews Europe) | PREEMPT_RT in mainline Linux since 6.12 on x86, ARM64 and RISC-V | https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/ |
| 35 | PREEMPT_RT prebuilt package for reComputer Jetson (Seeed Studio) | PREEMPT_RT DEB for JetPack 7.2 (R39.2) on Orin T234, tested on an Orin Nano Super; updated September 18, 2026 | https://wiki.seeedstudio.com/deploy_preempt_rt_kernel_with_prebuilt_deb_package_on_recomputer_jetson/ |
| 36 | Real-time Ubuntu free in 26.04 (TurboGeek) | Real-time kernel free from Ubuntu 26.04; installed with sudo apt install ubuntu-realtime | https://www.turbogeek.co.uk/real-time-ubuntu-free-in-26-04-who-should-use-it/ |
| 37 | Edge2 supports Xenomai 4 (Khadas) | 7.674 µs maximum latency with CPU, memory and GPU fully loaded | https://www.khadas.com/post/edge2-now-supports-xenomai4-real-time-kernel-unlock-low-latency-performance-on-ubuntu-24-04 |
| 38 | Eigen (GitLab) | MPL 2.0 license, header-only | https://gitlab.com/libeigen/eigen |
| 39 | mujoco (PyPI) | Apache 2.0 license | https://pypi.org/project/mujoco/ |
| 40 | Cheetah-Software (GitHub, MIT Biomimetics) | Reference quadruped controller in C++ | https://github.com/mit-biomimetics/Cheetah-Software |
| 41 | OSQP (GitHub) | Apache 2.0 license | https://github.com/osqp/osqp |
| 42 | Pinocchio (GitHub) | BSD-2 license | https://github.com/stack-of-tasks/pinocchio |
| 43 | Ethernet Kit for Teensy 4.1 (PJRC) | $3.90 jack kit; soldering required | https://pjrc.com/store/ethernet_kit.html |
| 44 | Ethernet Kit for Teensy 4.1 (SparkFun) | $9.95, in stock | https://www.sparkfun.com/ethernet-kit-for-teensy-4-1.html |
| 45 | TL-SG108S deal (Slickdeals) | $24.99 list; $17.49 deal on January 4, 2026 | https://slickdeals.net/f/19058596-17-49-tp-link-tl-sg108s-8-port-gigabit-ethernet-switch-at-amazon |
| 46 | MAX3491 (Analog Devices) | 10 Mb/s RS-485 transceiver, $2.96 at 1,000 units | https://www.analog.com/en/products/max3491.html |
| 47 | Sabrent 7-port hub deal (Slickdeals) | $45 list, $29.99 on sale | https://slickdeals.net/f/18341611-prime-members-sabrent-7-port-usb-3-0-hub-36w-30-more-free-shipping |
| 48 | EasyCAT shield (TinyTronics) | €59.50 ex VAT, €72 incl. VAT | https://www.tinytronics.nl/en/communication-and-signals/ethernet/modules/easycat-shield-arduino-ethercat-shield |
| 49 | SOEM (RT-Labs) | GPLv3 and commercial license terms | https://rt-labs.com/product/soem/ |
| 50 | EtherCAT (Wikipedia) | Cycle times; 100 servo axes at up to 10 kHz | https://en.wikipedia.org/wiki/EtherCAT |
| 51 | flexPTP (GitHub) | Microcontroller PTP better than 100 ns | https://www.github.com/epagris/flexPTP |
| 52 | PTP with QNEthernet (GitHub discussion) | IEEE 1588 interface implemented but unreleased (maintainer, April 7, 2023) | https://github.com/ssilverman/QNEthernet/discussions/34 |
| 53 | 4D LiDAR L2 (Unitree) | $419 price; specifications | https://unitree.com/L2/ |
| 54 | RealSense D435i (CDW-G) | $351.11 price, in stock | https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174 |
| 55 | Livox Mid-360L launch (DroneXL) | Mid-360 $979 list price | https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/ |
| 56 | Visual Studio Community (Microsoft) | Free for individuals, academic and open-source use, and up to 5 users in non-enterprise organizations; enterprise defined as more than 250 PCs or $1 million in revenue | https://visualstudio.microsoft.com/vs/community/ |
