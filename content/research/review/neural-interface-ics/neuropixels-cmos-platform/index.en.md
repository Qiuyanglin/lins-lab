---
type: lab-reading-note
original_note_language: zh
short_title: "The CMOS platform behind Neuropixels"
title: "Review notes on The Neuropixels probe: A CMOS based integrated microsystems platform for neuroscience and brain-computer interfaces"
reviewer: "Jiajie Lao"
authors: [jiajie]
date: 2026-12-08
summary: "A single probe recorded neurons in three brain regions of an awake mouse. These notes follow the electrode switches, low-noise readout and wafer process that made that experiment possible."
tags: [Neural Interface Review, Neural Probe, Neuropixels, CMOS]
---

## Background

Earlier probes could isolate only a few dozen neurons per shank. That makes it difficult to study how large populations act together. The optical calcium-imaging methods discussed in the paper reach depths of about 500 µm or less, respond too slowly to distinguish individual spikes reliably, and do not measure local field potentials. The authors therefore consider a different set of requirements: densely spaced electrodes, many simultaneous channels and a silicon probe suitable for long-term recording.

## The Neuropixels platform

The platform uses a 130 nm silicon-on-insulator (SOI) CMOS process on 200 mm wafers, with aluminium back-end-of-line interconnects. The probe base contains the low-noise amplifiers, multiplexers and digitizers. Together with the electrodes on the shank, it forms a self-contained electrophysiology readout system.

### What the process provides

- The 0.13 µm process supports five metal layers and a density of about 450,000 transistors/mm². On-chip circuits include low-power 10- or 14-bit ADCs. The paper gives about 7.5 µV of input-referred noise and 25–50 µW of power per channel, with a design target of less than 1 °C of tissue heating.
- Titanium nitride (TiN) provides a biocompatible electrode surface with low, uniform impedance.
- Stress-compensation layers keep shank bending within approximately ±100 µm.
- Schematic and layout tools let the designers change the probe geometry for different animal models.

![Silicon probe structure, fabrication cross-section and scanning electron micrographs of the electrodes.](figures/figure-01.png "[Dutta et al., 2019, Fig. 1](https://doi.org/10.1109/IEDM19573.2019.8993611)")

### Probe design and performance

The authors identify nine requirements:

1. Thousands of closely spaced recording sites help isolate individual neurons across a large brain region.
2. A small shank cross-section limits tissue damage and the foreign-body response.
3. Programmable switches connect 384 simultaneous recording channels to a selection of 960–5,120 sites, depending on the probe.
4. The readout electronics must add little noise.
5. The signal path must resist crosstalk and other interference.
6. The probe needs to transmit data efficiently.
7. Recordings must remain stable over time. The measured electrode impedance was 149 ± 6 kΩ (mean ± standard deviation).
8. The materials must support economical fabrication in a CMOS process.
9. A modular design allows several probe geometries to serve different animal models.

![Neuropixels readout architecture, probe tip, recording-site layout, and measured noise and impedance.](figures/figure-02.png "[Dutta et al., 2019, Fig. 2](https://doi.org/10.1109/IEDM19573.2019.8993611)")

Dutta et al. credit two earlier papers in the caption to Fig. 2: [C. Mora Lopez et al., “A Neural Probe With Up to 966 Electrodes and Up to 384 Configurable Channels in 0.13 µm SOI CMOS,” IEEE Transactions on Biomedical Circuits and Systems (2017)](https://doi.org/10.1109/TBCAS.2016.2646901) and [J. J. Jun et al., Nature (2017)](https://doi.org/10.1038/nature24636).

The paper sets a longer-term goal of recording 50,000–100,000 neurons simultaneously with several probes in one brain.

### An example in an awake mouse

One probe sampled the primary visual cortex, hippocampus and lateral posterior nucleus of the thalamus. Spike sorting of that recording isolated **206 putative individual neurons**. The same shank sampled several regions with enough spatial detail to distinguish individual units. Dutta et al. reproduce the recording in their Fig. 4 and credit the original experiment to [Jun et al., “Fully integrated silicon probes for high-density recording of neural activity,” Nature (2017)](https://doi.org/10.1038/nature24636).

### Implications for brain–computer interfaces

Neuropixels offers a way to increase channel count for future clinical brain–computer interfaces. Two questions remain central to long-term use: how long the device can function inside the brain, and whether the surrounding tissue stays healthy enough to sustain the interface. At the time of the **2019 paper**, the longest primate recording the authors reported was 160 days.
