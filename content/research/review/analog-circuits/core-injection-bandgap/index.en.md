---
type: lab-reading-note
original_note_language: zh
short_title: "A bandgap reference with sub-ranging core injection"
title: "Review notes on A 0.95-ppm/°C Voltage Reference With Second-Order Core-Injection Sub-Ranging Compensation"
reviewer: "Siyi Yuan"
authors: [siyi]
date: 2026-12-10
summary: "Two branches inject a negative correction at low temperatures and a positive correction at high temperatures. Ten samples averaged 0.95 ppm/°C from −60 to 85 °C, with a supply current of 29 μA at 27 °C."
tags: [Analog Circuit Review, Bandgap Reference, Temperature Compensation]
---

## What remains after first-order compensation?

A conventional bandgap reference (BGR) uses a voltage or current proportional to absolute temperature (PTAT) to compensate the negative temperature coefficient of the base–emitter voltage, V<sub>BE</sub>. Terms such as T ln(T) in V<sub>BE</sub> leave residual curvature after first-order compensation. Earlier second-order and sub-ranging methods can struggle with wide temperature ranges, sensitivity to process variation, or the power needed for on-chip heating.

Lv and colleagues start with a second-order BGR that has a shunt in the PTAT branch. They seek to reduce residual drift over a wide temperature range and make sub-ranging compensation less sensitive to process variation, without using a high-current heater.

## Operating principle

### Second-order compensation in the PTAT branch

![PTAT and CTAT branches in the bandgap core, with R₂ connected across Q₂.](figures/figure-01.png "[Lv et al., 2026](https://doi.org/10.1109/TCSII.2026.3681102), reproduced on p. 2 of the Chinese notes.")

Adding R₂ to the PTAT branch introduces a nonlinear current component. Changing R₂ therefore changes the second-order temperature dependence of I<sub>PTAT</sub>. The paper gives the implicit relationship

I<sub>PTAT</sub> = (V<sub>T</sub>/R₁) ln N + (V<sub>T</sub>/R₁) ln[I<sub>PTAT</sub> / (I<sub>PTAT</sub> − V<sub>BE2</sub>/R₂)].

A Taylor expansion yields the approximation

I<sub>PTAT</sub> ≈ (V<sub>T</sub> ln N)/R₁ + V<sub>BE2</sub>/(R₂ ln N).

The approximation shows the two components of the current. The paper uses the implicit equation and its derivatives to analyze the temperature coefficient (TC). The second-order core remains sensitive to process corners and leaves some temperature error across the full range.

### Sub-ranging injection into the core

![The blue branch applies the low-temperature correction and the red branch applies the high-temperature correction.](figures/figure-02.png "[Lv et al., 2026, Fig. 3](https://doi.org/10.1109/TCSII.2026.3681102).")

Two added branches adjust the output V<sup>∗</sup><sub>REF</sub> in three temperature ranges.

| Range | Output voltage |
|---|---|
| Low, T < T<sub>L</sub> | V<sub>REF</sub> + V<sub>L</sub>, with a negative correction |
| Middle, T<sub>L</sub> < T < T<sub>H</sub> | V<sub>REF</sub> |
| High, T > T<sub>H</sub> | V<sub>REF</sub> + V<sub>H</sub>, with a positive correction |

The high-temperature correction is V<sub>H</sub> = (R<sub>H</sub>/R<sub>S</sub>)(V<sub>REF</sub> − V<sub>BE2</sub>).

The low-temperature correction is V<sub>L</sub> = −[R<sub>L</sub>(R₅ + R<sub>H</sub>)]/[R<sub>S</sub>(R₃ + R<sub>L</sub>)] × (V<sub>BE</sub> − V<sub>REF</sub>).

Both corrections depend primarily on resistor ratios, which limits sensitivity to variations in absolute resistance. The simulations set the low and high thresholds at −35 °C and 45 °C. With compensation enabled, the output remains continuous at the transitions.

## Implementation and trimming

### Transistor-level circuit

![The BGR core, source-degenerated OTA, compensation mirrors and low- and high-temperature injection branches.](figures/figure-03.png "[Lv et al., 2026, Fig. 6](https://doi.org/10.1109/TCSII.2026.3681102).")

- R<sub>S</sub> sets the transconductance of the source-degenerated operational transconductance amplifier (OTA), which also detects the temperature ranges. The mirrors generate I<sub>L</sub> and I<sub>H</sub> for the low and high ranges.
- The low-temperature path uses a PMOS mirror. At the small correction voltages involved, an NMOS mirror could enter the deep triode region.
- Injecting the low-temperature current into the R₂ branch reduces the matching requirement on R₃ and R₄.
- R₃ and R₄ are each split into two sections, A and B, to lower the minimum supply voltage.

### Supporting circuits and trim sequence

| Technique | Purpose |
|---|---|
| 40 kHz chopping | Suppresses OTA input offset and 1/f noise |
| 10-bit resistor trim | Sets the BGR temperature coefficient. Separate mirror trimming sets the sub-ranging currents. |
| Startup circuit | Ensures reliable startup of the reference |

![Resistor trim network for TC1 and adjustable mirror for the low-temperature compensation current.](figures/figure-04.png "[Lv et al., 2026](https://doi.org/10.1109/TCSII.2026.3681102), reproduced on p. 5 of the Chinese notes.")

1. **Sub-ranging trim.** The currents are set by trimming current mirrors M₉ and M₁₁. Once selected, the same settings are used for every sample.
2. **Per-die TC1 trim.** R<sub>3B</sub> and R<sub>4B</sub> are adjusted together. Trim codes are swept at −20 °C and 85 °C for each die. The selected code minimizes the output voltage difference between these two temperatures.

## Measurements

Siyi Yuan compiled the table from the chip measurements reported in the [original IEEE TCAS II paper](https://doi.org/10.1109/TCSII.2026.3681102).

| Parameter | Result |
|---|---|
| Process and area | 65 nm CMOS, 0.09 mm² |
| Nominal output voltage | 0.65 V |
| Supply range | 1.2–1.8 V |
| Temperature range | −60 to 85 °C |
| Mean TC and standard deviation, 10 samples | 0.95 and 0.16 ppm/°C |
| TC range, 10 samples | 0.77–1.17 ppm/°C, worst case 1.17 ppm/°C |
| Supply current at 27 °C | 29 μA |
| Line regulation | 0.061 %/V |
| Low-frequency noise, 1–10 Hz | 9.4 μV |
| Output accuracy across temperature | ±0.32% (3σ) |

In the measurement illustrating the effect of core injection, enabling sub-ranging compensation reduced the TC from 3.58 to 0.84 ppm/°C. Across ten individually TC1-trimmed samples, the mean was 0.95 ppm/°C over the full range. The corresponding simulations after TC1 trimming gave 0.33 ppm/°C at the typical (TT) corner and 0.37 ppm/°C at the worst (FF) corner.

## Contributions and limitations

Injecting negative and positive corrections in the two outer temperature ranges reduces the residual error after second-order compensation. Setting the corrections by resistor ratios, and injecting the low-temperature current into the R₂ branch with a PMOS mirror, eases constraints on absolute resistance, device operating region and resistor matching. The 0.09 mm² design achieves a mean TC of 0.95 ppm/°C from −60 to 85 °C and draws 29 μA at 27 °C.

Measured TCs exceed some simulation results. The notes attribute much of this gap to process-model errors that shift the temperature thresholds. The worst measured sample reached 1.17 ppm/°C, above the 1 ppm/°C level. Calibration also requires selecting a common sub-ranging setting before trimming TC1 for each die. The authors identify trimming T<sub>L</sub> and T<sub>H</sub> as a possible way to correct threshold shifts.

## Comparison with sub-ranging on-chip heating

Siyi Yuan compiled this comparison from the conditions and results reported for the [self-heated design](https://doi.org/10.1109/JSSC.2025.3642879) and the [core-injection design](https://doi.org/10.1109/TCSII.2026.3681102).

| Parameter | Sub-ranging self-heating and second-order compensation (JSSC) | Sub-ranging core injection (TCAS II) |
|---|---|---|
| Compensation | On-chip heating at low temperature and second-order electrical compensation in the upper range | Negative injection at low temperature and positive injection at high temperature |
| Key circuits | Temperature-locked loop and heater | Source-degenerated OTA and compensation current mirrors |
| Measured range | −40 to 85 °C | −60 to 85 °C |
| Mean TC | 0.50 ppm/°C | 0.95 ppm/°C |
| Area | 0.12 mm² | 0.09 mm² |
| Room-temperature current | About 23 μA | 29 μA |
| Low-temperature heating | Up to about 81 mA of heater current at −40 °C | No on-chip heater required |

The self-heated design achieved a lower mean TC and drew substantial heater current at low temperatures. The core-injection design occupied less area and extended the lower test limit to −60 °C. A comparison therefore needs to account for the different test ranges and current requirements. For the derivation of the two injection voltages and the measurements before and after trimming, see [Lv et al.’s IEEE TCAS II paper](https://doi.org/10.1109/TCSII.2026.3681102).
