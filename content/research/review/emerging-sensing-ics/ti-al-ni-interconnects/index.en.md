---
type: lab-reading-note
original_note_language: zh
short_title: "Replacing Ti/Au with Ti/Al/Ni interconnects in neural probes"
title: "Replacing Ti/Au with Ti/Al/Ni interconnects in neural probes"
reviewer: "Yidi Sun"
authors: [yidi]
date: 2026-12-19
summary: "How much can aluminum traces save, and what happens at the recording site? A comparison of nickel capping, Parylene-C insulation and platinum black using soak tests, impedance measurements and mouse hippocampal recordings."
tags: [Electrode Review, Neural Probe]
---

I started with a question. Aluminum is inexpensive and conducts well, so why do some neural probes still use gold for the signal lines?

Current flowing along a continuous aluminum film encounters different interfaces from current crossing its surface into another metal. A native oxide can protect the underlying aluminum, yet increase contact resistance at a junction. Exposing aluminum to an acidic plating bath through an opening can also cause corrosion. Gold's chemical stability simplifies these steps.

[Park and colleagues](https://doi.org/10.1002/aelm.70569) assigned each interface a different job. Aluminum carries the signal along the shank, nickel protects the top of the aluminum, Parylene-C keeps the electrolyte away from the trace, and platinum black covers the recording site. I wanted to know where a change of metal might cause a problem and whether the finished probes would still record signals of comparable quality.

## Reading the cross section

Both flexible probe designs have a 4 mm shank and a total thickness of about 12 µm. The 8- and 16-channel versions are 250 and 410 µm wide, respectively. All recording windows measure 20 µm × 20 µm. The control uses 20 nm of Ti under 200 nm of Au. The aluminum design uses the following layers.

| Material | Role |
| --- | --- |
| Ti, 20 nm | Bonds the metal stack to the Parylene-C substrate. |
| Al, 240 nm | Carries most of the current along the trace. |
| Ni, 20 nm | Covers the top of the aluminum to limit oxidation and exposure during wet processing. |
| Parylene-C, 2 µm | Insulates the length of the trace, leaving windows at the sites and pads. |
| Platinum black (bPt) | Increases the electrochemically active area at the recording site and lowers interface impedance. |

![A copper sacrificial layer and a flexible substrate support the patterned metal. The subsequent steps insulate the traces, open windows, define the outline and release the probe.](figures/figure-01.png "[Park et al., Fig. 2b, notes p. 3](https://doi.org/10.1002/aelm.70569)")

## What do nickel and Parylene-C protect?

**The metal surface.** The authors compared Ti/Al and Ti/Al/Ni samples by X-ray photoelectron spectroscopy (XPS). They found no detectable aluminum oxide signal at the capped surface. Together with the high-resolution spectra, this finding supports their interpretation that the nickel cap suppresses oxidation of the underlying aluminum. On a patterned device, I would also check the sidewalls and edges of each window for exposed aluminum.

![Survey spectra of the capped sample in green and the Ti/Al control in pink. Red boxes mark differences in the characteristic peaks.](figures/figure-02.png "[Park et al., Fig. 3a, notes p. 4](https://doi.org/10.1002/aelm.70569)")

**The length of the trace.** In Fig. 3d the two measurement probes contact opposite ends of a test line. After one day in phosphate-buffered saline (PBS), the bare line's impedance at 1 kHz rose from about 10 kΩ to 51.6 MΩ. The lines insulated with 2 µm of Parylene-C stayed near 10 kΩ over the week. This test tracks continuity along the line. The next measurement examines the interface between a recording site and the electrolyte.

![Test geometry, bare line and insulated line. D0, D1 and W1 denote baseline, one day and one week. The vertical scale is logarithmic.](figures/figure-03.png "[Park et al., Fig. 3d–f, notes p. 4](https://doi.org/10.1002/aelm.70569)")

## Why does platinum black narrow the gap?

The rough surface of platinum black increases the active area. Using the values in [Fig. 4d](https://doi.org/10.1002/aelm.70569), the ratio between the two site impedances falls from about 4.6 to 1.7 after plating. This makes it difficult to predict the impedance of a finished site from the buried metal alone.

| Site impedance at 1 kHz | Ti/Al/Ni | Ti/Au |
| --- | ---: | ---: |
| Before plating | 2.84 MΩ | 622 kΩ |
| After plating | 19.3 kΩ | 11.4 kΩ |

![Each pair compares the same stack before and after plating. Both dark bars fall between 10 and 20 kΩ.](figures/figure-04.png "[Park et al., Fig. 4d, notes p. 5](https://doi.org/10.1002/aelm.70569)")

The authors also tested repeated insertion of plated Ti/Al/Ni probes into 0.9% agarose. Impedance started at 31.0 kΩ and reached 31.25 kΩ after 20 insertions. This provides preliminary evidence for coating adhesion. The relevant comparison is within the group in Fig. 5b. The 19.3 kΩ result in Fig. 4d came from a separate measurement.

![Recording sites after 0, 10 and 20 insertions. Insets show the surface at each stage.](figures/figure-05.png "[Park et al., Fig. 5b, notes p. 6](https://doi.org/10.1002/aelm.70569)")

## What changed in the recordings?

The authors used platinum black on both probes for acute recordings from hippocampal CA1 in anesthetized mice. Spikes are visible on several channels in the example below. Three comparisons help interpret the traces.

![Ti/Al/Ni recordings on the left and Ti/Au on the right. The lower panels show sorted spike waveforms from the highlighted channels of each 16-channel recording.](figures/figure-06.png "[Park et al., Fig. 6a, notes p. 7](https://doi.org/10.1002/aelm.70569)")

| Measure | Ti/Al/Ni | Ti/Au |
| --- | ---: | ---: |
| Baseline noise (µV) | 3.04 ± 0.20 | 2.89 ± 0.13 |
| Peak spike amplitude (µV) | 139.7 ± 24.43 | 115.1 ± 23.81 |
| Sorted units per electrode | 2.57 ± 0.37 | 2.50 ± 0.56 |

The authors found no statistically significant difference in any of these measures. The results support Ti/Al/Ni as a candidate for this geometry, coating and acute recording setting. Longer observations would be needed to evaluate insulation and window edges during chronic implantation.

**Editorial note on the statistics.** [Figure 6b–d](https://doi.org/10.1002/aelm.70569) reports means ± standard errors of the mean. In table order, the respective sample sizes are 16/16, 18/15 and 7/6. The third row follows the unit definition in the caption of Fig. 6d. The corresponding p values are 0.5224, 0.4813 and 0.9150. The authors did not define an equivalence margin, so these tests cannot establish equivalence across conditions.

## Implications for our passive SOI probe

For the authors' process and pricing, [Supplementary Table S1](https://doi.org/10.1002/aelm.70569) puts the cost at approximately USD 217 per Ti/Al/Ni probe and USD 827 per Ti/Au probe. The aluminum version costs about 26% as much. For our process, I would repeat the calculation with local deposition charges, batch size, finishing costs and yield.

I would consider aluminum separately at three locations.

- **Insulated traces.** What is the resistance of the longest line? Can the passivation cover both its top and its sidewalls continuously?
- **Recording windows.** Which metal does the etch expose? During formation of a TiN or Pt site, will the aluminum contact a solution, and can the two metals form a reliable junction?
- **Bond pads.** Given the bonding and packaging method, which surface metal will maintain low contact resistance?

The most useful lesson for me is the order of the checks. I would start with trace continuity through processing and soaking, then measure site impedance and finally examine the recordings. That sequence helps locate a failure at a particular interface. The stack we choose will still depend on adhesion, window formation and post-processing on SOI.

*The panels in Yidi Sun’s notes are from Park et al. The original paper is available under [CC BY](https://creativecommons.org/licenses/by/4.0/).*

**Read alongside**　[The passive SOI probe study](/en/research/review/emerging-sensing-ics/passive-soi-microprobes/) compares site impedance and recording noise before and after gold plating. It provides another example of the difference between the site and the complete readout chain.
