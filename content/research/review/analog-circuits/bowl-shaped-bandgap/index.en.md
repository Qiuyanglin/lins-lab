---
type: lab-reading-note
original_note_language: zh
short_title: "A bandgap with enhanced feedback and bowl-shaped compensation"
title: "Paper Review: A 3.0 μVrms, 2.4 ppm/°C BGR With Feedback Coefficient Enhancement and Bowl-Shaped Curvature Compensation"
reviewer: "Siyi Yuan"
authors: [siyi]
date: 2026-12-10
summary: "How the feedback sensing nodes set the noise gain of a current-mode bandgap, and how separate exponential branches correct its cold and hot temperature drift."
tags: [Analog Circuit Review, Bandgap Reference, Curvature Compensation]
---

**Process**　180 nm deep-n-well CMOS

**Topics**　Current-mode bandgap references, low-frequency noise and offset suppression, piecewise exponential curvature compensation

**Main result.** The authors change the feedback sensing points of a current-mode bandgap reference (BGR). This increases low-frequency feedback from the error-amplifier output to its differential input, reducing the gain from amplifier noise and offset to the reference output. Separate exponential currents compensate the cold and hot ends. Compensation switches off in the middle temperature range. From a 1.2 V supply, the reference produces approximately 0.6 V, consumes 60 μW and has a measured integrated noise of 3.0 μV RMS from 0.1 to 10 Hz. Ten trimmed samples have a mean temperature coefficient (TC) of 2.4 ppm/°C from −45 to 125 °C.

## 1. Background and design problem

In portable biopotential acquisition systems for ECG or EEG, the ADC reference needs low noise at low frequencies, output accuracy and stability over a wide temperature range. A conventional current-mode BGR can produce a sub-1 V reference from a low supply, but the closed loop amplifies the input-referred offset and flicker noise of its error amplifier (EA). Chopping and auto-zeroing suppress these errors and introduce switching feedthrough and charge injection.

The authors use continuous-time feedback to reduce the transfer of EA errors to the output. Independently adjustable cold and hot exponential corrections compensate the asymmetric curvature left after first-order correction.

## 2. Operating principles

### Current-mode bandgap core and first-order temperature compensation

![Start-up circuit, bandgap core and error amplifier](figures/p1-1.png "[Liao et al., 2024, Fig. 2](https://doi.org/10.1109/TCSI.2024.3373788)")

In Fig. 2, the EA forces V<sub>X</sub> ≈ V<sub>Y</sub> in steady state. The M<sub>3</sub>–R<sub>7</sub>–Q<sub>3</sub> branch replicates the M<sub>1</sub>–R<sub>5</sub>–Q<sub>1</sub> branch, giving V<sub>Z</sub> ≈ V<sub>X</sub> under matching. Diode-connected Q<sub>3</sub> sets the base potential of Q<sub>2</sub>. Neglecting base-current differences and assuming matched mirrors, the emitter-area ratio n = 7 of Q<sub>2</sub> and Q<sub>3</sub> produces a difference in V<sub>BE</sub>. This voltage appears across R<sub>2</sub>, generating a current proportional to absolute temperature (PTAT). V<sub>BE1</sub> across R<sub>1</sub> produces a current complementary to absolute temperature (CTAT). Both currents are mirrored into R<sub>3</sub> to form the first-order-compensated output. Here V<sub>REF1</sub> denotes the equivalent output before curvature compensation.

I<sub>PTAT</sub> ≈ (V<sub>T</sub> ln n)/R<sub>2</sub>,　V<sub>T</sub> = kT/q,　I<sub>CTAT</sub> ≈ V<sub>BE1</sub>/R<sub>1</sub>.

V<sub>REF1</sub> ≈ R<sub>3</sub> [(V<sub>T</sub> ln n)/R<sub>2</sub> + V<sub>BE1</sub>/R<sub>1</sub>].

### Increasing the feedback coefficient to lower EA noise gain

![Small-signal circuits and feedback models of the conventional and proposed current-mode cores](figures/p2-1.png "[Liao et al., 2024, Figs. 3 and 4](https://doi.org/10.1109/TCSI.2024.3373788)")

Let V<sub>O</sub> denote the EA output, F the feedback coefficient from V<sub>O</sub> to the differential input, and A the forward gain from V<sub>O</sub> to the reference output. At low frequencies and sufficiently high EA loop gain, the gain from input-referred error to reference output is approximately |A/F|. In the conventional core, the incremental voltage drop across R<sub>2</sub> largely determines the difference between the disturbances at the two EA inputs. Neglecting transistor output resistance gives F<sub>1</sub> ≈ −g<sub>mp</sub>R<sub>2</sub> and A<sub>1</sub> ≈ −g<sub>mp</sub>R<sub>3</sub>. The resulting transfer gain for EA noise and offset is approximately R<sub>3</sub>/R<sub>2</sub>.

The proposed core retains V<sub>Z</sub> for the DC bias of the PTAT branch and takes differential feedback at V<sub>X</sub> and V<sub>Y</sub>. The paper’s small-signal model neglects BJT base currents and uses R<sub>X</sub> ≈ R<sub>Y</sub> ≈ R<sub>1</sub> and R<sub>Z</sub> ≈ 1/g<sub>mQ</sub>. For a positive perturbation at V<sub>O</sub>, M<sub>2</sub> pulls V<sub>Y</sub> down. V<sub>Y</sub> then changes V<sub>X</sub> through the common-emitter path via Q<sub>1</sub>, with a voltage gain of approximately g<sub>mQ</sub>R<sub>1</sub>. Keeping this dominant term gives the expressions below. The transconductances g<sub>mp</sub> and g<sub>mQ</sub> refer to the mirror PMOS transistor and core BJT, respectively.

F<sub>2</sub> = (ΔV<sub>Y</sub> − ΔV<sub>X</sub>)/ΔV<sub>O</sub> ≈ −g<sub>mp</sub>g<sub>mQ</sub>R<sub>1</sub>².

|A<sub>2</sub>/F<sub>2</sub>| ≈ R<sub>3</sub>/(g<sub>mQ</sub>R<sub>1</sub>²),　|A<sub>2</sub>/F<sub>2</sub>| / |A<sub>1</sub>/F<sub>1</sub>| ≈ R<sub>2</sub>/(g<sub>mQ</sub>R<sub>1</sub>²).

PMOS mirror noise and mismatch have their own injection paths. Source-degeneration resistors R<sub>5</sub>–R<sub>8</sub> at M<sub>1</sub>–M<sub>4</sub> reduce the effective transconductance of the output mirror from g<sub>mp</sub> to approximately g<sub>mp</sub>/(1 + g<sub>mp</sub>R<sub>8</sub>), reducing the transfer of mirror errors to the output. With matched degeneration, A<sub>2</sub> and F<sub>2</sub> fall by roughly the same factor, leaving the EA error transfer ratio |A<sub>2</sub>/F<sub>2</sub>| largely intact. Source degeneration costs voltage headroom.

### Bowl-shaped curvature compensation

![Curvature correction schemes and operation of the proposed bowl-shaped compensation](figures/p3-1.png "[Liao et al., 2024, Figs. 7 and 8](https://doi.org/10.1109/TCSI.2024.3373788)")

First-order correction mainly cancels the linear temperature dependence of V<sub>BE</sub>. The residual V<sub>REF1</sub>(T) is higher near the middle of the range and has asymmetric curvature on either side. An ideal correction would approximate C − V<sub>REF1</sub>(T), where C is the target constant. The authors approximate this shape in three regions: an exponential upturn at low temperature, a flat middle, and an exponential upturn at high temperature. The two amplitudes can be trimmed independently.

![Exponential current generator with its buffer and current mirrors](figures/p3-2.png "[Liao et al., 2024, Fig. 9](https://doi.org/10.1109/TCSI.2024.3373788)")

In the cold branch, matched M<sub>16</sub> and M<sub>17</sub> operate in subthreshold with a common source. Cascoding reduces channel-length modulation. Taking the ratio of their currents cancels the common source potential and matched threshold terms. A simple differential pair with fixed total current would give a current division with a denominator of 1 + exp(·). In Fig. 9, a buffer and current mirrors copy I<sub>EXP1</sub> and return it to the common source node V<sub>S1</sub>. By Kirchhoff’s current law, the M<sub>17</sub> current stays close to I<sub>REF1</sub>, so current in the M<sub>16</sub> branch follows an approximately exponential relationship. The hot branch exchanges the two inputs to obtain the opposite temperature dependence.

I<sub>EXP1</sub> ≈ I<sub>REF1</sub> exp[(V<sub>CTAT1</sub> − V<sub>REF1</sub>)/(ηV<sub>T</sub>)].

I<sub>EXP2</sub> ≈ I<sub>REF2</sub> exp[(V<sub>REF2</sub> − V<sub>CTAT2</sub>)/(ηV<sub>T</sub>)].

Here η is the subthreshold slope factor. V<sub>REF1</sub> and V<sub>REF2</sub> are the two generator inputs tapped from different points on R<sub>3</sub> in Fig. 2. In a local temperature analysis, the reference tap can be approximated as constant and the CTAT tap as linear in temperature. The exponent then takes the form m/T + b, with T in kelvin. The design has m > 0 in the cold branch and m < 0 in the hot branch. Thus one current increases with falling temperature and the other with rising temperature.

A current subtractor delivers positive output only when the exponential current exceeds its threshold. The two outputs add and act on the 3 kΩ segment R<sub>3−4</sub> of the output resistor. To distinguish these quantities from the taps in Fig. 2, V<sub>REF,1st</sub> and V<sub>REF,comp</sub> below denote the equivalent outputs with compensation off and on, respectively.

I<sub>CP</sub> = max(I<sub>EXP1</sub> − I<sub>REF3</sub>, 0) + max(I<sub>EXP2</sub> − I<sub>REF4</sub>, 0).

V<sub>REF,comp</sub> ≈ V<sub>REF,1st</sub> + R<sub>3−4</sub>I<sub>CP</sub>.

![Post-layout simulation of the two compensation currents versus temperature](figures/p4-1.png "[Liao et al., 2024, Fig. 13(a)](https://doi.org/10.1109/TCSI.2024.3373788)")

- **Cold region, below approximately 22 °C.** The cold branch conducts. Its correction voltage grows as temperature falls.
- **Middle region, approximately 22–48 °C.** Neither difference is positive. Compensation current is zero.
- **Hot region, above approximately 48 °C.** The hot branch conducts and its correction voltage grows with temperature.

The 22 °C and 48 °C breakpoints in Fig. 13(a) come from post-layout simulation. Each is the intersection of an exponential branch current and its corresponding reference current. Around 40 °C is the target zero-slope temperature when trimming the first-order output.

## 3. Implementation and trimming

### Transistor-level implementation and auxiliary circuits

Siyi Yuan compiled this table from the circuit schematics published by Liao et al.

| Block | Implementation and function |
| --- | --- |
| Start-up | At power-up the M<sub>5</sub>–M<sub>6</sub> branch pulls V<sub>ST</sub> down and M<sub>7</sub> supplies start-up current to V<sub>X</sub>. Once normal bias is established, M<sub>8</sub> raises V<sub>ST</sub> and turns M<sub>7</sub> off. |
| Error amplifier | The Q<sub>4</sub>–Q<sub>5</sub> NPN input pair in Fig. 2 senses V<sub>X</sub> − V<sub>Y</sub>. Its output controls V<sub>O</sub>, the common gate node of the core PMOS devices. |
| Current mirrors | The core PMOS mirror uses source degeneration. The exponential generators and their replica branches use cascode mirrors for more accurate current copying. |
| Compensation switch | An off-chip signal controls S<sub>1</sub>, allowing measurements with compensation on and off during trimming. |

### Trimming procedure

1. **Trim the first-order slope.** Turn S<sub>1</sub> off and measure the output at −40 and 120 °C. Use simulation and these measurements to select R<sub>2−1</sub> so the first-order curve has zero slope near 40 °C. The trim range is 4.6–5.3 kΩ in 0.1 kΩ steps.
2. **Trim the DC output at room temperature.** With compensation still off, adjust R<sub>3−1</sub> to bring the output close to 601 mV. Table I and Section V of the paper give different upper limits for R<sub>3−1</sub>. Both give a 36.7 kΩ lower limit, and Section V specifies a 0.1 kΩ step.
3. **Trim the cold and hot corrections separately.** At −40 and 120 °C, measure the output difference between S<sub>1</sub> off and on. Use simulation to estimate the correction needed at each end and adjust I<sub>REF1</sub> and I<sub>REF2</sub>. Both range from 3.2 to 4.8 μA in 0.2 μA steps.

## 4. Measurements

Siyi Yuan compiled this table from the measurements reported by Liao et al.

| Parameter | Measured result |
| --- | --- |
| Process and active area | 180 nm deep-n-well CMOS, 0.088 mm² |
| Supply | 1.1–1.8 V, typically 1.2 V |
| Nominal output | 0.6 V |
| Typical power | 60 μW at 1.2 V and 27 °C |
| Integrated output noise | 3.0 μV RMS over 0.1–10 Hz at room temperature |
| Mean TC after trimming | 2.4 ppm/°C from −45 to 125 °C, ten samples |
| Individual TCs after trimming | 0.87–2.95 ppm/°C |
| Relative output spread after trimming | 0.21% (σ/μ as reported in Table II) |
| Line regulation at room temperature | 0.003 %/V |
| DC supply rejection, using the sign convention in Table II | −76 dB |
| Start-up time at room temperature | <50 μs |

![Ten samples with first-order compensation, with bowl-shaped compensation and after trimming](figures/p6-1.png "[Liao et al., 2024, Fig. 20](https://doi.org/10.1109/TCSI.2024.3373788)")

**Measured temperature drift (Fig. 20).** At a 1.2 V supply, the mean TC across ten samples falls from 17.6 ppm/°C with first-order compensation alone to 6.76 ppm/°C with bowl-shaped compensation enabled before trimming, and then to 2.4 ppm/°C after trimming. The corresponding change in the post-layout simulation was from 12.5 to 0.33 ppm/°C.

![Simulated noise spectra of both architectures and measured spectrum of the proposed chip](figures/p6-2.png "[Liao et al., 2024, Fig. 19(a), (b)](https://doi.org/10.1109/TCSI.2024.3373788)")

**Low-frequency noise and offset.** The simulated comparison uses two architectures with the same components, source degeneration and similar power consumption. A 1 mV offset applied at the EA input shifts the conventional core’s output by 6.25 mV and the proposed core’s output by 0.14 mV, an approximately 45-fold reduction (Fig. 18). Simulated integrated noise from 0.1 to 10 Hz falls from 69.9 to 2.18 μV RMS. The proposed chip measures 3.0 μV RMS with a 1.2 V battery supply (Fig. 19).

## 5. Contributions and limitations

### Contributions

1. **Enhanced differential feedback within a current-mode core.** The small-signal path from V<sub>Y</sub> through Q<sub>1</sub> to V<sub>X</sub> reduces the closed-loop transfer of EA offset and low-frequency noise while preserving a low output voltage of approximately 0.6 V.
2. **Two subthreshold exponential currents fit asymmetric curvature.** The hot and cold branches are independently adjustable. Current subtraction creates a middle region with zero compensation, avoiding an extra correction there.
3. **Low-frequency noise and wide-temperature measurements on the same chip.** At 1.2 V and 60 μW, the chip achieves 3.0 μV RMS integrated low-frequency noise and a mean post-trim TC of 2.4 ppm/°C.

### Limitations

- Increasing the feedback coefficient primarily suppresses the EA contribution. Mirror noise and mismatch still require measures such as source degeneration, which consumes voltage headroom.
- Trimming involves two temperature points as well as a room-temperature DC adjustment. S<sub>1</sub> must also be switched between compensation states. With compensation enabled before trimming, the ten samples span 1.74–11.69 ppm/°C.
- The post-layout figure of 0.33 ppm/°C differs from the measured post-trim mean of 2.4 ppm/°C. The roughly 7.3 mV simulated output change from the slow-slow to fast-fast process corner also indicates that BJT V<sub>BE</sub> process variation still affects initial accuracy after EA offset has been reduced.

To follow the derivation of the feedback coefficient, compare the small-signal models in Figs. 3 and 4 of [the original IEEE Transactions on Circuits and Systems I paper by Liao et al.](https://doi.org/10.1109/TCSI.2024.3373788).
