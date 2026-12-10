---
type: lab-reading-note
original_note_language: zh
short_title: "A low-noise bandgap and 20 mA ADC reference driver"
title: "Paper Review: A 1.9 μVrms 7.7 ppm/°C ADC Reference with 20 mA Output Current and Single-Trim Inaccuracy of ±0.03% (3σ) from −40 °C to 125 °C"
reviewer: "Siyi Yuan"
authors: [siyi]
date: 2026-12-10
summary: "How a chopped bandgap, bidirectional piecewise compensation and a ping-pong auto-zeroed LDO set the noise, drift and load drive of an ADC reference."
tags: [Analog Circuit Review, Bandgap Reference, ADC Reference]
---

**Process**　40 nm low-power CMOS

**Topics**　Precision ADC references, piecewise temperature compensation, dynamic offset cancellation and LDO load drive

**Main result.** A chopped current-mode bandgap sets the reference. An RC filter feeds a ping-pong auto-zeroed low-dropout regulator (LDO) that drives the load. From a 1.8 V supply the circuit produces approximately 1.2 V and can source 20 mA. With 1 μF off chip for both the filter and the output capacitor, measured output noise integrated from 0.1 to 10 Hz is 1.9 μV RMS. Ten samples trimmed at 27 °C have a mean temperature coefficient (TC) of 7.7 ppm/°C from −40 to 125 °C. The paper reports a post-trim inaccuracy of ±0.03% (3σ).

## 1. Background and design problem

The reference inputs of SAR and discrete-time ΣΔ ADCs often drive switched-capacitor networks. Switching draws charge from the reference or sends charge back, momentarily perturbing its voltage. A bandgap core typically supplies only microamperes, enough to set the voltage. The ADC reference also needs milliampere-level drive, fast voltage recovery, low noise at low frequencies, and control of thermal drift and initial error.

The authors use separate stages to generate the reference and drive the load. They cancel the dominant low-frequency errors in each stage and trim the final ADC reference voltage at room temperature.

## 2. Operating principles

### Dual-OTA current-mode bandgap and bidirectional piecewise compensation

![Dual-OTA current-mode bandgap and bidirectional piecewise curvature compensation](figures/p1-1.png "[Tian et al., 2023, note p. 1](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

**PTAT branch.** A<sub>1</sub> forces V<sub>1</sub> ≈ V<sub>2</sub>. The emitter area of Q<sub>1</sub> is N times that of Q<sub>2</sub>. Assuming nearly equal mirrored currents and negligible base current, the smaller Q<sub>2</sub> has the higher forward voltage. The difference appears across R<sub>1,BG</sub>, producing a current proportional to absolute temperature (PTAT).

**CTAT branch.** A<sub>2</sub> forces V<sub>3</sub> ≈ V<sub>2</sub>, placing the forward voltage of Q<sub>2</sub> across R<sub>2,BG</sub> to produce a current complementary to absolute temperature (CTAT). Both currents are mirrored into the summing resistor R<sub>O</sub>. Let positive I<sub>comp</sub> denote current injected into V<sub>BG</sub>. Neglecting current-mirror ratio errors and DC input current drawn by the next stage gives

I<sub>PTAT</sub> ≈ (kT ln N)/(qR<sub>1,BG</sub>),　I<sub>CTAT</sub> ≈ V<sub>BE,Q2</sub>/R<sub>2,BG</sub>,　V<sub>BG</sub> ≈ R<sub>O</sub>(I<sub>PTAT</sub> + I<sub>CTAT</sub> + I<sub>comp</sub>).

First-order PTAT/CTAT weighting leaves curvature in the temperature response. The compensation circuit uses V<sub>P</sub> and V<sub>C</sub> to mirror the PTAT and CTAT currents. The two currents vary in opposite directions with temperature. Different weights place their crossing at a chosen temperature. There are three thresholds at each end of the range. Each branch contributes slope only after its threshold is crossed and can either source current to or sink current from V<sub>BG</sub>. The circuit can correct the cold and hot ends independently and can accommodate successive bends in opposite directions.

Approximating each active branch current as linear over its operating region illustrates how these contributions add:

I<sub>comp</sub>(T) ≈ ∑<sup>3</sup><sub>i=1</sub> (a<sub>L,i</sub>[T<sub>L,i</sub> − T]<sub>+</sub> + a<sub>H,i</sub>[T − T<sub>H,i</sub>]<sub>+</sub>).

Here [x]<sub>+</sub> = max(x, 0). T<sub>L,i</sub> and T<sub>H,i</sub> are the cold and hot thresholds, and the signs of the slope coefficients a<sub>L,i</sub> and a<sub>H,i</sub> specify the direction of current injection.

### Bandgap chopping, dynamic element matching and ripple reduction

![Ripple-reduction loop of the chopped amplifier and its transistor-level implementation](figures/p2-1.png "[Tian et al., 2023, note p. 2](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

- **10 kHz chopping.** The two OTAs modulate the input signal, amplify it and demodulate it to baseband. The amplifiers’ input offsets and low-frequency noise move to frequencies near the chopping frequency.
- **Dynamic element matching (DEM).** Periodically interchanging current-mirror elements reduces the effects of fixed mismatch and low-frequency noise on I<sub>PTAT</sub> and I<sub>CTAT</sub>.
- **Ripple-reduction loop (RRL).** The sensing capacitor C<sub>S</sub> blocks DC and converts chopped ripple into AC current. After synchronous demodulation, C<sub>int</sub> integrates the ripple. The auxiliary transconductor G<sub>m2</sub> injects a correction current to cancel the offset of the main input stage G<sub>m1</sub>. The authors report about 5 μV of ripple on V<sub>BG</sub>. The following RC filter further attenuates residual ripple and noise.

### Ping-pong auto-zeroed LDO and dynamic loads

![Reference architecture from the bandgap core to the ADC load](figures/p3-1.png "[Tian et al., 2023, note p. 3](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

C<sub>1</sub> filters the noise passed from the bandgap to the LDO input. At the final output, C<sub>2</sub> affects the dominant pole and supplies charge when the ADC load suddenly increases. Neglecting capacitor ESR and interconnect parasitics, the initial change in V<sub>REF</sub> depends on the current deficit that the pass transistor has yet to supply. As the LDO loop responds, the pass device takes over the sustained load increase.

C<sub>2</sub> d(ΔV<sub>REF</sub>)/dt ≈ ΔI<sub>pass</sub> − ΔI<sub>load</sub>.

Two error-amplifier paths alternate. One compares the filtered bandgap voltage with the feedback voltage and drives the pass device. The other ties its inputs to the same potential, stores its correction on C<sub>AZ</sub> and rejoins the loop in the next phase. Auto-zeroing runs at 10 kHz. Alternating the paths keeps the load continuously regulated and reduces the ripple and slew-rate demands associated with chopping the pass-transistor gate.

![Ping-pong auto-zeroed LDO and trimmable feedback network](figures/p3-2.png "[Tian et al., 2023, note p. 3](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

Each path cascades five amplifier stages, each with a gain of about 4–5. The intermediate poles are near 50 MHz. A super source follower (SSF) drives the PMOS pass transistor. The dominant pole is at the output, while internal poles remain at higher frequencies. The reported LDO open-loop gain and phase margin are 75 dB and 90° at no load, and 60 dB and 60° at 20 mA.

## 3. Circuit implementation and trimming

The upper feedback arm contains R<sub>1,LDO</sub> in series with the adjustable resistor R<sub>T</sub>. R<sub>2,LDO</sub> forms the lower arm. With effective auto-zeroing and sufficient DC loop gain, V<sub>FB</sub> is approximately the filtered V<sub>BG</sub>. Neglecting input bias current and the DC voltage drop across the filter resistor, R<sub>T</sub> sets the final output level:

V<sub>REF</sub> ≈ V<sub>BG</sub> [1 + (R<sub>1,LDO</sub> + R<sub>T</sub>)/R<sub>2,LDO</sub>].

1. **Room-temperature measurement.** Measure the final V<sub>REF</sub> at 27 °C against a target of approximately 1.2 V.
2. **Feedback-divider adjustment.** Switches bypass selected binary-weighted elements of R<sub>T</sub> to change the upper-arm resistance. This corrects the combined initial error of the bandgap and LDO at the ADC input.
3. **Temperature sweep.** Hold the room-temperature trim code fixed and measure the output from −40 to 125 °C. Piecewise compensation shapes the temperature curve. The single-point divider trim primarily aligns the chips’ output levels at room temperature.

## 4. Measurements

Siyi Yuan compiled this table from the measurements and test conditions reported by Tian et al.

| Parameter | Measured result and conditions |
| --- | --- |
| Process and active area | 40 nm low-power CMOS, 0.18 mm² including bias and clock circuits |
| Supply and nominal output | 1.4–1.8 V supply, approximately 1.2 V output |
| Quiescent current | 56 μA at 1.8 V, including 25 μA for the bandgap, 29 μA for the LDO and 2 μA for other circuits |
| Maximum sourcing current | +20 mA |
| Load regulation | 0.25 mV/mA at 1.8 V and 27 °C, C<sub>1</sub> = C<sub>2</sub> = 1 μF |
| Load-step voltage change | Approximately 5 mV for 0 ↔ 20 mA |
| Supply sweep | From 1.4 to 1.8 V, the output changes by 0.19% at no load and 2.25% at 20 mA |
| Supply-rejection magnitude at 10 Hz | 77 dB at no load, 56 dB at 20 mA |
| Integrated low-frequency output noise | 1.9 μV RMS from 0.1 to 10 Hz at 1.8 V, C<sub>1</sub> = C<sub>2</sub> = 1 μF, dynamic offset cancellation enabled |
| Temperature coefficient | Mean 7.7 ppm/°C, range 6.5–9.6 ppm/°C over −40 to 125 °C, ten samples |
| Reported 3σ inaccuracy | ±0.26% before trimming, ±0.03% after a single-point trim at 27 °C, ten samples |

![Temperature sweeps for ten samples before and after single-point trimming](figures/p5-1.png "[Tian et al., 2023, note p. 5](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

Trimming reduces the spacing between the ten voltage curves at each temperature. Their statistical envelope still moves with temperature. The ±0.03% figure describes the post-trim sample spread. An absolute error budget against a fixed 1.2 V must also account for the drift the samples share. The box-method TC uses the peak-to-peak voltage excursion of each sample over the full temperature range. For 1.2 V and a 165 °C span, 7.7 ppm/°C corresponds to roughly 1.5 mV peak to peak.

TC<sub>box</sub> = (V<sub>max</sub> − V<sub>min</sub>)/[V<sub>nom</sub>(T<sub>max</sub> − T<sub>min</sub>)] × 10<sup>6</sup> (ppm/°C).

![Output noise for different offset-cancellation settings and filter capacitors. The notes give an integration band of 0.1–10 Hz. The figure labels only the upper integration limit of 10 Hz.](figures/p5-2.png "[Tian et al., 2023, note p. 5](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

With C<sub>1</sub> = 0.1 μF and C<sub>2</sub> = 1 μF, enabling chopping, DEM and auto-zeroing together reduces integrated noise from 61.7 to 3.3 μV RMS. With cancellation still enabled and C<sub>2</sub> fixed at 1 μF, increasing C<sub>1</sub> to 1 μF gives 1.9 μV RMS. A further increase to 10 μF gives 1.7 μV RMS.

![DC load sweep and response to a 0–20 mA load step](figures/p6-1.png "[Tian et al., 2023, note p. 6](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

In the DC sweep, 0.25 mV/mA corresponds to an effective output resistance of about 0.25 Ω. At 20 mA this predicts about 5 mV of voltage drop, consistent with the separation of the two load levels in the step waveform.

## 5. Contributions and limitations

### Contributions

1. **Two loops separate low-noise reference generation from 20 mA drive.** The dual-OTA bandgap sets the voltage. The LDO, SSF and PMOS pass device drive the ADC. Two external capacitors provide input filtering and output charge storage, respectively.
2. **Both cold and hot branches can source or sink current.** Three thresholds on each side and independently selected slopes allow successive changes in curvature to be fitted and the residual error in each interval to be adjusted.
3. **A single room-temperature trim acts on the final output.** Feedback-divider calibration reduces the reported 3σ inaccuracy across ten samples from ±0.26% to ±0.03%.

### Limitations

- Noise and transient behavior depend on the external capacitors used in the test. Integrated noise increases with a smaller C<sub>1</sub>. C<sub>2</sub> participates in LDO compensation and supplies transient charge, so decoupling at the actual ADC matters.
- At heavy load, supply disturbances couple more strongly to the output. At 20 mA, the change over the supply sweep rises from 0.19% to 2.25%, and supply rejection at 10 Hz falls from 77 to 56 dB.
- A single room-temperature trim leaves drift and chip-to-chip variation in TC. The worst TC among ten samples is 9.6 ppm/°C. The authors identify two-point trimming as a possible way to reduce this spread.

To see how a single room-temperature trim changes the spread across ten chips, compare the measured temperature sweeps in [the ESSCIRC paper by Tian et al.](https://doi.org/10.1109/ESSCIRC59616.2023.10268754).
