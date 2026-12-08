---
type: lab-reading-note
original_note_language: zh
short_title: "How Neuropixels probes are designed and made"
title: "Review notes on Design and fabrication of CMOS-based neural probes for large-scale electrophysiology"
reviewer: "Jiajie Lao"
authors: [jiajie]
date: 2026-12-08
summary: "Two generations of Neuropixels show how shank width, electrode impedance and mechanical stress shape the readout circuit and the fabrication process."
tags: [Neural Interface Review, Neural Probe, Neuropixels, CMOS]
---

## What the paper covers

Recording from large populations of neurons calls for a denser interface to the brain. This paper follows the design and fabrication of two generations of Neuropixels probes. They combine closely spaced microelectrodes with enough readout channels to record across brain regions in small animals. The authors also ask what will limit the next reduction in electrode pitch.

## Background

- An implantable interface has to record very small signals from structures on a microscopic scale. Its materials must be biocompatible and remain stable in a moist environment at body temperature.
- Implanted neural probes are widely used to monitor electrical activity at the level of individual cells.
- On a passive silicon probe, each site needs a metal connection along the shank. Keeping the shank only a few tens of micrometres wide to limit tissue damage leaves room for tens to hundreds of recording sites.
- An active CMOS probe can switch or multiplex sites on the shank. Locating amplification close to the electrodes can improve signal quality while allowing more sites and channels within the available area.

## Two generations of Neuropixels

The Neuropixels probes integrate amplification, filtering, multiplexing and digitization on the same silicon substrate. The following comparison shows where each generation puts those functions.

### Neuropixels 1.0

- There are 960 switchable electrode sites, or *pixels*, at a pitch of 20 µm.
- The probe provides 384 dual-band recording channels.
- The channels share 32 time-multiplexed 10-bit ADCs.
- Separate signal paths carry the relatively large, low-frequency local field potentials (LFP_Out) and the smaller, higher-frequency action potentials (AP_Out). Each path can use the ADC’s dynamic range for its own signal.
- Each pixel contains one bit of configuration memory.
- A pseudorandom selection of sites along the shank makes it possible to sample several brain regions simultaneously.

The base occupies about 48 mm². That is manageable for experiments in rats and larger animals, but can restrict the kinds of experiments possible in mice.

![Electrode selection and the two readout paths for local field potentials and action potentials in Neuropixels 1.0.](figures/figure-01.png "[C. M. Lopez et al., 2019, Fig. 1](https://doi.org/10.1109/IEDM19573.2019.8993529)")

### Neuropixels 2.0

The second generation uses fixed-gain, full-band amplification. A higher-resolution **14-bit ADC** accommodates the input dynamic range. Reducing the pixel pitch to 15 µm fits 1,280 electrodes on a shank. In their 2019 comparison, the authors report the lowest cross-sectional area coefficient (CSAC), a measure of shank cross-sectional area per electrode, among the probes they surveyed.

![Neuropixels 2.0 signal chain showing the pixel, full-band amplifier and digitization path.](figures/figure-02.png "[C. M. Lopez et al., 2019, Fig. 2](https://doi.org/10.1109/IEDM19573.2019.8993529)")

### The fabricated probes

![Photographs comparing the shanks, bases and physical dimensions of the two generations.](figures/figure-03.png "[C. M. Lopez et al., 2019, Fig. 4](https://doi.org/10.1109/IEDM19573.2019.8993529)")

## What limits further scaling?

### What fits at different pitches

| Pixel pitch | Circuit demonstrated at that pitch |
|---|---|
| 70 µm | A complete delta–sigma recording channel |
| 35 µm | A pixel amplifier with a gain of 20 V/V |
| 20 µm | One transistor of a unity-gain source follower |

### The effect of reducing the pitch

Less area is available for circuits at each electrode. Devices need sufficient area to keep flicker noise low, while reducing thermal noise requires bias power. As sites move closer together, the resulting power density can heat the tissue. Active circuits can reduce crosstalk, but their noise and dissipation still count against the budget of the whole shank.

### Architectures worth considering

- **A mixed-signal DC servo loop** can perform integration digitally. Routing signals in both directions between analog and digital circuits becomes difficult across hundreds or thousands of channels.
- **A delta–delta-sigma architecture** had been demonstrated for ECoG when the paper appeared. The larger, lower-impedance electrodes and narrower signal bandwidth in that application allow oversampling to reduce noise.
- **Multiplexing electrode signals** saves circuit area. Noise from the electrodes and the brain can fold into the signal band, a problem the authors identify as unresolved.
- **An ADC at each channel** would take advantage of CMOS scaling. A directly connected ADC needs high resolution and high input impedance. It must handle unpredictable electrode DC offsets and present a load that the electrode and tissue can drive. An intermediate approach keeps preamplification, impedance matching and anti-alias filtering while simplifying the analog front end. A modest increase in ADC resolution permits less analog gain. As the recording requirements become clearer, designers can also reconsider how much gain and bandwidth programmability is needed.

## Fabrication

### Manufacturing objectives

The proposed process has five aims: foundry-compatible processing across the wafer, automated pick-and-place packaging, tight control of shank thickness and bending, low-impedance recording electrodes, and demonstrated biocompatibility and stability for more than six months in vivo.

### Process steps

![Material cross-section of the probe shank and a photograph of the fabricated device.](figures/figure-04.png "[C. M. Lopez et al., 2019, Fig. 5](https://doi.org/10.1109/IEDM19573.2019.8993529)")

On the front side, the designers control stress in the back-end-of-line (BEOL) stack. On the back side, a deep silicon etch stops at the buried oxide of the silicon-on-insulator (SOI) wafer.

The fabrication sequence in the next figure runs from stress compensation **(a)** and electrode deposition **(b)** to front- and back-side deep silicon etching **(c, d)** and laser dicing **(e)**.

![Probe fabrication sequence, including stress compensation, electrode deposition, deep silicon etching and laser dicing.](figures/figure-05.png "[C. M. Lopez et al., 2019, Fig. 6](https://doi.org/10.1109/IEDM19573.2019.8993529)")

The 0.13 µm process uses six aluminium metal layers. A low-stress BEOL stack and a stress-adjusted silicon nitride layer over planarized silicon dioxide limit wafer bow. The recording sites use 600 nm of porous TiN, developed for these electrodes. Their impedance in phosphate-buffered saline is below 200 kΩ at 1 kHz.

The scanning electron micrographs below show the TiN electrode **(a)**, front-side deep etch **(b)**, released shank **(c)**, back-side deep etch **(d)**, single- and multi-shank probe tips **(e, f)**, and back-side etching of a multi-shank structure **(g, h)**.

![Scanning electron micrographs of the TiN electrode, etched structures and probe tips.](figures/figure-06.png "[C. M. Lopez et al., 2019, Fig. 7](https://doi.org/10.1109/IEDM19573.2019.8993529)")

One lithographic step defines the probe outline. A sequence of dielectric dry etches and Bosch deep silicon etches patterns the full BEOL stack, the 17 µm device silicon layer and the 0.5 µm buried oxide, leaving smooth sidewalls.

After thinning the handle wafer to 420 µm, a back-side deep silicon etch releases the shank. Water-free dicing separates the probes and avoids stiction.
