---
type: lab-reading-note
original_note_language: zh
short_title: "High-density monolithic neural probe"
reviewer: "Yiru Wang"
title: "Review: A Highly-Integrated 1536-Channel Quad-Shank Monolithic Neural Probe in 55nm CMOS for Full-Band Raw-Signal Recording"
date: 2026-08-24

authors:
  - yiru


summary: "Review of a 1536-channel monolithic CMOS neural probe for high-density full-band neural recording."

tags:
  - Neural Interface Review
  - Neural Interface
  - Neural Recording
  - Neural Probe
  - CMOS
---

## Why I chose this paper

I chose this paper because it asks what happens when thousands of recording electrodes have to work together on a single neural probe. The chip can read 1,536 channels simultaneously from 5,120 electrode sites. At that scale, electrode pitch, channel area and routing all constrain the design, even if an individual analog front end (AFE) is small and draws little power.

The probe also follows the Neuropixels line of development. The chip described here is an experimental prototype, but neuroscientists already use Neuropixels probes. That gives the design constraints a practical setting.

I was especially interested in the choice of readout architecture. Direct-digitization front ends (DDFEs) have attracted considerable interest, yet the authors achieved a high channel density with an instrumentation amplifier (IA), a buffer, a multiplexer (MUX) and a successive-approximation-register (SAR) ADC. I wanted to understand why that signal chain still makes sense for large recording arrays.

![Connections between electrode sites on four probe shanks and the readout channels of the earlier probe](figures/pixel-channel-map.webp "[Shiwei Wang et al., 2019, Fig. 3](https://doi.org/10.1109/TBCAS.2019.2942450)")

## Background

Increasing the number of electrodes and readout channels on a CMOS probe makes it possible to sample neural activity at finer spatial intervals. Shrinking a single AFE alone does not establish how densely a complete system can record. Direct digitization can save area per channel, but electrode pitch, shank width and channel count still set limits. Suppressing noise by oversampling also places considerable demands on the ADC, especially at the bandwidth needed to record action potentials (APs). Noise aliasing in a time-multiplexed ADC and current injected into or drawn from brain tissue are further design concerns.

The authors developed a monolithic, four-shank CMOS probe for full-band recording. An IA amplifies the electrode signal before it reaches the shared SAR ADCs.

What interests me here is how area, power, noise and data transmission scale together when more than a thousand channels operate simultaneously. That question explains many of the circuit choices below.

![Power efficiency and noise density for direct digitization and amplifier-plus-ADC recording architectures](figures/recording-architectures.webp "[Shiwei Wang et al., 2019, Fig. 1](https://doi.org/10.1109/TBCAS.2019.2942450)")

## System architecture

Each of the four shanks carries 1,280 selectable titanium nitride (TiN) recording electrodes and one reference electrode. Across the probe, 1,536 of the 5,120 recording sites can be read simultaneously. The 2019 predecessor had 384 readout channels. The 2024 design fits four times as many into approximately the same area.

An AC-coupled IA amplifies each selected electrode signal. Its output passes through a buffer and a multiplexer to a shared 12-bit SAR ADC. The digital backend then processes the samples for transmission.

The 2024 chip retains the earlier signal-chain arrangement while reducing channel area. The buffers use dynamic biasing timed to the multiplexing cycle. A 12-bit SAR ADC replaces the SAR-assisted pipeline converter of the earlier design. With the number of ADCs rising from 24 to 96, four shared reference buffers now supply all 96 converters.

The chip also integrates three capacitorless low-dropout regulators, on-chip reference generation, digital control logic, a phase-locked loop, a serializer and a low-voltage differential signaling (LVDS) interface. The digitized signals leave the probe as a serial data stream.

![Monolithic probe architecture showing the pixels, recording channels, ADCs, power supplies and digital backend](figures/probe-asics.webp "[Xiaolin Yang et al., 2024, Fig. 1](https://doi.org/10.1109/VLSITechnologyandCir46783.2024.10631430)")

## Circuit implementation

### Pixel circuits

#### Four shanks with contiguous electrode sites

The authors chose four shanks with contiguous electrode sites to meet the spatial sampling requirements of neuroscience experiments.

#### Removing the in-pixel amplifier or buffer

On a passive probe, a high electrode impedance and parasitic capacitance between parallel signal lines can cause substantial crosstalk. A buffer at each electrode can mitigate the coupling, but it also increases the electrode pitch.

To pack the sites closer together, the designers removed the pixel buffers and used lower-impedance electrodes to limit crosstalk. This also removes a source of noise. Measurements showed no substantial deterioration in crosstalk relative to the buffered design.

#### Selecting a signal

Because there are more electrodes than recording channels, each pixel needs a way to select its connection.

An analog switch makes the connection, and a shift register stores the switch settings. The 2019 design used a single bit to select an electrode. The 2024 design uses three bits. A pixel can be connected to the recording line for readout, to the `Cal_Sig` line to check its operation, or to ground to disable it and keep it from introducing noise.

![Pixel switches and the three-bit shift register that stores their settings](figures/pixel-switch.webp "[Xiaolin Yang et al., 2024, detail from Fig. 1](https://doi.org/10.1109/VLSITechnologyandCir46783.2024.10631430)")

### Instrumentation amplifier

The 2024 paper refers readers to the team's earlier probe for the detailed IA implementation. I used that paper to trace how the amplifier meets the area and power constraints. Shiwei Wang et al., *IEEE Transactions on Biomedical Circuits and Systems*, 13(6), 1625–1634 (2019). [A Compact Quad-Shank CMOS Neural Probe With 5,120 Addressable Recording Sites and 384 Fully Differential Parallel Channels](https://doi.org/10.1109/TBCAS.2019.2942450)

#### Electrode DC offset

The amplifier has a capacitively coupled input.

An active integrating DC servo loop would consume too much power and area for this design. In the low-frequency feedback path, a pseudoresistor and capacitor provide low-pass filtering. A dummy device in a deep n-well compensates substrate leakage, minimizing the DC current through the pseudoresistor.

The feedback capacitor could otherwise take up considerable silicon area. Building it as a metal–insulator–metal (MIM) capacitor above the circuitry avoids an additional footprint.

#### Input impedance

A capacitive positive-feedback loop raises the input impedance. A related implementation appears in the amplifier described by Qinwen Fan et al., *IEEE Journal of Solid-State Circuits*, 46(7), 1534–1543 (2011). [A 1.8 μW 60 nV/√Hz Capacitively-Coupled Chopper Instrumentation Amplifier in 65 nm CMOS for Wireless Sensor Nodes](https://doi.org/10.1109/JSSC.2011.2143610)

#### Where to place the choppers

Placing a chopper directly at the electrode input could inject charge into tissue. The usual precharge buffer would take too much area here.

The designers placed the choppers around the active load, one of the main sources of flicker noise. This leaves the forward signal path of the operational transconductance amplifier (OTA) intact and preserves its gain and bandwidth. The chopping frequency can then be raised enough to move the ripple into the stopband of the anti-aliasing filter, dispensing with a dedicated ripple-reduction loop.

![Two chopper placements and the change in midband gain with chopping frequency](figures/chopping-topologies.webp "[Shiwei Wang et al., 2019, Fig. 5](https://doi.org/10.1109/TBCAS.2019.2942450)")

#### Common-mode feedback

A switched-capacitor circuit provides the main common-mode feedback.

Transistors M11 and M12 form a simple auxiliary continuous-time common-mode feedback path to address loading effects.

![Instrumentation amplifier, common-mode feedback circuits and transistor dimensions](figures/instrumentation-amplifier.webp "[Shiwei Wang et al., 2019, Fig. 4](https://doi.org/10.1109/TBCAS.2019.2942450)")

#### How I interpret the transistor sizes

| Devices | W/L (μm/μm) | Design rationale |
| --- | --- | --- |
| Differential input pair M1–M2 | 512/0.3 | A large width-to-length ratio increases input transconductance and lowers input-referred thermal noise. |
| Bias current sources M0 and M9–M10 | M0: 64/4. M9–M10: 1/4. | The long channels reduce channel-length modulation and raise output resistance. M0 is wide enough to supply the main branch. M9–M10 provide a low-current reference. |
| Active loads M3–M4 | 33/0.4 | A large gate area would ordinarily help suppress flicker noise. Chopping around these loads allows smaller devices. |
| Cascode devices M5–M8 | M5–M6: 8/1. M7–M8: 2/0.5. | The cascodes contribute little input-referred noise. Keeping them small reduces parasitic capacitance at the internal nodes. |
| Auxiliary continuous-time common-mode feedback devices M11–M12 | 5/0.13 | The 0.13 μm channel length is the process minimum. These devices only assist the main feedback circuit, so small devices limit area and static power. |

### Dynamically biased buffer

A single-stage transconductance amplifier with a cross-coupled load and a current mirror buffers the IA output and drives the MUX and ADC.

Bias current is supplied only during the buffer's readout window, two out of every 16 clock cycles. For the remaining cycles, the circuit disconnects the supply and pulls internal transistor gates to ground to suppress leakage. The authors report a 65% reduction in buffer power.

![Clock-controlled dynamic biasing in the readout buffer](figures/dynamic-bias-buffer.webp "[Xiaolin Yang et al., 2024, Fig. 2(b)](https://doi.org/10.1109/VLSITechnologyandCir46783.2024.10631430)")

### The 12-bit SAR ADC

The ADC tackles capacitor mismatch, incomplete settling and noise in its analog switching scheme and conversion logic. This limits the area and power otherwise required for elaborate digital calibration.

#### Semi-switching-back for the five most significant bits

At a major carry transition in a conventional binary-weighted SAR ADC, for example from 011 to 100, several capacitors are disconnected and a larger one is connected. If mismatch makes the larger capacitor too small, the total capacitance can fall across a transition where it should rise.

The five most significant bits (MSBs) use 31 nominally equal, thermometer-coded unit capacitors. When testing a bit, the SAR logic connects a group of capacitors. If the comparator determines that the trial is too high, the logic disconnects half the group. The remaining half already has the weight needed for the next trial.

At each step the array either adds capacitance or removes part of the capacitance already connected. This preserves monotonic switching without having to exchange one group for a nominally equivalent one. It also avoids large simultaneous switching events in the capacitive DAC (CDAC), reducing transient loading on the reference.

Controlling the unit elements takes several dozen control lines. The designers therefore use this technique for the five MSBs, where the consequences of an error are greatest.

![SAR capacitor array, redundant elements and semi-switching-back sequence](figures/sar-converter.webp "[Xiaolin Yang et al., 2024, Fig. 2(c)](https://doi.org/10.1109/VLSITechnologyandCir46783.2024.10631430)")

#### Redundant bits for settling errors

An early decision error in a conventional binary search can exceed the remaining correction range. This design adds three redundant capacitors to the binary-weighted array for the lower seven bits. The resulting overlap gives subsequent decisions enough range to correct an earlier error.

#### Majority voting against thermal noise

The voltage differences for the least significant bits (LSBs) are small enough for thermal noise to change a comparator decision. For the last three bits, the comparator evaluates the same bit several times and the majority determines its value. This exchanges a little extra conversion time for accuracy.

### ADC reference buffer

Each reference buffer has two feedback loops. An error amplifier in the global loop regulates the final output and establishes DC accuracy and low-frequency stability. A shorter loop around the output stage responds quickly to transient disturbances.

A small number of these buffers can serve many SAR ADCs. The arrangement supports fast settling and accurate conversion within a low power budget, while avoiding a large reservoir capacitor.

![Global error feedback and local fast feedback around the ADC reference-buffer output stage](figures/reference-buffer.webp "[Xiaolin Yang et al., 2024, Fig. 2(d)](https://doi.org/10.1109/VLSITechnologyandCir46783.2024.10631430)")

## Conclusions

The 55 nm CMOS probe supports 1,536 readout channels and 5,120 recording electrodes. Total power is 29.7 mW, equivalent to 19.34 μW per channel, and channel area is 0.012 mm². Across the 1,536 channels, mean input-referred noise was 6.01 ± 0.39 μV rms in the AP band and 7.58 ± 0.79 μV rms in the local field potential (LFP) band. The on-chip 12-bit SAR ADC achieved a measured SNR of 67.63 dB and an SNDR of 64.92 dB. Semi-switching-back improved SNDR by 4.09 dB.

What I take from this paper is that the decisive test of a dense neural front end is whether its noise, area and power remain competitive with a thousand channels operating at once. The result also helps answer my opening question. Careful design of the amplifier, buffer, multiplexing and converter lets the IA–SAR architecture achieve both high density and good recording performance, even as direct-digitization approaches continue to develop.
