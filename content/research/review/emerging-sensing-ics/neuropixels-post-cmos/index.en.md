---
type: lab-reading-note
original_note_language: zh
short_title: "Post-CMOS fabrication and stress control in Neuropixels silicon probes"
title: "Post-CMOS fabrication and stress control in Neuropixels silicon probes"
reviewer: "Yidi Sun"
authors: [yidi]
date: 2026-12-19
summary: "How do you make a shank about 24 µm thick and a base about 450 µm thick on the same wafer? I follow the frontside and backside etches through two cross sections and look at how film stress affects tip deflection after release."
tags: [Electrode Review, Silicon Probes]
---

Earlier papers on Neuropixels helped me understand how the probe selects recording sites, routes signals to the readout channels and shares analog-to-digital converters (ADCs). This time I wanted to follow the wafer beyond the circuit fabrication steps. How do you turn it into a long, slender probe that stays straight and can be handled during assembly?

I had three questions in mind for our own passive silicon-on-insulator (SOI) probe. Which layers set the final shank thickness? Why leave so much silicon under the base? And if the shank thickness is uniform across the wafer, can the tips still bend after release?

## How site selection changes the routing problem

On a passive probe, each site typically needs its own trace running along the shank. When I lay out the traces, the number that have to fit side by side at the most crowded cross section often sets the minimum shank width.

Neuropixels 1.0 puts switches on the shank so that 960 selectable sites can share 384 recording channels. Each additional site can use an existing connection to the base. For our passive design, I still need to count the traces at each cross section. The part I can draw on directly is how the authors make a thin shank and a thick base on the same wafer.

## A thin shank and a thick base on one wafer

![The handle silicon has been removed under the shank on the left. The base on the right retains 420 µm of silicon. Green marks the TiN electrode and blue the metal interconnects.](figures/figure-01.png "[Mora López et al., Fig. 5, left panel, p. 2 of the Chinese notes](https://doi.org/10.1109/IEDM19573.2019.8993529)")

I started at the green electrode and worked down through the cross section. The CMOS back-end-of-line (BEOL) stack of interconnects and dielectrics is about 7 µm thick. Beneath it are 17 µm of device silicon and 0.5 µm of buried oxide (BOX). The authors report a finished shank thickness of **about 24 µm**, including the films above the silicon. Using just the 17 µm device layer from the SOI specification would underestimate the thickness of the finished probe.

Follow the BOX to the right and the handle silicon comes back into view under the base. The **420 µm** dimension in the drawing refers to the thinned handle silicon. With the device layer and films above it, the authors report a total base thickness of **about 450 µm**. The stiff base gives automated pick-and-place equipment a place to grip the probe.

| Feature | Process or dimension reported in the paper |
|---|---|
| Starting wafer | Custom 200 mm SOI with 17 µm of device silicon and 0.5 µm of BOX |
| CMOS and interconnects | 0.13 µm CMOS with six aluminum layers and a BEOL stack about 7 µm thick |
| Top passivation | Planarized SiO₂ covered by a silicon nitride (SiN) film with adjustable stress |
| Recording sites | A 600 nm film of porous titanium nitride (TiN) |
| Shank | 10 mm long, 70 µm wide and about 24 µm thick |
| Base | 5 mm × 9.5 mm and about 450 µm thick |

## If the frontside etch cuts through the BOX, how can the backside etch stop there?

![The process runs from stress compensation and electrode deposition through frontside etching, backside release and laser dicing. In panel e, the annotations outline the shank in green and the base in orange.](figures/figure-02.png "[Mora López et al., Fig. 6, annotated on p. 3 of the Chinese notes](https://doi.org/10.1109/IEDM19573.2019.8993529)")

I use the green TiN site to keep track of the front surface. The drawing flips the structure over in Fig. 6d, so the site faces down. Once I had that orientation straight, I could see where each etch acts in panels c and d.

| Panel and step | What the authors did | Purpose |
|---|---|---|
| a · Stress compensation | Planarized the SiO₂ on a low-stress BEOL stack and added a stress-tuned SiN film | Offset tensile stress and limit bending after release |
| b · Recording sites | Formed porous TiN electrodes on the front surface | Lower the interface impedance within a small site area |
| c · Frontside outline | Defined the outline in one lithography step, then alternated dielectric dry etching and Bosch deep silicon etching through the BEOL, device silicon and BOX | Set the shank width, tip shape and base outline while keeping the sidewalls smooth |
| d · Backside release | Thinned the handle silicon to 420 µm and etched away the silicon beneath the shank from the back, stopping on the BOX | Free the thin shank while retaining thick silicon under the base |
| e · Singulation | Panel e shows laser dicing. The text describes a water-free dicing process. | Reduce the risk of stiction during separation |

The key to my question is where the two etches meet the oxide. The frontside etch cuts through the BOX **along the probe outline**. The backside window opens **under the shank**. The oxide inside the outline is still there to stop the backside etch. The scanning electron micrographs in Figs. 7b, 7c and 7d show the frontside etched wall, the released shank and the backside etch window, respectively.

## Why can a shank of uniform thickness still bend?

The SOI device layer and the backside etch endpoint govern thickness control. Once release removes the support under the shank, the stack is free to bend. Both the stress in each film and its position in the stack matter. The authors highlight three factors.

- **Metal layout.** The pattern and density of the metal layers affect stress in the BEOL. The stack in this process was under net tension.
- **Top SiN film.** The authors introduced compressive stress into the top SiN to offset the BEOL tension. The passivation layer also helped control bending.
- **BOX under the shank.** The buried oxide was itself under compression. The authors found that even small changes in backside etch duration had a substantial effect on tip deflection. Timing still mattered after they had chosen an etch stop.

I keep three measurements separate. **Wafer bow below 15 µm** describes the wafer as a whole. **Submicron variation in shank thickness** describes dimensional uniformity. For straightness after release, **more than half the devices on the 200 mm wafer had a tip deflection below 100 µm**. Measuring wafer bow alone would leave me unable to tell which individual shanks met that target.

## Comparing the impedance of porous TiN sites

The IEDM paper reports an impedance below 200 kΩ at 1 kHz in phosphate-buffered saline (PBS) for sites made with 600 nm of porous TiN. For our own comparison, I would record the film thickness, test solution and frequency alongside the impedance.

**Further reading**  [Figure 1e in Jun et al., Nature (2017)](https://doi.org/10.1038/nature24636) shows the spread of impedances in a separate Neuropixels experiment. The researchers injected a 1 nA sinusoidal current at 1 kHz into each of 384 sites in saline and measured 149 ± 6 kΩ (mean ± standard deviation). The standard deviation describes the variation across sites, a detail that the IEDM paper's figure of less than 200 kΩ leaves open.

## What I would check on our passive SOI probe

For the next design, I want to draw two cross sections. On the shank, I would mark the device silicon, BOX, insulating films, traces and recording sites. At the base, I would add the handle silicon and show how the base attaches to the carrier. I would then compare both drawings with the backside etch window and mark exactly where the BOX should stay and where it should be removed.

On our first batch I would **measure shank thickness and tip deflection separately**. To test the effect of routing density, I would fabricate shanks with different metal densities in the same batch, keeping the passivation and backside etch conditions the same. Comparing shanks of similar thickness would then show how much the tip position changes with the metal layout.

**Read alongside**　[Jiajie Lao’s notes on the same IEDM paper](/en/research/review/neural-interface-ics/neuropixels-design-fabrication/) compare two generations of Neuropixels. The circuit diagrams complement the shank cross section here, particularly where site selection affects routing space.
