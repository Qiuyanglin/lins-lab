---
type: lab-reading-note
original_note_language: zh
short_title: "ECoG recording and artifact recovery"
reviewer: "Yiru Wang"
title: "Paper Review: A 2.5–20 kS/s In-Pixel Direct Digitization ECoG Front End With Submillisecond Stimulation Artifact Recovery"
date: 2026-08-31

authors:
  - yiru

summary: "An eight-channel ECoG recording front end fabricated in 180 nm CMOS, featuring in-pixel direct digitization and submillisecond stimulation artifact recovery."

tags:
  - Neural Interface Review
  - Neural Interface
  - Neural Recording
  - ECoG
  - Direct Digitization
  - Stimulation Artifact Recovery
---

## Why I chose this paper

1. **Recovery after an artifact.** I was interested in how a direct-digitization front end (DDFE) behaves when a stimulation pulse drives it beyond its input range. This design allows the converter to saturate briefly and then recover quickly. Other approaches emphasize higher dynamic range, common-mode interference tolerance or artifact cancellation.
2. **Electrode placement and bandwidth.** Microelectrocorticography (μECoG) uses electrodes on the pial surface of the cortex to measure local electrical activity. The acquisition bandwidth extends from local field potentials (LFPs) to the action-potential (AP) band. The design principles apply to other neural acquisition methods, but the authors focus on ECoG.
3. **Scaling to larger arrays.** The fabricated chip has eight channels. I wanted to understand the design choices that could support the authors' longer-term goal of 1,024 pixels on one chip.

## Background

### Limits of existing direct-digitization front ends

Many direct-digitization designs address stimulation artifacts by increasing dynamic range or common-mode tolerance. An artifact that exceeds even the extended input range can still destabilize the loop and leave the front end slow to recover. In a continuous-time delta–sigma (CT-ΔΣ) ADC with a voltage- or current-controlled oscillator (VCO or CCO) as a time-domain quantizer, an overrange input can cause the phase count to wrap around.

### Fast recovery

The paper addresses the interval after the largest allowable input has been exceeded. A sufficiently large artifact still produces brief saturation, but the phase quantizer detects overrange and prevents phase wrapping. When the stimulation pulse ends, the front end resumes recording in less than 1 ms, allowing the neural response immediately after stimulation to be observed.

## System architecture

![Recording pixel signal chain, pseudo-virtual-ground feedforward path and four operating modes](figures/ecog-readout.webp "[Jain et al., 2025, Fig. 3, system block diagram](https://doi.org/10.1109/JSSC.2024.3508544)")

### ADC

1. The pseudo-virtual-ground feedforward (PVG FF) path carries the error voltage at the PVG node. Its small signal swing helps maintain linearity and allows the designers to remove internal feedback DACs.
2. The first stage is a Gₘ-C integrator. Chopping suppresses its flicker noise.
3. The second stage is a time-domain integrator built around a CCO. A six-bit counter, a differencer and overrange logic quantize its output while preventing phase wraparound. The feedback capacitor DAC uses dynamic element matching (DEM).
4. Deadband switches suppress differential chopping artifacts at the high-impedance PVG node. Placing the switches at the feedforward input and the Gₘ-C output reduces the load that the switching network presents to the signal input.
5. An auxiliary circuit boosts input impedance.

### Artifact rejection

In a conventional CCO phase quantizer, subtraction of two *n*-bit counts operates modulo 2ⁿ. A large artifact can make the computed phase difference wrap around. In the proposed quantizer, two additional bits serve different purposes. The first extends the range before the modulator overloads. The second prevents phase wrapping at the differencer.

![Phase wrapping in the conventional quantizer and recovery after an artifact with the modified quantizer](figures/phase-wrap.webp "[Jain et al., 2025, Fig. 4(c)](https://doi.org/10.1109/JSSC.2024.3508544)")

### Scaling to more channels

Two system choices support a larger array. Each pixel adjusts its power to the recording bandwidth and reduces the volume of data it sends off chip.

The four modes span bandwidths of 1.25–10 kHz. Switching the transconductance of the first integrator and the CCO frequency of the second together lets power scale approximately in proportion to sampling rate. Lower-bandwidth recordings therefore use less power.

Each pixel contains its own decimation filter, which lowers the required data-link rate and transmission power. Local timing generation also reduces the routing complexity and skew of high-frequency clocks distributed across the chip.

| Mode | Modulator clock fₛ | Bandwidth | Gₘ₁ | Oscillator gain K<sub>CCO</sub> |
| --- | --- | --- | --- | --- |
| 0 | 160 kHz | 1.25 kHz | 11.87 μS | 3.37 MHz/μA |
| 1 | 320 kHz | 2.5 kHz | 23.75 μS | 6.75 MHz/μA |
| 2 | 640 kHz | 5 kHz | 47.5 μS | 13.5 MHz/μA |
| 3 | 1.28 MHz | 10 kHz | 95 μS | 27 MHz/μA |

All four modes use Gₘ₂ = 0.64 μS and Gₘ₃ = 9.5 μS. The integrating capacitance is 9 pF, the DAC unit capacitance is 3.2 fF and the input capacitance is 660 fF.

![Clock frequencies, bandwidths, transconductances, oscillator gains and capacitances in the four recording modes](figures/bandwidth-modes.webp "[Jain et al., 2025, Fig. 3, operating modes and coefficient table](https://doi.org/10.1109/JSSC.2024.3508544)")

## Circuit implementation

### Gₘ-C integrator

#### Scaling power in the transconductance array

Four transconductance branches operate in parallel with relative strengths of 1:1:2:4. Switching off a branch at its cascode bias node allows total transconductance to track the sampling rate. The branch inputs remain connected, keeping input capacitance nearly constant and preserving the signal-to-noise ratio across modes.

#### Transconductor core

A dual-tail, complementary input stage uses both PMOS and NMOS devices. Biasing the input devices deep in subthreshold doubles noise efficiency in the authors' analysis. Medium-threshold devices help the stage operate from a 0.9 V supply.

#### Compact integrating capacitors

High-density n-type MOS varactors provide the integrating capacitance in about one quarter of the area of conventional metal capacitors. The differential circuit allows an antiparallel connection that cancels even-order nonlinearity.

![Complementary input stage, cascode mode switches, varactors and common-mode feedback in the integrator](figures/integrator.webp "[Jain et al., 2025, Fig. 7](https://doi.org/10.1109/JSSC.2024.3508544)")

### Current-controlled oscillator

The CCO uses pseudo-differential, NMOS cross-coupled inverter stages for noise efficiency.

Switches change the number of active stages in the ring to scale its oscillation frequency while keeping the bias current constant.

![Current-controlled oscillator with a switchable number of ring stages](figures/cco.webp "[Jain et al., 2025, Fig. 8](https://doi.org/10.1109/JSSC.2024.3508544)")

### Digital backend

The quantizer implements its Gray-code counter directly with D flip-flops. This limits errors when sampling asynchronous oscillator edges and reduces power.

Small custom metal–oxide–metal (MOM) unit capacitors form the four-bit DAC. Dynamic element matching scrambles the selection of the capacitor elements.

A third-order cascaded integrator–comb (CIC) decimation filter in each pixel reduces the ADC data rate by a factor of 64 before transmission. This addresses the power cost of moving high-rate data out of a large array.

## Conclusions

The authors fabricated and tested a 4 × 2 array of direct-digitization ECoG recording pixels in 180 nm CMOS. A pixel occupies 0.09 mm² and consumes 14 μW in the highest-bandwidth mode. The overrange-detecting phase quantizer keeps the loop from becoming unstable when a large artifact exceeds the input range. Measured recovery took 0.05–0.4 ms across output sampling rates of 2.5–20 kS/s. In vivo rat experiments demonstrated recording during a train of stimulation pulses and resolved neural activity between pulses.
