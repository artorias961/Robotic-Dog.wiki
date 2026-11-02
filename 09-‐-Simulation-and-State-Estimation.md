# Simulation and State Estimation for a Quadruped Robot

This page plans the simulation model, the measures that make simulated results transfer to the real robot, the order in which controllers are developed, the state estimate the first milestone needs, and the calibrations. It plugs into the hardware interface on the Software Architecture page, section 2.

**As of:** November 1, 2026

**Status:** Planning document.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Simulation model](#2-simulation-model)
3. [Closing the gap between simulation and reality](#3-closing-the-gap-between-simulation-and-reality)
4. [Controller development path](#4-controller-development-path)
5. [State estimation](#5-state-estimation)
6. [Calibration](#6-calibration)
7. [Sources](#7-sources)

---

## 1. Purpose and scope

Simulation lets controllers be developed without risking hardware, but a controller that works in simulation often fails on the real robot because the model is wrong in ways that matter. The state estimate turns raw sensor data into the body's orientation and motion, which the balance and gait controllers need. Calibration supplies the constants that both depend on.

## 2. Simulation model

The simulation model describes each link's mass, center of mass and inertia, each joint's limits and each actuator's behavior. In the sim-to-real study of the Minitaur quadruped, the team disassembled the robot, measured the dimensions, weighed each part and located each link's center of mass; inertia was estimated from each link's shape and mass assuming uniform density, and motor friction was measured experimentally [1]. The same procedure is followed here in MuJoCo, using the CAD geometry and the mass budget on the Mechanical Design page, section 2.

## 3. Closing the gap between simulation and reality

Two effects dominate the gap. The first is the actuator: a real motor's torque saturates as the current rises, and without an actuator model the simulated Minitaur controller made the real robot sink or fail to lift its feet [1]. The second is latency: the Minitaur's servo had about 3 ms of latency and its locomotion controller 15–19 ms, and a controller trained without that latency oscillated on the real robot [1]. The simulator therefore models the torque limit and friction measured in test stage 1 and the latency measured in test stage 0 before any simulated gait is trusted. Randomizing the uncertain parameters during development is a later step.

## 4. Controller development path

Controllers are developed in stages, each tested in simulation and then on the robot before the next begins. The first milestone ends at stage 4, a heuristic trot: diagonal leg pairs on a fixed gait period, with foot placement set from the commanded velocity. Stanford Doggo reached 0.9 m/s with open-loop tracking of this kind [2], above the 0.5 m/s of PERF-01.

**TABLE I: Controller development stages**

| Stage | Controller | Runs on | Rate | Prerequisite |
| --- | --- | --- | --- | --- |
| 1 | Joint impedance control | Leg microcontrollers | 1 kHz | Actuator test stand (Test Plan page, stage 1) |
| 2 | Standing and posture control | Computer | 0.5–1 kHz | Stage 1; orientation estimate (section 5) |
| 3 | Statically stable walk | Computer | 0.5–1 kHz | Stage 2; contact estimate from joint torque |
| 4 | Heuristic trot | Computer | Gait 50–200 Hz over a 0.5–1 kHz balance loop | Stage 3 |
| Later | Trot with model predictive control, using OSQP and MIT's Cheetah-Software as a reference [3]; learned policies | Computer | 30–200 Hz | Validated actuator model; full state estimator |

## 5. State estimation

For the first milestone, the computer estimates the body's orientation from the body IMU with a complementary filter, and the joint states come from the legs. The robot hangs from a gantry, so neither absolute position nor heading is needed. Body velocity from leg kinematics, assuming that stance feet do not move, can be added for the trot.

The contact-aided invariant extended Kalman filter is the planned full estimator: it estimates orientation, velocity, position, contact points and IMU biases, and it converged faster than a quaternion-based extended Kalman filter in its authors' tests [4]. It comes with the model-predictive trot. Absolute position and heading cannot be observed from the IMU and legs alone [4], so they will later need lidar localization.

## 6. Calibration

Each calibration has a written procedure, a stated frequency and a single stored copy, held by the computer and sent to the boards at start-up (Software Architecture page, section 8). The actuators' encoders measure motor rotation, not joint rotation, so transmission flex appears as an error that calibration cannot remove; the Solo authors name this as a possible cause of the gap between commanded and measured stiffness [5].

**TABLE II: Calibrations for the first milestone**

| Item | Method | When |
| --- | --- | --- |
| Joint zero positions | Place each leg in a fixture or against hard stops and record the encoder offsets | After assembly and after any actuator replacement |
| Leg link lengths | Measure the assembled legs | After assembly |
| Body IMU bias and alignment | Record data with the robot stationary and level, then in several orientations | Before each session (bias); after assembly (alignment) |
| Actuator torque constant and friction | Measure torque against current, and friction, on the test stand [1] | Once per actuator |
| Contact thresholds | Record joint torque and position during known contact and swing | After assembly and after any foot replacement |

## 7. Sources

Numbers in square brackets on this page refer to the sources below, numbered in order of first citation. Sources were checked on November 1, 2026.

| # | Source | What it confirms | Link |
| --- | --- | --- | --- |
| 1 | Sim-to-real: learning agile locomotion for quadruped robots (arXiv) | Measured masses and inertia estimation; motor friction measured; actuator model; 3 ms and 15–19 ms latencies; latency causes instability | https://ar5iv.labs.arxiv.org/html/1804.10332 |
| 2 | Stanford Doggo: an open-source, quasi-direct-drive quadruped (arXiv) | 0.9 m/s steady speed, limited by open-loop tracking | https://arxiv.org/pdf/1905.04254 |
| 3 | Cheetah-Software (GitHub, MIT Biomimetics) | Reference quadruped controller in C++ with convex MPC | https://github.com/mit-biomimetics/Cheetah-Software |
| 4 | Contact-aided invariant extended Kalman filtering for legged robot state estimation (arXiv) | Estimated states; faster convergence than a quaternion EKF; position and yaw unobservable | https://arxiv.org/pdf/1805.10410 |
| 5 | An open torque-controlled modular robot architecture for legged locomotion research (arXiv) | Motor-side encoders named as a possible cause of the stiffness gap | https://arxiv.org/pdf/1910.00093 |
