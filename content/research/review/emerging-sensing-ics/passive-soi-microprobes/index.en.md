---
type: lab-reading-note
original_note_language: zh
short_title: "Design, fabrication, and packaging of open-source passive SOI silicon microprobes"
title: "Design, fabrication, and packaging of open-source passive SOI silicon microprobes"
reviewer: "Yidi Sun"
authors: [yidi]
date: 2026-12-19
summary: "How wide does a probe shaft have to be if 128 traces cross it at the same point? I estimate the space needed for a single metal layer and follow each signal from the recording site to the external readout."
tags: [Electrode Review, Silicon Probes]
---

I chose this paper because the probe comes close to what we have in mind. We want to make a passive, penetrating probe on silicon-on-insulator (SOI). Each recording site along the shaft has its own trace to the base. Wire bonds carry the signals to a circuit board that connects to an external readout.

I had two questions as I read. Could we change the site layout and keep the same board? And if we routed every signal on one metal layer, where would we run out of room first?

## What sets the shaft width?

Yang and colleagues divide the probe into a shaft that enters the tissue and a base that stays outside. The number and arrangement of sites, shaft length, spacing between shafts, and tip angle can all vary with the experiment. The base carries the wire-bond pads and comes in standard sizes for different channel counts.

| Design feature | Values reported in the paper |
| --- | --- |
| Recording sites | Up to 256 per probe, typically 10 µm × 10 µm each |
| Site layout | Linear, staggered, or honeycomb |
| Shaft | A 21 µm silicon device layer, a default length of 7 mm, and a maximum length of about 18 mm set by the reticle |
| Single routing layer | Minimum trace width and spacing of 0.4 µm each, giving a minimum pitch of 0.8 µm |
| Standard bases | 64, 128, and 256 channels, each with a matching printed circuit board (PCB) |

Imagine moving from the tip toward the base. Each time you pass a site, another trace joins the bundle. The largest number of traces has to fit across the shaft just beyond the last site. Even if we shrink the sites, all those traces still have to pass through that section.

**My estimate.** Suppose 128 independent signal traces run side by side at one cross section. There are 127 gaps between them. At the minimum width and spacing reported in the paper, the traces alone take up

**128 × 0.4 µm + 127 × 0.4 µm = 102.0 µm.**

That gives me a lower bound for the routing width in this example. For our shaft, I still need to allow for insulation at the edges, reference lines, and local fan-out. I also need to replace the two 0.4 µm values with dimensions our own process can deliver reliably.

To compare several recording spans or site layouts, I would hold the base outline, pad coordinates, and channel order fixed while varying the shaft. If the channel map and bonding rules hold across the variants, we can reuse the board.

## Looking at the three masks together

![Orange marks the openings in the insulation, magenta the metal pattern, and blue the silicon outline. The inset shows the sites and traces near the tip.](figures/figure-01.png "[Yang et al., Fig. 3C, p. 3 of the Chinese notes](https://doi.org/10.1088/1741-2552/ab581a)")

The authors use three masks to define the probe. I would overlay them for review because the active area of a site depends on how much metal the opening in the insulation exposes.

| Mask | What it defines | What I would check |
| --- | --- | --- |
| Metal | The metal under each site, the traces, and the bonding pads | Line width, spacing, bends, and pad fan-out |
| Windows in the insulation | Openings above sites and bonding pads | Exposed area and enough alignment margin to keep each window entirely over metal |
| Silicon outline | The shape of the shaft, tip, and base in plan view | The shaft-to-base junction, tip geometry, and clearance from the etched silicon edge |

The single routing layer consists of Ti (10 nm), Au (100 nm), and Ti (10 nm), with low-stress silicon nitride (SiNₓ) insulation above and below. The paper gives a nitride thickness of about 400 nm. After patterning the metal and insulation, the authors used deep reactive ion etching (DRIE) to define the silicon outline, producing vertical sidewalls and a chisel-shaped tip. A temporary carrier supported the wafer while they etched from the back to the buried oxide (BOX) and finally removed the BOX.

## From the base to the readout

The authors fixed the probe base to a 0.46 mm FR-4 board with epoxy, wire-bonded the probe pads to the PCB, and protected the bonds with epoxy. The connectors mate with an Intan 128-channel amplifier headstage. They can sit on the same side of the board as the probe or on the reverse side.

![The three standard board layouts and assembled probes appear above the connector orientations, holders, 32-channel board, and adapter.](figures/figure-02.png "[Yang et al., Fig. 5, p. 4 of the Chinese notes](https://doi.org/10.1088/1741-2552/ab581a)")

This part of the design feels especially close to ours. The board supports the probe and fans the closely spaced bond pads out to a coarser connector pitch. The paper uses an Intan headstage. Our board will connect to a custom application-specific integrated circuit (ASIC). I would put the probe pad coordinates, board traces, and ASIC pad numbers on the same drawing. Flipping the board or reversing a connector can mirror the order of an entire row of channels.

## How much did gold plating change impedance and noise?

The Ti/Au/Ti stack forms the interconnects. After assembly, the authors electroplated gold onto the exposed recording sites, changing the surface in contact with the electrolyte. We can make separate design choices for the traces and for that surface.

![Electron micrographs show a rougher surface after gold plating. The plots compare site impedance and recording noise before and after plating.](figures/figure-03.png "[Yang et al., Fig. 6, p. 5 of the Chinese notes](https://doi.org/10.1088/1741-2552/ab581a)")

The authors measured the same 128 sites in saline. Values are means ± standard deviations.

| Measurement | Before plating | After plating |
| --- | --- | --- |
| Site impedance at 1 kHz | 4.8 ± 0.3 MΩ | 0.2 ± 0.1 MΩ |
| Recording noise after 0.3–7 kHz bandpass filtering | 4.5 ± 0.4 µV RMS | 3.5 ± 0.6 µV RMS |

What struck me was the difference in scale. Mean impedance fell to about one twenty-fourth of its original value, while root-mean-square noise across the recording chain fell by just 1 µV. When we compare site coatings, I would measure both quantities. The impedance at 1 kHz alone tells me little about how much quieter the recording will be.

## What can I learn from recordings and fabrication yield?

The authors recorded from the secondary motor cortex (M2) of head-fixed mice during quiet wakefulness, using a 64-channel, single-shaft probe. They could sort the spikes into individual units. Neighboring sites sometimes picked up the same putative unit. Across five sessions, the median yield was 0.4 sorted units per electrode. The paper also describes a separate demonstration combining a 256-channel probe with fiber photometry.

This tells me a passive probe with an external readout can work in the kind of setting we care about. How many units we recover will still depend on the brain region, site layout, and spike-sorting procedure.

The fabrication results made me look again at the 0.4 µm spacing. Yields varied considerably across earlier batches, and shorts between neighboring traces were the most common source of lost yield. My question now is how many lines will stay electrically isolated when we pack a full bundle into the narrowest section.

## What I would draw for our first design

- **A complete outline.** Label the number of sites, the span of the recording array, and the total shaft length separately. Include the base and pad coordinates.
- **A cross section at the routing bottleneck.** Fit the signal lines, references, edge margins, and fan-out to our local process rules. Then decide whether we need a second metal layer.
- **A channel-by-channel connection map.** Trace every site through its probe pad and carrier pad to the ASIC input. When the shaft changes, we can check which connections we can reuse.

## Further reading

[The author manuscript at the University of California](https://escholarship.org/content/qt174628mx/qt174628mx.pdf) includes the full figures on masks, packaging and site measurements in Figs. 3, 5 and 6.

The authors' [Silicon microprobes repository](https://github.com/sotmasman/Silicon-microprobes) includes probe layouts, PCB designs, and electrode mapping scripts. Comparing `PCB designs.dwg` with `Electrode maps` helps relate pad positions on the board to channel numbers at the amplifier output.

When a single layer runs out of space, [the four-layer cortical array](/en/research/review/emerging-sensing-ics/four-layer-microecog/) illustrates how stacking interconnects changes both routing width and bonding requirements.
