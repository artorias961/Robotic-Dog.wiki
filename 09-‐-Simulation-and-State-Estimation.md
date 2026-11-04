# Simulation and State Estimation for a Quadruped Robot

> [!NOTE]
> **TODO.** This page is written when the team reaches this stage. Until then, the [Home](Home) page and the [Trade Study](01-%E2%80%90-Trade-Study) are the reference. The earlier draft is in this page's history.

**Will cover:** the simulation model, the gap between simulation and the robot, controller stages, the orientation estimate and calibration.

## To do

- [ ] Build the MuJoCo model from the CAD geometry and the measured masses.
- [ ] Agree on coordinate-frame and joint-sign conventions, with one kinematic model shared by the simulator and the controllers.
- [ ] Choose the gait period, swing height and foot-placement gain of the first trot.
- [ ] Calibrate the joint zeros, the IMU and the contact thresholds.
