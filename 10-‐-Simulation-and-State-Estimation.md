# Simulation and State Estimation for a Quadruped Robot

This page plans the simulation model, the measures that make simulated results transfer to the real robot, the order in which controllers should be developed, the state estimator, and the calibrations the robot needs. It uses the C++ libraries listed on the Trade Study page, section 7.5, and plugs into the hardware interface on the Software Architecture page, section 2.

**As of:** October 31, 2026

**Status:** Planning document.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Simulation model](#2-simulation-model)
3. [Closing the gap between simulation and reality](#3-closing-the-gap-between-simulation-and-reality)
4. [Controller development path](#4-controller-development-path)
5. [State estimation](#5-state-estimation)
6. [Calibration](#6-calibration)
7. [Open decisions and next steps](#7-open-decisions-and-next-steps)
8. [Sources](#8-sources)

---

## 1. Purpose and scope

Simulation lets controllers be developed and tested without risking hardware, but a controller that works in simulation often fails on the real robot because the model is wrong in ways that matter. State estimation turns the raw sensor data into the body's position, orientation and velocity, which every balance and gait controller needs. Calibration supplies the constants that both depend on. Together these determine whether the software described on the Software Architecture page can actually control the robot.

## 2. Simulation model

The simulation model describes each link's mass, center of mass and inertia, each joint's limits and each actuator's behavior. In the sim-to-real study of the Minitaur quadruped, the team disassembled the robot, measured the dimensions, weighed each part and located each link's center of mass; inertia was estimated from each link's shape and mass assuming uniform density, because it is difficult to measure, and motor friction was measured experimentally [1]. The same procedure should be followed here, using the mass budget on the Mechanical Design page, section 2. MuJoCo, a free physics simulator with a C API, is already listed on the Trade Study page (Table XI) for testing gaits before risking hardware.

## 3. Closing the gap between simulation and reality

Two effects dominate the gap between simulation and the real robot. The first is the actuator: a real motor's torque saturates as the current rises, and without an actuator model the simulated Minitaur controller made the real robot sink or fail to lift its feet [1]. The second is latency: the Minitaur's microcontroller servo had about 3 ms of latency and its locomotion controller 15–19 ms, and because simulation feeds back instantly, a policy learned there oscillated and failed on the real robot until latency was modeled [1]. Domain randomization varies the uncertain parameters during training so that the controller tolerates errors in the model, at the cost of more conservative motion [1]. A 2026 study that trained a Unitree Go1 policy in Isaac Lab similarly found that the gap was large until it added a learned actuator model, and it also injected noise into the observations [2]. Table I lists the randomization ranges used in the Minitaur study as a starting point.

**TABLE I: Randomized simulation parameters in the Minitaur study**

| Parameter | Range used [1] | For this robot |
| --- | --- | --- |
| Link mass | 80–120% | Start from the measured masses |
| Motor friction | 0–0.05 N·m | Measure on the actuator test stand |
| Link inertia | 50–150% | Start from the CAD model |
| Motor strength | 80–120% | Measure the torque constant |
| Control step | 3–20 ms | Set from the chosen control rates |
| Latency | 0–40 ms | Measure the round trip (Trade Study page, section 8.5) |
| Battery voltage | 14.0–16.8 V | Use the chosen pack's range (Power System page, section 4) |
| Contact friction | 0.5–1.25 | Keep as a starting range |

## 4. Controller development path

Controllers should be developed in stages, each tested in simulation and then on the robot before the next begins, so that every stage builds on verified behavior. Learned locomotion policies are an alternative to model-based gait control and fit the same controller interface. In the 2026 Isaac Lab study, training used 4,096 parallel simulated robots on an NVIDIA RTX 3090 for about 3 hours; the policy ran at 50 Hz in training and was deployed at 100 Hz, exported in the ONNX format and executed on an NVIDIA Jetson Nano [2]. Table II lists the proposed stages.

**TABLE II: Controller development stages**

| Stage | Controller | Runs on | Rate | Prerequisite |
| --- | --- | --- | --- | --- |
| 1 | Joint impedance control | Leg microcontrollers | 1–2 kHz | Actuator test stand (Test Plan page, section 2) |
| 2 | Standing and posture control | Computer | 0.5–1 kHz | Stage 1; state estimator (section 5) |
| 3 | Statically stable walk | Computer | 0.5–1 kHz | Stage 2; foot-contact detection |
| 4 | Trot with model predictive control | Computer | 30–200 Hz MPC over a 0.5–1 kHz balance loop | Stage 3; OSQP or qpOASES (Trade Study Table XII) |
| 5 (optional) | Learned locomotion policy | Computer (Jetson) | 50–100 Hz [2] | Validated simulation model and actuator model (section 3) |

## 5. State estimation

The state estimator combines the body IMU with the leg kinematics to estimate the body's orientation, velocity and position at the control rate. While a foot is in stance it is assumed not to move, so the leg kinematics provide a measurement of the body's motion relative to that foot; foot-contact detection (Electronics page, section 6) therefore directly affects estimation quality. The contact-aided invariant extended Kalman filter (InEKF), developed on a bipedal robot, estimates the IMU's orientation, velocity and position, the positions of the contact points and the IMU biases, and it converged faster than a conventional quaternion-based extended Kalman filter in the authors' simulations and experiments [3]. Absolute position and rotation about the gravity vector (yaw) cannot be observed from the IMU and legs alone [3], so they drift and must be corrected by lidar localization (Trade Study page, section 9.6). Table III compares the estimator options.

The contact-aided InEKF should be used at 0.5–1 kHz on the computer, at no cost, with lidar odometry correcting position and yaw at the scan rate. A conventional quaternion extended Kalman filter is the runner-up, as a simpler first implementation.

**TABLE III: State-estimator options**

| Estimator | Cost | Estimates | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- | --- |
| Complementary filter | $0 | Orientation only | Simplest; very fast | No velocity or position; no contact use | ●○○ |
| Quaternion extended Kalman filter with leg kinematics | $0 | Orientation, velocity, position | Widely documented | Slower convergence than the InEKF from a poor initial estimate [3] | ●●○ |
| Contact-aided invariant EKF | $0 | Orientation, velocity, position, contact points, IMU biases [3] | Faster convergence; consistent observability [3] | Position and yaw still drift without exteroception [3] | ●●● |
| Factor graph (GTSAM) | $0 | Full trajectory, including loop closures | Fuses lidar, legs and IMU over time (Trade Study Table XI) | Heavier; suited to the slower mapping loop rather than the 1 kHz loop | ●●○ for mapping |

## 6. Calibration

Calibration measures the constants that the model, the controller and the estimator assume. Each calibration should have a written procedure, a stated frequency and a single stored copy, held by the computer and sent to the boards at start-up (Software Architecture page, section 7). The actuators' encoders measure motor rotation, not joint rotation, so transmission flex appears as an error that calibration cannot remove; on the Solo robot this limited the achievable stiffness [4]. Table IV lists the calibrations needed.

**TABLE IV: Calibrations**

| Item | Method | When |
| --- | --- | --- |
| Joint zero positions | Place each leg in a fixture or against hard stops and record the encoder offsets | After assembly and after any actuator replacement |
| Leg link lengths | Measure the assembled legs | After assembly |
| Body IMU bias and alignment | Record data with the robot stationary and level, then in several orientations | Before each session (bias); after assembly (alignment) |
| Lidar and camera mounting offsets | Use the lidar's published lidar-to-IMU offset (Trade Study Table XXII) and a calibration target for the body offsets | After assembly and after any sensor move |
| Actuator torque constant and friction | Measure torque against current and friction on the test stand [1] | Once per actuator |
| Foot-contact thresholds | Record the sensor and current signals during known contact and swing | After assembly and after any foot replacement |

## 7. Open decisions and next steps

- [ ] Build the MuJoCo model from the measured masses and the CAD geometry.
- [ ] Measure actuator latency, friction and torque saturation on the test stand.
- [ ] Decide whether a learned policy is in scope and, if so, which GPU computer trains it.
- [ ] Implement the contact-aided InEKF and compare it with the quaternion EKF on logged data.
- [ ] Write the calibration procedures and store the results with the configuration.

## 8. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Each address is written out in full so that it opens from any Markdown viewer. Sources were checked on October 31, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Sim-to-real: learning agile locomotion for quadruped robots (arXiv) | Measured masses and inertia estimation; actuator model; 3 ms and 15–19 ms latencies; latency causes instability; randomization ranges | https://arxiv.org/pdf/1804.10332 |
| 2 | Isaac sim-to-real: reinforcement learning based locomotion for quadrupeds (arXiv) | Go1 policy trained in Isaac Lab with 4,096 environments on an RTX 3090 in about 3 h; actuator network; observation noise; 50 Hz training, 100 Hz deployment; ONNX on a Jetson Nano | https://arxiv.org/pdf/2607.18135 |
| 3 | Contact-aided invariant extended Kalman filtering for legged robot state estimation (arXiv) | Developed on a biped; estimated states; faster convergence than a quaternion EKF; position and yaw unobservable | https://arxiv.org/pdf/1805.10410 |
| 4 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | Solo electronics; foot sensor triggers at 3 N within 3 ms versus about 31 ms from motor current; belt chosen over spur gears; cable routing limits joints to about three turns; motor-side encoders; tethered power | https://arxiv.org/pdf/1910.00093 |
