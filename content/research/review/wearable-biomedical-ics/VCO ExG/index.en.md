---
type: lab-reading-note
original_note_language: zh
short_title: "VCO-based ExG front end"
reviewer: "Xinao Ji"
title: "Paper Review: A 174.7-dB FoM, 2nd-Order VCO-Based ExG-to-Digital Front-End Using a Multi-Phase Gated-Inverted-Ring Oscillator Quantizer"
date: 2026-10-08

authors:
  - xinao

summary: "A 65 nm CMOS second-order VCO-based biopotential front-end that combines a multiphase GIRO quantizer, a wide input range, and input-impedance boosting for high-linearity, low-power direct digitization."

tags:
  - Wearable Biomedical ICs Review
  - Wearable Biomedical ICs
  - Biopotential Recording
  - ExG
  - VCO-Based ADC
  - GIRO Quantizer
---

## Why I chose this paper

In wearable biopotential (ExG) recording, a weak signal can arrive at the electrodes together with a much larger motion artifact or mains interference. The front end has to stay within range and keep harmonic and intermodulation products from obscuring the signal. I chose this paper to understand how time-domain processing can provide a wide input range and high linearity while keeping noise and power low. Its second-order VCO-based direct-digitization architecture achieves 92.3 dB SNDR and 110.3 dB SFDR with a 400 mVpp input range and a 1 kHz bandwidth. It is a useful case study in recording through motion artifacts.

## Performance summary

| Parameter | Result and conditions |
| --- | --- |
| Process | TSMC 65 nm low-power CMOS |
| ADC architecture | Single-loop, second-order VCO-based direct-digitization front end |
| Quantizer | Multiphase array of GIRO time-to-digital converters (TDCs) with digital summation |
| Input coupling | AC-coupled with chopping |
| Active area | 0.075 mm² |
| Supply voltages | 1.2 V for the first integrator, input-impedance booster and capacitive DAC (CDAC). 0.8 V for the TDC and digital blocks. |
| Sampling frequency | 200 kHz |
| Signal bandwidth | 1 kHz |
| Input range | 400 mVpp |
| Power | 4.25–5.8 µW, depending on input amplitude |
| Peak signal-to-noise-and-distortion ratio (SNDR) | 92.3 dB |
| Dynamic range (DR) | 92.3 dB |
| Spurious-free dynamic range (SFDR) | 110.3 dB with a 400 mVpp, 86.6 Hz sine-wave input |
| SFDR across chips | 107.9 dB on average across five chips, with a minimum of approximately 104 dB |
| Variation in in-band SNDR | Less than 0.7 dB from 1 Hz to 1 kHz |
| Integrated input-referred noise | 3.5 µVrms from 1 Hz to 1 kHz |
| Input-referred noise density | 110 nV/√Hz |
| Input impedance | 60 MΩ at DC and 50 MΩ at the band edge (Table I of the paper), approximately a 12-fold boost |
| Common-mode rejection ratio (CMRR) | Table I reports 100.2 dB. A 200 mVpp common-mode input gives more than 95 dB across the band, falling to approximately 82 dB at 400 mVpp. |
| Two-tone intermodulation distortion (IMD) | −99.8 dBc with two 200 mVpp tones |
| Schreier figure of merit | 174.7 dB |
| Large-transient test | A 150 µVpp sine wave superimposed on a 300 mVpp square wave shows how the small signal recovers after a transient |
| Biopotential recordings | ECG, EOG and EMG, including an ECG recording in the presence of motion artifacts |

## 1. Introduction

![ExG acquisition and direct digitization in the presence of motion artifacts](figures/figure-02-1.webp "[Pochet et al., 2021, Fig. 1](https://doi.org/10.1109/TBCAS.2021.3133531)")

Wearable recordings of electrical activity in the heart, brain or muscles require low noise, high input impedance and low power. A dynamic range exceeding 90 dB helps accommodate electrode offsets, mains interference and large motion artifacts. The programmable-gain amplifier in a conventional PGA–ADC chain can saturate. A conventional continuous-time delta-sigma (ΔΣ) ADC presents its own challenges, including low supply voltages and element mismatch. The authors use a second-order VCO-based direct-digitization front end. A multiphase noise-shaping quantizer supports high linearity across a wide input range, and some of the circuit's power scales with signal amplitude.

## 2. Earlier VCO-based ADCs

Voltage-to-frequency conversion in a VCO is intrinsically nonlinear. Without correction, open-loop linearity is typically below 50 dB.

![Comparison of four earlier VCO-based sensor front-end architectures](figures/figure-03-1.webp "[Pochet et al., 2021, Fig. 2](https://doi.org/10.1109/TBCAS.2021.3133531)")

- In (a), the corrected open-loop converter reaches approximately 80 dB SFDR.
- In (b), the closed-loop design reaches 90 dB SFDR but accepts only 100 mVpp at the input.
- In (c), DC coupling provides high input impedance. The circuit is sensitive to the input common-mode voltage and requires a complex analog first stage.
- In (d), the predictor provides second-order shaping of the input. The large input capacitance lowers input impedance.

## 3. Architecture

### 3.1 Basic operation

![Signal chain, pulse-width waveforms and model of the second-order single-loop ADC](figures/figure-04-1.webp "[Pochet et al., 2021, Fig. 3](https://doi.org/10.1109/TBCAS.2021.3133531)")

- The overall architecture is a single-loop, second-order VCO-based ADC.
- The design targets high DR and SNDR at low power.
- The second stage uses a multiphase, multi-quantizer noise-shaping TDC.
- An auxiliary input-impedance booster raises the impedance seen by the electrodes.

**Signal path**

Input → G<sub>m</sub> transconductor → differential current-controlled oscillator (CCO) → phase detector (PD) → dual-mode ring oscillator (DMRO) TDC → multibit feedback DAC

**What each block does**

- The G<sub>m</sub>–CCO is the first phase-domain integrator. It accumulates the error between the input voltage and the DAC feedback.
- The PD compares the phases of the differential CCO outputs and encodes the result as a pulse width.
- The DMRO-TDC quantizes the pulse width and adds another order of noise shaping, bringing the system to second order.
- The multibit DAC feeds the digital output back to the input, reducing the swing at the G<sub>m</sub> cell.

**Benefits of time encoding**

1. Pulse width carries the information, allowing a lower supply voltage after the first stage.
2. A two-level signal drives the second stage, allowing it to remain highly linear.
3. Multibit feedback limits the swing at the first-stage input, maintaining overall linearity despite the nonlinear G<sub>m</sub>–CCO.

### 3.2 Loop dynamics

The loop contains two continuous-time integrators and one discrete-time differentiator. Converting them to a common discrete-time model gives the signal transfer function (STF) and the noise transfer function (NTF). The authors report second-order noise shaping. For stability, the differentiator cancels the effect of one integration, so the loop behaves much like a first-order ΔΣ modulator. This allows substantial variation in the loop coefficients and up to one clock period of excess loop delay.

The transfer functions are given in Eqs. (1) and (2) of the paper.

STF(z) = 2FT<sub>s</sub>² / [2 + (FG<sub>DAC</sub>T<sub>s</sub>² − 2)z⁻¹ + FG<sub>DAC</sub>z⁻²]

NTF(z) = 2(1 − z⁻²) / [2 + (FG<sub>DAC</sub>T<sub>s</sub>² − 2)z⁻¹ + FG<sub>DAC</sub>z⁻²]

### 3.3 Implementation

#### Design challenges

1. **Path mismatch.** Pseudo-differential encoding at the PD output makes the circuit sensitive to mismatch between its positive and negative paths. Harmonic distortion typically limited SFDR in earlier designs to below 80 dB.
2. **Second-stage power.** A switched-ring oscillator (SRO) TDC offers good linearity, but the second integrator can consume as much power as the first, or more. This reduces overall energy efficiency.
3. **PWM spurs.** The time-encoded signal contains strong tones near the CCO frequency, f<sub>CCO</sub>. Keeping them from folding into the signal band can require f<sub>CCO</sub> > f<sub>s</sub>, which increases power.

#### Design choices

1. A gated-inverted-ring oscillator (GIRO) TDC improves path matching and power efficiency, increasing SFDR.
2. A multiphase, multi-quantizer architecture reduces the required first-stage CCO frequency and power while preserving linearity.
3. A counter-based quantizer replaces phase quantization with sense-amplifier flip-flops. Its power scales with input amplitude, saving energy when motion artifacts are absent.

### 3.4 Mismatch-resilient GIRO-based quantizer

#### 1. TDC model and input range

- A continuous-time integrator followed by a digital differentiator models the TDC.
- The encoded pulse width must be proportional to input amplitude.
- The PD range before saturation sets the ADC input range. Exceeding that range can destabilize the loop.
- A phase-frequency detector (PFD) has approximately twice the unsaturated input range of an XOR-based PD.

#### 2. Mismatch in a two-path TDC

![Effect of mismatch between the two TDC paths on spur levels](figures/figure-06-1.webp "[Pochet et al., 2021, Fig. 4](https://doi.org/10.1109/TBCAS.2021.3133531)")

A PFD-based TDC uses separate positive and negative paths according to the polarity of the input. This pseudo-differential arrangement has several limitations.

- Mismatch between the two paths degrades SFDR even at high loop gain.
- SFDR above 100 dB requires path mismatch below about 0.5%.
- At 5% mismatch, SFDR falls to approximately 80 dB, mainly because of even harmonics.
- Earlier dual-path DMRO TDCs showed a substantial gap between simulation and measurement.
    - Simulated linearity could exceed 100 dB.
    - Measured SFDR was often below 80 dB.

#### 3. Gated and switched ring oscillators

Two common noise-shaping TDCs use current-starved ring oscillators.

**Gated-ring oscillator (GRO)**

![Gated-ring oscillator TDC and phase-detection schemes](figures/figure-07-1.webp "[Straayer and Perrott, 2009, Figs. 4–6](https://doi.org/10.1109/JSSC.2009.2014709)")

- The GRO consumes less power.
- Its switching behavior improves noise performance.

**Switched-ring oscillator (SRO)**

![Switched-ring oscillator TDC architecture and loop](figures/figure-08-1.webp "[Elshazly et al., 2014, Figs. 4 and 5](https://doi.org/10.1109/JSSC.2014.2305651)")

![Switched-ring oscillator structure and phase evolution](figures/figure-09-1.webp "[Elshazly et al., 2014, Fig. 6](https://doi.org/10.1109/JSSC.2014.2305651)")

- This arrangement can reduce timing skew.
- It provides better linearity.

Three quantities account for much of the frequency mismatch in current-starved ring oscillators.

1. Total node capacitance C<sub>tot</sub> varies with device dimensions and oxide capacitance.
2. Voltage swing V<sub>sw</sub> varies with threshold voltage.
3. The bias current I<sub>B</sub> varies between paths.

#### 4. GIRO design

![Sign detection, timing and frequency-mismatch distribution for the bidirectional ring oscillator](figures/figure-10-1.webp "[Pochet et al., 2021, Fig. 5](https://doi.org/10.1109/TBCAS.2021.3133531)")

The GIRO combines two elements.

- A TDC whose ring can oscillate in either direction.
- A sign-detection circuit.

Like the corresponding logic in a digital PLL, it recovers both magnitude and sign.

- An XOR gate extracts pulse width, giving the magnitude of the input.
- The XOR output also clocks a D flip-flop (DFF).
- The DFF samples the DWN path to determine the sign.
- The sign bit updates at the beginning of each XOR pulse and remains stable for its duration.

The two original TDC paths can therefore be combined.

> A single analog path processes both polarities. The sign is applied in the digital domain.

#### 5. Why the GIRO improves matching

The ring can reverse its direction of propagation.

- The SIGN bit selects clockwise or counterclockwise oscillation.
- Positive and negative inputs use the same node capacitances and bias current.
- Sharing these elements removes a major source of mismatch between the paths.
- The circuit retains its noise-shaping capability.
- Charge is held only briefly between successive pulses, reducing leakage error.

#### 6. Quantitative comparison

Monte Carlo simulations with 100 runs gave the following results.

| Metric | GRO | GIRO |
| --- | --- | --- |
| Mean mismatch | Approximately zero | Approximately zero |
| Mismatch spread | Approximately 4% | Approximately 0.6% |
| Matching improvement | Baseline | Approximately 6.5-fold |
| SFDR | Approximately 82 dB | Approximately 100 dB achievable |

By Pelgrom's scaling law, a conventional dual-path DMRO would need roughly 36 times the device area to achieve comparable matching. Its quantizer power would increase substantially.

### 3.5 Multi-quantizer TDC

#### 1. Folding of high-frequency PWM tones

After the PFD, the output of the first integrator is a PWM signal at f<sub>CCO</sub>. It contains

- the integrated input information at low frequencies, and
- PWM tones near f<sub>CCO</sub> and its harmonics.

The second integrator attenuates some of these high-frequency components. Sampling can still fold the residual tones into the ADC passband and reduce the signal-to-quantization-noise ratio (SQNR).

One way to avoid this is to operate with

f<sub>CCO</sub> > f<sub>s</sub>

at the cost of higher power.

#### 2. CCO frequency and integrator power

The integrator gain is

K<sub>int</sub> = G<sub>m</sub> K<sub>CCO</sub> ∝ (G<sub>m</sub> / I<sub>B</sub>) f<sub>CCO</sub>

where

- G<sub>m</sub> is the transconductance of the input stage,
- I<sub>B</sub> is the CCO bias current, and
- f<sub>CCO</sub> is the CCO oscillation frequency.

For a fixed K<sub>int</sub>,

- increasing f<sub>CCO</sub> reduces the power efficiency of the G<sub>m</sub> cell,
- the noise specification sets a lower bound on G<sub>m</sub>, and
- a lower physical f<sub>CCO</sub> is therefore desirable for low integrator power.

The trade-off is clear.

> Raising the oscillation frequency reduces the risk of tone folding. Lowering it saves power but makes in-band folding more likely.

#### 3. Limitations of earlier multiphase methods

Earlier designs tapped several phases of the oscillator and combined them in the current domain to raise the effective f<sub>CCO</sub>.

The oscillator itself can then run more slowly, but analog summation has drawbacks.

- The circuit must combine the phase signals in the analog domain.
- Summing currents changes the inherently two-level input of the TDC quantizer.
- The quantizer loses its intrinsic linearity.

#### 4. Parallel noise-shaping TDCs

The authors use several noise-shaping GIRO TDCs in parallel.

![Digital addition of the multiphase quantizer outputs and cancellation of folded tones](figures/figure-13-1.webp "[Pochet et al., 2021, Fig. 6](https://doi.org/10.1109/TBCAS.2021.3133531)")

1. Tap multiple phases of the ring oscillator.
2. Detect a separate SIGN bit for each phase.
3. Route each XOR output to an independent GIRO-TDC.
4. Quantize each channel separately.
5. Sum the results digitally.

The location of the summing operation matters.

> Each channel processes a two-level signal throughout quantization. Digital summation preserves the intrinsic linearity of the individual channels.

The example in Fig. 6 uses N = 3 channels with phase spacing

Δφ = 120°

#### 5. How the digital sum cancels tones

Each TDC output contains two components.

- The desired input component, scaled by 1/N.
- An interfering tone produced by PWM encoding and folded into the signal band.

Their relationship across channels determines the result of summation.

| Component | Relationship across channels | Digital sum |
| --- | --- | --- |
| Desired signal | Same frequency and phase | Adds coherently |
| Folded PWM tones | Same alias frequency, different phases | The phase-shifted components cancel |

After summation,

- the full input signal is recovered,
- folded tones in the signal band are strongly suppressed, and
- SQNR increases.

Channel imperfections can leave small residual tones.

## 4. Circuit implementation

### 4.1 System architecture

![Complete circuit with input-impedance boosting and multiphase GIRO quantization](figures/figure-14-1.webp "[Pochet et al., 2021, Fig. 8](https://doi.org/10.1109/TBCAS.2021.3133531)")

- The ADC samples at 200 kHz. An OSR of 100 gives 1 kHz of signal bandwidth.
- A 7-bit DAC targets more than 110 dB SQNR. The system can accommodate approximately 2% of a clock period in digital logic and dynamic element matching (DEM) delay.
- The first integrator is chopped at f<sub>s</sub>/2 = 100 kHz to reduce flicker noise and avoid folding quantization noise into the passband.
- The input capacitor is 900 fF. The total CDAC capacitance is 300 fF, capacitor matching is better than 0.2%, and the input swing at the transconductor is below 15 mV<sub>pp</sub>.
- Chopping reduces the input impedance to approximately 5 MΩ, too low for small, high-impedance electrodes.
- An auxiliary amplifier precharges the input capacitance to raise the input impedance. The chopping and low-duty-cycle requirements still limit the maximum impedance to tens of megohms.

### 4.2 Gm–CCO integrator

![Chopped transconductance integrator and common-mode switching transients](figures/figure-15-1.webp "[Pochet et al., 2021, Fig. 9](https://doi.org/10.1109/TBCAS.2021.3133531)")

- The first integrator contains a chopped G<sub>m</sub> cell and two 30-stage ring oscillators.
- Chopping suppresses 1/f noise, leaving thermal noise as the main limitation.
- A differential pair in the G<sub>m</sub> cell directly controls the CCO current, reducing power and improving linearity.
- An adjustable 12 kΩ source-degeneration resistor (±10%) tunes the loop parameters while keeping f<sub>CCO</sub> constant.
- Thick-oxide NMOS input devices reduce gate leakage and help prevent common-mode drift.
- The deadband switches at the input to the G<sub>m</sub> stage open for 300 ns during chopping, converting differential switching glitches to common-mode signals.
- The ring-oscillator cells use cross-coupled PMOS devices to improve noise performance.
- Tapping every sixth CCO node produces five outputs spaced 72° apart, allowing f<sub>CCO</sub> to fall to 120 kHz.

### 4.3 GIRO quantizer

![GIRO sign detector, delay chain and common-centroid layout](figures/figure-16-1.webp "[Pochet et al., 2021, Fig. 10](https://doi.org/10.1109/TBCAS.2021.3133531)")

- Each TDC channel contains a PFD, a sign detector and a GIRO.
- The PFD's UP and DOWN signals drive an XOR gate and a DFF to recover pulse width and polarity.
- The XOR propagation delay must give the DFF time to settle. The sign can be misidentified only when the UP and DOWN pulses are extremely close, when the corresponding timing error is negligible.
- A cross-coupled delay chain between the XOR and GIRO introduces approximately 2 ns of delay, giving the counter time to settle after a change of polarity.
- Thick-oxide single-ended inverters in the GIRO reduce leakage. A common-centroid layout improves matching between the two propagation directions.
- Minimum-size switches reduce charge injection and leakage.
- The five channels share their bias-generation circuitry. Metal–insulator–metal (MIM) capacitors reduce timing skew through rapid charge sharing.
- At a bias current of 200 nA, switch leakage would introduce nonlinearity. The design uses a low-leakage switch to limit this effect.
- A common buffer shared by the five channels draws approximately 100 nA.

### 4.4 Digital blocks

- Each GIRO drives a counter. The sign bit selects the rising or falling edges to count.
- The counter is asynchronous to the sampling clock. Several bits of an ordinary binary counter may change at the sampling instant, producing a large error.
- A Gray-code counter changes one bit per count. Its output is converted to binary before the channel outputs are combined.
- The multibit feedback DAC needs mismatch shaping. The authors use segmented tree-structured DEM in place of data-weighted averaging (DWA).
    - DWA needs 2⁷ = 128 connections, complicating layout.
    - Segmented DEM needs only 2⁴ = 16 connections, simplifying placement and routing.
    - The trade-off is a higher noise floor, with no pronounced tones.
- Simulations give an SQNR above 100 dB even with 1% DAC mismatch.
- All digital logic was written in Verilog and synthesized using a standard digital design flow.

## 5. Measurement results

![Die micrograph and locations of the main circuit blocks](figures/figure-17-1.webp "[Pochet et al., 2021, Fig. 11](https://doi.org/10.1109/TBCAS.2021.3133531)")

![Measured ADC output spectrum](figures/figure-17-2.webp "[Pochet et al., 2021, Fig. 12](https://doi.org/10.1109/TBCAS.2021.3133531)")

![SFDR averages 107.9 dB across five chips, and measured SNDR varies by less than 0.7 dB across the passband](figures/figure-18-1.webp "[Pochet et al., 2021, Figs. 13 and 14](https://doi.org/10.1109/TBCAS.2021.3133531)")

## Additional sources for the oscillator comparison

- M. Z. Straayer and M. H. Perrott, “A Multi-Path Gated Ring Oscillator TDC With First-Order Noise Shaping,” *IEEE Journal of Solid-State Circuits*, vol. 44, no. 4, pp. 1089–1098, April 2009. The GRO illustration uses Figs. 4–6. [DOI 10.1109/JSSC.2009.2014709](https://doi.org/10.1109/JSSC.2009.2014709)
- A. Elshazly, S. Rao, B. Young and P. K. Hanumolu, “A Noise-Shaping Time-to-Digital Converter Using Switched-Ring Oscillators—Analysis, Design, and Measurement Techniques,” *IEEE Journal of Solid-State Circuits*, vol. 49, no. 5, pp. 1184–1197, May 2014. The SRO illustrations use Figs. 4–6. [DOI 10.1109/JSSC.2014.2305651](https://doi.org/10.1109/JSSC.2014.2305651)
