---
type: lab-reading-note
original_note_language: zh
short_title: "Four-layer routing for a flexible 5,376-channel cortical array"
title: "Four-layer routing for a flexible 5,376-channel cortical array"
reviewer: "Yidi Sun"
authors: [yidi]
date: 2026-12-19
summary: "How do 5,376 individually wired sites connect to a single chip? The routing stack, iridium oxide electrodes and bonding yield offer a starting point for estimating the shank width of a passive SOI probe."
tags: [Electrode Review, Microelectrode Arrays]
---

The electrodes we bought use iridium oxide (IrOₓ). I opened this paper to find out how the authors made their IrOₓ sites and what impedance they measured. Then the layout caught my attention. **If every site has its own connection, how do you fit 5,376 traces into one flexible cable?**

## From the cortical surface to the readout chip

Follow the signal from one site. A metal trace embedded in polyimide runs to a ring-shaped pad at the back of the probe. The pad array matches the pitch of the 84 × 64 recording pixels on the application-specific integrated circuit (ASIC). The first gold bump passes through the opening at the center of the pad. A second bump connects the metal rim to the bump beneath it.

![The flexible array and headstage. The exploded view at lower left shows how two gold bumps connect a ring-shaped pad to a recording pixel.](figures/figure-01.png "[Fan et al., Fig. 1, p. 2 of the Chinese notes](https://doi.org/10.1038/s44385-026-00103-8)")

Each pixel has its own low-noise amplifier (LNA) and programmable gain amplifier (PGA). **The four signals are multiplexed after amplification** and share a 12-bit fourth-order ΣΔ analog-to-digital converter (ADC). At 80 kS/s per ADC, each channel gets 20 kS/s. Sharing converters saves circuit area, but every site still needs a dedicated trace.

![Each of the four recording pixels has its own amplifiers. In the yellow block, the 4:1 multiplexer sits between the amplifiers and the ADC.](figures/figure-02.png "[Fan et al., Fig. 2a, p. 2 of the Chinese notes](https://doi.org/10.1038/s44385-026-00103-8)")

| Readout and assembly | Reported performance |
| --- | --- |
| Analog front-end bandwidth | 2 Hz–10 kHz |
| Output data rate | Approximately 1.3 Gb/s to the FPGA |
| ASIC input-referred noise | 5.5 µV RMS for a representative pixel at minimum gain, 5.3 µV RMS averaged across the array |
| System input-referred noise after bonding | 6.06 µV RMS in phosphate-buffered saline (PBS) |
| Electrical yield after bonding | About 92% of sites had impedances of 10–100 kΩ |

The pixel count describes the chip's capacity. In the test configuration shown in [Fig. 4h](https://www.nature.com/articles/s44385-026-00103-8#Fig4), the probe used 80 ASIC columns and the remaining four served as references. The number of usable cortical signals in an experiment therefore depends on both the wiring and the yield.

## Why use four routing layers?

The authors first chose a minimum line width of 2 µm and a spacing of 2.5 µm to maintain lithography yield. Dividing the connections evenly across four layers gave them 1,344 traces per layer. This kept a separate line for each site within the resolution of their existing process.

Each metal layer consists of 5 nm Ti, 150 nm Au and 5 nm Ti. A 1 µm polyimide film insulates adjacent routing layers. The outer polyimide films provide support and insulation, with about 5 µm on each side. The target probe thickness was approximately 13 µm. Each layer required another round of coating, lithography, metal deposition and lift-off. The team then etched openings for the recording sites and bonding pads.

The cost of stacking shows up in the bonding results. In the [Methods](https://doi.org/10.1038/s44385-026-00103-8), the authors trace a periodic pattern of failed channels at layer boundaries to thickness variations across the metal layers. Slight curling of the flexible substrate also reduced bonding force at the edges.

| Flexible microelectrocorticography (μECoG) array | Coverage | Site diameter | Pitch |
| --- | --- | --- | --- |
| Rodent | 7.6 × 10 mm | 25 µm | 120 µm |
| Human-scale | 22.9 × 30.5 mm | 60 µm | 360 µm |

The reported crosstalk below 0.8% comes from a capacitive coupling model of the approximately 3 cm interconnects in the **human-scale array**. Changing the trace length, spacing or dielectric would call for a fresh estimate.

## What does a site impedance of 100 kΩ tell us?

After opening the sites, the authors sputtered IrOₓ and patterned it by lift-off. From bottom to top, a typical site contains 10 nm Cr, 100 nm Pt, 10 nm Cr and 300 nm IrOₓ. The top IrOₓ film contacts the electrolyte. The metal traces beneath it carry signals along the cable.

The authors measured cyclic voltammograms, voltage transients under current pulses and electrochemical impedance spectra. Following the dashed lines in the plot below gives an impedance magnitude of about **100 kΩ at 1 kHz** for a representative rodent-array site in PBS.

![Impedance magnitude versus frequency for a rodent-array IrOₓ site. The dashed lines mark the reading at 1 kHz.](figures/figure-03.png "[Fan et al., Fig. 3e, p. 3 of the Chinese notes](https://doi.org/10.1038/s44385-026-00103-8)")

This gives me an order of magnitude to work with. Before comparing our electrodes directly, I would check the exposed area, how the IrOₓ was formed, its thickness and surface morphology, and the electrolyte and test frequency. Two electrodes labeled IrOₓ can have quite different impedance spectra.

## What did the in vivo experiment demonstrate?

The team placed the rodent array on the cortical surface of adult rats and mapped responses to sensory stimuli. In [Fig. 5c–e](https://www.nature.com/articles/s44385-026-00103-8#Fig5), the forelimb, hindlimb and whiskers evoke responses in distinct regions. The enlarged map shows submillimeter spatial features at the native 120 µm pitch.

Our interest is in full-band recordings at depth, so I would separate the electrical and physiological evidence. The ASIC bandwidth extends into the frequency range of action potentials. The acute rat experiment demonstrated high-density mapping of population field potentials at the cortical surface. Assessing single-unit recording would require further in vivo tests with penetrating probes.

## Where would I start on our SOI probe?

I would look along the shank of our passive silicon-on-insulator (SOI) probe for the cross section where the most traces compete for the least available width. When all signals exit at one end, that point may be near the base of the shank. Its location depends on the distribution of sites.

Let *W* be the width left after subtracting the edge margins, *w* the trace width and *s* the spacing. A row of *N* straight traces has only *N* − 1 gaps. The layout must therefore satisfy *Nw* + (*N* − 1)*s* ≤ *W*. The maximum number of traces per layer is

**N<sub>max</sub> = ⌊(W + s) / (w + s)⌋**

The real layout also has to accommodate openings, vias, bends and reference lines. When comparing one and two layers, I would first ask how much narrower the shank could be at the bottleneck, or how many more sites we could connect at the same width. I would then weigh that gain against the extra masks, alignment, insulation and pad routing.

### Supplementary calculation · How much width do 1,344 traces need?

Using the [minimum dimensions reported in the paper](https://doi.org/10.1038/s44385-026-00103-8), assume that all traces run parallel through the same cross section. A layer with 1,344 traces requires 1,344 × 2 + 1,343 × 2.5 = 6,045.5 µm, or approximately **6.05 mm**. Putting all 5,376 traces in a single layer would require **24.19 mm**. Both values describe an ideal straight section. The actual cable needs additional space for margins and local routing.

The illustrations in Yidi Sun’s notes reproduce Fig. 1 and panels 2a and 3e from [Fan et al.](https://doi.org/10.1038/s44385-026-00103-8) without redrawing. Original figures © 2026 The Authors, licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).

**Read alongside**　[Open-source passive SOI microprobes](/en/research/review/emerging-sensing-ics/passive-soi-microprobes/) applies the same width estimate to 128 traces on a single routing layer.
