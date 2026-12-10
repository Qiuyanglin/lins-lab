---
type: lab-reading-note
original_note_language: zh
short_title: "A clock-free 6.5 ppm/°C bandgap reference with a 20 mA in-loop driver"
title: "Review notes on a clock-free low-noise bandgap reference with 20 mA drive capability"
reviewer: "Siyi Yuan"
authors: [siyi]
date: 2026-12-10
summary: "A Brokaw bandgap, a load-dependent auxiliary driver and a room-temperature trim allow one feedback loop to establish the reference voltage and supply a 20 mA ADC load."
tags: [Analog Circuit Review, Bandgap Reference, ADC Reference]
---

**Process**　130 nm CMOS

**Topics**　ADC references, adaptive in-loop drive, clock-free low-noise circuits and piecewise temperature compensation

**Main result.** Zhuang and colleagues place a load-dependent auxiliary PMOS driver inside the main Brokaw bandgap feedback loop. A small transistor supplies light loads and a larger one takes over most of the current at heavy loads. The reference delivers 20 mA directly at room temperature. With an NPN-input error amplifier, five-segment curvature compensation and an individual room-temperature trim, 32 samples have a mean temperature coefficient (TC) of 6.5 ppm/°C. At room temperature and no load, the integrated output noise from 0.1 to 10 Hz is 1.39 µV rms.

## 1. The ADC reference problem

An ADC reference must combine low noise and low temperature drift with the ability to supply transient current. Reference noise degrades the signal-to-noise ratio. A shift in the reference voltage produces a conversion gain error. A conventional design places a buffer or low-dropout regulator (LDO) after the bandgap core to supply the load. That stage contributes its own offset, noise and regulation error.

The authors use one bandgap feedback loop to set the reference voltage and regulate the load current. Continuous-time offset and noise reduction dispense with a chopping clock during normal operation.

## 2. Operating principles

### Brokaw core and offset attenuation

![Brokaw bandgap core and its in-loop auxiliary driver. A load-sensing transistor shares a gate with the main driver.](figures/figure-01.png "[Zhuang et al., Fig. 2, reproduced on p. 2 of the notes](https://doi.org/10.1109/TCSI.2026.3741561)")

In Fig. 2, Q₁ and Q₂ share a base and have an emitter area ratio N = 8. Through PMOS M₁, A₁ adjusts the common base voltage until the voltages at the bottoms of the two R₃ resistors are nearly equal. If R₃A ≈ R₃B and the difference in base currents is negligible, the two branches carry approximately equal currents. The voltage across R₂ is the difference ΔV<sub>BE</sub> between the two transistors. R₁ carries the sum of the branch currents. Adding the voltage drops from the base of Q₂ to ground gives the reference voltage of the basic circuit.

ΔV<sub>BE</sub> ≈ (kT/q) ln N,　V<sub>REF0</sub> ≈ V<sub>BE2</sub> + (2R₁/R₂) ΔV<sub>BE</sub>.

R₂ = 3.5 kΩ and R₁ ≈ 13.2 kΩ. The ratio 2R₁/R₂ weights the proportional-to-absolute-temperature (PTAT) term to cancel the first-order negative temperature coefficient of V<sub>BE2</sub>. Equation (2) in the paper estimates the transfer of A₁ input offset to the output as R₁/R₃. With R₃ ≈ 71 kΩ, the coefficient is approximately 0.19. Increasing R₃ also increases the DC voltage drop in the collector branches, which reduces headroom at low supply voltages.

### An in-loop driver that responds to the load

Node G₁ directly drives M₁ and the gate of PMOS M₂. M₂ senses a scaled copy of the M₁ current according to the device dimensions in the diagram. The common-source stages M₂–R₅ and M₃–R₆ amplify the change and drive power transistor M₄. Each stage inverts once, so M₁ and M₄ change their output currents in the same direction in response to a low-frequency change at G₁.

- **Light load, below about 10 µA.** M₃ and M₄ are nearly off. A₂ draws little power and M₁ supplies the load.
- **Heavy load, above about 1 mA.** M₂ senses the increase in M₁ current, raising the auxiliary path gain. M₄ then supplies most of the load current, reducing the V<sub>SG</sub> swing of M₁. The heavy-load A<sub>aux</sub> in the simulation of Fig. 3 is about 50.

Neglect the effect of the auxiliary stages’ output resistances on gain. Define A<sub>aux</sub> as the voltage gain from G₁ to the gate of M₄, as in Eq. (3). For a low-frequency perturbation at G₁, the incremental currents in the two paths add, giving the effective output-stage transconductance.

A<sub>aux</sub> ≈ (g<sub>m2</sub>R₅)(g<sub>m3</sub>R₆),　g<sub>m,eff</sub> = g<sub>m1</sub> + g<sub>m4</sub>A<sub>aux</sub>.

Let R<sub>OL</sub> be the open-loop resistance at the output node and β<sub>BG</sub> the feedback factor from an output perturbation to the differential input of A₁. Linearizing the circuit in Fig. 2 gives the low-frequency loop-gain magnitude and the closed-loop output resistance.

T₀ ≈ A₁β<sub>BG</sub>R<sub>OL</sub>g<sub>m,eff</sub>,　R<sub>out,cl</sub> ≈ R<sub>OL</sub>/(1 + T₀).

![Simulated output resistance versus load current with and without the auxiliary path, for the same output transistor dimensions.](figures/figure-02.png "[Zhuang et al., Fig. 4, reproduced on p. 3 of the notes](https://doi.org/10.1109/TCSI.2026.3741561)")

**Evidence.** With the same output transistor dimensions, enabling the auxiliary path reduces the simulated output resistance at 20 mA by a factor of nearly 50 in Fig. 4. The comparison isolates the auxiliary path’s contribution to closed-loop regulation. Equations (4) and (5) simplify the transconductances and resistances further. A quantitative hand calculation should retain g<sub>m4</sub>A<sub>aux</sub>, β<sub>BG</sub> and the actual open-loop output resistance.

### Five-segment curvature compensation

![Four resistor taps, the low- and high-temperature compensation branches, and the resulting compensation over temperature.](figures/figure-03.png "[Zhuang et al., reproduced on p. 4 of the notes](https://doi.org/10.1109/TCSI.2026.3741561)")

The resistor string R₄ on the right divides V<sub>REF0</sub> into four tap voltages. The monotonically rising V<sub>PTAT</sub> crosses these voltages in turn. The four breakpoints T₁ through T₄ divide the temperature range into five segments.

- **Low temperatures.** Two current subtractors respond to positive values of V<sub>T1</sub> − V<sub>PTAT</sub> and V<sub>T2</sub> − V<sub>PTAT</sub>, respectively. The compensation current decreases as temperature rises.
- **Middle range.** The ideal compensation current is close to zero between T₂ and T₃.
- **High temperatures.** Swapping the differential inputs produces two compensation currents that grow with the positive differences V<sub>PTAT</sub> − V<sub>T3</sub> and V<sub>PTAT</sub> − V<sub>T4</sub>.

Each branch enters or leaves conduction continuously from zero at its breakpoint. The compensation current flows through R<sub>comp</sub>, contributing a voltage that adds to V<sub>REF0</sub>. Let R<sub>4i</sub> be the cumulative resistance from tap i to ground. At the crossing, the drop below the tap is V<sub>PTAT</sub> and the drop above it is V<sub>REF0</sub> − V<sub>PTAT</sub> = V<sub>BE2</sub>. The divider ratio gives Eq. (15).

ΔV<sub>BE</sub>(Tᵢ)/V<sub>BE2</sub>(Tᵢ) ≈ [R₂/(2R₁)] × [R<sub>4i</sub>/(R₄ − R<sub>4i</sub>)].

The breakpoints depend mainly on resistor ratios and the temperature characteristics of the BJT voltages. Common process shifts in resistors of the same type preserve the divider ratio. Process variation in V<sub>BE</sub> can still move the crossings.

## 3. Circuit implementation and trimming

### Clock-free low-offset error amplifier

![NPN differential input pair and CMOS folded-cascode load in error amplifier A₁.](figures/figure-04.png "[Zhuang et al., Fig. 7, reproduced on p. 5 of the notes](https://doi.org/10.1109/TCSI.2026.3741561)")

A₁ in Fig. 7 uses NPN input transistors Q₃ and Q₄ and a CMOS folded-cascode load. The NPN pair improves matching and low-frequency noise. Source degeneration with R₇ and R₈ in the M₅–M₈ mirror applies local negative feedback, reducing the effect of mirror mismatch and low-frequency noise on the output current.

The NPN current gain in this process is about 9. The input base currents therefore draw current from the two R₃ branches. Their common component mainly shifts the operating currents of both branches together. A difference between the base currents perturbs the core ΔV<sub>BE</sub>. Under the specified worst-case simulation condition of Fig. 8, the difference is about 5 nA. The Monte Carlo input offset in Fig. 9 is approximately ±500 µV (3σ). Applying Eq. (2), the authors obtain a bandgap output error of about ±90 µV.

### Supporting circuits

| Technique | Purpose |
|---|---|
| Miller compensation with C<sub>C</sub> = 8 pF | With small C<sub>L</sub>, G₁ is the dominant pole. With 1 µF connected, the output pole moves down and becomes dominant. |
| Auxiliary-stage pole near 10 MHz | Separates this pole from the main-loop crossover frequency, which is below approximately 0.6 MHz. |
| Constant-g<sub>m</sub> bias with matched resistor types | Sets the scale of the piecewise compensation current. Using the same polysilicon resistor type reduces sensitivity of I<sub>comp</sub>R<sub>comp</sub> to process variation in resistance. |
| NMOS trim switches driven by V<sub>REF</sub> | Reduces the supply-voltage sensitivity of the switch on-resistance. |

As the load increases, the output resistance falls while the voltage gain from G₁ to the output rises. At small C<sub>L</sub>, the nondominant output pole moves up in frequency. With large C<sub>L</sub>, the Miller-equivalent capacitance at G₁ increases and the nondominant G₁ pole moves down. Figure 6 simulates stability from 0 to 20 mA. Under the worst conditions shown, the phase margin exceeds 54° with no external C<sub>L</sub> and 49° with 1 µF. Equations (9) and (13) use different output-transconductance approximations for the right-half-plane zero. In the node equations for Fig. 2, C<sub>L</sub> itself changes the output-node admittance. Whether one can omit M₄ from the zero expression depends on how much the auxiliary path contributes near the zero.

### PTAT trim procedure

![Coarse and fine resistor trim arrays in the bandgap core, with trim switch gates driven by the reference voltage.](figures/figure-05.png "[Zhuang et al., reproduced on p. 6 of the notes](https://doi.org/10.1109/TCSI.2026.3741561)")

Adjusting R₁ changes 2R₁/R₂ and thus the slope of the PTAT voltage versus absolute temperature. Consider process variation in the BJT saturation current I<sub>S</sub>. If I<sub>S</sub> differs between chips by an approximately temperature-independent factor, the difference in V<sub>BE</sub> at fixed I<sub>C</sub> is approximately proportional to absolute temperature. A counteracting PTAT adjustment at room temperature then reduces this component of error over the temperature range.

| Trim array | Base resistance | Step | Selection |
|---|---:|---:|---|
| 3-bit fine trim | 900 Ω | 10 Ω | One-hot. One series switch is closed among eight parallel branches. |
| 3-bit coarse trim | 9.5 kΩ | 70 Ω | One-cold. One bypass switch is opened among eight series resistors. |

The eight fine settings span seven intervals, exactly one coarse step. Both arrays are in series with R₁. Their base resistances are subtracted from the fixed resistance. From the core equation, a 10 Ω increase at room temperature raises the output by approximately I<sub>R1</sub> × 10 Ω. Using I<sub>R1</sub> ≈ 30.7 µA gives 0.31 mV. The paper gives a design range of approximately 20 mV and shows a step of about 400 µV on a representative sample in Fig. 13. Larger base resistances reduce the fraction of total branch resistance contributed by switch on-resistance, although differences between adjacent switches still affect the actual step size.

1. **Batch trim.** The same code is applied to all 32 samples to reduce the error they share. Full-temperature-range 3σ inaccuracies are ±0.40% in ceramic packages and ±0.42% in plastic packages.
2. **Individual room-temperature trim.** R₁ is adjusted on each chip to reach the target voltage at room temperature. Full-temperature-range 3σ inaccuracy narrows to approximately ±0.20%. The samples receive the trim codes through test pads.

## 4. Measurements

![Measured reference voltage versus temperature in ceramic and plastic packages after individual room-temperature trimming, with 3σ spread.](figures/figure-06.png "[Zhuang et al., reproduced on p. 7 of the notes](https://doi.org/10.1109/TCSI.2026.3741561)")

Siyi Yuan compiled the following measurements from the paper, retaining the supply, load and external-capacitance conditions for each result where reported. [Zhuang et al., original paper](https://doi.org/10.1109/TCSI.2026.3741561)

| Metric | Measurement and conditions |
|---|---|
| CMOS process and active area | 130 nm, 0.32 mm² |
| Nominal output | 1.230 V |
| Supply range | 2.8–3.6 V |
| Quiescent current | 95 µA at V<sub>DD</sub> = 3.3 V |
| Temperature range | −40 to 125 °C, V<sub>DD</sub> = 3.3 V, I<sub>LOAD</sub> = 0 |
| Mean TC and range | 6.5 ppm/°C, range 3.1–8.1 ppm/°C |
| Output inaccuracy after individual single-point trim | Approximately ±0.20% (3σ) |
| Integrated low-frequency output noise | 1.39 µV rms from 0.1 to 10 Hz, room temperature, 3.3 V, no load, no external C<sub>L</sub> |
| Maximum load and voltage drop | 20 mA, approximately 1.4 mV drop at room temperature, 1 µF connected for load-step measurements |
| Load regulation | 0.07 mV/mA |
| Power-supply rejection (PSR) | At 10 Hz, −70 dB at no load and −69 dB at 20 mA |
| Samples | 32 chips, 16 in ceramic packages and 16 in plastic packages |

![Measured response to a 20 mA load step, incremental load steps and output voltage versus load current.](figures/figure-07.png "[Zhuang et al., Fig. 19, reproduced on p. 8 of the notes](https://doi.org/10.1109/TCSI.2026.3741561)")

**Interpreting the results.** The 1.4 mV drop and 0.07 mV/mA regulation in Fig. 19 are measurements at the sample output. The nearly 50-fold improvement in Fig. 4 comes from a simulation comparing operation with and without the auxiliary branch. The authors estimate series resistances of 40 mΩ for the chip output routing, 15 mΩ for the dual bond wires, 5 mΩ for the package lead and 10 mΩ for the PCB trace. Their sum of roughly 70 mΩ accounts for a resistance comparable to the measured load regulation in Fig. 19.

## 5. Contributions and limitations

### Contributions

1. **The main contribution is load drive inside the bandgap loop.** M₁ supplies light loads and senses load changes. M₂–M₃ amplify the change, and M₄ supplies the heavy-load current. The same loop regulates the reference voltage and supplies the load. Figure 4 explains the reduction in output impedance. Figure 19 demonstrates a measured 20 mA output with a 1.4 mV drop at room temperature.
2. **Low noise comes from the devices, amplifier and feedback network working together.** The NPN input pair, source degeneration and small offset-to-output transfer coefficient reduce reliance on chopping. In the 10 Hz simulation of Fig. 11, R₂ accounts for approximately 24% of output noise power, the core BJTs 24%, and A₁ 22%. Further reductions would require attention to both the core and the amplifier.
3. **A room-temperature trim improves consistency over the full temperature range.** Five-segment compensation addresses systematic curvature. Individual PTAT trimming reduces the dominant process-related spread. Across the same temperature range, individual single-point trimming narrows the 3σ output spread for both package types from about ±0.4% to about ±0.2%. The compensation and trim allow the main architecture to meet its accuracy target.

### Limitations

- **Supply and temperature limit the available drive.** At 20 mA, headroom becomes insufficient below approximately 2.8 V. For the five samples in Fig. 20, stepping from no load to 20 mA gives a maximum loaded voltage drop of about 1 mV at −40 °C and 2 mV at 125 °C.
- **High output current makes routing and packaging important.** Series resistance beyond the loop’s sense point still produces a load-dependent voltage drop. The estimated series resistance of the sample is already close to the measured load regulation.
- **Stability was established for specific capacitive loads.** The paper concentrates on operation with no external C<sub>L</sub> and with 1 µF. Decoupling, capacitor ESR and dynamic loading in an ADC affect both stability and transient response.

## 6. Comparison with a 20 mA bandgap-plus-LDO ADC reference

Tian and colleagues target the same 20 mA ADC reference load using a bandgap and an LDO. Both data columns below are drawn from Table I of Zhuang et al. In the discussion following the table, Siyi Yuan compares the voltage drop, supply voltage, area and quiescent current in light of each design’s test conditions. [Zhuang et al., Table I](https://doi.org/10.1109/TCSI.2026.3741561) · [Tian et al., ESSCIRC 2023](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)

| Metric | Bandgap + LDO (Tian et al.) | Adaptive in-loop drive (Zhuang et al.) |
|---|---|---|
| Process | 40 nm CMOS | 130 nm CMOS |
| Supply range | 1.4–1.8 V | 2.8–3.6 V |
| Active area | 0.18 mm² | 0.32 mm² |
| Quiescent current | 56 µA | 95 µA |
| TC range | 6.5–9.6 ppm/°C | 3.1–8.1 ppm/°C |
| Room-temperature drop at 20 mA with 1 µF | About 5 mV | About 1.4 mV |
| Output noise, 0.1–10 Hz | 1.9 µV rms with 1 µF | 1.39 µV rms with no external C<sub>L</sub> |

Under the room-temperature, 1 µF conditions in Table I, the Zhuang reference shows about 28% of the voltage drop of the comparison design at the same 20 mA load. The Tian design operates at lower supply voltages, occupies less area and draws less quiescent current. Process, supply and noise measurement conditions differ between the two papers, so the comparison is most useful for understanding the architectural trade-offs.

For a closer look at the 20 mA load-step waveforms and how the voltage drop changes with temperature, see Figs. 19 and 20 and their accompanying measurement conditions in the original paper. [Read Zhuang et al. in IEEE Transactions on Circuits and Systems I](https://doi.org/10.1109/TCSI.2026.3741561).
