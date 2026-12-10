---
type: lab-reading-note
original_note_language: zh
short_title: "A bandgap reference with sub-ranging self-heating"
title: "Review notes on A 0.5-ppm/°C Voltage Reference With Sub-Ranging On-Chip Self-Heating and Second-Order Compensation in 65-nm CMOS"
reviewer: "Siyi Yuan"
authors: [siyi]
date: 2026-12-10
summary: "An on-chip heater holds the bandgap core near 10 °C in cold environments, while electrical compensation corrects curvature at higher temperatures. Fifteen samples averaged 0.50 ppm/°C from −40 to 85 °C."
tags: [Analog Circuit Review, Bandgap Reference, Temperature Compensation]
---

## What limits a conventional bandgap reference?

First-order temperature compensation leaves higher-order nonlinearity in a bandgap reference (BGR). Across a wide temperature range, the residual curvature can cause an appreciable change in output voltage. Second-order compensation reduces drift but has a limited effective range. Heating a chip over its full operating range can consume considerable power, while the crossover points of sub-ranging compensation can be sensitive to process variation.

## Two forms of compensation for two temperature ranges

![The two temperature ranges, the compensation used in each, and the measured mean temperature coefficient.](figures/figure-01.png "Summary diagram by Siyi Yuan, p. 1 of the Chinese notes, based on [Lv et al., 2026](https://doi.org/10.1109/JSSC.2025.3642879).")

### Holding the core near 10 °C in cold environments

![The temperature-locked loop, the planar heater layout and a cross-section through the metal layers.](figures/figure-02.png "[Lv et al., 2026, Fig. 8](https://doi.org/10.1109/JSSC.2025.3642879).")

When ambient temperature falls below 10 °C, the temperature-locked loop (TLL) compares the temperature-sensor voltage with a reference and drives the heater transistor. As the die warms up, the sensed voltage approaches the reference. Once the core reaches about 10 °C, negative feedback adjusts average heater power to balance the heat lost to the environment.

The core therefore stays close to 10 °C as ambient temperature varies from −40 to 10 °C. Heating only across this lower range reduces the power needed to keep the die at an elevated temperature throughout its operating range.

### Correcting electrical curvature in the upper range

![The bandgap core with its shunt resistor and heater loop. At higher temperatures, the core provides second-order compensation.](figures/figure-03.png "[Lv et al., 2026, Fig. 4](https://doi.org/10.1109/JSSC.2025.3642879).")

From 10 to 85 °C the circuit can rely on electrical compensation alone. A conventional BGR sums a current proportional to absolute temperature (PTAT) with a complementary-to-absolute-temperature (CTAT) current for first-order compensation. The added resistor R₂ changes the temperature dependence of the PTAT current and introduces a nonlinear component that counteracts the curvature of the base–emitter voltage.

![Implicit equation for I_PTAT including the current V_BE2/R₂ through the shunt.](figures/figure-04.png "[Lv et al., 2026](https://doi.org/10.1109/JSSC.2025.3642879), reproduced on p. 3 of the Chinese notes.")

The implicit relationship is I<sub>PTAT</sub> = (V<sub>T</sub>/R₁) ln N + (V<sub>T</sub>/R₁) ln[I<sub>PTAT</sub> / (I<sub>PTAT</sub> − V<sub>BE2</sub>/R₂)]. A Taylor expansion shows how R₂ affects the compensation current.

![Taylor approximation of the PTAT current.](figures/figure-05.png "[Lv et al., 2026, Eq. (8)](https://doi.org/10.1109/JSSC.2025.3642879).")

I<sub>PTAT</sub> ≈ (V<sub>T</sub> ln N)/R₁ + V<sub>BE2</sub>/(R₂ ln N).

![The two branch currents develop the reference voltage across R₅.](figures/figure-06.png "[Lv et al., 2026, Eq. (9)](https://doi.org/10.1109/JSSC.2025.3642879).")

V<sub>REF</sub> = (I<sub>PTAT</sub> + V<sub>BE1</sub>/R₃) R₅.

With suitable ratios of R₁, R₂ and R₃, the second-order temperature dependence of the PTAT current offsets higher-order nonlinearity in V<sub>BE</sub>. In simulations from 10 to 85 °C, the temperature coefficient (TC) fell from 3.05 ppm/°C with first-order compensation to 0.29 ppm/°C with second-order compensation.

## Transistor-level implementation

![Transistor-level schematic of the temperature sensor, bias circuitry, bandgap core and temperature-locked loop.](figures/figure-07.png "[Lv et al., 2026, Fig. 11](https://doi.org/10.1109/JSSC.2025.3642879).")

R₃ is divided into R<sub>3A</sub> and R<sub>3B</sub>, and R₄ into R<sub>4A</sub> and R<sub>4B</sub>. This reduces the minimum supply voltage set by the input operational transconductance amplifier (OTA) to 1.2 V.

### Startup

![Startup branch and internal node voltages during power-up.](figures/figure-08.png "[Lv et al., 2026](https://doi.org/10.1109/JSSC.2025.3642879), reproduced on p. 5 of the Chinese notes.")

### Mismatch, offset and trimming

| Technique | Purpose |
|---|---|
| Dynamic element matching (DEM) | Mitigates mismatch between current-mirror transistors |
| Chopping | Reduces OTA input offset |
| TC trim | Corrects process-induced TC variation using a 10-bit binary-weighted resistor network |

## Measurements

Siyi Yuan compiled the table from the chip measurements reported in the [original IEEE JSSC paper](https://doi.org/10.1109/JSSC.2025.3642879).

| Parameter | Result |
|---|---|
| Process | 65 nm CMOS |
| Chip area | 0.12 mm² |
| Reference output | 0.65 V |
| Supply range | 1.2–1.8 V |
| Operating temperature range | −40 to 85 °C |
| Best TC | 0.34 ppm/°C |
| Mean TC | 0.50 ppm/°C |
| Line regulation | 0.105 %/V |
| Low-frequency noise, 0.1–10 Hz | 9.6 μV |
| Number of samples | 15 |

## Contributions and limitations

1. **Compensation architecture.** Combining second-order electrical compensation with sub-ranging on-chip heating reduces higher-order drift over a wide ambient temperature range.
2. **Heater power.** The TLL drives the heater only at low ambient temperatures, reducing the power cost of thermal compensation.
3. **Accuracy and process compatibility.** The circuit uses substrate PNP transistors in a standard 65 nm CMOS process. DEM, chopping and TC trimming reduce the effects of mismatch and process variation.

The heater still draws 81 mA at −40 °C, and the power needed depends strongly on package thermal resistance. A temperature gradient between the heater and the core introduces additional error. Measurements cover the industrial range of −40 to 85 °C. Operation beyond that range remains to be verified. For the derivation of the compensated PTAT current and the conditions used to measure temperature drift, see [Lv et al.’s IEEE JSSC paper](https://doi.org/10.1109/JSSC.2025.3642879).
