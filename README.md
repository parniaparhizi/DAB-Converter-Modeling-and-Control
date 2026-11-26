# 1-MW Dual Active Bridge DC–DC Converter: Modeling and Control

MATLAB/Simulink switching-model project exploring the control and transient behavior of an isolated **Dual Active Bridge (DAB)** DC–DC converter. The work focuses on cascaded voltage/current regulation, model-based current feedforward, phase-shift modulation, and sensitivity to digital timing resolution.

> **Project status:** Simulation and controller development. This repository does **not** claim a validated 1-MW hardware prototype. Reverse-power operation is a planned extension and has not yet been verified in the supplied model.

## System specifications

| Parameter | Nominal value |
| --- | ---: |
| Rated power (design target) | 1 MW |
| Input DC voltage | 20 kV |
| Target output DC voltage | 1 kV |
| Transformer turns ratio | 20:1 |
| Switching frequency | 20 kHz |
| Switching period | 50 µs |
| Series power-transfer inductance | 1.875 mH |
| Output capacitance | 50 µF |
| Load | Resistive, with step-change capability |

The simulation uses full-bridge switching devices, a high-frequency transformer, a series power-transfer inductance, and an output capacitor/load. The electrical and control parameters can be inspected in the Simulink model.

## Main features implemented

### 1. Switching-level DAB model

The electrical plant uses two active bridges and an isolated transformer. The model enables observation of inductor current, bridge behavior, output voltage, and load transients.

### 2. Cascaded voltage–current control

The control architecture includes an outer output-voltage PI controller and an inner output-current PI controller. Average-current and voltage signals are used for feedback. Controller gains and bandwidth are subjects of ongoing tuning, rather than universally validated values.

### 3. Model-based current feedforward

An inverse steady-state Single Phase Shift (SPS) relationship estimates the required phase shift from the current command:

```math
I_{\mathrm{out}} = K D(1-2D),\qquad
K=\frac{n V_{\mathrm{in}}}{f_s L}, \qquad 0\leq D\leq 0.25.
```

```math
D_{\mathrm{ff}}=\frac{1-\sqrt{1-8I_{\mathrm{ref}}/K}}{4}.
```

For the nominal parameters, $K\approx 10{,}666.67\,\mathrm{A}$. The implementation also includes **empirical, load-dependent corrections** to the nominal coefficient to investigate mismatch between ideal analytical predictions and switching simulations. These corrections are model-specific and should not be assumed valid for other hardware or operating conditions.

**Current limitation:** The supplied feedforward function clips the current reference to nonnegative values. Signed feedforward and reverse-power tests are not yet complete.

### 4. SPS gate generation with optional DRES correction

A MATLAB Function-based PWM implementation generates timing signals for the two bridges. Its phase-shift command is bounded, updated at switching-period boundaries, and optionally corrected with a **DRES** timing adjustment intended to reduce transient inductor-current DC bias during phase-shift changes. DRES can be enabled or disabled for comparison.

The digital timing clock is explicitly modeled; time-step resolution can materially affect the realized phase shift at light load.

## Development snapshots and preliminary results

The following figures are reproduced from an **earlier current-control development report**, before the addition of the full cascaded voltage loop. They document the project’s progression and **must not be interpreted as performance plots for the current 20-kV model**. That earlier test report lists a 28-kV input and examines a 500-A to 900-A current-reference step at approximately 0.1 s.

### Earlier Simulink implementation

![Earlier DAB switching model with PI current control, feedforward and DRES timing logic](images/simulink-model.png)

*Figure 1. Earlier switching-model prototype, including the DAB power stage, current feedback, feedforward, and optional DRES gate-timing logic. The latest model also contains cascaded voltage/current control.*

### Inductor-current transient

![Earlier average inductor current during a current reference step](images/inductor-current.png)

*Figure 2. Recorded mean inductor-current excursion around the reference step at 0.1 s. This plot illustrates transient bias behavior; by itself it does not establish a quantitative DRES improvement relative to an identical SPS-only test.*

### Output-current tracking

![Earlier output-current response to a reference change from 500 A to 900 A](images/output-current.png)

*Figure 3. Recorded output-current response in the earlier current-loop experiment, for a reference change from approximately 500 A to 900 A.*

### Insights from the initial study

- The phase-shift command combines an inverse SPS feedforward estimate with a PI-generated correction.
- In the DRES implementation, the normalized rising-edge correction depends on the difference between consecutive switching-period commands:

  ```math
  \Delta D[k]=D[k]-D[k-1],\qquad
  t_{\mathrm{corr}}^{*}[k]=\frac{\Delta D[k]}{4}.
  ```

- The report documents transient-current and output-current traces, but does **not** provide a controlled DRES ON/OFF comparison or a verified efficiency measurement. These remain useful follow-up experiments.

## Suggested evaluation cases

| Test | What to measure |
| --- | --- |
| Fixed load | Steady-state output-voltage error, inductor RMS current |
| Load resistance step | Voltage undershoot/overshoot, settling time |
| Feedforward enabled/disabled | Current tracking and voltage recovery |
| DRES enabled/disabled | Transient DC bias in series-inductor current |
| Digital clock resolution sweep | Applied edge timing, light-load ripple, regulation error |
| Analytical versus switching model | Difference between ideal SPS current predictions and measured averages |

No quantitative improvement or efficiency results are asserted here without reproducible plots and specified test conditions.

## Technical observations and research directions

- **Model mismatch:** Semiconductor on-state resistance, transformer winding resistance, timing/discretization, and measurement conventions can affect the agreement between ideal SPS calculations and switching-level results.
- **Light-load sensitivity:** When the demanded phase shift is very small, finite PWM time resolution can become a dominant source of phase-command error.
- **Future work:** Signed phase-shift/feedforward control for bidirectional power transfer; validation with an energy-capable source/sink at each DC port; quantization-aware modulation; systematic PI tuning; current-RMS and DC-bias comparisons.

