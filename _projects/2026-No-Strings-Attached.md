---
layout: project
title: No Strings Attached
description: MAE 3260 Final Group Work — active control of a 3-DoF robotic arm
technologies: Control Systems, System Dynamics, PID Control
---

# No Strings Attached — 3-DoF Robotic Arm

This project is part of MAE 3260 (System Dynamics) at Cornell University. Our team (Ava Shi, Jason Yang, and Junseok Kang) designed a 3-DoF robotic arm, "No Strings Attached", and validated its controller in simulation. The arm has three revolute joints with link lengths L = [0.15, 0.13, 0.10] m and masses m = [0.25, 0.20, 0.12] kg, and it must hold poses and track commands while carrying payloads up to 0.25 kg.

## Team roles

Ava Shi derived the equations of motion, linearized the model, and built the state-space and block-diagram model. Jason Yang did the open-loop analysis, parameter estimation, and the payload study. I designed the active controller: a PID controller with gravity feedforward from Ava's linearized model, plus anti-windup and closed-loop stability and disturbance-rejection analysis.

## My design

The controller is a decentralized PID with gravity feedforward, tuned against the full nonlinear model. The holding pose is q0 = [-60, 30, 30] degrees, the payloads are 0.05, 0.15, and 0.25 kg, and the torque caps are ±[3, 2, 1] N·m.

Gains: Kp = diag(8.53330, 11.83468, 20.70186), Ki = diag(8.92765, 31.72201, 127.50940), Kd = diag(1.34713, 0.29996, 0.04801).

Requirements and worst-case results across all payloads:

| Requirement | Limit | Worst case |
|---|---|---|
| Rise time | ≤ 0.5 s | 0.293 s |
| Settling time | ≤ 2.0 s | 1.760 s |
| Overshoot | ≤ 5% | 4.71% |
| Steady-state error | ≤ 0.5° | 0.00021° |
| Disturbance deviation | ≤ 3° | 2.64° |
| Disturbance recovery | ≤ 2.0 s | 1.966 s |
| Disturbance residual | ≤ 0.5° | 0.00075° |

The design meets every requirement in the worst case. It was selected from 5,888 evaluated designs and passed 27/27 nonlinear tests. It also had the lowest combined RMS torque of the four architectures compared (PID 1.377 N·m, versus P 1.478, PI 1.407, PD 1.392).

![Command following: step response, joint 1](/portfolio-Junny55/assets/images/figure4_command_following.png)

![Disturbance rejection: tracking error after step disturbance](/portfolio-Junny55/assets/images/figure5_disturbance_rejection.png)

Two limits are worth stating plainly. The controller passes 27/27 tests at 0.25 ms and 2 ms sample periods, but 0/27 at 4, 5, and 10 ms, so it needs a fast sample rate. Negative steps passed only 6/9, with all three failures from Joint 2 overshoot, worst 15.31% at 0.25 kg. The torque caps are assumed simulation limits; no motor was selected.

## Reflection

My part was the active controller: the PID design, the gravity feedforward, the anti-windup, and the stability and disturbance checks. Ava's linearized model is what my controller is built on, and Jason's open-loop and payload work set the cases I had to design for, so the three parts only make sense together. What I took away from this project is that tuning against one nominal case is not enough: the design only held up once I checked it across payloads and sample periods, and the sample-period test showed a hard limit I would not have found from the step response alone. Checking the edges, not just the nominal case, is what I will carry into the next controls project.

We submitted the report in December 2026.
