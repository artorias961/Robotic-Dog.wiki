<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Robot Dog Trade Study</h1>
<p>Actuators, microcontrollers, real-time software, communication and timing, central computer and perception sensors for a quadruped robot written in plain C++, without ROS.</p>
<p><strong>As of:</strong> October 31, 2026
<strong>Prices:</strong> USD, list or typical US retail, excluding shipping and sales tax. Memory shortages pushed many board prices up sharply in 2026, so confirm before you buy.
<strong>Ratings:</strong> ●●● strong · ●●○ adequate · ●○○ weak · ✗ not recommended, judged for a robot dog.</p>
<h2>Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#1-summary">Summary</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#2-system-architecture">System architecture</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#3-timing-requirements">Timing requirements</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#4-actuators-and-motor-drivers">Actuators and motor drivers</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#5-microcontrollers-and-rtos">Microcontrollers and RTOS</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#6-central-computer-and-real-time-software">Central computer and real-time software</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#7-communication-and-time-sync">Communication and time sync</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#8-perception-sensors">Perception sensors</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#9-builds-and-budget">Builds and budget</a></li>
<li><a href="https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#10-sources">Sources</a></li>
</ol>
<hr>
<h2>1. Summary</h2>
<p>The plan uses one Teensy 4.1 per leg plus a fifth as a hub, a central computer running real-time Linux with plain C++, a depth camera on the nose and a 3D lidar on the back. All five Teensy boards talk to the computer over 100 Mbit Ethernet (UDP) through a small switch, and the hub sends a 1 kHz pulse on a separate sync wire so every leg samples at the same instant. The fastest loops stay in the motor drivers and microcontrollers; balance, gait and perception run on the computer.</p>

Layer | Pick | Cost | Runner-up
-- | -- | -- | --
Actuators (×12) | SteadyWin GIM8108-8 with CAN driver | ~$214 each, ~$2,568 for 12 | Unitree GO-M8010-6 ($369 each)
Leg and hub MCUs (×5) | Teensy 4.1 | $31.50 each, $157.50 for 5 | STM32 Nucleo-H753ZI ($27.59; Ethernet and an on-board debugger)
MCU software | Bare-metal C++; Apache NuttX if task juggling gets messy | $0 | FreeRTOS
Link to the computer | 100 Mbit Ethernet with UDP through an 8-port gigabit switch | $44.49 (5 jack kits $19.50 + switch $24.99) | Full-duplex RS-485 through the hub (~$25–50 in parts)
Time sync | 1 kHz sync wire from the hub to each leg | ~$0 | PTP (IEEE 1588) over the same Ethernet
Body IMU | TDK ICM-42688-P on SPI | $88 breakout | Bosch BMI088 ($51)
Central computer | NVIDIA Jetson Orin Nano Super | $399 | Raspberry Pi 5 8 GB ($180)
Computer software | Ubuntu with PREEMPT_RT, plain C++20 | $0 | Xenomai 4
Depth camera | RealSense D435i | $351 | Orbbec Gemini 335 ($264)
Lidar | Unitree L2 (3D, built-in IMU) | $419 | Livox Mid-360 ($979)


<p>Not included: battery, frame, feet and foot-contact sensors, actuator-bus transceivers (about $4–13 each, 4–8 per dog), Ethernet patch cables, a DC-DC supply for the switch, connectors and wiring. The premium IMU is converted from £407.55 at about $1.33 per pound.</p>
<p>All software in this plan is free: Teensyduino or NuttX on the microcontrollers; PREEMPT_RT Linux, GCC or Clang, the sensor SDKs and the libraries in section 6.5 on the computer.</p>
<hr>
<h2>10. Sources</h2>
<p>Prices and specs are linked beside each row above. Main references:</p>
<ul>
<li><strong>Actuators and drivers:</strong> <a href="https://shop.unitree.com/products/go1-motor">Unitree GO-M8010-6</a> · <a href="https://servodatabase.com/servo/unitree/go-m8010-6">GO-M8010-6 specs</a> · <a href="https://www.cubemars.com/categorys/robot-dog-motor">CubeMars robot-dog motors</a> · <a href="https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics">SteadyWin GIM8108-8</a> · <a href="https://m.reach.dog/shop/mjbots-robotic-systems/products/moteus-r4-11">moteus r4.11</a> · <a href="https://shop.odriverobotics.com/products/odrive-s1">ODrive S1</a></li>
<li><strong>Microcontrollers and IMUs:</strong> <a href="https://www.pjrc.com/store/teensy41.html">PJRC Teensy 4.1 specs</a> · <a href="https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html">ST Nucleo-H753ZI</a> · <a href="https://www.nxp.jp/MIMXRT1170-EVK">NXP i.MX RT1170 EVK</a> · <a href="https://www.adafruit.com/products/4754">Adafruit BNO085</a> · <a href="https://uk.rs-online.com/web/p/sensor-development-tools/2614472">Xsens MTi-3 kit</a></li>
<li><strong>RTOS:</strong> <a href="https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html">NuttX Teensy-4.x board docs</a> · <a href="https://www.github.com/tsandmann/freertos-teensy">freertos-teensy port</a> · <a href="https://docs.zephyrproject.org/3.7.0/boards/pjrc/teensy4/doc/index.html">Zephyr Teensy 4 board</a> · <a href="https://threadx.io/faq/">Eclipse ThreadX FAQ</a> · <a href="https://chibios.sourceforge.net/docs/19.1/rt/chlicense_8h_source.html">ChibiOS license options</a> · <a href="https://www.segger.com/pricelist-embos.html">SEGGER embOS price list</a> · <a href="https://en.wikipedia.org/wiki/Mbed">Mbed end of life</a> · <a href="https://hubble.com/community/comparisons/zephyr-vs-freertos-for-iot-in-2026-memory-footprint-ecosystem-and-devex-compared/">Hubble: Zephyr vs FreeRTOS 2026</a></li>
<li><strong>Real-time computing:</strong> <a href="https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/">PREEMPT_RT in mainline Linux 6.12</a> · <a href="https://ubuntu.com/real-time?format=md">Real-time Ubuntu</a> · <a href="https://v4.xenomai.org/overview/">Xenomai 4 overview</a> · <a href="https://forum.khadas.com/t/xenomai-4-realtime-kernel-for-edge2-ubuntu-24-04-development-test-release/24912">EVL latency test on RK3588</a> · <a href="https://wiki.seeedstudio.com/flash_preempt_rt_kernel_on_recomputer_jetson_jetpack_6_2_1/">PREEMPT_RT on Jetson</a> · <a href="https://blackberry.qnx.com/en/products/qnx-everywhere">QNX Everywhere</a></li>
<li><strong>Central computers:</strong> <a href="https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html">Jetson price increases, July 2026</a> · <a href="https://www.rttnews.com/3684264/nvidia-unveils-jetson-orin-nano-2-for-edge-ai-robotics">Jetson Orin Nano 2 announcement</a> · <a href="https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50">Raspberry Pi 5 prices, Oct 2026</a> · <a href="https://www.dfrobot.com/search-Lattepanda.html">DFRobot LattePanda prices</a> · <a href="https://www.amd.com/en/products/system-on-modules/kria/k26/kr260-robotics-starter-kit.html">AMD Kria KR260</a> · <a href="https://amd.com/en/corporate/university-program/aup-boards/pynq-z2.html">AMD PYNQ-Z2</a></li>
<li><strong>Communication links:</strong> <a href="https://pjrc.com/store/ethernet_kit.html">PJRC Ethernet Kit</a> · <a href="https://www.sparkfun.com/ethernet-kit-for-teensy-4-1.html">SparkFun Ethernet Kit</a> · <a href="https://slickdeals.net/f/19058596-17-49-tp-link-tl-sg108s-8-port-gigabit-ethernet-switch-at-amazon">TP-Link TL-SG108S price</a> · <a href="https://github.com/ssilverman/QNEthernet">QNEthernet (raw frames, AGPL-3.0)</a> · <a href="https://industrialmonitordirect.com/de/blogs/knowledgebase/raspberry-pi-to-teensy-serial-high-speed-data-transfer-guide">Teensy 4.x UART speeds</a> · <a href="https://www.analog.com/en/products/max3491.html">MAX3491 transceiver</a> · <a href="https://www.sparkfun.com/sparkfun-transceiver-breakout-rs-485.html">SparkFun RS-485 breakout</a> · <a href="https://www.adafruit.com/product/5708">Adafruit CAN Pal</a> · <a href="https://www.pishop.us/product/2-channel-isolated-can-fd-expansion-hat-for-raspberry-pi-multi-protections/">Waveshare CAN-FD HAT</a> · <a href="https://acceptance.reach.dog/shop/openlight-labs/products/canable-2-0">CANable 2.0</a> · <a href="https://m.reach.dog/shop/phytools/products/pcan-usb-fd-adapter">PCAN-USB FD</a> · <a href="https://slickdeals.net/f/18341611-prime-members-sabrent-7-port-usb-3-0-hub-36w-30-more-free-shipping">Sabrent 7-port USB hub price</a> · <a href="https://en.wikipedia.org/wiki/EtherCAT">EtherCAT performance</a> · <a href="https://www.tinytronics.nl/en/communication-and-signals/ethernet/modules/easycat-shield-arduino-ethercat-shield">EasyCAT shield</a> · <a href="https://rt-labs.com/product/soem/">SOEM licensing</a></li>
<li><strong>Time synchronization:</strong> <a href="https://lists.febo.com/pipermail/time-nuts_lists.febo.com/2020-May/100339.html">Teensy 4.1 IEEE 1588 hardware (time-nuts)</a> · <a href="https://github.com/ssilverman/QNEthernet/discussions/71">QNEthernet IEEE 1588 discussion</a> · <a href="https://www.github.com/epagris/flexPTP">flexPTP</a> · <a href="https://www.livoxtech.com/jp/mid-360/specs">Livox Mid-360 specs</a> · <a href="https://livox-wiki-en.readthedocs.io/en/latest/tutorials/new_product/common/time_sync.html">Livox time-sync guide</a> · <a href="https://www.sparkfun.com/sparkfun-gps-breakout-neo-m9n-chip-antenna-qwiic.html">SparkFun NEO-M9N</a> · <a href="https://www.batronix.com/shop/frequency-references/GPSDO/index.html">Leo Bodnar GPSDO prices (Batronix)</a> · <a href="https://www.microchip.com/en-us/product/csac-sa65">Microchip SA65 chip-scale atomic clock</a> · <a href="https://www.gpsworld.com/microchip-technology-unveils-low-noise-chip-scale-atomic-clock/">SA65 specs (GPS World)</a> · <a href="https://www.febo.com/pipermail/time-nuts/2011-June/057595.html">First chip-scale atomic clock at $1,500 (time-nuts, 2011)</a></li>
<li><strong>Depth cameras:</strong> <a href="https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174">RealSense D435i at CDW-G</a> · <a href="https://www.stereolabs.com/en-pe/store/collections/cameras">Stereolabs store</a> · <a href="https://store.orbbec.com/products/Femto-Bolt">Orbbec Femto Bolt</a> · <a href="https://vision-systems.com/embedded/article/55303384/intel-completes-realsense-spinoff">RealSense spin-off</a></li>
<li><strong>Lidars:</strong> <a href="https://unitree.com/L2/">Unitree L2 specs</a> · <a href="https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/">Livox Mid-360 and Mid-360L</a> · <a href="https://www.hesaitech.com/product/jt16/">Hesai JT16</a> · <a href="https://openelab.com/products/hesai-jt16-mini-3d-lidarfor">Hesai JT16 price and range</a> · <a href="https://openelab.com/collections/brands-slamtec">Slamtec price list</a></li>
<li><strong>Software:</strong> <a href="https://docs.rs/crate/iceoryx2/latest">iceoryx2</a> · <a href="https://pypi.org/project/mujoco/">MuJoCo license</a> · <a href="https://github.com/mit-biomimetics/Cheetah-Software">MIT Cheetah-Software</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Robot Dog Trade Study

Actuators, microcontrollers, real-time software, communication and timing, central computer and perception sensors for a quadruped robot written in plain C++, without ROS.

**As of:** October 31, 2026
**Prices:** USD, list or typical US retail, excluding shipping and sales tax. Memory shortages pushed many board prices up sharply in 2026, so confirm before you buy.
**Ratings:** ●●● strong · ●●○ adequate · ●○○ weak · ✗ not recommended, judged for a robot dog.

## Contents

1. [[Summary](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#1-summary)](#1-summary)
2. [[System architecture](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#2-system-architecture)](#2-system-architecture)
3. [[Timing requirements](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#3-timing-requirements)](#3-timing-requirements)
4. [[Actuators and motor drivers](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#4-actuators-and-motor-drivers)](#4-actuators-and-motor-drivers)
5. [[Microcontrollers and RTOS](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#5-microcontrollers-and-rtos)](#5-microcontrollers-and-rtos)
6. [[Central computer and real-time software](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#6-central-computer-and-real-time-software)](#6-central-computer-and-real-time-software)
7. [[Communication and time sync](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#7-communication-and-time-sync)](#7-communication-and-time-sync)
8. [[Perception sensors](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#8-perception-sensors)](#8-perception-sensors)
9. [[Builds and budget](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#9-builds-and-budget)](#9-builds-and-budget)
10. [[Sources](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#10-sources)](#10-sources)

---

## 1. Summary

The plan uses one Teensy 4.1 per leg plus a fifth as a hub, a central computer running real-time Linux with plain C++, a depth camera on the nose and a 3D lidar on the back. All five Teensy boards talk to the computer over 100 Mbit Ethernet (UDP) through a small switch, and the hub sends a 1 kHz pulse on a separate sync wire so every leg samples at the same instant. The fastest loops stay in the motor drivers and microcontrollers; balance, gait and perception run on the computer.

| Layer | Pick | Cost | Runner-up |
| --- | --- | --- | --- |
| Actuators (×12) | SteadyWin GIM8108-8 with CAN driver | ~$214 each, ~$2,568 for 12 | Unitree GO-M8010-6 ($369 each) |
| Leg and hub MCUs (×5) | Teensy 4.1 | $31.50 each, $157.50 for 5 | STM32 Nucleo-H753ZI ($27.59; Ethernet and an on-board debugger) |
| MCU software | Bare-metal C++; Apache NuttX if task juggling gets messy | $0 | FreeRTOS |
| Link to the computer | 100 Mbit Ethernet with UDP through an 8-port gigabit switch | $44.49 (5 jack kits $19.50 + switch $24.99) | Full-duplex RS-485 through the hub (~$25–50 in parts) |
| Time sync | 1 kHz sync wire from the hub to each leg | ~$0 | PTP (IEEE 1588) over the same Ethernet |
| Body IMU | TDK ICM-42688-P on SPI | $88 breakout | Bosch BMI088 ($51) |
| Central computer | NVIDIA Jetson Orin Nano Super | $399 | Raspberry Pi 5 8 GB ($180) |
| Computer software | Ubuntu with PREEMPT_RT, plain C++20 | $0 | Xenomai 4 |
| Depth camera | RealSense D435i | $351 | Orbbec Gemini 335 ($264) |
| Lidar | Unitree L2 (3D, built-in IMU) | $419 | Livox Mid-360 ($979) |

Build totals ([[section 9](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#9-builds-and-budget)](#9-builds-and-budget)): **$1,266.13** budget, **$4,026.98** recommended, **≈$7,049.03** premium.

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

Each layer closes its own loop at the rate shown, so a slow layer never holds up a faster one below it. Dotted lines are the sync wire.

- **Actuators** contain their own field-oriented-control (FOC) driver, which closes the current loop.
- **Leg MCUs** run joint impedance control, read foot contact, and swap one small UDP packet with the computer every millisecond. The bus to the actuators depends on which actuator you pick; Teensy 4.1 has 3 CAN ports (one CAN-FD) and 8 UARTs, so it handles any of them.
- **The hub** reads the IMU, battery and e-stop, and drives the 1 kHz sync wire that tells every leg when to sample. This is the "rest for comms" role.
- **The switch** joins the five Teensy boards, the lidar and the computer. [[Section 7](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#7-communication-and-time-sync)](#7-communication-and-time-sync) compares it with RS-485, CAN, USB and EtherCAT.
- **The central computer** runs state estimation, balance and gait, plus perception and planning.

---

## 3. Timing requirements

The tighter the jitter budget, the closer to the hardware a loop must run. Anything under about 10 µs belongs in a timer interrupt or a motor driver; 10–100 µs fits an RTOS task or a tuned real-time Linux thread; milliseconds are fine on ordinary Linux threads.

| Function | Typical rate | Jitter budget | Runs on |
| --- | --- | --- | --- |
| Motor current loop (FOC) | 10–40 kHz | < 1 µs | Actuator driver |
| Motor velocity / position loop | 1–10 kHz | < 10 µs | Actuator driver or leg MCU interrupt |
| Encoder and foot-force sampling (ADC) | 1–10 kHz | < 10 µs | Leg MCU, timer-triggered DMA |
| Sync pulse | 1 kHz | < 100 ns | Hub timer output → leg timer input capture |
| Joint impedance control | 1–2 kHz | < 50 µs | Leg MCU, highest-priority task |
| Actuator bus exchange | 1 kHz | < 50 µs | Leg MCU ↔ its 3 actuators |
| Leg ↔ computer packets | 1 kHz | < 50 µs | Ethernet UDP ([[section 7](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#7-communication-and-time-sync)](#7-communication-and-time-sync)) |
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

**Bus budget check:** 3 joints × 2 frames (command + feedback) × 1 kHz = 6,000 frames/s per leg. An eight-byte classic CAN frame is 111–135 bits long depending on stuff bits, so a 1 Mbit/s bus carries about 7,400–9,000 of them per second and would run at about 67–81% load. CAN-FD, with a faster data phase and 64-byte frames, leaves comfortable headroom. With classic-CAN actuators, spread each leg across two of the Teensy's three CAN ports, or run joint commands at 500 Hz.

---

## 4. Actuators and motor drivers

Choose actuators first: they set the dog's size and are usually the largest cost. Because you are writing your own controllers, pick an actuator with a built-in FOC driver that accepts torque, position and gain commands and reports position, velocity and torque. Hobby PWM servos give no feedback and cannot do torque control.

**Pick:** SteadyWin GIM8108-8 with its CAN driver, at about $214 each. At about $9.70 per newton-metre of peak torque, it is the cheapest of the back-drivable actuators here (only the 36:1 AK45-36 and the feedback-less DS3225 hobby servo cost less per N·m), and its low 8:1 gear ratio keeps the legs back-drivable and tolerant of impacts. Seller listings disagree on driver-variant pricing (from $85 motor-only), so confirm before ordering. The Unitree GO-M8010-6 is the proven upgrade.

### 4.1 Integrated actuators

| Actuator | Cost each | Cost for 12 | Peak torque | Mass | Bus | Notes | Fit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [[SteadyWin GIM8108-8](https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics)](https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics) + GDS68 driver | ~$214; [[from $85 motor-only](https://aifitlab.com/products/steadywin-gim8108-8-planetary-reducer-servo-motor)](https://aifitlab.com/products/steadywin-gim8108-8-planetary-reducer-servo-motor) | ~$2,568 | 22 N·m stall, 7.5 N·m rated | 396 g with driver | CAN | 8:1 planetary, 48 V; RS-485 on other driver variants | ●●● |
| [[Unitree GO-M8010-6](https://shop.unitree.com/products/go1-motor)](https://shop.unitree.com/products/go1-motor) | $369 (backordered) | $4,428 | [[23.7 N·m](https://servodatabase.com/servo/unitree/go-m8010-6)](https://servodatabase.com/servo/unitree/go-m8010-6) | ~530 g | RS-485, 4 Mbps | 6.33:1, 12–30 V, absolute encoder, temperature sensor; sold for Unitree's own dogs | ●●● |
| [[CubeMars AK70-10](https://www.cubemars.com/categorys/robot-dog-motor)](https://www.cubemars.com/categorys/robot-dog-motor) | $398.90–498.90 | $4,787–5,987 | 24.8 N·m | 621 g | CAN | Integrated driver | ●●○ |
| [[CubeMars AK80-9 V3.0](https://www.cubemars.com/categorys/robot-dog-motor)](https://www.cubemars.com/categorys/robot-dog-motor) | $479.90–579.90 | $5,759–6,959 | 22 N·m | 490 g | CAN | Lighter than the AK70-10 at similar torque | ●●○ |
| [[CubeMars AK60-6 V3.0](https://www.cubemars.com/categorys/robot-dog-motor)](https://www.cubemars.com/categorys/robot-dog-motor) | $229.90–298.90 | $2,759–3,587 | 9 N·m | 380 g | CAN | For a lighter dog | ●●○ |
| [[CubeMars AK45-36](https://www.cubemars.com/categorys/robot-dog-motor)](https://www.cubemars.com/categorys/robot-dog-motor) | $149.90–185.90 | $1,799–2,231 | 24 N·m | 340 g | CAN | 36:1 gearing is strong but hard to back-drive, so it absorbs impacts poorly | ●○○ |
| [[MyActuator RMD-X8 V3, 6:1](https://www.robotshop.com/products/myactuator-myactuator-rmd-x8-v3-can-bus-reduction-ratio-16-helical-gear-w-new-driver-mc-x-500-o)](https://www.robotshop.com/products/myactuator-myactuator-rmd-x8-v3-can-bus-reduction-ratio-16-helical-gear-w-new-driver-mc-x-500-o) | $425 | $5,100 | 6 N·m rated, ~3× overload | 660 g | CAN, 1 Mbps | 48 V | ●●○ |
| [[Feetech STS3215](https://robotshop.com/products/feetech-12v-30kgcm-magnetic-encoding-servo-sts3215)](https://robotshop.com/products/feetech-12v-30kgcm-magnetic-encoding-servo-sts3215) | $49.22 incl. US tariffs (out of stock) | $590.64 | 30 kg·cm (2.9 N·m) at 12 V | — | Half-duplex serial, up to 1 Mbps | Reports position, speed, load and temperature; desktop-size dogs only | ●●○ small dog |
| [[Dynamixel XM430-W350-T](https://www.generationrobots.com/en/402710-dynamixel-xm430-w350-t-servo.html)](https://www.generationrobots.com/en/402710-dynamixel-xm430-w350-t-servo.html) | €264.50 ex VAT | €3,174 | 4.1 N·m at 12 V | 82 g | TTL multi-drop | Current-based control; expensive per N·m | ●○○ |
| [[DS3225 hobby servo](https://rcdrone.top/products/dsservo-ds3225-update-servo)](https://rcdrone.top/products/dsservo-ds3225-update-servo) | $17.88 | $214.56 | ~25 kg·cm | — | PWM | No feedback, no torque control | ✗ |

CubeMars price ranges depend on configuration. CubeMars AK actuators also offer an "MIT mode" that takes position, velocity, stiffness, damping and feed-forward torque in one CAN frame, which suits impedance control.

### 4.2 Standalone drivers (for your own motor and gearbox)

| Driver | Cost each | Cost for 12 | Supply and current | Bus | Notes | Fit |
| --- | --- | --- | --- | --- | --- | --- |
| [[mjbots moteus r4.11](https://m.reach.dog/shop/mjbots-robotic-systems/products/moteus-r4-11)](https://m.reach.dog/shop/mjbots-robotic-systems/products/moteus-r4-11) | $59 (sale; $79 regular) | $708 | 10–44 V, 100 A peak phase, 22 A continuous with cooling | CAN-FD, 5 Mbps | Integrated absolute magnetic encoder; 14.2 g | ●●● |
| [[ODrive S1](https://shop.odriverobotics.com/products/odrive-s1)](https://shop.odriverobotics.com/products/odrive-s1) | $149 (sold out) | $1,788 | 12–48 V, 40 A continuous | CAN 2.0B, 1 Mbps (CAN-FD experimental) | On-board magnetic encoder | ●●○ |

A do-it-yourself actuator also needs a motor, a gearbox and a housing. That costs more time than money, but it is where open-source designs such as MIT Mini Cheetah started.

---

## 5. Microcontrollers and RTOS

### 5.1 Microcontroller boards

**Pick:** Teensy 4.1 for every leg and for the hub, at $31.50 each. It has the fastest single core here (600 MHz Cortex-M7), a CAN-FD port, 8 UARTs for RS-485 or serial servos, a 100 Mbit Ethernet port with IEEE 1588 timestamp hardware (add a $3.90 jack kit), and 480 Mbit/s USB for programming and bench tests. Its main gap is debugging: there is no on-board debug probe, so you rely on prints, GPIO timing pins and a scope. SparkFun has manufactured Teensy boards since March 2025.

| Board | Cost | CPU | RAM / flash | CAN | Other I/O | On-board debugger | Fit for a leg |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [[Teensy 4.1](https://www.pjrc.com/store/teensy41.html)](https://www.pjrc.com/store/teensy41.html) | [[$31.50 without pins](https://robotshop.com/products/teensy-41-usb-microcontroller-development-board-no-pins)](https://robotshop.com/products/teensy-41-usb-microcontroller-development-board-no-pins), [[$35.50 with pins](https://pjrc.com/store/teensy41_pins.html)](https://pjrc.com/store/teensy41_pins.html) | Cortex-M7 600 MHz, 64- and 32-bit FPU | 1 MB / 8 MB, PSRAM option | 3 (1 is CAN-FD) | 100 Mbit Ethernet PHY, USB host, 8 UARTs, 3 SPI, 4 encoder timers, SD | No | ●●● |
| [[Teensy 4.0](https://www.robotshop.com/products/teensy-40-usb-microcontroller-development-board)](https://www.robotshop.com/products/teensy-40-usb-microcontroller-development-board) | $23.80 | Same chip | 1 MB / 2 MB | 3 (CAN-FD pins are bottom pads) | Smaller; no Ethernet or SD | No | ●●● |
| [[STM32 Nucleo-H753ZI](https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html)](https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html) | $27.59 | Cortex-M7 480 MHz | 1 MB / 2 MB | 2 CAN-FD | Ethernet, USB | Yes (ST-LINK) | ●●○ (large board) |
| [[STM32 Nucleo-G474RE](https://www.tme.com/in/en/katalog/stm-development-kits_113434/p,stmicroelectronics_35/)](https://www.tme.com/in/en/katalog/stm-development-kits_113434/p,stmicroelectronics_35/) | $21.40 | Cortex-M4F 170 MHz | 128 KB / 512 KB | 3 CAN-FD | Motor-control timers, fast ADCs; no Ethernet | Yes (ST-LINK) | ●●○ (also good for DIY motor drivers) |
| [[ESP32-S3-DevKitC-1 N8R8](https://www.jameco.com/z/5336-Adafruit-Industries-Esp32-S3-Devkitc-1-N8R8-Esp32-S3-Wroom-1-8MB-Flash-8MB-PSRAM_2524143.html)](https://www.jameco.com/z/5336-Adafruit-Industries-Esp32-S3-Devkitc-1-N8R8-Esp32-S3-Wroom-1-8MB-Flash-8MB-PSRAM_2524143.html) | $31.55 (clones from ~$12) | 2× Xtensa LX7 240 MHz | 512 KB + 8 MB PSRAM / 8 MB | 1 classic CAN, no FD | Wi-Fi, Bluetooth LE; FreeRTOS built in | Yes (USB JTAG) | ●○○ for legs, ●●○ for wireless telemetry |
| [[Raspberry Pi Pico 2](https://www.cnx-software.com/2024/08/08/raspberry-pi-pico-2-raspberry-pi-rp2350-dual-core-risc-v-or-arm-cortex-m33-microcontroller/)](https://www.cnx-software.com/2024/08/08/raspberry-pi-pico-2-raspberry-pi-rp2350-dual-core-risc-v-or-arm-cortex-m33-microcontroller/) | $5 | 2× Cortex-M33 150 MHz | 520 KB / 4 MB | None (software CAN over PIO) | PIO state machines for encoders and custom buses | Via a separate debug probe | ●○○ |
| [[Arduino Portenta H7](https://www.switch-science.com/collections/arduino/products/9001)](https://www.switch-science.com/collections/arduino/products/9001) | ~$114 list | Cortex-M7 480 MHz + M4 240 MHz | 1 MB / 16 MB | 2 CAN-FD (on dense connector) | Wi-Fi, Bluetooth, Ethernet | No | ●○○ (price) |
| [[NXP MIMXRT1170-EVKB](https://www.nxp.jp/MIMXRT1170-EVK)](https://www.nxp.jp/MIMXRT1170-EVK) | $182.85 | Cortex-M7 1 GHz + M4 400 MHz | 2 MB on chip + SDRAM | 3 CAN-FD | Gigabit Ethernet | Yes | ●○○ (bench board) |
| [[nRF5340 DK](https://www.digikey.com/en/videos/n/nordic-semiconductor/introducing-the-nrf5340-dk)](https://www.digikey.com/en/videos/n/nordic-semiconductor/introducing-the-nrf5340-dk) | $47.53 | 2× Cortex-M33 128 + 64 MHz | 512 KB / 1 MB | None | Bluetooth LE, Thread | Yes (J-Link) | ✗ for legs; ●●○ as a handheld remote |

Add one transceiver per CAN or RS-485 port, such as the $3.95 [[Adafruit CAN Pal](https://www.adafruit.com/product/5708)](https://www.adafruit.com/product/5708) or the $12.50 [[SparkFun RS-485 breakout](https://www.sparkfun.com/sparkfun-transceiver-breakout-rs-485.html)](https://www.sparkfun.com/sparkfun-transceiver-breakout-rs-485.html); none of these boards has one built in. Links between the boards and the computer are compared in [[section 7](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#7-communication-and-time-sync)](#7-communication-and-time-sync).

### 5.2 Body IMU

**Pick:** a raw 6-axis IMU on the hub's SPI bus, read at 1–4 kHz, feeding your own estimator. The TDK ICM-42688-P is the pick; the Bosch BMI088 is the vibration-hardened runner-up. Mount it rigidly near the body's center of mass. The lidar and cameras below have their own IMUs, which help their own processing but should not replace the body IMU.

| IMU | Cost | Type | Max output rate | Interface | Notes | Fit |
| --- | --- | --- | --- | --- | --- | --- |
| [[TDK ICM-42688-P breakout](https://www.elecrow.com/icm-42688-p-ultra-low-power-imu-breakout.html)](https://www.elecrow.com/icm-42688-p-ultra-low-power-imu-breakout.html) | $88 | 6-axis raw | Up to 32 kHz | SPI or I2C | Very low noise; the bare chip costs a few dollars if you make your own board | ●●● |
| [[Bosch BMI088 breakout](https://www.tindie.com/products/bobbiebots/bmi088-i2c-breakout-castellated-pin-version/)](https://www.tindie.com/products/bobbiebots/bmi088-i2c-breakout-castellated-pin-version/) | $51 | 6-axis raw | Gyro 2 kHz, accel 1.6 kHz | I2C on this breakout (chip also supports SPI) | Designed to resist vibration; common in drone flight controllers | ●●● |
| [[Adafruit BNO085](https://www.adafruit.com/products/4754)](https://www.adafruit.com/products/4754) | $29.50 | 9-axis with on-chip fusion | Lower than raw IMUs | I2C, SPI, UART | Ready-made orientation, but the fusion is a black box and its magnetometer is disturbed by motor fields | ●●○ |
| [[Xsens MTi-3 development kit](https://uk.rs-online.com/web/p/sensor-development-tools/2614472)](https://uk.rs-online.com/web/p/sensor-development-tools/2614472) | £407.55 ex VAT (≈$542) | Factory-calibrated AHRS module | — | USB / UART | Industrial quality; overkill for a first dog | ●●○ |
| [[Xsens MTi-630 development kit](https://www.cytechsystems.com/de/product/mti-630-dk)](https://www.cytechsystems.com/de/product/mti-630-dk) | ~$1,619 reference price | Industrial AHRS | — | USB / RS-232 / CAN | Built for vehicles and survey rigs | ●○○ |

### 5.3 RTOS for the microcontrollers

**Pick:** start with bare-metal C++ on the Teensyduino core, using timer interrupts for the control loop. Move to Apache NuttX or FreeRTOS only if task juggling gets messy. NuttX has the most complete Teensy 4.1 port, including all three CAN buses.

| RTOS | License and cost | C++ | Teensy 4.1 support | Strengths for robotics / DSP | Weaknesses | Fit |
| --- | --- | --- | --- | --- | --- | --- |
| Bare metal (Teensyduino core) | Free | Native | Native; every Teensy library works | Lowest jitter; 4 dedicated interval timers, nested interrupt priorities, DMA | You design all scheduling; gets messy past ~5 concurrent jobs | ●●● |
| [[Apache NuttX](https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html)](https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html) | Apache 2.0, free | Yes (POSIX + libc++) | Official board: CAN on all 3 FlexCAN ports (CAN3 is FD), encoder, PWM, Ethernet, SD | POSIX threads like Linux; tickless mode down to 10 µs on a Teensy base-board config; powers the PX4 autopilot | Unix-style build; smaller community than [FreeRTOS](https://www.github.com/tsandmann/freertos-teensy) or Zephyr | ●●● |
| [FreeRTOS](https://www.github.com/tsandmann/freertos-teensy) | MIT, free | Yes (C API, C++ wrappers) | Community port via PlatformIO with a C++20 toolchain | Tiny, best-documented kernel; static allocation; huge example base | Port has no thread-safe Teensy drivers, so shared peripherals need your own locks | ●●○ |
| [[Zephyr](https://docs.zephyrproject.org/3.7.0/boards/pjrc/teensy4/doc/index.html)](https://docs.zephyrproject.org/3.7.0/boards/pjrc/teensy4/doc/index.html) | Apache 2.0, free | Yes (C++17/20) | Official board, but only GPIO, I2C, UART, USB, SD and Ethernet are enabled; CAN needs your own devicetree work | Unified drivers, CAN-FD and sensor APIs, logging, tracing; same code across STM32 and nRF | Steep learning curve (Kconfig, devicetree, west); thin Teensy port | ●●○ |
| [[Eclipse ThreadX](https://threadx.io/faq/)](https://threadx.io/faq/) | MIT since 2024, free | Yes | No Teensy board; generic Cortex-M7 port | Safety certified (IEC 61508, ISO 26262); very fast context switch | You write the board layer; community smaller since Microsoft handed it off | ●●○ |
| [[ChibiOS/RT](https://chibios.sourceforge.net/)](https://chibios.sourceforge.net) | GPL3 kernel, Apache HAL; [[zero-cost commercial license up to 500 cores](https://chibios.sourceforge.net/docs/19.1/rt/chlicense_8h_source.html)](https://chibios.sourceforge.net/docs/19.1/rt/chlicense_8h_source.html) (reduced feature set, no source changes) | Yes (C++ wrapper) | No mainline Teensy port | Very fast kernel, excellent STM32 drivers; used in ArduPilot flight controllers | Best only on STM32; license terms more complex | ●○○ on Teensy, ●●● on STM32 |
| QP/C++ active objects | GPL or paid commercial | Native C++ | Runs bare-metal on any Cortex-M or on top of an RTOS | Event-driven state machines fit gait modes, fault handling and leg state logic; no blocking calls | Different programming model to learn | ●●○ as a layer |
| RTEMS | BSD-2, free | Yes (POSIX) | No Teensy port | Space-grade heritage, multicore support | Aimed at bigger processors; heavier setup | ●○○ |
| RT-Thread | Apache 2.0, free | Yes | No Teensy port | Rich components; strong Chinese MCU ecosystem | Thinner English documentation | ●○○ |
| µC/OS-III | Apache 2.0, free | Yes | Generic Cortex-M7 port | Mature, well-documented kernel with a textbook | Smaller community today | ●○○ |
| [[SEGGER embOS](https://www.segger.com/pricelist-embos.html)](https://www.segger.com/pricelist-embos.html) | Free non-commercial; commercial $4,980 (object) or $7,480 (source) per core and compiler | Yes | Generic Cortex-M7 port | Excellent tooling (SystemView timing traces) | Closed source; paid for products | ●○○ |
| Mbed OS | Free, but end of life July 2026 | Yes | — | — | [[Archived by Arm](https://en.wikipedia.org/wiki/Mbed)](https://en.wikipedia.org/wiki/Mbed); do not start new work on it | ✗ |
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
| NVIDIA Jetson Orin Nano Super dev kit | [[$399 since July 2026](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html)](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html) (was $249) | 6-core Cortex-A78AE | 8 GB | 67 TOPS GPU with CUDA | [[7–25 W](https://microcontrollerslab.com/?p=44315)](https://microcontrollerslab.com/?p=44315) | Runs every camera here, including ZED; PREEMPT_RT kernel available. [[Orin Nano 2](https://www.rttnews.com/3684264/nvidia-unveils-jetson-orin-nano-2-for-edge-ai-robotics)](https://www.rttnews.com/3684264/nvidia-unveils-jetson-orin-nano-2-for-edge-ai-robotics) (~2× inference) ships in the first half of 2027 | ●●● |
| Raspberry Pi 5 (8 GB) | [[$180 as of Oct 1, 2026](https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50)](https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50) (launched at $80); 16 GB $305 | 4× Cortex-A76, 2.4 GHz | 8 GB | None built in | — | Huge community; [[Ubuntu's real-time kernel has a Pi variant](https://ubuntu.com/blog/enable-real-time-ubuntu)](https://ubuntu.com/blog/enable-real-time-ubuntu); tight on CPU for SLAM, vision and control at once | ●●○ |
| [[Radxa ROCK 5B+](https://dev.to/revenueclaw/orange-pi-5-max-vs-rock-5b-the-32gb-sbc-battle-in-2026-3ho0)](https://dev.to/revenueclaw/orange-pi-5-max-vs-rock-5b-the-32gb-sbc-battle-in-2026-3ho0) | ~$251 (8 GB, mid-2026 listing) | RK3588, 8 cores | 8–32 GB | 6 TOPS NPU | — | About twice the CPU of a Pi 5; Linux support less polished | ●●○ |
| [[LattePanda IOTA](https://www.dfrobot.com/product-2989.html)](https://www.dfrobot.com/product-2989.html) | $339 (8 GB), $459 (16 GB); both currently unavailable | Intel N150, 4 cores | 8–16 GB | Intel integrated GPU | 6–15 W | Palm-sized x86 with an RP2040 co-processor on board; every SDK installs as on a laptop; weak for neural networks | ●●○ |
| [[LattePanda Mu](https://www.dfrobot.com/search-lattepanda-mu.html)](https://www.dfrobot.com/search-lattepanda-mu.html) | $359 (N100, 8 GB) to $599 (N305, 16 GB), plus a $39–89 carrier | Intel N100 (4 cores) or N305 (8 cores) | 8–16 GB | Integrated GPU | — | Compute module, so you can design your own carrier board into the body later | ●○○ (price) |
| LattePanda Mu Ultra | $599 (Core Ultra 5 226V) / $699 (Core Ultra 7 256V), 16 GB | Intel Core Ultra | 16 GB | Intel NPU and Arc GPU | — | Newest Mu; strong CPU and NPU in a module | ●●○ |
| [[LattePanda Sigma](https://www.dfrobot.com/search-Lattepanda.html)](https://www.dfrobot.com/search-Lattepanda.html) | $709 (16 GB), $819 (32 GB) | Core i5-1340P, 12 cores / 16 threads | 16–32 GB | Iris Xe | [[Up to 44 W](https://www.pakronics.com.au/products/lattepanda-sigma-x86-windows-linux-single-board-computer-server-df-dfr1091)](https://www.pakronics.com.au/products/lattepanda-sigma-x86-windows-linux-single-board-computer-server-df-dfr1091) | Fastest CPU in this size; drains a dog-sized battery quickly | ●○○ |
| [[LattePanda 3 Delta 864](https://www.dfrobot.com/search-Lattepanda.html)](https://www.dfrobot.com/search-Lattepanda.html) | $369 (back order) | Celeron N5105, 4 cores | 8 GB | — | — | Older generation | ✗ |
| [[AMD Kria KR260](https://www.amd.com/en/products/system-on-modules/kria/k26/kr260-robotics-starter-kit.html)](https://www.amd.com/en/products/system-on-modules/kria/k26/kr260-robotics-starter-kit.html) | $349 | 4× Cortex-A53 + 2× Cortex-R5F real-time cores + FPGA | 4 GB | FPGA fabric | — | On-chip real-time cores and FPGA are appealing, but needs FPGA skills and the A53 cores are slow for perception | ●○○ |
| [[TUL PYNQ-Z2](https://amd.com/en/corporate/university-program/aup-boards/pynq-z2.html)](https://amd.com/en/corporate/university-program/aup-boards/pynq-z2.html) | $129 | [[2× Cortex-A9, 650 MHz + Zynq-7020 FPGA](https://www.notebookcheck.net/TUL-PYNQ-Z2-An-Arduino-and-Raspberry-Pi-compatible-Xilinx-Zynq-C7Z020-based-PYNQ-development-board.426529.0.html)](https://www.notebookcheck.net/TUL-PYNQ-Z2-An-Arduino-and-Raspberry-Pi-compatible-Xilinx-Zynq-C7Z020-based-PYNQ-development-board.426529.0.html) | 512 MB | FPGA fabric | — | Great for learning FPGA motor control or DSP; too weak and USB 2.0-limited as the main computer | ✗ as main computer, ●○○ as an FPGA side board |
| Jetson Orin NX 16 GB | [[$999 module (1,000-unit price)](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html)](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html) plus a carrier board | 8-core Cortex-A78AE | 16 GB | CUDA GPU, faster than Orin Nano | — | Same software as Orin Nano with more headroom | ●●○ |
| Jetson AGX Orin 64 GB dev kit | $3,499 (was $1,999) | 12-core Cortex-A78AE | 64 GB | 275 TOPS | Up to 60 W | Overkill and heavy for a small dog | ●○○ |
| Jetson AGX Thor dev kit | $5,499 (was $3,499) | 14-core Arm | 128 GB | Blackwell GPU | [[40–130 W](https://www.electronics-lab.com/get-nvidia-jetson-agx-thor-developer-kit-at-just-3499-with-2070-tflops-ai-performance-for-edge-ai-and-robotics/)](https://www.electronics-lab.com/get-nvidia-jetson-agx-thor-developer-kit-at-just-3499-with-2070-tflops-ai-performance-for-edge-ai-and-robotics/) | Built for humanoids; far beyond a hobby dog | ✗ |

You can develop all the central-computer code on a laptop running Ubuntu's real-time kernel, with the Teensy boards plugged into the same switch, and move it to the robot's board later. Plain C++ and POSIX threads port unchanged between x86 and ARM.

### 6.2 Real-time operating system options

Computers do have an RTOS equivalent: Linux with PREEMPT_RT. It has been part of the [[mainline kernel since 6.12](https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/)](https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/) on x86, ARM64 and RISC-V, it is free, and you write plain C++ against POSIX threads.

**Pick:** Ubuntu 26.04 with its real-time kernel, plain C++20, and one or two isolated CPU cores for the control threads. Keep loops faster than 1 kHz on the Teensy boards.

| Option | Cost | Worst-case latency (typical) | C++ / tooling | Pros | Cons | Fit |
| --- | --- | --- | --- | --- | --- | --- |
| PREEMPT_RT Linux + plain C++ | Free; [Ubuntu 26.04 installs it with `apt install ubuntu-realtime`](https://ubuntu.com/real-time?format=md); [[free Ubuntu Pro on up to 5 machines](https://www.phoronix.com/news/Ubuntu-24.04-LTS-Real-Time)](https://www.phoronix.com/news/Ubuntu-24.04-LTS-Real-Time) for 22.04 and 24.04 | Tens of µs on tuned hardware | Any compiler, gdb, perf, all Linux drivers (RealSense, lidar SDKs, CUDA) | Normal Linux development; same code runs on a laptop | Must tune BIOS, CPU frequency and core isolation; some GPU drivers add latency | ●●● |
| Stock Linux + plain C++ (no RT kernel) | Free | Usually under 100 µs, but occasional multi-ms spikes | Same | Zero setup; fine for perception and planning | Not trustworthy for a 1 kHz balance loop | ●●○ if the MCUs close all fast loops |
| [[Xenomai 4 (EVL)](https://v4.xenomai.org/overview/)](https://v4.xenomai.org/overview/) dual kernel | Free (GPL / LGPL / MIT) | [[7.7 µs max under full CPU, memory and GPU stress](https://forum.khadas.com/t/xenomai-4-realtime-kernel-for-edge2-ubuntu-24-04-development-test-release/24912)](https://forum.khadas.com/t/xenomai-4-realtime-kernel-for-edge2-ubuntu-24-04-development-test-release/24912) on an RK3588 board | C/C++ via libevl; real-time threads must use EVL calls only | Lowest latency possible on Linux hardware | Patched kernel per board; real-time code cannot use normal Linux calls | ●●○ |
| PREEMPT_RT on NVIDIA Jetson | Free | Tens of µs | JetPack + CUDA | GPU vision and real-time control on one board; [[Seeed ships prebuilt RT kernel packages](https://wiki.seeedstudio.com/flash_preempt_rt_kernel_on_recomputer_jetson_jetpack_6_2_1/)](https://wiki.seeedstudio.com/flash_preempt_rt_kernel_on_recomputer_jetson_jetpack_6_2_1/) | Kernel builds can be fiddly; users report boot issues on some carriers | ●●● if Jetson is the computer |
| [[QNX SDP 8.0](https://blackberry.qnx.com/en/products/qnx-everywhere)](https://blackberry.qnx.com/en/products/qnx-everywhere) | Free for non-commercial use; paid license for products | Low µs (microkernel RTOS) | POSIX C++, Momentics IDE | True RTOS on x86 and Raspberry Pi; great to learn | Closed source; few drivers for depth cameras, lidars or GPUs | ●○○ for this robot |
| [[IntervalZero RTX64](https://embedded-world.de/en/exhibitors-products/i/intervalzero/rtx64)](https://embedded-world.de/en/exhibitors-products/i/intervalzero/rtx64) (Windows) | Commercial, quote only | Low µs | Visual Studio C/C++; dedicates 1–63 cores to real time | Keep Windows for the GUI side | Cost; Windows only; overkill here | ●○○ |
| [[TenAsys INtime](https://tenasys.com/wp-content/uploads/2021/08/TenAsys-INtime-RTOS-datasheet-07022024.pdf)](https://tenasys.com/wp-content/uploads/2021/08/TenAsys-INtime-RTOS-datasheet-07022024.pdf) (Windows) | Commercial, quote only | Low µs | Visual Studio | Hard real time next to Windows | Cost; Windows only | ●○○ |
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

With the sync wire in [[section 7](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#7-communication-and-time-sync)](#7-communication-and-time-sync), the loop can instead wake when the legs' packets for the current pulse arrive, so the computer follows the hub's clock rather than its own.

### 6.4 Messaging between processes, without ROS

**Pick:** keep the 1 kHz control path inside one process using threads and lock-free buffers. Use iceoryx2 for zero-copy hand-off of camera and lidar data between processes, and LCM or plain UDP for telemetry to your laptop.

| Tool | License and cost | Transport | Pros | Cons | Fit |
| --- | --- | --- | --- | --- | --- |
| One process, threads + lock-free ring buffers | $0 | Shared memory inside one process | Lowest latency; nothing to install | One crash stops everything | ●●● for control |
| [[iceoryx2](https://docs.rs/crate/iceoryx2/latest)](https://docs.rs/crate/iceoryx2/latest) | Apache 2.0 or MIT, $0 | Zero-copy shared memory between processes | Latency stays flat as messages grow; C and C++ bindings on a Rust core | Same machine only | ●●● for sensor data |
| [[LCM](https://github.com/lcm-proj/lcm)](https://github.com/lcm-proj/lcm) | LGPL 2.1, $0 | UDP multicast | Used by MIT's open-source Mini Cheetah software; simple message definitions; logging and playback tools | Older project; copies every message | ●●○ |
| [[Eclipse Zenoh](https://github.com/eclipse-zenoh/zenoh)](https://github.com/eclipse-zenoh/zenoh) | EPL 2.0 or Apache 2.0, $0 | Shared memory, UDP, TCP | One API from microcontrollers (zenoh-pico) to the laptop | Newer; bigger dependency | ●●○ |
| [[eCAL](https://github.com/eclipse-ecal/ecal)](https://github.com/eclipse-ecal/ecal) | Apache 2.0, $0 | Shared memory + UDP | Built-in recorder and player | Large install | ●●○ |
| [[ZeroMQ](https://github.com/zeromq/libzmq)](https://github.com/zeromq/libzmq) | MPL 2.0, $0 | TCP, IPC sockets | Mature and simple for telemetry and remote commands | No zero-copy between processes; not for the 1 kHz path | ●●○ for telemetry |
| Plain UDP + your own packed structs | $0 | UDP | Full control; also how Ethernet lidars and the leg boards talk to you ([[section 7.2](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#72-packets)](#72-packets)) | You write versioning, logging and playback | ●●○ |

### 6.5 C++ libraries for your own algorithms

These are libraries you call, not frameworks that own your program.

| Library | Use | License and cost | Notes |
| --- | --- | --- | --- |
| [[Eigen](https://gitlab.com/libeigen/eigen)](https://gitlab.com/libeigen/eigen) | Linear algebra, fixed-size matrices | MPL 2.0, $0 | Header-only; runs on the Teensy too |
| [[Pinocchio](https://github.com/stack-of-tasks/pinocchio)](https://github.com/stack-of-tasks/pinocchio) | Rigid-body kinematics and dynamics | BSD-2, $0 | Fast dynamics and derivatives for MPC and whole-body control |
| [[OSQP](https://github.com/osqp/osqp)](https://github.com/osqp/osqp) | Quadratic programs (MPC, whole-body control) | Apache 2.0, $0 | Sparse solver, embedded code generation |
| [[qpOASES](https://github.com/coin-or/qpOASES)](https://github.com/coin-or/qpOASES) | Small dense quadratic programs | LGPL 2.1, $0 | Used by MIT Cheetah-Software for its convex MPC |
| [[acados](https://github.com/acados/acados)](https://github.com/acados/acados) | Fast nonlinear MPC | BSD-2, $0 | Generates C code for real-time loops |
| [[CasADi](https://github.com/casadi/casadi)](https://github.com/casadi/casadi) | Symbolic modeling and code generation | LGPL 3.0, $0 | Write the model once, generate C |
| [[GTSAM](https://github.com/borglab/gtsam)](https://github.com/borglab/gtsam) | Factor-graph state estimation | BSD, $0 | Leg-inertial and visual-inertial odometry |
| [[KISS-ICP](https://github.com/PRBonn/kiss-icp)](https://github.com/PRBonn/kiss-icp) | Lidar odometry | MIT, $0 | C++ core usable without ROS; most lidar-inertial SLAM packages (FAST-LIO and others) are ROS-based |
| [[OpenCV](https://github.com/opencv/opencv)](https://github.com/opencv/opencv) | Image processing | Apache 2.0, $0 | Works directly with RealSense and Orbbec frames |
| [[Open3D](https://github.com/isl-org/Open3D)](https://github.com/isl-org/Open3D) | Point clouds and meshes | MIT, $0 | Filtering, registration, visualization |
| [[MuJoCo](https://pypi.org/project/mujoco/)](https://pypi.org/project/mujoco/) | Physics simulation | Apache 2.0, $0 | C API; test gaits before risking hardware |
| [[Cheetah-Software](https://github.com/mit-biomimetics/Cheetah-Software)](https://github.com/mit-biomimetics/Cheetah-Software) | Reference quadruped controller | MIT, $0 | MIT Mini Cheetah's C++ code: convex MPC, whole-body control, LCM, real-time Linux. Read it for structure. |

---

## 7. Communication and time sync

The goal is not raw speed but a short, fixed delay and one shared clock. At 1 kHz, a jitter budget of 5% of the period is 50 µs, so each link below is judged on whether it can carry every leg's packet both ways, every millisecond, with time to spare for the control math.

**Pick:** 100 Mbit Ethernet with UDP. Each of the five Teensy boards (four legs and the hub) has its own cable to an 8-port gigabit switch, and the computer and the lidar plug into the same switch. A separate 1 kHz sync wire from the hub tells every leg when to sample. The actuator buses (CAN, RS-485 or UART) stay local to each leg. If Ethernet gives you trouble, the fallback is full-duplex RS-485 from each leg to the hub, with the hub forwarding to the computer.

| Item | Part | Cost |
| --- | --- | --- |
| Ethernet jack kit ×5 | [[PJRC Ethernet Kit for Teensy 4.1](https://pjrc.com/store/ethernet_kit.html)](https://pjrc.com/store/ethernet_kit.html) (also [[$9.95 at SparkFun](https://www.sparkfun.com/ethernet-kit-for-teensy-4-1.html)](https://www.sparkfun.com/ethernet-kit-for-teensy-4-1.html)); soldering required | $3.90 each, $19.50 |
| Switch | [[TP-Link TL-SG108S](https://slickdeals.net/f/19058596-17-49-tp-link-tl-sg108s-8-port-gigabit-ethernet-switch-at-amazon)](https://slickdeals.net/f/19058596-17-49-tp-link-tl-sg108s-8-port-gigabit-ethernet-switch-at-amazon), 8-port gigabit, unmanaged | $24.99 list (seen at $17.49) |
| Cables | 7 short Cat5e or Cat6 patch cables; 7 of the 8 ports are used (4 legs, hub, computer, lidar), leaving one for a laptop | Not priced; a few dollars each |
| Sync wire | One extra conductor plus ground from the hub to each leg | ~$0 |
| Software | [[QNEthernet](https://github.com/ssilverman/QNEthernet)](https://github.com/ssilverman/QNEthernet) on the Teensy, plain UDP sockets on Linux | $0 |
| **Total** | | **$44.49** plus cables |

### 7.1 What each board computes

Work that needs only one leg's sensors and must happen every cycle stays on that leg's MCU. Work that needs the whole body goes to the computer's real-time thread. Work that can arrive late goes to ordinary threads. This keeps packets small, and it keeps each leg safe when a packet is late.

| Job | Rate | Runs on | Why there |
| --- | --- | --- | --- |
| Sample encoders, motor current and foot sensors on the sync edge | 1–10 kHz | Leg MCU | Hardware timers and DMA give exact sample times |
| Filtering and velocity estimation | Every sample | Leg MCU | Cheap with CMSIS-DSP; the packet carries clean values, not raw samples |
| Foot contact detection | 1 kHz | Leg MCU | Needs only that leg's data; reacts within one cycle |
| Forward kinematics and foot Jacobian | 1 kHz | Leg MCU | A few microseconds for a 3-joint leg at 600 MHz; lets the leg report foot position and force |
| Joint impedance control, τ = kp(q_des − q) + kd(q̇_des − q̇) + τ_ff | 1–2 kHz | Leg MCU | Keeps the leg stiff and stable between computer commands |
| Torque and temperature limits, link watchdog | 1 kHz | Leg MCU | Must still work if the computer or a cable fails; after a few missed packets the leg switches to damping only |
| Body IMU, battery, e-stop, sync pulse | 1–4 kHz | Hub MCU | One place for body-level sensors and the clock |
| State estimation and balance / whole-body control | 0.5–1 kHz | Computer, real-time thread | Needs all four legs and the IMU together |
| Gait MPC | 30–200 Hz | Computer, separate thread | Heavy solver; its output is targets, not torques |
| Perception, SLAM, neural networks | 1–30 Hz | Computer, ordinary threads or GPU | Can be late without the dog falling |

### 7.2 Packets

Send one fixed-size binary struct per leg per cycle in each direction. The Teensy and the computer's ARM or x86 CPU are all little-endian, so the same header compiles on both ends. The command format (position, velocity, stiffness, damping, feed-forward torque) matches the "MIT mode" many actuators accept, so the leg can pass it straight on or interpolate it.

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

The hub sends a similar packet with the body IMU, battery and e-stop state. The computer groups the five incoming packets by `tick`, and each leg can tell from the `tick` in a command how many pulses old it is. At 1 kHz, one 55-byte state and one 40-byte command come to about 1 Mbit/s each way per leg, roughly 1% of a 100 Mbit link.

### 7.3 Link options

Times are for one 55-byte leg state at the rates shown. "Fits 1 kHz" counts all nine packets per cycle (five states up, four commands down).

| Link | Hardware cost (5 boards + computer side) | Bandwidth | Time for one 55-byte state | Fits 1 kHz with these packets? | Fit |
| --- | --- | --- | --- | --- | --- |
| 100 Mbit Ethernet + UDP through a switch | $44.49 plus cables | 100 Mbit/s per leg, full duplex | 9.7 µs on the wire | Yes; about 1% of each link | ●●● |
| Full-duplex RS-485, one link per leg to the hub | ~$25–50 in transceiver chips and small boards, plus a hub-to-computer link | 5 Mbit/s per leg (Teensy UART limit) | 110 µs at 5 Mbaud | Yes; 0.19 ms of each 1 ms on the wire | ●●○ fallback |
| Half-duplex RS-485, one shared bus | 5 transceivers: $1–3 as chips, $12.50 as SparkFun breakouts | 5 Mbit/s shared | 110 µs | Barely; polling four legs takes ~0.84 ms | ●○○ |
| CAN-FD, one shared bus | 5 × $3.95 Adafruit CAN Pal, plus a computer adapter at $35–347 | 1 Mbit/s arbitration, 5 Mbit/s data, shared | 140–170 µs (64-byte frame) | No; 1.15–1.39 ms per cycle. Fits 500 Hz at 58–69% load | ●○○ at 1 kHz, ●●○ at 500 Hz |
| Classic CAN, one shared bus | Same as CAN-FD | 1 Mbit/s shared | 0.78–0.95 ms (7 frames) | No; 5.9–7.2 ms per cycle, so about 140–170 Hz | ✗ |
| USB from each Teensy to the computer | Powered 7-port USB 3 hub, $45 list (seen at $29.99), plus cables | 480 Mbit/s per device | Waits for the next 125 µs USB microframe, plus driver time | Yes, but harder to bound | ●●○ to start on the bench |
| EtherCAT | EasyCAT (LAN9252) boards at €59.50 ex VAT, ~€300–360 for 5; SOEM master free under GPLv3 | 100 Mbit/s, one frame passes through every node | ~40 µs for one frame carrying every board's data | Yes, easily; 100 servo axes can run at up to 10 kHz | ●○○ for a hobby dog, ●●● for a product |
| SPI | ~$0 in wires; line drivers for longer runs | 10–30 Mbit/s | 15–44 µs | Yes, on short wires | ●○○ |
| Wi-Fi or Bluetooth | ~$12–32 per ESP32 board | Varies | Milliseconds, with spikes | No | ✗ |

### 7.4 Pros and cons of each link

#### 100 Mbit Ethernet with UDP through a switch (pick) — ●●●

**Cost:** $19.50 for five PJRC jack kits plus $24.99 for the switch, $44.49 in all before cables. The computer uses its built-in port.

Pros:

- Shortest wire time of the low-cost options: about 10 µs per packet, against 110 µs on RS-485 and 140–170 µs on CAN-FD.
- Each leg has its own full-duplex port, so legs never wait for each other and there is no bus arbitration.
- Each leg talks straight to the computer, so the hub is not a relay: no extra hop, no merge code, and about 0.23 ms less round trip than RS-485 through the hub ([[section 7.5](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#75-latency-budget)](#75-latency-budget)).
- Huge headroom: the 1 kHz traffic uses about 1% of each link, leaving room for 2 kHz loops, bigger packets, logging and debug streams.
- Teensy 4.1 already has the Ethernet PHY on board; you add only a $3.90 jack kit.
- The jacks contain isolation transformers and the pairs are differential, so the link tolerates motor noise and ground offsets.
- Plain UDP sockets on the computer: no special drivers, the same code on Jetson, Raspberry Pi or an x86 laptop.
- Wireshark and `tcpdump` show every packet with timestamps, which makes debugging much easier than on a serial bus.
- The lidar and your laptop share the same switch; plug a laptop into the spare port to watch or record traffic.
- Easy to grow: a tail, an arm or a second sensor board is one more port.
- Two upgrade paths without new hardware: QNEthernet can send raw Ethernet frames, skipping IP and UDP, and the Teensy's Ethernet MAC has IEEE 1588 timestamp hardware for PTP.
- Commodity parts: a replacement switch or cable is available almost anywhere.

Cons:

- Software, not the wire, sets the latency: the Teensy's network stack and Linux receive path take tens of µs and need tuning ([[section 7.5](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#75-latency-budget)](#75-latency-budget)).
- The switch is one more box that needs power (a DC-DC converter from the battery) and space, and it is a single point of failure for all legs. Each leg must fall back to damping when packets stop.
- A store-and-forward switch adds a few µs and some jitter. Cheap unmanaged switches have no traffic priority, so a 1,500-byte lidar frame can hold the computer's port for about 12 µs.
- RJ45 plugs are bulky and can work loose under vibration. Use latching cables and strain relief, or industrial M12 connectors at extra cost.
- UDP does not guarantee delivery. You need sequence numbers, timeouts and a rule for lost packets (reuse the last command once, then damp).
- Nothing in Ethernet itself aligns the legs' sampling; that is what the sync wire (or PTP) is for.
- The Teensy port is 100 Mbit only, and running Ethernet adds some power draw and a jack to mount on every leg.
- QNEthernet, the usual Teensy stack, is licensed AGPL-3.0. That is fine for a personal robot; a closed-source product would need another stack, such as NuttX networking (Apache 2.0).
- Cat5e cable is thicker and stiffer than a 2- or 4-wire bus harness, which matters where cables cross moving joints.

#### Full-duplex RS-485, one link per leg to the hub (fallback) — ●●○

**Cost:** 8 full-duplex transceiver chips such as the 10 Mbps [[MAX3491](https://www.analog.com/en/products/max3491.html)](https://www.analog.com/en/products/max3491.html) ($2.96 each at 1,000-unit list price, more for a few) on small boards you make, about $25–50 in all. Pairs of $12.50 half-duplex SparkFun breakouts also work but cost about $200 for 16. The hub still needs its own link to the computer, such as one more $3.90 Ethernet kit.

Pros:

- Each leg has its own two wire pairs, so there is no arbitration and the timing is identical every cycle.
- The Teensy's hardware UART and DMA move the bytes; no network stack, so software latency is a few µs and very predictable.
- Thin, light cabling: two twisted pairs plus ground per leg.
- Differential signaling tolerates motor noise over several metres.
- Teensy 4.1 has 8 UARTs, so the hub can serve four legs with ports to spare.
- Cheap transceiver chips, and a USB-to-RS-485 adapter lets your laptop listen in.
- Full duplex: the hub can send commands while legs send state.
- No switch to power, buy or fail.

Cons:

- Over ten times slower on the wire than Ethernet: 110 µs per state packet at 5 Mbaud, and the round trip is about 0.23 ms longer.
- 5 Mbaud is near the Teensy's UART ceiling (6 Mbaud is marginal), so there is little room for bigger packets or a 2 kHz loop.
- The hub becomes a relay: an extra hop, merge and split code to write, and a single point of failure in software as well as hardware.
- Common MAX485 modules are half-duplex and rated at 2.5 Mbit/s, so you will likely need fast full-duplex chips on your own boards.
- Needs termination resistors, fail-safe biasing and a shared ground reference; mistakes cause intermittent errors.
- You write framing, CRC checks and resynchronization after errors yourself.
- Star wiring from the hub means four cable runs converging on one board.

#### Half-duplex RS-485, one shared bus — ●○○

**Cost:** 5 transceivers, $1–3 each as chips or $12.50 each as SparkFun breakouts ($62.50).

Pros:

- Fewest wires: one twisted pair daisy-chained through the body.
- Cheapest hardware; the same bus style as Dynamixel and Unitree actuators.
- Simple master-slave polling from the hub; easy to reason about.

Cons:

- Polling four legs (command, reply and two turnarounds each) takes about 0.84 ms of every 1 ms cycle at 5 Mbaud.
- Legs are served one after another, so without the sync wire they also sample at different times.
- Bus turnaround timing (driver enable and disable) is fiddly at high baud rates.
- One stuck transmitter or broken wire takes down every leg at once.
- Termination and biasing still required.

#### CAN-FD, one shared bus — ●○○ at 1 kHz, ●●○ at 500 Hz

**Cost:** 5 × $3.95 Adafruit CAN Pal transceivers ($19.75, 5 Mbit/s data phase), plus a computer adapter: [[$54.95 Waveshare isolated 2-channel CAN-FD HAT](https://www.pishop.us/product/2-channel-isolated-can-fd-expansion-hat-for-raspberry-pi-multi-protections/)](https://www.pishop.us/product/2-channel-isolated-can-fd-expansion-hat-for-raspberry-pi-multi-protections/) for a Pi, [[$35 CANable 2.0](https://acceptance.reach.dog/shop/openlight-labs/products/canable-2-0)](https://acceptance.reach.dog/shop/openlight-labs/products/canable-2-0) (CAN-FD support still in beta), or [[$347 PEAK PCAN-USB FD](https://m.reach.dog/shop/phytools/products/pcan-usb-fd-adapter)](https://m.reach.dog/shop/phytools/products/pcan-usb-fd-adapter).

Pros:

- Arbitration, CRC, automatic retransmission, error counters and bus-off handling are all in hardware.
- Multi-drop: one twisted pair through every node.
- Very noise-tolerant and proven in cars and industrial machines.
- The Teensy's FlexCAN hardware has receive mailboxes, a FIFO and a timestamp on every frame.
- Same skills and tools (`candump`, SocketCAN) as CAN actuators, so one bus type for the whole robot.
- SocketCAN on Linux is standard and simple to use from C++.
- Message IDs set priority, so an e-stop frame always wins arbitration.
- Hardware filters keep unwanted frames off the CPU.

Cons:

- Shared bandwidth: the nine packets need 1.15–1.39 ms per cycle at 1 Mbit/s arbitration and 5 Mbit/s data, so 1 kHz does not fit; 500 Hz uses 58–69% of the bus.
- Only one of the Teensy's three CAN ports (CAN3) supports CAN-FD, and CAN actuators may need the other two.
- Frame sizes jump in steps (48, 64 bytes), so a 55-byte state uses a 64-byte frame.
- The computer needs an adapter. USB adapters add USB polling and driver delay, and the well-supported CAN-FD ones are expensive.
- Data rates above 5 Mbit/s need better transceivers and short, careful stubs.
- Bit timing, sample points and termination take tuning.
- Under load, lower-priority nodes wait for the bus, so jitter grows with traffic.

#### Classic CAN, one shared bus — ✗ at 1 kHz

**Cost:** same transceivers ($3.95 each) and adapters as CAN-FD; the $35 CANable 2.0 handles classic CAN at up to 1 Mbit/s.

Pros:

- All of CAN's robustness, the cheapest adapters and the widest tool support.
- Fine for slow traffic such as battery, temperature and fault messages.

Cons:

- Only 8 bytes per frame: one 55-byte state needs 7 frames, and all nine packets need 5.9–7.2 ms per cycle, so the bus tops out around 140–170 Hz.
- No room to grow; even 500 Hz does not fit.

#### USB from each Teensy to the computer — ●●○ to start on the bench

**Cost:** a powered 7-port USB 3 hub ([[$45 list, seen at $29.99](https://slickdeals.net/f/18341611-prime-members-sabrent-7-port-usb-3-0-hub-36w-30-more-free-shipping)](https://slickdeals.net/f/18341611-prime-members-sabrent-7-port-usb-3-0-hub-36w-30-more-free-shipping)) plus cables; no extra parts on the Teensy.

Pros:

- No extra hardware: the Teensy's native 480 Mbit/s USB port is already there.
- Fastest way to start writing code; each board appears as `/dev/ttyACM*` or a raw HID device.
- High bandwidth for streaming debug data and logs.
- Power and data on one cable during bench tests.
- Firmware uploads over the same cable.

Cons:

- USB is polled by the computer: each transfer waits for the next 125 µs microframe, then passes through the Linux USB and serial drivers, so delay and jitter are harder to bound than on Ethernet.
- USB connectors are not built for vibration, and motor noise or static can cause a disconnect and re-enumeration in the middle of a stride.
- Not isolated: USB ties every leg's ground to the computer's ground, inviting ground loops with the motor supply.
- Usually shares the computer's USB controller and bandwidth with the depth camera.
- Needs udev rules so each leg keeps the same device name.
- No time sync of its own; you still need the sync wire.

#### EtherCAT — ●○○ for a hobby dog, ●●● for a product

**Cost:** one LAN9252-based slave board per node, such as [[EasyCAT](https://www.tinytronics.nl/en/communication-and-signals/ethernet/modules/easycat-shield-arduino-ethercat-shield)](https://www.tinytronics.nl/en/communication-and-signals/ethernet/modules/easycat-shield-arduino-ethercat-shield) at €59.50 ex VAT (€72 incl. VAT), about €300–360 for five. The [[SOEM](https://rt-labs.com/product/soem/)](https://rt-labs.com/product/soem/) master is free under GPLv3 for evaluation; its commercial license starts at €490 per year plus a €3,000 sign-up fee. The computer's Ethernet port becomes dedicated to EtherCAT, so the lidar needs a second port.

Pros:

- Built for exactly this job: industrial motion control with hard real-time cycles; 1,000 digital I/O in about 30 µs, 100 servo axes at up to 10 kHz.
- Distributed clocks keep every node within well under 1 µs of each other, with no extra sync wire.
- Line topology: one cable daisy-chains through the legs, no switch.
- Each node reads and writes its data as the frame passes through, in hardware.
- Built-in diagnostics: the working counter in every frame flags any cycle in which a node missed its data.
- Many commercial servo drives speak EtherCAT, so it opens a path to industrial actuators.
- The master is software on a normal Ethernet port.

Cons:

- About €60–72 per node, or €300–360 for five, against $44.49 for the Ethernet jack kits and switch together.
- The Teensy has no EtherCAT controller; it talks to the LAN9252 over SPI, adding code and latency, and the EasyCAT is an Arduino-shield board you must wire to a Teensy by hand.
- Steep learning curve: ESI device-description files, the INIT/PRE-OP/SAFE-OP/OP state machine, process-data mapping and EEPROM setup.
- SOEM's free version is GPLv3 and meant for evaluation; a product needs the paid license or another master.
- A dedicated network port for EtherCAT, so the lidar needs another (a ~$11–15 USB 3 gigabit adapter).
- Small hobby community compared with UDP.

#### SPI — ●○○

**Cost:** wires only for short runs; line drivers (for example RS-422 chips) for anything longer.

Pros:

- Fast and simple: 10–30 MHz clocks move 55 bytes in 15–44 µs, full duplex, with DMA on both ends.
- Deterministic, because the master sets the clock.
- No protocol stack at all.

Cons:

- Single-ended and meant for a few centimetres on one circuit board; motor noise corrupts it on cables.
- The Teensy has little library support as an SPI slave.
- From Linux user space, each `spidev` transfer costs tens of µs of overhead, and the SPI pins must be enabled in the device tree.
- One chip-select line per leg, and no error checking unless you add a CRC.

#### Wi-Fi or Bluetooth — ✗ for control

**Cost:** about $12–32 for an ESP32 board.

Pros:

- No cables; fine for teleoperation, telemetry and a handheld remote.

Cons:

- Delays of milliseconds with spikes of tens of ms and occasional dropouts.
- Shares the air with every other device; interference changes from room to room.
- Never close a control loop over it.

### 7.5 Latency budget

Round trip from the sync edge to the leg applying the new command, comparing the pick with the RS-485 fallback. Wire times are calculated; software times are estimates for a tuned PREEMPT_RT system. The actuator bus inside each leg is the same for both and not included.

| Step | Ethernet, leg straight to computer (pick) | RS-485 through the hub |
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

Both fit a 1 kHz loop with one cycle of delay. Ethernet saves about 0.23 ms per cycle, which is room for a heavier controller. A 2 kHz loop needs the whole round trip under 0.5 ms: Ethernet leaves about 350 µs for the controller, RS-485 only about 120 µs. Measure the real number by toggling a pin on a leg at the sync edge and again when the command lands, and reading the gap on a scope.

**Tuning the Ethernet path:**

- Use static IP addresses and permanent ARP entries (`ip neigh add <ip> lladdr <mac> dev eth0 nud permanent`), so no packet waits for address lookup.
- Turn off interrupt coalescing on the computer's network port (`ethtool -C eth0 rx-usecs 0`, if the driver allows it); coalescing can hold packets for tens of µs.
- On PREEMPT_RT, give the network interrupt's thread a real-time priority above the control thread, and keep it off the other busy cores.
- Read all five packets with one `recvmmsg` call. Wait until all five arrive or a deadline passes, then run with the newest data you have.
- Turn off Energy-Efficient Ethernet where the hardware allows it (`ethtool --set-eee eth0 eee off`); waking the link adds delay.
- Configure the lidar to send unicast to the computer's address. Broadcast traffic would flood every Teensy port.
- If lidar bursts add visible jitter, move the lidar to a USB 3 gigabit adapter (~$11–15) or use a managed switch with traffic priority.
- On the Teensy, use a static IP and do not call the network stack from inside an interrupt; set a flag in the sync interrupt and send from the main loop.

### 7.6 Time synchronization

Every board's crystal runs slightly fast or slow, typically within about ±20 ppm. Two boards that never re-sync can drift apart by up to 40 µs every second; a pulse every millisecond limits that to about 40 ns between pulses. The dog needs its own boards to agree with each other, not absolute world time.

**Pick:** the hub's 1 kHz sync wire, with the pulse number (`tick`) in every packet. Add PTP later if you want to drop the wire or put the lidar on the same clock.

| Method | Cost | Agreement between boards | Gives world time? | Fit |
| --- | --- | --- | --- | --- |
| Sync wire from the hub | ~$0 | Tens of ns (6.7 ns timer steps plus about 5 ns of cable delay per metre) | No | ●●● |
| PTP (IEEE 1588) over the leg Ethernet | $0 in parts; your time to write it | Sub-µs with hardware timestamps; worse through a switch that doesn't support PTP | Optional | ●●○ |
| Software timestamps over UDP (NTP-style ping-pong) | $0 | Tens of µs (estimate), limited by software jitter | No | ●●○ for logs |
| NTP or chrony to your laptop | $0 | Around a millisecond over Wi-Fi | Yes | ●●○ for logs |
| GPS pulse-per-second | [[$76.50](https://www.sparkfun.com/sparkfun-gps-breakout-neo-m9n-chip-antenna-qwiic.html)](https://www.sparkfun.com/sparkfun-gps-breakout-neo-m9n-chip-antenna-qwiic.html) (SparkFun NEO-M9N, 30 ns pulse accuracy) | ~30 ns to UTC, outdoors only | Yes | ●○○ |
| GPS-disciplined oscillator | [[€155–399 net](https://www.batronix.com/shop/frequency-references/GPSDO/index.html)](https://www.batronix.com/shop/frequency-references/GPSDO/index.html) (Leo Bodnar; 1 PPS output from €225) | Lab-grade reference | Yes | ✗ |
| Chip-scale atomic clock | [[Microchip SA65](https://www.microchip.com/en-us/product/csac-sa65)](https://www.microchip.com/en-us/product/csac-sa65), quote only; the first such clock [[launched at about $1,500 in 2011](https://www.febo.com/pipermail/time-nuts/2011-June/057595.html)](https://www.febo.com/pipermail/time-nuts/2011-June/057595.html) | [[Drifts less than 0.9 ppb per month; under 295 mW](https://www.gpsworld.com/microchip-technology-unveils-low-noise-chip-scale-atomic-clock/)](https://www.gpsworld.com/microchip-technology-unveils-low-noise-chip-scale-atomic-clock/) | Holds time for days without GPS | ✗ |

**How the sync wire works:**

1. The hub's timer toggles an output pin every 1 ms by output compare, with no software in the timing path.
2. Each leg's timer captures the edge by input capture and starts its sensor reads with DMA or a top-priority interrupt.
3. Each leg counts pulses and puts the count in the `tick` field of every packet, so the computer groups packets by tick.
4. If pulses stop for 3–5 ms, the legs fall back to their own timers, switch to damping and set a fault flag.
5. The hub sends its tick with the IMU packet. The computer fits a running line between tick and its own clock, which puts camera and lidar timestamps on the same time base.

Run the sync signal on a twisted pair with its ground, or drive it differentially with an RS-485 transceiver at each end, so motor noise cannot fake an edge. Turn on the input pin's hysteresis.

#### Sync wire (pick) — ●●●

Pros:

- Costs nothing but one wire.
- Hardware does the work (output compare at the hub, input capture at each leg), so software delays never touch the timing.
- Every leg samples at the same instant, which is what the estimator really needs.
- Works with any link (Ethernet, RS-485, CAN, USB) and on any microcontroller with a timer.
- Doubles as a heartbeat: no pulses means the hub or wiring failed.
- Not affected by network load.

Cons:

- One more wire to route to each leg, and a single-ended wire can pick up motor noise.
- Gives a shared tick, not absolute time; the computer maps ticks to its clock in software.
- The computer is not on the wire, so its own timestamps are only as good as that mapping (tens of µs).
- The hub is a single point of failure for timing (legs fall back to their own timers).

#### PTP (IEEE 1588) — ●●○

Pros:

- No extra wires; runs over the Ethernet you already have.
- A true shared clock with absolute time, not just a tick.
- Hardware timestamps on the Teensy's Ethernet MAC and on STM32H7 chips; MCU stacks such as [[flexPTP](https://www.github.com/epagris/flexPTP)](https://www.github.com/epagris/flexPTP) report better than 100 ns.
- Standard on Linux (`ptp4l`), and the Livox Mid-360 accepts PTP, so the lidar can share the clock.

Cons:

- No maintained, ready-made PTP library for the Teensy; QNEthernet's [[IEEE 1588 API has not been released](https://github.com/ssilverman/QNEthernet/discussions/71)](https://github.com/ssilverman/QNEthernet/discussions/71), so you would write it against the hardware.
- Cheap switches are not PTP-aware, and their queueing delays reduce accuracy.
- The computer's network port needs hardware timestamping for good results (check with `ethtool -T`).
- Synchronizes clocks but not sampling; you still schedule each sample from the synced clock.
- More moving parts: a clock-servo loop, path-delay measurement and master selection.

#### Software timestamps and NTP — ●●○ for logs

Pros:

- Free, no hardware, works over any link including Wi-Fi.
- Good enough to line up logs from the robot and your laptop.

Cons:

- Limited by software jitter: tens of µs on a wired link, about a millisecond over Wi-Fi.
- Not good enough to align samples across legs.

#### GPS pulse-per-second — ●○○

Pros:

- World time (UTC) to about 30 ns outdoors, for $76.50.
- Lines up logs between several robots or with external recordings.
- The Livox Mid-360 accepts GPS time.

Cons:

- Needs open sky; useless indoors, where most testing happens.
- The antenna must sit on top of the dog with a clear view.
- Adds nothing to leg-to-leg agreement that the sync wire doesn't already give.

#### GPS-disciplined oscillator and chip-scale atomic clock — ✗

Pros:

- A GPSDO is an excellent bench reference for testing other clocks.
- A chip-scale atomic clock keeps absolute time for days without GPS; it is built for satellites, military radios and underwater gear.

Cons:

- €155–399 for a GPSDO; the atomic clock is quote-only and costs far more.
- Solve a problem the dog doesn't have: its boards need to agree with each other, which the sync wire does for free.

### 7.7 Timing hardware in the microcontrollers

Precise timing comes from hardware timers, not from software speed. A timer can stamp an input edge (input capture) or flip an output pin (output compare) at an exact count, with no CPU involvement, so interrupt latency doesn't matter.

| Board | Core clock (cycle counter step) | Finest timer step | Capture / compare | Ethernet timestamps | Notes |
| --- | --- | --- | --- | --- | --- |
| Teensy 4.1 | 600 MHz (1.67 ns; `ARM_DWT_CYCCNT` wraps every 7.16 s) | 6.7 ns (150 MHz timers) | Yes: QuadTimer, FlexPWM, GPT; XBAR routes signals between peripherals; DMA on timer events | IEEE 1588 timer in the Ethernet MAC; no ready-made PTP library | FlexCAN timestamps every frame |
| STM32 Nucleo-H753ZI | 480 MHz (2.1 ns) | 2.1 ns (high-resolution timer); 4.2 ns on general timers | Yes | Yes, with PTP stacks such as flexPTP | On-board debugger |
| STM32 Nucleo-G474RE | 170 MHz (5.9 ns) | 184 ps (high-resolution timer) | Yes | No Ethernet | Best for motor-drive PWM |
| Raspberry Pi Pico 2 (RP2350) | 150 MHz (6.7 ns) | 6.7 ns (PIO reads pins every cycle) | Through PIO and PWM | No Ethernet | PIO can implement custom sync and serial links |
| ESP32-S3 | 240 MHz (4.2 ns) | 12.5 ns (80 MHz timers) | Yes (MCPWM capture) | No Ethernet controller | Wi-Fi interrupts add jitter |
| ATmega328P (Arduino Uno) | 16 MHz (62.5 ns) | 62.5 ns | Yes (Timer1 input capture) | No | Even this can follow a 1 kHz sync wire |

The Cortex-M7 enters an interrupt in 12 cycles, about 20 ns at 600 MHz; on the Teensy, peripheral bus delays and your own code add more, so measure with a GPIO pin and a scope.

**Can other microcontrollers do this?** Yes. Any board with input capture and output compare can run the sync wire, down to a $5 Pico 2 or an Arduino Uno. The Teensy's advantages are the 600 MHz core for the leg math, Ethernet with timestamp hardware, and three CAN ports on one $31.50 board.

### 7.8 How fast is fast enough

| Timing level | Typical jitter | What delivers it | Extra cost | Used for on the dog |
| --- | --- | --- | --- | --- |
| Nanoseconds | 1–100 ns | Timer capture and compare, DMA, PWM hardware, the sync wire, FPGA logic | $0 in every MCU here; FPGA boards $129–349 | Sample alignment, PWM, encoder edges |
| Below a few µs | ~0.02–5 µs | Bare-metal interrupts on the Teensy | $0 | Leg control loop at 1–2 kHz |
| Tens of µs | 10–100 µs | PREEMPT_RT Linux thread; Xenomai 4 measured 7.7 µs worst case | $0 | Balance loop on the computer |
| Milliseconds | 1 ms and worse | Stock Linux, USB, Wi-Fi, neural-network inference | $0 | Perception, planning, telemetry |

**Is a nanosecond-fast computer worth it?** No. No operating system gives nanosecond control loops on a computer, and the dog couldn't use one: actuator buses take tens to hundreds of µs per frame, sensors sample at kilohertz rates, and the legs respond mechanically in milliseconds. Nanoseconds matter only for when things are sampled and stamped, and every microcontroller here already does that in hardware for free. Spend the money on actuators; a faster computer buys perception throughput, not lower control latency.

### 7.9 Keeping ML and DSP off the control path

- The 1 kHz control thread never waits for neural networks, perception or logging. It takes the newest result if there is one and otherwise keeps using the last.
- Neural networks output targets (footholds, a terrain height map, a velocity command), never motor torques.
- Every result carries the timestamp of the sensor data it came from. The control thread ignores results older than a limit, such as 200 ms, and falls back to a blind gait at reduced speed.
- Run perception and neural networks at normal priority, on cores outside the isolated control cores, and on the GPU where possible.
- Pass small results through a lock-free latest-value mailbox (below), and pass images and point clouds between processes with iceoryx2 ([[section 6.4](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#64-messaging-between-processes-without-ros)](#64-messaging-between-processes-without-ros)).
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

## 8. Perception sensors

### 8.1 Depth cameras

**Pick:** the RealSense D435i is a safe choice, with the biggest community and an open-source C++ SDK. The [Orbbec Gemini 335](https://www.switch-science.com/collections/%E5%85%A8%E5%95%86%E5%93%81/products/9994) is the better value: cheaper, longer range, and built for indoor and outdoor use. Both have an IMU and global-shutter depth sensors, which matter on a robot that shakes as it walks.

| Camera | Cost | Depth method | Range | Depth resolution | IMU | Interface and C++ SDK | Robot-dog notes | Fit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Orbbec Gemini 335](https://www.switch-science.com/collections/%E5%85%A8%E5%95%86%E5%93%81/products/9994) | $264 list; [[$304 incl. US tariffs](https://www.robotshop.com/products/orbbec-gemini-335-camera)](https://www.robotshop.com/products/orbbec-gemini-335-camera) | Active + passive stereo | 0.1–20 m | 1280×800 @ 30 fps | Yes | USB 3, Orbbec SDK | 97 g; dust-rated; works in sunlight | ●●● |
| [[RealSense D435i](https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174)](https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174) | $351.11 (in stock); resellers up to [[$550](https://www.roboticscenter.ai/ar/store/product/intel-realsense-d435i)](https://www.roboticscenter.ai/ar/store/product/intel-realsense-d435i) | Active IR stereo | ~0.2–10 m, best under 3 m | 848×480 @ 90 fps, 1280×720 @ 30 fps | Yes | USB 3, librealsense (open source) | Most examples and drivers; RealSense became [[independent of Intel in July 2025](https://vision-systems.com/embedded/article/55303384/intel-completes-realsense-spinoff)](https://vision-systems.com/embedded/article/55303384/intel-completes-realsense-spinoff) | ●●● |
| [[Orbbec Gemini 335L](https://www.switch-science.com/collections/%E5%A3%B2%E4%B8%8A%E3%83%A9%E3%83%B3%E3%82%AD%E3%83%B3%E3%82%B0/products/9995)](https://www.switch-science.com/collections/%E5%A3%B2%E4%B8%8A%E3%83%A9%E3%83%B3%E3%82%AD%E3%83%B3%E3%82%B0/products/9995) | $359 list | Active + passive stereo, 95 mm baseline | Longer than the 335 | 1280×800 @ 30 fps | Yes | USB 3, Orbbec SDK | IP65; global-shutter color too; better at 2–6 m | ●●○ |
| Luxonis OAK-D Pro W | [[$449](https://streakwave.focuspointsap.com/luxonis-oak-d-pro-w-12mp-imx378-wide-fixed-2xov9282-ir)](https://streakwave.focuspointsap.com/luxonis-oak-d-pro-w-12mp-imx378-wide-fixed-2xov9282-ir) | Active stereo + IR night light | Medium | 1280×800 | Yes | USB 3, DepthAI (C++ and Python) | Runs neural networks on the camera, so a smaller computer can cope; very wide view | ●●○ |
| [[Stereolabs ZED 2i](https://www.stereolabs.com/en-pe/store/collections/cameras)](https://www.stereolabs.com/en-pe/store/collections/cameras) | $499 | Passive stereo + neural depth | Up to 20 m | Up to 2208×1242 | Yes, plus magnetometer and barometer | USB 3, ZED SDK needs an NVIDIA GPU | IP66; excellent outdoors; Jetson only | ●●○ with Jetson |
| [[Stereolabs ZED Mini](https://www.stereolabs.com/en-pe/store/collections/cameras)](https://www.stereolabs.com/en-pe/store/collections/cameras) | $399 | Passive stereo | [[0.1–15 m](https://www.roboticscenter.ai/de/blog/best-depth-cameras-robotics)](https://www.roboticscenter.ai/de/blog/best-depth-cameras-robotics) | 2208×1242 @ 15 fps | Yes | USB-C, NVIDIA GPU required | 63 g, the lightest ZED | ●●○ with Jetson |
| Stereolabs ZED X Mini | [[from $549](https://www.generation-nt.com/communiques-presse/stereolabs-eur-rugged-zed-x-is-the-first-3d-robot-camera-optimized-for-2031528)](https://www.generation-nt.com/communiques-presse/stereolabs-eur-rugged-zed-x-is-the-first-3d-robot-camera-optimized-for-2031528) + capture card | Global-shutter stereo | 0.08–12.5 m | 1920×1200 | Yes | GMSL2, Jetson only | Most vibration-proof; extra cabling and cost | ●○○ |
| Luxonis OAK-D Lite | [[$149.95 list](https://www.sparkfun.com/sensors/imaging.html?p=2)](https://www.sparkfun.com/sensors/imaging.html?p=2) (discontinued at SparkFun) | Passive stereo + on-camera AI | Short to medium | 640×480 | Varies | USB-C, DepthAI | Cheapest stereo; struggles on blank walls and floors | ●○○ |
| [[Orbbec Femto Bolt](https://store.orbbec.com/products/Femto-Bolt)](https://store.orbbec.com/products/Femto-Bolt) | $418 | Time of flight | 0.25–5.5 m | 1024×1024 @ 15 fps | Yes | USB-C, Orbbec SDK | 335 g and indoor only | ✗ |
| [[Arducam ToF](https://www.arducam.com/blog/?p=88487)](https://www.arducam.com/blog/?p=88487) | $49.99 | Time of flight | 2 m or 4 m modes | 240×180 @ 30 fps | No | MIPI CSI (Raspberry Pi, Jetson) | Cheap close-range foothold or obstacle sensor | ●○○ as a second sensor |

Also in the RealSense family: the D457 (GMSL2, IP65, [[$499 list](https://www.switch-science.com/collections/intel/products/8712)](https://www.switch-science.com/collections/intel/products/8712)) and the D405 for 7–50 cm close range.

### 8.2 Lidars

**Pick:** a 3D lidar with a built-in IMU. A walking dog pitches and rolls with every step, so a 2D lidar's single scan plane keeps tilting into the floor or the sky and its maps smear. The Unitree L2 at $419 is the best value; the Livox Mid-360 at $979 is the common choice on legged robots, with more range and points.

| Lidar | Cost | Type | Field of view | Range | Points / s | Built-in IMU | Robot-dog notes | Fit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [[Unitree 4D LiDAR L2](https://unitree.com/L2/)](https://unitree.com/L2/) | $419; [[$477.80 incl. US tariffs](https://www.robotshop.com/products/unitree-4d-lidar-l2)](https://www.robotshop.com/products/unitree-4d-lidar-l2) | 3D, hemispherical | 360° × 96° | 30 m at 90% reflectivity, 15 m at 10% | 64,000 effective (128,000 sampled) | Yes | 230 g, 10 W; 0.05 m blind zone; Ethernet (UDP) and TTL UART, so a Teensy can read it too | ●●● |
| [[Livox Mid-360](https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/)](https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/) | $979 list | 3D, hybrid solid-state | 360° × 59° | [[40 m at 10%, 70 m at 80%](https://www.livoxtech.com/jp/mid-360)](https://www.livoxtech.com/jp/mid-360) | 200,000 | Yes | ~265 g; 0.1 m minimum range; 100 Mbit Ethernet; 9–27 V supply; [[accepts PTP (IEEE 1588) and GPS time](https://www.livoxtech.com/jp/mid-360/specs)](https://www.livoxtech.com/jp/mid-360/specs) | ●●● |
| [[Livox Mid-360L](https://openelab.io/fr/products/livox-mid-360l-3d-lidar)](https://openelab.io/fr/products/livox-mid-360l-3d-lidar) | Not published by Livox; €739 at one reseller | 3D, hybrid solid-state | 360° × 44° | 45 m at 10% | 100,000 | Not listed | Cheaper Mid-360 with half the points and less upward view | ●●○ |
| [[Hesai JT16](https://www.hesaitech.com/product/jt16/)](https://www.hesaitech.com/product/jt16/) | [[$559 on sale, $863.99 regular](https://openelab.com/products/hesai-jt16-mini-3d-lidarfor)](https://openelab.com/products/hesai-jt16-mini-3d-lidarfor) | 3D, 16-channel | 360° × 40° (0° to 40°, upward only) | 30 m at 10% reflectivity; 0.15 m minimum | 48,000 | Not listed | 200 g, 4.3 W; very small; shipped in high volume on robot lawn mowers; tilt it down to see the ground | ●●○ |
| [[RoboSense Airy](https://aifitlab.com/collections/robot-lidar/products/robosense-airy-lidar)](https://aifitlab.com/collections/robot-lidar/products/robosense-airy-lidar) | $1,099 | 3D, 96 beams, hemispherical | 360° × 90° | 30 m at 10% | Not listed | Not listed | IP67, ±1 cm accuracy; lists quadruped robots as a target use | ●●○ |
| [[RoboSense Airy Lite](https://www.roboticscenter.ai/store/product/robosense-airy-lite)](https://www.roboticscenter.ai/store/product/robosense-airy-lite) | $779 (backorder) | 3D, compact | 360° × 45° | 30 m at 10% | Not listed | Not listed | IP67; 235 g | ●○○ |
| Ouster OS0-32 / OS0-128 | Quote only; used units [[~$2,200](https://www.ebay.com/itm/376113952535)](https://www.ebay.com/itm/376113952535) to [[~$6,000](https://www.ebay.de/itm/376027752274)](https://www.ebay.de/itm/376027752274) | 3D, digital spinning | 360° × 90° | Short range | High | Yes | Research-grade; heavy and power-hungry for a small dog | ✗ |
| [[Slamtec RPLIDAR C1](https://category.yahboom.net/products/rplidar_slamtec)](https://category.yahboom.net/products/rplidar_slamtec) | $99 | 2D | 360° | 12 m | Not listed | No | Cheapest 2D option; good for a flat-floor test cart | ●○○ |
| [[Slamtec RPLIDAR A1M8](https://openelab.com/collections/brands-slamtec)](https://openelab.com/collections/brands-slamtec) | ~$116 | 2D, triangulation | 360° | 12 m | 8,000 | No | Older design | ●○○ |
| [[LDROBOT LD19 / STL-19P](https://core-electronics.com.au/dtof-ld19-laser-lidar-sensor-kit-12m.html.plain.md)](https://core-electronics.com.au/dtof-ld19-laser-lidar-sensor-kit-12m.html.plain.md) | A$209.95 (~US$135) | 2D, time of flight | 360° | 12 m | 4,500 | No | Plain 230,400-baud UART: a Teensy can read it directly | ●○○ |
| [[Slamtec RPLIDAR S2](https://openelab.com/collections/brands-slamtec)](https://openelab.com/collections/brands-slamtec) | ~$584 | 2D, time of flight | 360° | 30 m | 32,000 | No | Long-range 2D; still has the tilt problem | ●○○ |
| [[Slamtec RPLIDAR S3](https://openelab.com/collections/brands-slamtec)](https://openelab.com/collections/brands-slamtec) | ~$770 | 2D, time of flight | 360° | 40 m | 32,000 | No | IP65 outdoor 2D | ●○○ |

**Mounting tips:**

- Put the depth camera low on the nose, tilted down about 30°, so it sees the ground 0.3–2 m ahead for foot placement.
- Put the 3D lidar on top of the body, toward the front, with nothing above its window.
- Check the computer first: ZED cameras need an NVIDIA GPU, and the PYNQ-Z2 has only USB 2.0, which starves every USB 3 depth camera here.
- Timestamp every camera frame, point cloud and IMU sample against one clock ([[section 7.6](https://claude.ai/chat/2282271e-3ec7-417f-b55a-af4ef53dc63c#76-time-synchronization)](#76-time-synchronization)), and feed the sensor IMUs and the body IMU into the same estimator.

---

## 9. Builds and budget

| Part | Budget (desktop-size dog) | Recommended | Premium |
| --- | --- | --- | --- |
| Actuators (×12) | Feetech STS3215 — $590.64 | SteadyWin GIM8108-8 + driver — ~$2,567.88 | Unitree GO-M8010-6 — $4,428.00 |
| Leg + hub MCUs (×5) | Teensy 4.1 — $157.50 | Teensy 4.1 — $157.50 | Teensy 4.1 — $157.50 |
| Network (5 Ethernet jack kits + 8-port switch) | $44.49 | $44.49 | $44.49 |
| Body IMU | Adafruit BNO085 — $29.50 | TDK ICM-42688-P breakout — $88.00 | Xsens MTi-3 dev kit — ≈$542.04 |
| Central computer | Raspberry Pi 5 8 GB — $180.00 | Jetson Orin Nano Super — $399.00 | Jetson Orin Nano Super — $399.00 |
| Depth camera | Orbbec Gemini 335 — $264.00 | RealSense D435i — $351.11 | Stereolabs ZED 2i — $499.00 |
| Lidar | None at first — $0 | Unitree L2 — $419.00 | Livox Mid-360 — $979.00 |
| Software | $0 | $0 | $0 |
| **Total** | **$1,266.13** | **$4,026.98** | **≈$7,049.03** |

Not included: battery, frame, feet and foot-contact sensors, actuator-bus transceivers (about $4–13 each, 4–8 per dog), Ethernet patch cables, a DC-DC supply for the switch, connectors and wiring. The premium IMU is converted from £407.55 at about $1.33 per pound.

All software in this plan is free: Teensyduino or NuttX on the microcontrollers; PREEMPT_RT Linux, GCC or Clang, the sensor SDKs and the libraries in section 6.5 on the computer.

---

## 10. Sources

Prices and specs are linked beside each row above. Main references:

- **Actuators and drivers:** [[Unitree GO-M8010-6](https://shop.unitree.com/products/go1-motor)](https://shop.unitree.com/products/go1-motor) · [[GO-M8010-6 specs](https://servodatabase.com/servo/unitree/go-m8010-6)](https://servodatabase.com/servo/unitree/go-m8010-6) · [[CubeMars robot-dog motors](https://www.cubemars.com/categorys/robot-dog-motor)](https://www.cubemars.com/categorys/robot-dog-motor) · [[SteadyWin GIM8108-8](https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics)](https://openelab.com/products/steadywin-gim8108-8-gearmotor-robotics) · [[moteus r4.11](https://m.reach.dog/shop/mjbots-robotic-systems/products/moteus-r4-11)](https://m.reach.dog/shop/mjbots-robotic-systems/products/moteus-r4-11) · [[ODrive S1](https://shop.odriverobotics.com/products/odrive-s1)](https://shop.odriverobotics.com/products/odrive-s1)
- **Microcontrollers and IMUs:** [[PJRC Teensy 4.1 specs](https://www.pjrc.com/store/teensy41.html)](https://www.pjrc.com/store/teensy41.html) · [[ST Nucleo-H753ZI](https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html)](https://estore.st.com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-nucleo-boards/nucleo-h753zi.html) · [[NXP i.MX RT1170 EVK](https://www.nxp.jp/MIMXRT1170-EVK)](https://www.nxp.jp/MIMXRT1170-EVK) · [[Adafruit BNO085](https://www.adafruit.com/products/4754)](https://www.adafruit.com/products/4754) · [[Xsens MTi-3 kit](https://uk.rs-online.com/web/p/sensor-development-tools/2614472)](https://uk.rs-online.com/web/p/sensor-development-tools/2614472)
- **RTOS:** [[NuttX Teensy-4.x board docs](https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html)](https://nuttx.apache.org/docs/12.0.0/platforms/arm/imxrt/boards/teensy-4.x/index.html) · [[freertos-teensy port](https://www.github.com/tsandmann/freertos-teensy)](https://www.github.com/tsandmann/freertos-teensy) · [[Zephyr Teensy 4 board](https://docs.zephyrproject.org/3.7.0/boards/pjrc/teensy4/doc/index.html)](https://docs.zephyrproject.org/3.7.0/boards/pjrc/teensy4/doc/index.html) · [[Eclipse ThreadX FAQ](https://threadx.io/faq/)](https://threadx.io/faq/) · [[ChibiOS license options](https://chibios.sourceforge.net/docs/19.1/rt/chlicense_8h_source.html)](https://chibios.sourceforge.net/docs/19.1/rt/chlicense_8h_source.html) · [[SEGGER embOS price list](https://www.segger.com/pricelist-embos.html)](https://www.segger.com/pricelist-embos.html) · [[Mbed end of life](https://en.wikipedia.org/wiki/Mbed)](https://en.wikipedia.org/wiki/Mbed) · [[Hubble: Zephyr vs FreeRTOS 2026](https://hubble.com/community/comparisons/zephyr-vs-freertos-for-iot-in-2026-memory-footprint-ecosystem-and-devex-compared/)](https://hubble.com/community/comparisons/zephyr-vs-freertos-for-iot-in-2026-memory-footprint-ecosystem-and-devex-compared/)
- **Real-time computing:** [[PREEMPT_RT in mainline Linux 6.12](https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/)](https://www.eenewseurope.com/en/real-time-officially-comes-to-linux/) · [[Real-time Ubuntu](https://ubuntu.com/real-time?format=md)](https://ubuntu.com/real-time?format=md) · [[Xenomai 4 overview](https://v4.xenomai.org/overview/)](https://v4.xenomai.org/overview/) · [[EVL latency test on RK3588](https://forum.khadas.com/t/xenomai-4-realtime-kernel-for-edge2-ubuntu-24-04-development-test-release/24912)](https://forum.khadas.com/t/xenomai-4-realtime-kernel-for-edge2-ubuntu-24-04-development-test-release/24912) · [[PREEMPT_RT on Jetson](https://wiki.seeedstudio.com/flash_preempt_rt_kernel_on_recomputer_jetson_jetpack_6_2_1/)](https://wiki.seeedstudio.com/flash_preempt_rt_kernel_on_recomputer_jetson_jetpack_6_2_1/) · [[QNX Everywhere](https://blackberry.qnx.com/en/products/qnx-everywhere)](https://blackberry.qnx.com/en/products/qnx-everywhere)
- **Central computers:** [[Jetson price increases, July 2026](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html)](https://www.notebookcheck.net/Nvidia-quietly-increases-Jetson-prices-by-up-to-101.1348323.0.html) · [[Jetson Orin Nano 2 announcement](https://www.rttnews.com/3684264/nvidia-unveils-jetson-orin-nano-2-for-edge-ai-robotics)](https://www.rttnews.com/3684264/nvidia-unveils-jetson-orin-nano-2-for-edge-ai-robotics) · [[Raspberry Pi 5 prices, Oct 2026](https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50)](https://www.phoronix.com/news/Raspberry-Pi-5-2GB-Price-77.50) · [[DFRobot LattePanda prices](https://www.dfrobot.com/search-Lattepanda.html)](https://www.dfrobot.com/search-Lattepanda.html) · [[AMD Kria KR260](https://www.amd.com/en/products/system-on-modules/kria/k26/kr260-robotics-starter-kit.html)](https://www.amd.com/en/products/system-on-modules/kria/k26/kr260-robotics-starter-kit.html) · [[AMD PYNQ-Z2](https://amd.com/en/corporate/university-program/aup-boards/pynq-z2.html)](https://amd.com/en/corporate/university-program/aup-boards/pynq-z2.html)
- **Communication links:** [[PJRC Ethernet Kit](https://pjrc.com/store/ethernet_kit.html)](https://pjrc.com/store/ethernet_kit.html) · [[SparkFun Ethernet Kit](https://www.sparkfun.com/ethernet-kit-for-teensy-4-1.html)](https://www.sparkfun.com/ethernet-kit-for-teensy-4-1.html) · [[TP-Link TL-SG108S price](https://slickdeals.net/f/19058596-17-49-tp-link-tl-sg108s-8-port-gigabit-ethernet-switch-at-amazon)](https://slickdeals.net/f/19058596-17-49-tp-link-tl-sg108s-8-port-gigabit-ethernet-switch-at-amazon) · [[QNEthernet (raw frames, AGPL-3.0)](https://github.com/ssilverman/QNEthernet)](https://github.com/ssilverman/QNEthernet) · [[Teensy 4.x UART speeds](https://industrialmonitordirect.com/de/blogs/knowledgebase/raspberry-pi-to-teensy-serial-high-speed-data-transfer-guide)](https://industrialmonitordirect.com/de/blogs/knowledgebase/raspberry-pi-to-teensy-serial-high-speed-data-transfer-guide) · [[MAX3491 transceiver](https://www.analog.com/en/products/max3491.html)](https://www.analog.com/en/products/max3491.html) · [[SparkFun RS-485 breakout](https://www.sparkfun.com/sparkfun-transceiver-breakout-rs-485.html)](https://www.sparkfun.com/sparkfun-transceiver-breakout-rs-485.html) · [[Adafruit CAN Pal](https://www.adafruit.com/product/5708)](https://www.adafruit.com/product/5708) · [[Waveshare CAN-FD HAT](https://www.pishop.us/product/2-channel-isolated-can-fd-expansion-hat-for-raspberry-pi-multi-protections/)](https://www.pishop.us/product/2-channel-isolated-can-fd-expansion-hat-for-raspberry-pi-multi-protections/) · [[CANable 2.0](https://acceptance.reach.dog/shop/openlight-labs/products/canable-2-0)](https://acceptance.reach.dog/shop/openlight-labs/products/canable-2-0) · [[PCAN-USB FD](https://m.reach.dog/shop/phytools/products/pcan-usb-fd-adapter)](https://m.reach.dog/shop/phytools/products/pcan-usb-fd-adapter) · [[Sabrent 7-port USB hub price](https://slickdeals.net/f/18341611-prime-members-sabrent-7-port-usb-3-0-hub-36w-30-more-free-shipping)](https://slickdeals.net/f/18341611-prime-members-sabrent-7-port-usb-3-0-hub-36w-30-more-free-shipping) · [[EtherCAT performance](https://en.wikipedia.org/wiki/EtherCAT)](https://en.wikipedia.org/wiki/EtherCAT) · [[EasyCAT shield](https://www.tinytronics.nl/en/communication-and-signals/ethernet/modules/easycat-shield-arduino-ethercat-shield)](https://www.tinytronics.nl/en/communication-and-signals/ethernet/modules/easycat-shield-arduino-ethercat-shield) · [[SOEM licensing](https://rt-labs.com/product/soem/)](https://rt-labs.com/product/soem/)
- **Time synchronization:** [[Teensy 4.1 IEEE 1588 hardware (time-nuts)](https://lists.febo.com/pipermail/time-nuts_lists.febo.com/2020-May/100339.html)](https://lists.febo.com/pipermail/time-nuts_lists.febo.com/2020-May/100339.html) · [[QNEthernet IEEE 1588 discussion](https://github.com/ssilverman/QNEthernet/discussions/71)](https://github.com/ssilverman/QNEthernet/discussions/71) · [[flexPTP](https://www.github.com/epagris/flexPTP)](https://www.github.com/epagris/flexPTP) · [[Livox Mid-360 specs](https://www.livoxtech.com/jp/mid-360/specs)](https://www.livoxtech.com/jp/mid-360/specs) · [[Livox time-sync guide](https://livox-wiki-en.readthedocs.io/en/latest/tutorials/new_product/common/time_sync.html)](https://livox-wiki-en.readthedocs.io/en/latest/tutorials/new_product/common/time_sync.html) · [[SparkFun NEO-M9N](https://www.sparkfun.com/sparkfun-gps-breakout-neo-m9n-chip-antenna-qwiic.html)](https://www.sparkfun.com/sparkfun-gps-breakout-neo-m9n-chip-antenna-qwiic.html) · [[Leo Bodnar GPSDO prices (Batronix)](https://www.batronix.com/shop/frequency-references/GPSDO/index.html)](https://www.batronix.com/shop/frequency-references/GPSDO/index.html) · [[Microchip SA65 chip-scale atomic clock](https://www.microchip.com/en-us/product/csac-sa65)](https://www.microchip.com/en-us/product/csac-sa65) · [[SA65 specs (GPS World)](https://www.gpsworld.com/microchip-technology-unveils-low-noise-chip-scale-atomic-clock/)](https://www.gpsworld.com/microchip-technology-unveils-low-noise-chip-scale-atomic-clock/) · [[First chip-scale atomic clock at $1,500 (time-nuts, 2011)](https://www.febo.com/pipermail/time-nuts/2011-June/057595.html)](https://www.febo.com/pipermail/time-nuts/2011-June/057595.html)
- **Depth cameras:** [[RealSense D435i at CDW-G](https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174)](https://www.cdwg.com/product/intel-realsense-d435i-depth-camera/6152174) · [[Stereolabs store](https://www.stereolabs.com/en-pe/store/collections/cameras)](https://www.stereolabs.com/en-pe/store/collections/cameras) · [[Orbbec Femto Bolt](https://store.orbbec.com/products/Femto-Bolt)](https://store.orbbec.com/products/Femto-Bolt) · [[RealSense spin-off](https://vision-systems.com/embedded/article/55303384/intel-completes-realsense-spinoff)](https://vision-systems.com/embedded/article/55303384/intel-completes-realsense-spinoff)
- **Lidars:** [[Unitree L2 specs](https://unitree.com/L2/)](https://unitree.com/L2/) · [[Livox Mid-360 and Mid-360L](https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/)](https://dronexl.co/2026/09/21/livox-mid-360l-lidar-half-point-rate-robots/) · [[Hesai JT16](https://www.hesaitech.com/product/jt16/)](https://www.hesaitech.com/product/jt16/) · [[Hesai JT16 price and range](https://openelab.com/products/hesai-jt16-mini-3d-lidarfor)](https://openelab.com/products/hesai-jt16-mini-3d-lidarfor) · [[Slamtec price list](https://openelab.com/collections/brands-slamtec)](https://openelab.com/collections/brands-slamtec)
- **Software:** [[iceoryx2](https://docs.rs/crate/iceoryx2/latest)](https://docs.rs/crate/iceoryx2/latest) · [[MuJoCo license](https://pypi.org/project/mujoco/)](https://pypi.org/project/mujoco/) · [[MIT Cheetah-Software](https://github.com/mit-biomimetics/Cheetah-Software)](https://github.com/mit-biomimetics/Cheetah-Software)