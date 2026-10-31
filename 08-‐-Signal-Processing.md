# Signal Processing for a Quadruped Robot

This page sets out the digital signal processing (DSP) decisions for the quadruped robot: how signals are sampled, how much delay filters add to the control loop, how joint velocity is estimated, how filters adapt to a change of control rate, and how DSP code should run on the Teensy boards. It extends the DSP workloads listed on the Trade Study page, section 4.

**As of:** October 31, 2026

**Status:** Planning document. Delay figures are calculated for the stated filters.

## Contents

1. [Purpose and scope](#1-purpose-and-scope)
2. [Sampling](#2-sampling)
3. [Filter delay in the control loop](#3-filter-delay-in-the-control-loop)
4. [Velocity estimation](#4-velocity-estimation)
5. [Designing for a change of rate](#5-designing-for-a-change-of-rate)
6. [Implementation on the microcontrollers](#6-implementation-on-the-microcontrollers)
7. [Other DSP workloads](#7-other-dsp-workloads)
8. [Open decisions and next steps](#8-open-decisions-and-next-steps)

---

## 1. Purpose and scope

Every measurement the controllers use passes through sampling and filtering, and both shape the result: sampling too slowly folds noise into the band of interest, and filtering too heavily delays the signal enough to destabilize a feedback loop. The robot's DSP runs mainly on the leg and hub microcontrollers, which sample encoders, motor currents, foot sensors and the body IMU at 1–10 kHz (Trade Study Table II). This page records the rules that keep this processing fast, predictable and easy to change.

## 2. Sampling

- **Sample rate:** each signal should be sampled well above the highest frequency the controller needs; the sync edge already triggers the leg sensor reads with timer-driven DMA (Trade Study Table XIV).
- **Anti-aliasing:** an analog low-pass filter should precede each analog-to-digital converter, so that noise above half the sample rate does not fold into the measured band (Electronics page, section 3).
- **Switching noise:** where a board drives its own PWM, the converter should be triggered at a fixed point of the PWM cycle away from the switching edges. Noise from the actuators' integrated drivers is not synchronized with the Teensy, so for those signals analog filtering and averaging are needed instead.
- **Timestamps:** every sample should carry the sync tick and its position within the cycle, so that the computer can align data from all legs (Trade Study page, section 8.6).

## 3. Filter delay in the control loop

Any filter that smooths a signal also delays it, and inside a feedback loop that delay behaves like communication latency: it reduces the stability margin and, if large enough, causes oscillation. The delay of a low-pass filter at low frequencies is its group delay, which for a first-order filter with cutoff frequency f_c is 1/(2π f_c) and for a second-order Butterworth filter is √2/(2π f_c); a moving average or linear-phase finite impulse response (FIR) filter of N taps delays the signal by (N − 1)/2 samples. Filters outside the feedback loop, such as those used only for logging or display, add no such risk. At a 1 kHz loop rate these delays are often several control cycles, which is larger than the entire network round trip of 197–447 µs on the Trade Study page (Table XVI). Table I compares common filters at a 1 kHz sample rate.

Filters inside the 1 kHz loop should therefore be chosen by their delay, not only by their noise reduction, at no extra cost: the cutoff should be the highest that gives acceptable noise, and each filter's delay should be added to the latency budget. A second-order Butterworth filter is the runner-up where a first-order filter does not suppress noise enough, at the cost of about 1.4 times the delay for the same cutoff.

**TABLE I: Low-frequency delay of common filters at a 1 kHz sample rate (calculated)**

| Filter | Cost | Parameter | Delay | Delay in 1 kHz cycles | Rating inside a 1 kHz loop |
| --- | --- | --- | --- | --- | --- |
| First-order low-pass | $0 | f_c = 200 Hz | 0.80 ms | 0.8 | ●●● |
| First-order low-pass | $0 | f_c = 100 Hz | 1.59 ms | 1.6 | ●●○ |
| First-order low-pass | $0 | f_c = 50 Hz | 3.18 ms | 3.2 | ●○○ |
| Second-order Butterworth low-pass | $0 | f_c = 100 Hz | 2.25 ms | 2.3 | ●●○ |
| Moving average | $0 | N = 4 | 1.5 ms | 1.5 | ●●○ |
| Moving average | $0 | N = 8 | 3.5 ms | 3.5 | ●○○ |
| Moving average or linear-phase FIR | $0 | N = 16 | 7.5 ms | 7.5 | ✗ |

## 4. Velocity estimation

Joint velocity drives the damping term of the impedance controller (Trade Study Table XIV), but encoders measure position, so velocity must be estimated. Differencing two successive positions amplifies the encoder's quantization: one count of a 14-bit encoder, used here as an example, is 2π/16,384 = 0.38 mrad, which at a 1 kHz sample interval corresponds to a velocity step of 0.38 rad/s (calculated). An encoder on the motor side of a gearbox improves this by the gear ratio at the joint, 8 times for the selected 8:1 actuator (Trade Study Table III). The selected actuators' drivers already report velocity (Trade Study page, section 5), computed inside the driver. Table II compares the estimation methods.

The velocity reported by the actuator driver should be used first, at no cost, once its delay and noise have been measured on the test stand (Test Plan page, section 2). A state observer on the leg microcontroller, such as a Kalman filter or tracking loop, is the runner-up if the driver's estimate proves too noisy or too delayed.

**TABLE II: Joint-velocity estimation methods**

| Method | Cost | Advantages | Disadvantages | Rating |
| --- | --- | --- | --- | --- |
| Finite difference of positions | $0 | No delay beyond half a sample; trivial | Noise equal to one encoder count per sample interval | ●○○ |
| Finite difference with a low-pass filter | $0 | Simple; adjustable noise | Adds the filter delay in Table I | ●●○ |
| Velocity reported by the actuator driver | $0 | Computed inside the driver; no extra code | Its filtering and delay are not documented and must be measured | ●●● |
| State observer (Kalman filter or tracking loop) | $0 | Low noise with little delay; can fuse motor current | More code and tuning | ●●○ |

## 5. Designing for a change of rate

Filters, observers and controllers that are designed for one sample rate behave differently at another, because their discrete coefficients depend on the sample interval. To allow the control rate to change through configuration (Requirements page, CTL-05), every filter should be specified by its physical parameters, such as cutoff frequency and damping, and its coefficients computed at start-up from the actual sample interval. Unit tests should check each filter's frequency response at more than one sample rate (Software Architecture page, section 3).

## 6. Implementation on the microcontrollers

- Signal processing on the Cortex-M7 should use single-precision floating point with CMSIS-DSP, which keeps the computation on the hardware floating-point unit (Trade Study page, section 4); the Teensy 4.1 also has double-precision hardware for the few calculations that need it (Trade Study Table V).
- All buffers should be allocated statically, so that nothing allocates memory inside a control loop (Trade Study page, section 6.3).
- The execution time of each processing step should be measured with a timing pin and an oscilloscope (Electronics page, section 8).

## 7. Other DSP workloads

- Vibration and contact detection: FFTs or filters on IMU or motor-current data at 1–4 kHz (Trade Study page, section 4).
- Audio, if added: 16–48 kHz sampling over I2S with DMA, for which Zephyr provides an I2S driver for the Teensy (Trade Study page, section 4).
- Body-wide or heavy processing, such as sound direction finding, runs in an ordinary thread on the computer, away from the control loop (Trade Study page, section 8.9).

## 8. Open decisions and next steps

- [ ] Measure the delay and noise of the driver-reported velocity on the test stand.
- [ ] Choose the cutoff frequency of every filter inside the 1 kHz loop and add its delay to the latency budget.
- [ ] Choose the anti-aliasing filter for the foot sensor.
- [ ] Write filter classes that compute coefficients from the sample interval, with unit tests at two rates.
