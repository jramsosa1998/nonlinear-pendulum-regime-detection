# Nonlinear Time-Series Regime Detection Using a Driven Damped Pendulum

## Project Overview

Many real-world systems look stable under normal conditions but become unpredictable when external forcing, stress, or demand increases. Examples include mechanical vibration systems, sensor signals, control systems, climate dynamics, electrical systems, and even business operations with unstable demand patterns.

This project uses a nonlinear driven damped pendulum as a controlled test system to study a practical problem:

**Can we detect when a system shifts from stable, predictable behavior into chaotic or unstable behavior using measurable time-series signals?**

The pendulum is not the final business product. It is a physics-based model used to demonstrate a reusable analysis workflow for nonlinear time-series data.

The project analyzes the system using:

1. Time-domain simulation
2. Sensitivity to initial conditions
3. Frequency-domain analysis using FFT
4. Spectral concentration as a quantitative stability metric

---

## Applied Problem

In real-world systems, instability is often not obvious from a single data point. A system may appear normal until small changes in input conditions begin producing large, unpredictable changes in output.

This matters in areas such as:

- Predictive maintenance for machines and rotating equipment
- Vibration monitoring in mechanical systems
- Robotics and control systems
- Sensor signal analysis
- Scientific modeling of nonlinear systems
- Detecting regime shifts in complex time-series data

The core applied question is:

**How can we use Python to detect whether a system response is stable, periodic, or becoming chaotic?**

---

## Why This Project Matters

A basic plot can show that behavior changes, but visual inspection alone is weak. A more useful workflow needs measurable indicators.

This project builds that workflow by combining:

- Numerical simulation
- Nonlinear dynamics
- Signal processing
- Frequency analysis
- Quantitative regime comparison

Instead of only saying “the motion looks chaotic,” the project uses measurable outputs such as:

- Trajectory separation over time
- Growth or decay of small perturbations
- Dominant frequency components
- Spectral concentration

This makes the analysis closer to a real-world monitoring problem, where decisions should be based on signals and metrics rather than visual guesses.

---

## Physical Model

The driven damped pendulum is modeled using the nonlinear equation:

`dω/dt = -(g/l)sin(θ) - qω + Fd sin(Ωd t)`

Where:

- `θ` = angular displacement
- `ω` = angular velocity
- `q` = damping coefficient
- `Fd` = driving force amplitude
- `Ωd` = driving angular frequency

The angle is wrapped between `-π` and `π` to keep the angular motion bounded and easier to analyze.

---

## Methodology

### 1. Time-Domain Simulation

The system was simulated under different driving force amplitudes:

- `Fd = 0.0`
- `Fd = 0.5`
- `Fd = 1.2`

This shows how the system response changes as the external forcing increases.

Low driving force produces damped or regular motion. Stronger driving force produces irregular nonlinear behavior.

---

### 2. Sensitivity to Initial Conditions

To test whether the system becomes chaotic, two pendulums were simulated with nearly identical starting angles.

The trajectory separation was measured using the smallest angular difference:

`Δθ(t) = |wrap(θ1(t) - θ2(t))|`

This avoids misleading jumps caused by angle wrapping.

In stable systems, small differences shrink over time.  
In chaotic systems, small differences grow over time.

This is useful because many real-world systems become dangerous or unreliable when tiny changes in initial conditions create large differences in future behavior.

---

### 3. Frequency-Domain Analysis

A Fast Fourier Transform was applied to the pendulum signal to identify dominant frequency components.

Because the angle is wrapped between `-π` and `π`, the FFT was applied to:

`sin(θ)`

instead of the raw angle values. This avoids artificial discontinuities from angle wrapping and gives a cleaner frequency-domain signal.

The theoretical driving frequency is:

`fd = Ωd / 2π`

For this simulation:

`fd ≈ 0.106`

---

### 4. Spectral Concentration

To quantify how organized or spread out the frequency response is, the project calculates the fraction of total spectral power contained in the top five frequency components.

A high spectral concentration means the system response is concentrated in a few dominant frequencies. This indicates regular, predictable behavior.

A low spectral concentration means power is spread across more frequencies. This indicates more complex or chaotic behavior.

---

## Key Results

### Stable Regime: `Fd = 0.5`

For `Fd = 0.5`, the pendulum settles into regular forced oscillation.

The dominant frequency occurs near:

`f ≈ 0.107`

This closely matches the theoretical driving frequency:

`fd ≈ 0.106`

The top five spectral components contain nearly all of the measured spectral power:

`Top 5 spectral concentration = 1.000`

This indicates that the system is highly regular and primarily driven by the external forcing frequency.

---

### Chaotic Regime: `Fd = 1.2`

For `Fd = 1.2`, the system becomes more irregular.

The sensitivity analysis shows that small initial differences grow over time, indicating sensitivity to initial conditions.

The FFT results also show that power is distributed across multiple frequencies instead of being concentrated near one dominant frequency.

Important frequency components include:

- `f ≈ 0.200`
- `f ≈ 0.107`
- `f ≈ 0.160`
- `f ≈ 0.040`

The spectral concentration decreases to:

`Top 5 spectral concentration = 0.446`

This shows that the system response is no longer concentrated in a small number of simple periodic components.

---

## Visual Results

### Time-Domain Response

This plot compares angular displacement over time for different driving forces.

Low forcing produces damped or regular motion. Strong forcing produces irregular nonlinear motion.

![Angle vs Time](images/angle_vs_time.png)

---

### Sensitivity to Initial Conditions

This plot compares how two nearly identical initial conditions separate over time.

For `Fd = 0.5`, the separation decays.  
For `Fd = 1.2`, the separation grows.

![Sensitivity to Initial Conditions](images/sensitivity_initial_conditions.png)

---

### Power Spectrum: Stable Regime

For `Fd = 0.5`, the dominant frequency is concentrated near the driving frequency.

![Power Spectrum Fd 0.5](images/power_spectrum_fd_05.png)

---

### Power Spectrum: Chaotic Regime

For `Fd = 1.2`, spectral power spreads across multiple frequency components.

![Power Spectrum Fd 1.2](images/power_spectrum_fd_12.png)

---

## Applied Interpretation

This project demonstrates a workflow that can be applied to real-world nonlinear time-series systems.

The same type of analysis could be used when monitoring:

- A machine that begins vibrating irregularly under load
- A control system that becomes unstable under stronger input
- A sensor signal that shifts from periodic to noisy or chaotic behavior
- A scientific system where small changes produce large future differences

The pendulum provides a controlled environment where the true system parameters are known. That makes it useful for testing and demonstrating the analysis pipeline before applying similar methods to real-world data.

---

## Skills Demonstrated

- Python programming
- Numerical simulation
- Nonlinear dynamics
- Time-series analysis
- FFT signal processing
- Scientific computing
- Data visualization
- Quantitative metric design
- Technical communication
- Applied problem framing

---

## Project Summary

This project models a nonlinear driven damped pendulum and uses it as a controlled example of real-world regime detection.

Using Euler-Cromer integration, the system was simulated under different external driving forces. The time-domain results showed that low forcing produced regular oscillations, while stronger forcing produced irregular nonlinear behavior.

To evaluate chaotic behavior, a Lyapunov-style divergence test was performed by simulating two nearly identical starting conditions. In the stable regime, the separation between trajectories decayed. In the chaotic regime, the separation grew over time.

Finally, FFT-based frequency-domain analysis was used to extract dominant frequencies and calculate spectral concentration. The stable regime showed a concentrated response near the driving frequency, while the chaotic regime showed power distributed across multiple frequencies.

Overall, the project demonstrates how Python can be used to identify stability, sensitivity, and complexity in nonlinear time-series systems.

---

## Future Improvements

Potential extensions include:

- Estimate the Lyapunov exponent from the divergence curve
- Run a parameter sweep across many driving force values
- Build a bifurcation diagram
- Compare numerical stability across different time steps
- Apply the same workflow to real sensor or vibration data
- Create an automated instability detection threshold