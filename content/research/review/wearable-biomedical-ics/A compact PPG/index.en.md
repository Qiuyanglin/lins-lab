---
type: lab-reading-note
original_note_language: zh
short_title: "Compact PPG photocurrent readout"
reviewer: "Xinao Ji"
title: "Paper Review: A Compact Photocurrent Recording IC With High-Linearity Dual PWM Buffered R-DACs"
date: 2026-09-03

authors:
  - xinao

summary: "A compact, high-dynamic-range photocurrent recording IC fabricated in 90 nm CMOS, featuring a passive integrator, VCO quantizer, and coarse-fine feedback R-DACs."

tags:
  - Wearable Biomedical ICs Review
  - Wearable Biomedical ICs
  - Photocurrent Recording
  - PPG
  - VCO-Based ADC
  - PWM DAC
---

## Why I chose this paper

1. A photoplethysmography (PPG) front end has to resolve small photocurrents over a wide dynamic range while consuming little power and silicon area. These requirements usually compete. I chose this paper to see how one design balances all three.
2. A passive integrator and a voltage-controlled oscillator quantizer (VCOQ) take the place of the usual transimpedance amplifier (TIA) and high-performance operational amplifier. The passive first stage draws no static power and introduces no active-device noise.
3. Two buffered resistive DACs (R-DACs) generate the feedback current. The coarse DAC extends the input range. The fine DAC uses dual pulse-width modulation (PWM) to improve resolution in a small area and suppress the even harmonics of single-edge PWM.

## Background

A photocurrent readout circuit must detect a small AC signal in the presence of a much larger background photocurrent or stimulation artifact. Voltage headroom limits the dynamic range of a conventional TIA followed by an ADC. A current conveyor can extend the input range, but current-mirror noise limits its current resolution. Higher-order direct current-to-digital converters can improve dynamic range and linearity, typically at the cost of a high-performance operational amplifier, a large feedback DAC or an additional baseline-cancellation circuit.

A VCO-based ADC can replace an analog amplifier with a time-domain quantizer and use the VCO's inherent first-order noise shaping to improve conversion efficiency. The feedback DAC can still occupy substantial area. A PWM DAC uses timing resolution to reduce the number of analog elements, saving area and reducing feedback-current noise. With ordinary single-edge PWM, however, the second harmonic limits linearity.

## 1. System architecture

![Photocurrent readout and its coarse and fine digital feedback paths](figures/figure-02-1.webp "[Park et al., 2026, Fig. 2](https://doi.org/10.1109/JSSC.2025.3558937)")

The readout combines a passive integrator, a counter-based VCOQ, digital logic, a second-order infinite-impulse-response (IIR) filter and the coarse and fine feedback R-DACs.

A 17-bit second-order IIR filter sets the feedback code. The coarse and fine paths cancel most of the input current, including a large low-frequency baseline, reducing the dynamic range required of the main conversion path. The remaining error current charges the passive integrator, and the VCOQ quantizes the resulting voltage.

Neglecting leakage and finite output impedance, the integrating node can be described by the following relations.

I<sub>ERR</sub>(t) = I<sub>IN</sub>(t) − I<sub>FB</sub>(t)

V<sub>INT</sub>(s) = I<sub>ERR</sub>(s) / (sC<sub>TOT</sub>) = [I<sub>IN</sub>(s) − I<sub>FB</sub>(s)] / [s(C<sub>INT</sub> + C<sub>PAR</sub>)]

Here C<sub>INT</sub> is the integrating capacitor and C<sub>PAR</sub> includes the parasitic capacitances of the photodiode, pad and printed circuit board. This simplified circuit model shows how the difference between the input and feedback currents sets the integrating-node voltage.

The VCOQ provides first-order quantization-noise shaping. A digital differentiator restores the signal response after the two integrations. The complete converter achieves second-order quantization-noise shaping.

![Equivalent model of the coarse and fine feedback DACs and the signal and noise transfer functions](figures/figure-03-1.webp "[Park et al., 2026, Fig. 3](https://doi.org/10.1109/JSSC.2025.3558937)")

The upper 8 bits of the feedback DAC provide coarse adjustment over approximately 1–256 µA. The lower 9 bits control the dual-PWM fine DAC for currents below 1 µA.

With 9-bit PWM, one sample period contains 512 PWM time steps.

T<sub>s</sub> = 2⁹ T<sub>PWM</sub> = 512 T<sub>PWM</sub>

Each fine-DAC branch supplies approximately half of one coarse-DAC LSB current, I<sub>C</sub>. For a digital code D, the pulse in each branch lasts DT<sub>PWM</sub>. The total feedback charge and equivalent average current over a sample period are

Q<sub>F</sub>(D) = (I<sub>C</sub>/2) DT<sub>PWM</sub> + (I<sub>C</sub>/2) DT<sub>PWM</sub> = I<sub>C</sub> DT<sub>PWM</sub>

Ī<sub>F</sub>(D) = Q<sub>F</sub>(D) / T<sub>s</sub> = I<sub>C</sub> D / 512

The timing of the two branches thus provides 9-bit fine resolution without requiring 512 separate analog current elements.

### 1.1 PWM DAC

Conventional rising- or falling-ramp PWM uses a ramp counter and a comparator. The sampling frequency, master clock and clock jitter together set the pulse-width resolution. For a fixed DAC resolution, raising the oversampling ratio (OSR) leaves less time for each PWM cycle and requires a faster master clock. Conventional PWM also introduces appreciable harmonic distortion.

The paper compares three pulse patterns.

- Single-edge PWM produces appreciable even and odd harmonics and has the lowest linearity of the three.
- Triangular PWM suppresses harmonics, but its faster clock and up/down counter increase power, area and sensitivity to jitter.
- Dual PWM places the rising- and falling-ramp pulses at opposite ends of each sampling period. In the ideal pulse pattern, even harmonics cancel. The remaining odd harmonics decrease as the OSR increases.

![Circuits and timing for rising-ramp, falling-ramp, triangular and dual PWM](figures/figure-04-1.webp "[Park et al., 2026, Fig. 5](https://doi.org/10.1109/JSSC.2025.3558937)")

## 2. Circuit implementation

### 2.1 VCO-based quantizer

A pseudo-differential stage compares the integrating-node voltage with a reference. Cascoded tail-current sources suppress supply and common-mode noise.

![Passive integrator, VCO quantizer and digital feedback control](figures/figure-05-1.webp "[Park et al., 2026, Fig. 7](https://doi.org/10.1109/JSSC.2025.3558937)")

The digital phase decoder contains a dual-edge detector, a ripple counter and a digital differentiator. Counting both rising and falling VCO edges increases the effective conversion gain. The ripple counter accumulates transitions. The differentiator subtracts successive sampled counts to give the phase accumulated within each sample period.

The VCO has a small output swing, and kickback from a directly connected level shifter can stop the oscillator. The authors limit kickback with a cross-coupled level shifter that contains diode-connected PMOS devices. Charge-neutralization capacitance implemented with layout parasitics allows the low-swing signal to drive the digital counting logic reliably.

![Cross-coupled level shifter with charge-neutralization capacitance](figures/figure-06-1.webp "[Park et al., 2026, Fig. 8](https://doi.org/10.1109/JSSC.2025.3558937)")

### 2.2 Counter-based dual-PWM logic

A conventional dual-PWM circuit uses two high-speed comparators to compare the input code with rising and falling ramps, incurring significant dynamic power. Here a counter loads the input code at the beginning of each sample period, counts down to zero and holds its state until the next sample. This generates the rising-ramp PWM pattern. A second counter loads the one's complement of the code and uses its hold interval to generate falling-ramp PWM. These operations remove the two high-speed digital comparators.

![Counter-based dual-PWM control logic and timing](figures/figure-07-1.webp "[Park et al., 2026, Fig. 9](https://doi.org/10.1109/JSSC.2025.3558937)")

### 2.4 Saturation detection and the feedforward path

A sudden change in input current produces a large error current that rapidly charges the passive integrator. The transconductance (G<sub>m</sub>) stage and the VCOQ can then leave their linear ranges. Positive and negative threshold comparators monitor the VCOQ output. A four-tap finite-impulse-response (FIR) filter runs at one-eighth of the main sample clock to detect sustained saturation.

The detector confirms saturation when the VCOQ output stays beyond a threshold for 32 consecutive samples and the FIR output exceeds 4.

## 3. Measurement results

The prototype was fabricated in 90 nm CMOS and occupies 0.067 mm² of core area. The analog and digital supplies are 1.2 V and 0.7 V, respectively. In the measurement setup an external 37.5 MHz crystal oscillator clocks the PWM logic, and the sampling frequency is 73.2 kHz.

With coarse-DAC range extension disabled, the converter resolves 15.6 pA at a maximum AC input of approximately 1 µA. Its dynamic range is 95.92 dB and its peak signal-to-noise-and-distortion ratio (SNDR) is 87.66 dB. The lower even harmonics measured with dual PWM agree with the frequency-domain analysis.

![AC input spectra and SNDR for single and dual PWM, and DC-input noise and extended dynamic range](figures/figure-08-1.webp "[Park et al., 2026, Fig. 13](https://doi.org/10.1109/JSSC.2025.3558937)")

In the PPG experiment, the authors used an ADPD221x photodiode. The recorded waveform resolves the systolic and diastolic peaks on a DC baseline of approximately 108 µA, showing that the circuit can recover a small physiological signal in a large background photocurrent.

![Measured PPG waveform with its DC background and pulsatile component](figures/figure-09-1.webp "[Park et al., 2026, Fig. 16](https://doi.org/10.1109/JSSC.2025.3558937)")

## 4. Main contributions

1. A passive integrator and a VCOQ form a second-order noise-shaping current readout, reducing core power and area without a high-performance operational amplifier.
2. A two-stage buffered R-DAC combines 15.6 pA current resolution and a maximum input of 256 µA in a 0.067 mm² core.
3. Dual PWM implements the fine DAC's lower 9 bits. A Fourier-series analysis explains the cancellation of even harmonics.
4. Preloading the counters with a code and its one's complement eliminates two high-speed comparators. The high-speed PWM digital logic consumes approximately 2 µW.
5. Digital loop-gain calibration compensates for bandwidth loss caused by input parasitic capacitance. A saturation-detection feedforward path shortens recovery after a large input step.

## 6. Conclusions

The design moves part of the area and power burden of analog current readout into the digital domain. The passive integrator accumulates photocurrent at low power, the VCOQ converts the result in the time domain, and the coarse DAC handles the baseline. In the fine DAC, precise pulse timing provides additional bits of resolution. The digital IIR filter, gain calibration and saturation feedforward path maintain the loop response. For me, the paper's value lies both in the dual-PWM technique and in seeing how passive integration, time-domain quantization and coarse/fine digital feedback work together in a measured photocurrent readout.
