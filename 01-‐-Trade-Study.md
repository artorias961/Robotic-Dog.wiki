<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Robot Dog Trade Study</h1>
<p>Actuators, microcontrollers, real-time software, communication and timing, central computer and perception sensors for a quadruped robot written in plain C++, without ROS.</p>
<p><strong>As of:</strong> October 30, 2026
<strong>Prices:</strong> USD, list or typical US retail, excluding shipping and sales tax. Memory shortages pushed many board prices up sharply in 2026, so confirm before you buy.
<strong>Ratings:</strong> ●●● strong · ●●○ adequate · ●○○ weak · ✗ not recommended, judged for a robot dog.</p>
<h2>Contents</h2>
<ol>
<li>Summary</li>
<li>System architecture</li>
<li>Timing requirements</li>
<li>Actuators and motor drivers</li>
<li>Microcontrollers and RTOS</li>
<li>Central computer and real-time software</li>
<li>Communication and time sync</li>
<li>Perception sensors</li>
<li>Builds and budget</li>
<li>Sources</li>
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

</body></html><!--EndFragment-->
</body>
</html>