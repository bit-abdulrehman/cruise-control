# Cruise Control System — MATLAB/Simulink

A closed-loop feedback control simulation of an automotive cruise control system, built in MATLAB/Simulink. The controller automatically regulates throttle to track a driver-set speed, and the project evaluates its performance using standard time-domain metrics.

## Overview

The model implements a classical feedback loop:

```
Setpoint (dashboard knob) → Error = Setpoint − Speed → Controller → Throttle (u) → Vehicle Dynamics → Speed → (fed back)
```

The plant represents longitudinal vehicle dynamics, where throttle generates tractive force opposed by aerodynamic drag and rolling resistance. The controller continuously adjusts throttle to minimize the error between the desired and actual speed.

## Features

- Closed-loop speed regulation with dashboard-style setpoint and gain controls
- Step response testing (speed increase and decrease)
- Controller gain sensitivity analysis (high gain vs. low gain)
- Disturbance rejection testing (simulated load/slope change)
- Performance evaluation via rise time, overshoot, settling time, and steady-state error
- Data captured and visualized using the Simulink Data Inspector

## Repository Structure

```
.
├── cruise_control.slx        # Simulink model
├── figures/                  # Block diagrams, flowchart, and result plots
├── report/                   # Full write-up DOCX
└── README.md
```

## How It Works

1. The driver sets a target speed via the setpoint block.
2. The error signal (setpoint − measured speed) is computed at the summing junction.
3. The controller converts this error into a throttle command, `u`.
4. The vehicle/road block converts throttle into vehicle speed, accounting for resistive forces.
5. Measured speed is fed back to close the loop.

<p align="center"><img src="figures/block_diagram.png" width="600" alt="Simulink block diagram"></p>

## Results Summary

| Case | Description     | Setpoint        | Overshoot | Settling Time | Steady Error |
|------|------------------|------------------|-----------|----------------|---------------|
| 1    | Steady State     | 40 → 40 mph      | 0         | –              | 0             |
| 2    | Step Increase    | 40 → 60 mph      | ~5%       | ~12 s          | ~0            |
| 3    | Step Decrease    | 60 → 40 mph      | None      | ~8 s           | 0             |
| 4    | High Gain        | 40 → 60 mph      | High      | Variable       | 0             |
| 5    | Low Gain         | 40 → 60 mph      | Low       | High           | 0             |
| 6    | Disturbance      | 50 → 50 mph      | Dip 3 mph | ~10 s          | 0             |

**Key takeaway:** Increasing controller gain speeds up the response but increases overshoot and oscillation; decreasing gain smooths the response at the cost of speed. The system rejects disturbances (e.g., load or slope changes) and returns to setpoint without steady-state error.

## Running the Model

1. Open `cruise_control.slx` in MATLAB/Simulink (tested on R2023a+).
2. Run the simulation.
3. Open the **Simulation Data Inspector** to view speed, setpoint, and throttle (`u`) over time.
4. Adjust the controller gain or setpoint blocks to reproduce the test cases above.

## Limitations

- No active brake control — deceleration relies on reduced throttle only
- No sensor noise or actuator saturation modeled
- Single-vehicle model only (no adaptive cruise control / lead-vehicle interaction)

## Future Work

- Anti-windup protection for integral control
- Gain scheduling for varying vehicle mass/road grade
- Realistic actuator model with rate limits
- Extension to adaptive cruise control (lead-vehicle spacing)
- Hardware-in-the-loop (HIL) validation

## References

- K. Ogata, *Modern Control Engineering*, Prentice Hall.
- N. S. Nise, *Control Systems Engineering*, Wiley.
- MathWorks, *Cruise Control System Documentation*.
