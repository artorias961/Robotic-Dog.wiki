<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Trade Study: Hardware and Software for a Quadruped Robot</h1>
<p>This study evaluates actuators, microcontrollers, real-time software, communication and timing, the central computer, perception sensors and build tools for a quadruped robot whose software is written in plain C++ without ROS.</p>
<p><strong>As of:</strong> October 30, 2026
<strong>Prices:</strong> USD, list or typical US retail, excluding shipping and sales tax. Memory shortages raised many board prices sharply in 2026; for example, LattePanda boards more than doubled and the Raspberry Pi 5 8 GB rose from $80 at launch to $180, so prices should be confirmed before purchase. Prices quoted in other currencies are converted at €1 = $1.117 [1], £1 = $1.34 [2] and A$1 = $0.7029 [3], with the original amount in parentheses.
<strong>Ratings:</strong> ●●● strong · ●●○ adequate · ●○○ weak · ✗ not recommended, judged for this quadruped application as defined in section 2.</p>
<h2>Contents</h2>
<ol>
<li>Summary</li>
<li>Evaluation method</li>
<li>System architecture</li>
<li>Timing requirements</li>
<li>Actuators and motor drivers</li>
<li>Microcontrollers and RTOS</li>
<li>Central computer and real-time software</li>
<li>Communication and time sync</li>
<li>Perception sensors</li>
<li>Build system and toolchain</li>
<li>Hardware builds and budget</li>
<li>Sources</li>
</ol>
<hr>
<h2>1. Summary</h2>
<p>The proposed architecture uses one Teensy 4.1 microcontroller per leg plus a fifth as a hub, a central computer running real-time Linux with plain C++, a depth camera on the nose and a 3D lidar on the back. All five Teensy boards communicate with the computer over 100 Mbit/s Ethernet (UDP) through a small switch, and the hub distributes a 1 kHz pulse on a dedicated sync wire so that every leg samples at the same instant. The fastest loops run in the motor drivers and microcontrollers; balance, gait and perception run on the computer. All code, including the firmware, is built with CMake and Ninja from a single repository.</p>
<p>Table I lists the recommended component for each layer of the robot, its cost and its runner-up, which is the option to adopt if the primary choice becomes unavailable or too expensive. Each choice results from the comparisons in sections 4–10, where every option is rated on performance, timing determinism, software support and cost.</p>
<p><strong>TABLE I: Recommended components, costs and runners-up</strong></p>

Layer | Recommended | Cost | Runner-up
-- | -- | -- | --
Actuators (×12) | SteadyWin GIM8108-8 with CAN driver | ~$214 each, ~$2,568 for 12 | Unitree GO-M8010-6 ($369 each)
Leg and hub MCUs (×5) | Teensy 4.1 | $31.50 each, $157.50 for 5 | STM32 Nucleo-H753ZI ($27.59; Ethernet and an on-board debugger)
MCU software | Bare-metal C++; Apache NuttX if task scheduling becomes complex | $0 | FreeRTOS
Link to the computer | 100 Mbit Ethernet with UDP through an 8-port gigabit switch | $44.49 (5 jack kits $19.50 + switch $24.99) | Full-duplex RS-485 through the hub (~$25–50 in parts)
Time sync | 1 kHz sync wire from the hub to each leg | ~$0 | PTP (IEEE 1588) over the same Ethernet
Body IMU | TDK ICM-42688-P on SPI | $88 breakout | Bosch BMI088 ($51)
Central computer | NVIDIA Jetson Orin Nano Super | $399 | Raspberry Pi 5 8 GB ($180)
Computer software | Ubuntu with PREEMPT_RT, plain C++20 | $0 | Xenomai 4
Depth camera | RealSense D435i | $351 | Orbbec Gemini 335 ($264)
Lidar | Unitree L2 (3D, built-in IMU) | $419 | Livox Mid-360 ($979)
Build system | CMake + Ninja, one preset for the computer and one for the Teensy boards | $0 | Meson; PlatformIO for the Teensy firmware

</body></html><!--EndFragment-->
</body>
</html>