---
type: lab-reading-note
original_note_language: zh
short_title: "Low-noise integrated circuits for in vivo neural interfaces"
title: "Dissertation review: Design of Low-Noise Integrated Circuits for In Vivo Neural Interfaces"
reviewer: "Jiajie Lao"
authors: [jiajie]
date: 2026-12-08
summary: "Jiajie Lao follows the signal from the electrode–tissue interface through the amplifier and two measured chips in Carolina Mora Lopez’s dissertation on neural recording."
tags: [Neural Interface Review, Neural Recording, Neural Probe, CMOS]
---

## What the thesis sets out to do

Carolina Mora Lopez designs and tests low-power, low-noise CMOS circuits for simultaneous, high-fidelity recording of neural activity on many channels. She examines how to make the readout configurable while reducing its noise, area and power. The work culminates in an active neural probe in which the electrodes and readout share a substrate. This improves the recording while limiting damage to the surrounding tissue.

## A note to the reader

I wrote these notes with two purposes in mind.

1. I wanted to organize the technical material. I kept some of the background review even where it falls outside the thesis author’s own research contribution. Readers can choose which topics to examine closely and which to skim.

2. Because this is a dissertation, I learned as much from the structure of the argument and the introduction as I did from the circuits. I have kept the chapter order and interspersed my own observations on the reading and on writing a dissertation. These comments are set apart in the text.

## 1 Introduction

### 1.1 Motivation and background

- Hundreds of millions of people worldwide are affected by conditions such as visual or hearing impairment, Parkinson’s disease, epilepsy and dementia. The cost of care is substantial. <em class="reading-annotation">The thesis brings together a great deal of survey data here. It reminded me how important it is to look up the evidence and give actual figures when explaining the motivation for a study.</em>

![Neurological conditions and the functions they affect](figures/figure-01.png "[Mora Lopez, 2012, Fig. 1.1, p. 12](https://lirias.kuleuven.be/1732726). Adapted in the thesis from an illustration in John Horgan’s [The Bionic Age Begins](https://www.vis.caltech.edu/documents/9132/discover10_05.pdf) (2005, thesis ref. 7). The statistics come from the World Health Organization and the Parkinson’s Disease Foundation (refs. 1–5).")

- A neural implant is a medical device that interfaces with a specific neural structure, such as the cortex or hippocampus, to stimulate or record from individual neurons or neuronal populations, or to do both.

- The thesis distinguishes three types of implant.

    1. Sensory prostheses, such as cochlear and retinal implants, collect information through sensors and convert it into electrical stimuli to restore a particular sense.

    2. Brain pacemakers include deep brain stimulation (DBS) devices used for conditions such as Parkinson’s disease and investigated for depression. Most systems discussed in the thesis operated open loop, although closed-loop designs were emerging.

    3. Brain–computer interfaces (BCIs) provide a direct communication channel between the brain and an external device. One application is restoring motor function by controlling a robotic arm. Interfaces may be invasive, partially invasive or noninvasive.

    > After introducing the definition and categories, the author traces how implants developed. When reviewing a field, I think it is worth explaining how the technology got to its present form.

- At the time of the thesis, long-term stability, biocompatibility and electrode density were still difficult to achieve together. Signal extraction needed improvement, and wireless transmission consumed considerable power. Successful demonstrations often involved short recording periods or limited numbers of electrodes.

> Sections 1.2–1.4 describe the three types of implant in detail. On a first pass, readers may want to concentrate on the type that interests them most.

### 1.2 Sensory prostheses

- A sensory prosthesis uses electronics to restore an impaired sense, such as hearing, sight or touch.

- Its main elements are a sensor, a processing unit that amplifies and filters the signal and extracts features, and an electrical stimulation system.

![Sensing, signal processing and neural stimulation in a sensory prosthesis](figures/figure-02.png "[Mora Lopez, 2012, Fig. 1.2, p. 14](https://lirias.kuleuven.be/1732726)")

- The devices described typically operated open loop, without a feedback signal from the brain.

- Three central challenges are:

    - accurately sensing the external information that the person cannot perceive;

    - understanding and reproducing the neural code by which a healthy sensory organ conveys that information;

    - identifying a stimulation site that can be reached safely.

#### 1. Auditory prostheses

- The site of stimulation distinguishes cochlear implants (CIs), auditory brainstem implants (ABIs) and auditory midbrain implants (AMIs).

- The cochlear implant was the most widely commercialized and clinically established neural prosthesis discussed in the thesis.

- A cochlear implant has five main components.

    - A microphone picks up external sounds.

    - A speech processor conditions the signal and separates it into components.

    - A transmitter sends the processed signal across the skin through electromagnetic induction.

    - A receiver/stimulator converts the signal into electrical pulses and delivers them to the electrodes through an internal lead.

    - An electrode array in the scala tympani stimulates auditory neurons in the inner ear.

- The number of electrodes is limited, and current spreads through the tissue. Crosstalk between electrodes reduces neural selectivity and limits how faithfully sound can be perceived.

- Research directions include placing electrodes closer to neurons, lowering power, making the entire device implantable, introducing feedback and improving stimulation algorithms.

#### 2. Visual prostheses

- In the period covered by the thesis, visual prostheses were experimental. Retinal prostheses target retinal ganglion cells or photoreceptors, while cortical visual prostheses target the visual cortex.

- Major challenges include:

    - increasing spatial resolution by increasing the electrode count;

    - reducing tissue damage after implantation;

    - improving long-term device stability;

    - developing algorithms that map images efficiently into electrical pulses.

### 1.3 Brain pacemakers

- Brain pacemakers deliver stimulation for neurological or psychiatric conditions. The thesis discusses Parkinson’s disease, essential tremor, obsessive–compulsive disorder, epilepsy and major depression.

- A system contains three main components.

    1. An external portable programmer communicates with the implant by telemetry.

    2. A control unit implanted in the chest generates and regulates the stimulation pulses.

    3. An electrode array delivers the pulses to the target in the brain.

![Programmable control and stimulation pathways in a brain pacemaker](figures/figure-03.png "[Mora Lopez, 2012, Fig. 1.3, p. 17](https://lirias.kuleuven.be/1732726)")

- Conventional devices operated open loop. Clinicians adjusted the amplitude, pulse width and frequency during or after surgery, largely by trial and observation.

- Directions for development include:

    - closing the loop by using electrophysiological recordings to adjust stimulation in real time;

    - reducing surgical risk, matching stimulation parameters to the anatomy of the target and integrating recording functions capable of supporting more complex feedback.

### 1.4 Brain–computer interfaces

- A BCI measures activity in the central nervous system and translates it into an artificial output that replaces, restores or augments a natural function, most often movement.

- BCIs commonly operate in a closed loop. Their main components are:

    1. an implanted or wearable sensor, such as an electrode array;

    2. a processing unit that analyzes the signal, extracts features and translates them into commands;

    3. a device that acts on those commands, such as a robotic arm, an exoskeleton, a computer cursor or a speech processor.

![A BCI acquiring and processing neural signals to control an external device](figures/figure-04.png "[Mora Lopez, 2012, Fig. 1.4, p. 19](https://lirias.kuleuven.be/1732726)")

- Recording approaches differ in how they access the signal.

    - Invasive arrays enter the brain and offer high signal quality at greater risk.

    - Partially invasive systems record electrocorticography (ECoG) from the cortical surface.

    - Noninvasive systems can use electroencephalography (EEG) recorded through scalp electrodes.

- The thesis identifies several challenges.

    - Electrode arrays must be safe and reliable enough to acquire high-quality signals over long periods.

    - Existing algorithms recover only part of the useful information in the neural signals.

    - Learning algorithms must allow the brain to adapt to interaction with the device.

    - Noninvasive recordings have limited resolution. Invasive devices can damage tissue, and the electrodes have a finite lifetime.

    - Further challenges include the power consumed by wireless transmission, implant miniaturization and real-time processing of signals from many neurons.

### 1.5 Scope of the thesis

> An introduction can present a broad field, but it should eventually define the actual scope of the thesis. That scope may be a small part of the field introduced.

- The aim is to design low-power, low-noise CMOS readout circuits that accurately record action potentials (APs) and local field potentials (LFPs).

- As electrodes become smaller and more densely spaced, the circuits must meet tighter constraints on size, noise and power while remaining programmable and handling a larger volume of data.

- The thesis makes two main contributions.

    - Configurable amplification and filtering separate different types of neural signals in real time.

    - Integrating the readout with a multielectrode array reduces parasitic effects and packaging difficulties.

    - *Scope.* The thesis emphasizes acquiring complete analog waveforms in real time. On-chip compression methods such as spike detection lie outside its scope.

## 2 Neural recording devices

This chapter reviews the characteristics of neural signals, existing neural probes and the state of integrated readout circuits at the time of the thesis.

### 2.1 Introduction

- Neuroscientists need interfaces capable of monitoring large numbers of neurons at once.

- A typical device pairs a neural probe with an integrated readout circuit that amplifies and processes the signals and transmits them to an external system.

- Three design trends are to reduce size and power while maintaining spatial and temporal resolution, to reduce tethering through flexible cables or wireless links, and to process signals on the chip to reduce noise pickup and preserve signal integrity.

> The introduction also explains the organization of the chapter and what to expect in each section.

### 2.2 The nature of neural signals

- An action potential, or spike, is a transient change in membrane potential that lasts about 1–5 ms and briefly reverses its polarity. It arises from changes in membrane permeability to Na⁺ and K⁺. During in vivo recordings, spike amplitude falls rapidly with distance. Electrode size also matters because a larger recording surface averages the signal.

![Action-potential waveforms recorded inside and outside a cell](figures/figure-05.png "[Mora Lopez, 2012, Fig. 2.1, p. 24](https://lirias.kuleuven.be/1732726). Adapted in the thesis from [Siggins and Gruol](https://onlinelibrary.wiley.com/doi/10.1002/cphy.cp010401/full) (thesis ref. 82).")

- Different recording locations sample different activity.

    - Scalp electrodes record EEG.

    - Electrodes on the cortical surface record ECoG.

    - An extracellular electrode within brain tissue records LFPs associated with currents flowing near the electrode, typically within about 0.1–1 mm.

    - The high-frequency AP component can resolve individual neurons.

![Recording sites for EEG, ECoG, local field potentials and action potentials](figures/figure-06.png "[Mora Lopez, 2012, Fig. 2.2, p. 25](https://lirias.kuleuven.be/1732726). Adapted in the thesis from [Leuthardt et al.](https://pubmed.ncbi.nlm.nih.gov/19569892/) (2009, thesis ref. 85).")

- Signal properties set the design requirements.

    - Amplitudes range from microvolts to millivolts.

    - Examples include EEG at 1–100 Hz, LFPs at 1–300 Hz and APs at 300–10,000 Hz. Neural activity also includes the delta, theta, alpha, beta and gamma frequency bands.

      ![Amplitude and frequency ranges of the different neural signals](figures/figure-07.png "[Mora Lopez, 2012, Fig. 2.3, p. 26](https://lirias.kuleuven.be/1732726)")

    - High signal-to-noise ratio (SNR) requires very low input-referred noise. A large DC offset must also be rejected by high-pass filtering with a very low cutoff.

    - The thesis concentrates on recording APs and LFPs with implanted planar microelectrodes.

### 2.3 Neural probes for in vivo recording

> Electrical probes are the main subject of this thesis.

#### 2.3.1 Electrical neural probes

##### Cross-sectional area coefficient (CSAC)

The CSAC describes the cross-sectional tissue footprint per recording electrode. It is defined by the following equation.

![The probe shank’s cross-sectional area divided by the number of electrodes on that shank](figures/figure-08.png "[Mora Lopez, 2012, Eq. 2.1, p. 28](https://lirias.kuleuven.be/1732726)")

Here, A<sub>cs</sub> is the shank’s cross-sectional area in µm² and N<sub>elec</sub> is the number of electrodes on the shank.

##### Metal probes

Examples include platinum–iridium and tungsten wires. They are simple and inexpensive to fabricate, but only the tips record signals, which makes dense arrays difficult to achieve.

![Metal neural probes and electrode arrays, shown in photographs and scanning electron micrographs](figures/figure-09.png "[Mora Lopez, 2012, Fig. 2.4, p. 31](https://lirias.kuleuven.be/1732726). The thesis credits panel (a) to [Musallam et al.](https://doi.org/10.1016/j.jneumeth.2006.09.005), (b) to [Xu et al.](https://www.sciencedirect.com/science/article/abs/pii/S092442470100766X) and (c) to [Motta and Judy](https://doi.org/10.1109/TBME.2005.845225) (refs. 95–97).")

##### Silicon probes

Silicon micromachining provides precision and high electrode density. It accommodates complex geometries, including multishank and three-dimensional arrays. The precision and repeatability of fabrication also make automation and low-cost production at scale possible.

- *Utah array.* The design described has 100 silicon needles up to 1.5 mm long. The needles penetrate the tissue perpendicular to its surface.

- *Michigan probes.* Two- and three-dimensional arrays can have up to 54 sites per shank in the examples discussed. Some integrate CMOS circuitry to form active probes.

- *imec/IMTEK probes.* Commercial CMOS processing is followed by micromachining to shape the probe and define the recording sites. CMOS switches on the shank connect eight of 256 electrodes to external recording circuits. Dense placement improves spatial resolution, and the recording targets can be selected along the shank after implantation.

![Silicon microelectrode arrays and active neural probes](figures/figure-10.png "[Mora Lopez, 2012, Fig. 2.5, p. 33](https://lirias.kuleuven.be/1732726). Panel sources cited in the thesis: (a) [Campbell et al.](https://doi.org/10.1109/10.83588), (b) [Wise et al.](https://doi.org/10.1109/JPROC.2008.922564), (c) [Torfs et al.](https://doi.org/10.1109/TBCAS.2011.2162840), (d) [Norlin et al.](https://doi.org/10.1088/0960-1317/12/4/312) and [Kindlundh et al.](https://doi.org/10.1016/j.snb.2003.10.009) (refs. 98, 92, 105, 107 and 117).")

Silicon-on-insulator (SOI) processing can produce thin probes of precisely controlled thickness. The buried insulating layer, usually SiO₂, acts as an etch stop, so the final thickness is set by the silicon device layer. SOI wafers and the associated fabrication can add cost.

##### Polymer probes

Polyimide, parylene and SU-8 are examples. Flexible, biocompatible probes can reduce damage from brain micromotion. Their flexibility also makes them prone to buckling during insertion, so they may need an insertion aid.

![Flexible polymer neural probes and insertion aids](figures/figure-11.png "[Mora Lopez, 2012, Fig. 2.6, p. 35](https://lirias.kuleuven.be/1732726). For panel (a), the thesis lists [Y.-C. Chen et al.](https://doi.org/10.1088/1741-2560/8/3/034001) as ref. 113. The scanning electron micrograph labelled ‘PEG Microchannel’ is credited to [C.-H. Chen et al., Lab on a Chip (2011)](https://doi.org/10.1039/C0LC00718H) in [Kim et al., Sensors (2019), Fig. 3B](https://www.mdpi.com/1424-8220/19/5/1069#fig_body_display_sensors-19-01069-f003). For panel (b), the thesis credits [Mercanzini et al.](https://doi.org/10.1016/j.sna.2007.07.027) (ref. 114).")

##### Two challenges for implantable electrical probes

- Increase recording yield by producing larger arrays with higher spatial resolution.

- Minimize tissue response and damage by making implants smaller and using materials suitable for long-term contact with tissue.

#### 2.3.2 Chemical and microfluidic neural probes

- Integrated microsensors can detect changes in neurotransmitters, pH or glucose. Some probes also contain microfluidic channels for drug delivery or electrodes for electrical recording.

- Microfluidic channels fabricated in silicon or in polymers such as parylene and SU-8 can deliver drugs, genes or cells.

#### 2.3.3 Optical neural probes

- The rise of optogenetics motivated probes that can stimulate optically while recording electrically.

- Optogenetics and optical stimulation allow researchers to influence neural processing on the scale of individual spikes and synaptic events.

- Neurons that express light-sensitive membrane channels or pumps can respond to optical stimulation.

- The thesis outlines several advantages of optical stimulation:

    - genetic targeting gives access to particular cell types;

    - the wavelength of light and the choice of light-sensitive protein can determine whether stimulation excites, inhibits or initiates a biochemical process;

    - optical power density gives fine control over the stimulus;

    - it may be possible to record electrically during stimulation without the artifacts produced by an electrical stimulus.

- Early designs attached an optical fiber to a silicon probe. Later designs fabricated polymer waveguides directly on the probe for multisite light delivery and simultaneous electrical recording.

### 2.4 Integrated circuits for neural recording

The central problem is to handle many parallel data streams on a limited power and area budget.

#### 2.4.1 Neural recording system architectures

- The physical arrangement of the system can take several forms.

    - *Merged.* The entire system is integrated in the implant. This improves immunity to interference but increases its size.

    - *Mixed.* The amplifier sits near the probe and the remaining electronics are external. The thesis uses this approach.

    - *Distributed.* The probe and the readout circuits are separate. Longer cables are susceptible to noise pickup.

![Merged, mixed and distributed neural-interface architectures](figures/figure-12.png "[Mora Lopez, 2012, Fig. 2.7, p. 39](https://lirias.kuleuven.be/1732726). Adapted in the thesis from [Jochum, Denison and Wolf](https://doi.org/10.1088/1741-2560/6/1/012001) (2009, thesis ref. 145).")

Three on-chip readout arrangements are illustrated.

- *Figure 2.8a.* An analog multiplexer combines the channels ahead of a shared high-speed ADC. The output buffer consumes considerable power.

- *Figure 2.8b.* A low-speed ADC in each channel precedes digital multiplexing. This eliminates the shared analog buffer and reduces crosstalk at the expense of area.

- *Figure 2.8c.* Analog multiplexing is followed by analog transmission. This uses the least area and power of the three arrangements and is especially susceptible to crosstalk.

![Electrophysiological readout architectures using analog multiplexing, digital multiplexing or analog transmission](figures/figure-13.png "[Mora Lopez, 2012, Fig. 2.8, p. 40](https://lirias.kuleuven.be/1732726). Adapted in the thesis from [Benoit Gosselin](https://doi.org/10.3390/s110504572) (2011, thesis ref. 77).")

#### 2.4.2 Neural amplifiers

- The designer must consider noise, power dissipation, offset, common-mode rejection ratio (CMRR), overall gain and area.

- Examples include current-mirror, two-stage, folded-cascode and telescopic-cascode operational transconductance amplifiers (OTAs), the fully differential self-biased OTA of Chae and colleagues (reference 69 in the thesis), and source-degenerated folded cascodes. Closed-loop operation with capacitive feedback is common.

- Noise comes from the electrode and its interface with brain tissue, and from thermal and flicker noise in the OTA and the other active and passive components. The amplifier’s input-referred noise should remain below the electrode noise.

- The ideal OTA input-referred noise can be estimated as follows.

![Ideal input-referred OTA noise as a function of bias current and amplifier bandwidth](figures/figure-14.png "[Mora Lopez, 2012, Eq. 2.2, p. 43](https://lirias.kuleuven.be/1732726). The thesis attributes this estimate to [Wattanapanitch, Fee and Sarpeshkar](https://doi.org/10.1109/TBCAS.2007.907868) (2007, ref. 149).")

Here k is Boltzmann’s constant, T is absolute temperature, U<sub>T</sub> is thermal voltage, κ is the subthreshold gate-coupling coefficient, I<sub>D</sub> is the nominal current in each input transistor, and BW is the amplifier’s −3 dB bandwidth.

- Two efficiency metrics are useful.

    - The noise efficiency factor (NEF) relates the design’s noise, current consumption and bandwidth to those of a reference bipolar junction transistor amplifier.

      ![Noise efficiency factor as a function of input-referred noise, total current and bandwidth](figures/figure-15.png "[Mora Lopez, 2012, Eq. 2.3, p. 44](https://lirias.kuleuven.be/1732726). The thesis cites the noise efficiency factor of [Steyaert and Sansen](https://doi.org/10.1109/JSSC.1987.1052869) (1987, ref. 151).")

    - The power efficiency factor (PEF) also accounts for differences in supply voltage.

![The power efficiency factor equals the square of the noise efficiency factor times the supply voltage](figures/figure-16.png "[Mora Lopez, 2012, Eq. 2.5, p. 45](https://lirias.kuleuven.be/1732726). The thesis credits this metric to [Muller, Gambini and Rabaey](https://doi.org/10.1109/ISSCC.2011.5746328) (2011, ref. 142).")

#### 2.4.3 Filtering techniques

- The goal is to suppress DC offset with an on-chip high-pass cutoff as low as the millihertz range while using little area.

- Figure 2.9 compares four active high-pass architectures: (a) capacitive coupling to a high resistance, (b) capacitive coupling with a closed-loop OTA, the most common option, (c) subtraction of a low-pass signal in the forward path, and (d) subtraction through a low-pass feedback path.

![Four ways to implement high-pass filtering in a neural amplifier](figures/figure-17.png "[Mora Lopez, 2012, Fig. 2.9, p. 46](https://lirias.kuleuven.be/1732726). Adapted in the thesis from [Jochum, Denison and Wolf](https://doi.org/10.1088/1741-2560/6/1/012001) (2009, thesis ref. 145).")

- Teraohm resistances can be realized using a MOS transistor in weak inversion, a MOS–bipolar pseudoresistor of the type described by Harrison, or an OTA at an extremely low bias current. MOS pseudoresistors are nonlinear and sensitive to process variation. Harrison’s approach was widely used in the designs reviewed.

#### 2.4.4 Programmable gain amplifiers

- APs and LFPs differ greatly in frequency and amplitude, with signal amplitudes spanning roughly 60 µV to 20 mV. A shared ADC therefore requires a carefully chosen gain range.

- A closed-loop OTA can set its gain with a programmable resistor or capacitor array. Digitally programmable arrays can occupy a considerable area, so one PGA is often shared after multiplexing.

#### 2.4.5 Analog-to-digital converters

- The successive-approximation-register (SAR) ADC was a popular choice for neural interfaces in this survey because of its favorable energy per conversion step and moderate resolution.

- Quantization noise degrades SNR. The resolution therefore has to be chosen together with the power budget.

### 2.5 Challenges in neural recording

1. Materials and dimensions. Smaller probes and biocompatible, low-impedance electrodes that remain stable over time are needed to reduce tissue damage.

2. High-density integration. Shank width limits the number of conventional interconnects. An active probe must fit its low-noise amplifiers in a much smaller area.

3. Power and heat. Fully implanted devices must limit tissue heating. The thesis uses a temperature-rise criterion below 1 °C.

4. Signal processing and transmission. The thesis targets complete waveforms in real time. On-chip compression could reduce the power needed for future data links.

### 2.6 Summary

- Neural signals combine a wide dynamic range and bandwidth with low amplitudes. Together these properties place tight constraints on the readout.

- The amplifier, filters, PGA and ADC all involve trade-offs between noise, power and area.

- Increasing the number of neurons that can be recorded simultaneously requires dense electrodes and compact, low-power readout circuits on a single substrate. This active probe is the central subject of the thesis.

## 3 The electrode–tissue interface during neural recording

### Quantities used in this chapter

**Double-layer capacitance (C<sub>dl</sub>).** A metal immersed in an electrolyte develops an interfacial potential as charge is distributed unevenly on either side. The double layer can be approximated as a parallel-plate capacitor.

**Constant-phase element (CPE).** Its equivalent resistive and capacitive components decrease with frequency. A finite network of ideal resistors and capacitors cannot reproduce its behavior exactly.

**Charge-transfer resistance (R<sub>ct</sub>).** This represents charge transfer in electrochemical reactions at the interface.

**Series or bulk resistance (R<sub>b</sub>).** This includes the resistance of the lead and the electrolyte or tissue.

**Warburg impedance (W).** Diffusion of ions toward or away from the interface during a faradaic process gives rise to a frequency-dependent impedance with constant phase. Its magnitude tends to infinity as the frequency approaches zero.

**Pseudocapacitance (C<sub>ϕ</sub>).** This represents capacitive behavior associated with faradaic processes at the electrode.

**Shunt capacitance (C<sub>sh</sub>).** Device insulation and the experimental setup contribute stray capacitance.

### 3.1 Introduction

- Signal quality, expressed as SNR, and long-term recording stability depend on several factors:

    - the distance between the electrode and the neuron;

    - the electrode surface area;

    - the electrode–tissue interface impedance;

    - the extent of insertion trauma, including edema, and the foreign-body response, including encapsulation. <em class="reading-annotation">I knew “encapsulation” primarily as an electronics packaging term and initially wondered how to read it here. The chapter later describes the tissue that forms around the electrode.</em>

    - the bandwidth used by the recording system.

- There is a trade-off between selectivity and sensitivity.

    Selectivity is the ability to preferentially record signals from a target population while rejecting activity from other neural sources.

    Sensitivity is the ability to preserve AP information and record a high-quality signal with little loss.

    - A small electrode has good spatial selectivity for a nearby cell. Its small surface area also gives it a high impedance, which increases thermal noise and susceptibility to interference.

    - A larger electrode has lower impedance, but spatial averaging over its surface can reduce the signal amplitude.

- After long-term implantation, relatively poorly conducting tissue can form around the electrode as part of the foreign-body response. This increases impedance and noise and can eventually make APs difficult to detect.

- By modeling the impedance and noise of the electrode–tissue interface, the chapter establishes what input impedance and noise specifications a neural amplifier needs.

### 3.2 Impedance models of the electrode–tissue interface

- Methods discussed for lowering the interface impedance include:

    - optimizing the electrode’s dimensions, shape and surface texture;

    - depositing metals or special coatings on its surface;

    - increasing the effective surface area using materials such as poly(3,4-ethylenedioxythiophene) (PEDOT) and carbon nanotubes (CNTs);

    - improving insertion procedures to minimize initial tissue trauma;

    - delivering anti-inflammatory drugs locally to reduce the tissue reaction.

- Four common impedance models use the quantities defined earlier.

  ![Four interface models using capacitors, constant-phase elements, charge-transfer resistance and diffusion elements](figures/figure-18.png "[Mora Lopez, 2012, Fig. 3.1, p. 58](https://lirias.kuleuven.be/1732726)")

    - The ideal model treats the double-layer capacitance as a parallel-plate capacitor.

    - The nonideal model uses a CPE to capture the frequency dependence of the interface capacitance.

    - A more detailed model includes R<sub>ct</sub> for electrochemical charge transfer and R<sub>b</sub> for lead and electrolyte resistance.

    - A faradaic diffusion model adds a Warburg impedance to represent low-frequency ion diffusion.

- Electrochemical impedance spectroscopy (EIS) uses a three-electrode system to measure impedance from 1 Hz to 100 kHz in this work.

- The fitted model includes C<sub>ϕ</sub>, R<sub>ct</sub>, C<sub>dl</sub>, R<sub>b</sub> and the parasitic shunt capacitance C<sub>sh</sub>.

![Interface impedance model including pseudocapacitance, double-layer capacitance and parasitic shunt capacitance](figures/figure-19.png "[Mora Lopez, 2012, Fig. 3.2, p. 60](https://lirias.kuleuven.be/1732726)")

- Findings from the measurements:

    - Platinum (Pt) and titanium nitride (TiN) electrodes with diameters of 5, 10, 25 and 50 µm were characterized.

      ![Measured impedance spectra of Pt and TiN electrodes of different diameters](figures/figure-20.png "[Mora Lopez, 2012, Fig. 3.3, p. 61](https://lirias.kuleuven.be/1732726)")

    - Smaller electrodes had higher impedance. At intermediate frequencies, all electrodes showed a predominantly capacitive response: impedance fell approximately in inverse proportion to frequency. At 1 kHz, the TiN electrodes had slightly higher impedance than the Pt electrodes.

### 3.3 Noise model of the electrode–tissue interface

- The total noise budget has four contributions.

  ![Total system noise variance from biological, electrode, tissue and circuit noise](figures/figure-21.png "[Mora Lopez, 2012, Eq. 3.3, p. 64](https://lirias.kuleuven.be/1732726)")

  ![Equivalent noise model of the electrode, tissue and recording front end](figures/figure-22.png "[Mora Lopez, 2012, Fig. 3.4, p. 63](https://lirias.kuleuven.be/1732726)")

    1. Tissue noise (V<sub>n,tissue</sub>) is thermal noise from the bulk resistance R<sub>b</sub>, which represents the solution or tissue, including encapsulating tissue.

       ![Thermal noise from the tissue resistance as a function of temperature, resistance and bandwidth](figures/figure-23.png "[Mora Lopez, 2012, Eq. 3.1, p. 63](https://lirias.kuleuven.be/1732726). For the flat-disc expression, the thesis cites Hassibi et al., *Comprehensive Study of Noise Processes in Electrode Electrolyte Interfaces* (2004), and West and Newman, *Current Distributions on Recessed Electrodes* (1991), refs. 181 and 188.")

    2. Electrode noise (V<sub>n,elec</sub>) is the thermal noise of R<sub>ct</sub>, low-pass filtered by R<sub>ct</sub> and C<sub>dl</sub>.

       ![Electrode thermal noise integrated over the measurement bandwidth](figures/figure-24.png "[Mora Lopez, 2012, Eq. 3.2, p. 64](https://lirias.kuleuven.be/1732726). The thesis cites [Yang et al.](https://proceedings.neurips.cc/paper/2009/file/8e296a067a37563370ded05f5a3bf3ec-Paper.pdf) (2009) and B. Razavi, *Design of Analog CMOS Integrated Circuits* (2001), refs. 176 and 189.")

    3. Circuit noise (V<sub>n,circ</sub>) is the amplifier’s input-referred thermal and flicker noise.

    4. Biological noise (V<sub>n,neu</sub>) is background activity from more distant neurons, usually with a 1/f<sup>x</sup> frequency dependence.

- For a small, high-impedance electrode, the electrode impedance Z<sub>elec</sub> forms a voltage divider with the amplifier input impedance Z<sub>in</sub> and the parasitic shunt impedance Z<sub>sh</sub>. The attenuation factor β applies to both the signal and the noise contributions originating ahead of the amplifier.

![Squared attenuation factor set by the electrode, amplifier input and shunt impedances](figures/figure-25.png "[Mora Lopez, 2012, Eq. 3.4, p. 64](https://lirias.kuleuven.be/1732726)")

#### 3.3.1 In vitro noise predictions and measurements

- The thesis gives the test conditions, procedures and data-analysis methods.

- Figures 3.5 and 3.6 compare the predictions and measurements.

    - Smaller electrodes had higher impedance and higher noise.

    - For the larger Pt electrodes (50 and 25 µm), circuit noise and electrolyte thermal noise dominated.

    - As Pt electrode size decreased, the electrode’s own noise began to dominate.

    - For TiN, electrode noise dominated across the sizes tested. The other contributions were small in comparison.

    - The predicted noise agreed closely with the measurements.

#### 3.3.2 In vivo noise predictions and measurements

- Recordings in the hippocampus of an anesthetized rat were compared before and after euthanasia. The cessation of brain activity allowed the biological noise contribution to be estimated. The thesis gives the experimental details.

- Figures 3.7 and 3.10 compare predictions with measurements.

    - Noise was higher in vivo than in vitro. Tissue had a higher resistivity (about 300 Ω·cm versus 62.5 Ω·cm for phosphate-buffered saline), and the tissue temperature was higher (37 °C).

    - The biological noise measured with 50 and 25 µm Pt electrodes was 0.94 and 1.43 µV rms, respectively. The corresponding values for TiN were 0.99 and 1.06 µV rms. As the electrode area decreased, it averaged over less tissue, and the measured biological noise increased.

    - The model agreed well with the in vivo results.

### 3.4 What the noise model means for circuit design

After testing the model against measurements, the author draws three conclusions for neural-amplifier design.

1. With a low-impedance electrode, electronic noise makes a substantial contribution. Reducing the amplifier’s input-referred noise is a priority.

2. With a high-impedance electrode, electrode thermal noise can dominate. There is then room to relax the amplifier noise specification in exchange for less area or power.

3. To avoid excessive signal attenuation, the amplifier input impedance should be at least ten times the electrode impedance.

## 4 A 16-channel programmable system for recording neural activity

> After surveying the probes and interfaces, the thesis turns to its own designs. I read this first chip as a way to test ideas that the author revisits and improves in Chapter 5.

> I especially recommend reading the original circuit sections. The explanations of why a particular topology was chosen and how conflicting specifications were weighed are among my favorite parts of the thesis.

### 4.1 Introduction

- Neural recordings contain both high-frequency APs (300–6,000 Hz here) and low-frequency LFPs (1–200 Hz). Recording both helps relate neural firing to network activity, including synaptic input.

- APs of 60–1,000 µV and LFPs of 1–10 mV require different gains and filters. A multichannel interface must record in parallel while allowing each channel to be programmed independently.

- The chapter describes a low-noise, highly configurable 16-channel ASIC with high-order filtering and sufficient temporal resolution for in vitro and in vivo recording. It has an analog output and uses external acquisition equipment for digitization.

### 4.2 Architecture and circuit design

- The system contains the following blocks.

  ![Channels, multiplexer and output buffer in the 16-channel programmable recording system](figures/figure-26.png "[Mora Lopez, 2012, Fig. 4.1, p. 75](https://lirias.kuleuven.be/1732726)")

    - Sixteen AC-coupled, fully differential input channels provide high common-mode and power-supply rejection.

    - Four gain stages per channel provide eight programmable gain settings from 100 to 6,000 and fourth-order bandpass filtering.

    - A 16:1 time-division analog multiplexer selects the channel for output.

    - A 112-bit serial-in, parallel-out shift register provides digital control.

    - A buffer drives the analog output.

#### 4.2.1 Preamplifier

- A fully differential folded-cascode OTA gives a fixed closed-loop gain of 50.

![Fully differential folded-cascode preamplifier](figures/figure-27.png "[Mora Lopez, 2012, Fig. 4.2(a), p. 77](https://lirias.kuleuven.be/1732726)")

- Noise design. <em class="reading-annotation">Section 4.2.1 of the thesis works through the noise analysis in unusually useful detail. I recommend reading it directly.</em>

    - The design involves several trade-offs.

        - Lower noise calls for high transconductance in M1–M2 and low transconductance in M4–M5 and M10–M11. Increasing transistor area reduces flicker noise at the cost of silicon area.

        - Enlarging M1–M2 also increases the input parasitic capacitance C<sub>p,in</sub>. The pair has to be sized with the effect on overall input-referred noise in mind.

        - Raising the input pair’s drain current increases transconductance and improves noise performance but consumes more power.

        - Obtaining low transconductance in M4–M5 and M10–M11 at the chosen currents requires larger overdrive voltages, reducing output swing. This matters less in the first stage, where signal amplitudes are small.

    - The PMOS input pair M1–M2 operates in weak inversion to maximize transconductance efficiency, g<sub>m</sub>/I<sub>D</sub>.

    - Load devices M4–M5 and M10–M11 operate in strong inversion to limit their noise contribution.

    - The transistor areas are made as large as practical to reduce 1/f noise.

- Table 4.I lists the resulting device choices.

- Simulations gave an open-loop gain of 105 dB, input-referred noise of 1.9 µV rms and a current of 20 µA per preamplifier.

- Continuous-time common-mode feedback (CMFB) stabilizes the common-mode output voltage.

![Continuous-time common-mode feedback for the fully differential amplifier](figures/figure-28.png "[Mora Lopez, 2012, Fig. 4.2(b), p. 77](https://lirias.kuleuven.be/1732726). The thesis credits the common-mode feedback circuit in panel (b) to [Hernandez-Garduno and Silva-Martinez](https://doi.org/10.1109/JSSC.2005.852047) (2005, ref. 201).")

#### 4.2.2 Filters

- High-pass filtering:

    - PMOS–NMOS pseudoresistors and feedback capacitors set a very low cutoff.

    - Biased deep in subthreshold, the pseudoresistors can provide resistance on the order of 1 TΩ in little chip area.

    - A current-mode DAC biases their gates to select six high-pass corners, three for APs and three for LFPs. Table 4.II gives the design parameters.

![Current-mode DAC that sets the gate bias of the pseudoresistors](figures/figure-29.png "[Mora Lopez, 2012, Fig. 4.3, p. 80](https://lirias.kuleuven.be/1732726)")

- Low-pass filtering:

    - Four cascaded first-order voltage integrators, each built from an OTA and a load capacitor, provide fourth-order filtering.

    - A programmable load-capacitor array sets a nominal cutoff of 200 Hz in LFP mode or 6 kHz in AP mode.

- In LFP mode, reducing the OTA bias current saves approximately half the system power. Channel current falls to 17 µA.

#### 4.2.3 Output stage

- A transmission-gate multiplexer supports sampling rates from at least 12.5 kS/s up to 30 kS/s.

- A rail-to-rail buffer based on a recycling folded cascode drives an external capacitive load of up to 70 pF, such as an ADC input, with settling time below 1 µs.

![Rail-to-rail output buffer for driving the external ADC](figures/figure-30.png "[Mora Lopez, 2012, Fig. 4.4, p. 82](https://lirias.kuleuven.be/1732726). The buffer uses the recycling folded-cascode architecture of [Assaad and Silva-Martinez](https://doi.org/10.1109/JSSC.2009.2024819) (2009, thesis ref. 202).")

#### 4.2.4 Digital configuration

- A 112-bit serial-in, parallel-out register allocates seven bits per channel: three for gain, three for the high-pass filter and one for the low-pass filter. The timing diagram shows configuration proceeding from channel 16 to channel 1, with the high-pass setting followed by the low-pass setting and then gain.

![Timing of channel gain and filter configuration through the 112-bit shift register](figures/figure-31.png "[Mora Lopez, 2012, Fig. 4.5, p. 83](https://lirias.kuleuven.be/1732726)")

### 4.3 Experimental results

- The ASIC was fabricated in the AMIS 0.35 µm CMOS process. Its core measures 4.1 × 3.8 mm, with 0.76 mm² per channel.

![Micrograph of the 16-channel neural recording chip and its principal blocks](figures/figure-32.png "[Mora Lopez, 2012, Fig. 4.6, p. 84](https://lirias.kuleuven.be/1732726)")

- Tables 4.IV and 4.V summarize performance. <em class="reading-annotation">I recommend reading the thesis author’s interpretation of the measurements alongside the tables.</em>

    - Power was 5.9 mW in AP mode at 70 µA per channel and 2.6 mW in LFP mode at 17 µA per channel.

    - Input-referred noise density was 37 nV/√Hz. Integrated from 1 Hz to 6 kHz, the noise was 2.3–2.9 µV rms.

    - The NEF was 5.1.

    - CMRR exceeded 60 dB and THD was below 1%. Gains ranged from 100 to 6,000, high-pass corners from 2.6 to 572 Hz, and the two low-pass corners were 230 Hz and 6.2 kHz.

    Figure 4.7 shows a channel’s frequency response measured with a spectrum analyzer.

    Gains of approximately 100, 200, 500, 1,000, 2,000, 3,000, 4,000 and 6,000 were digitally programmable across the frequency settings. Measured −3 dB high-pass corners were 2.6, 5.6, 13.4, 213, 323 and 572 Hz. The low-pass corners were 230 Hz and 6.2 kHz.

    ![Measured channel frequency response at different gain and cutoff settings](figures/figure-33.png "[Mora Lopez, 2012, Fig. 4.7, p. 87](https://lirias.kuleuven.be/1732726)")

    Figure 4.8 shows the input-referred noise measured with a spectrum analyzer in the different modes.

    Integrated from 1 Hz to 6 kHz, it was 2.3–2.9 µV rms.

    ![Measured input-referred noise spectra in LFP and AP recording modes](figures/figure-34.png "[Mora Lopez, 2012, Fig. 4.8, p. 88](https://lirias.kuleuven.be/1732726)")

    The common-mode rejection ratio was also measured with a spectrum analyzer.

![Measured common-mode rejection versus frequency in LFP and AP modes](figures/figure-35.png "[Mora Lopez, 2012, Fig. 4.9, p. 88](https://lirias.kuleuven.be/1732726)")

#### 4.3.2 In vitro measurements (see the original thesis)

- Embryonic rat cardiomyocytes beat spontaneously and produce electrical signals with some characteristics in common with neural signals.

- Calcium imaging with Fluo-4 AM provided a simultaneous reference measurement.

- The electrical APs recorded by the chip coincided with Ca²⁺ transients seen by fluorescence microscopy (Fig. 4.11). The readout detected signals as small as 40 µV peak-to-peak against background noise of 10–30 µV peak-to-peak.

#### 4.3.3 In vivo measurements (see the original thesis)

- Recordings were made in anesthetized rats along a track from motor cortex through hippocampus to thalamus using a 1 cm micromachined probe with 13 electrodes. Figure 4.12 shows all 13 channels operating simultaneously with APs and LFPs recorded together.

- Two analyses illustrate how the recordings can be used.

    - *Spike sorting.* Wave_clus separated APs from multiple units. Electrodes of 10, 25 and 50 µm gave good SNR (Fig. 4.13).

    - *LFP phase coupling.* Analysis with the Chronux toolbox showed that the firing of one group of neurons (cluster 3) was coupled to the phase of the theta-band LFP (Fig. 4.14e). This illustrates how the system can relate single-unit firing to activity in a local network.

### 4.4 Summary and design limitations

- The chip combines low noise, high linearity, independently programmable gain and filtering per channel, and fourth-order filtering. It met the requirements of the in vitro and in vivo experiments.

- Three limitations motivate the next design.

    1. The analog output and large pin count complicate packaging for chronic implants.

    2. An external ADC requires a power-hungry output buffer.

    3. Channel area limits straightforward scaling to hundreds or thousands of channels.

- Integrating the ADC for a digital output, while reducing power and area, leads to the full-CMOS Cerebro active probe in Chapter 5.

## 5 Cerebro, a 455-electrode, 52-channel CMOS implantable neural probe

### 5.1–5.2 Introduction and concept

- Recording from many neurons calls for a high-aspect-ratio probe. On a passive shank, long interconnects pick up noise and electromagnetic interference. Parasitic capacitance attenuates the signal, closely spaced traces couple signals between channels, and many leads have to leave the probe.

- The analysis shows that placing an amplifier beside each electrode is particularly effective at reducing both crosstalk and attenuation. The high-impedance electrode node is buffered locally, leaving a low-impedance output to drive the long interconnect.

- Cerebro implements this idea in a full-CMOS active probe. An amplifier sits beneath each electrode, and a switch matrix on the shank allows multiple sites to share a metal line. This gives access to hundreds of sites within a narrow shank cross section.

### 5.3 Architecture and system design

- The shank is 10 mm long and 100 µm wide. Its 455 electrodes are arranged in 35 groups of 13 with a pitch of 35 µm. The probe body contains 52 parallel recording channels, thirteen 10-bit SAR ADCs and a serial peripheral interface (SPI). Registers control electrode selection and signal conditioning.

![System architecture of the Cerebro probe shank and body](figures/figure-36.png "[Mora Lopez, 2012, Fig. 5.5, p. 106](https://lirias.kuleuven.be/1732726)")

- Each pixel amplifier has to fit within 35 × 35 µm. To keep the temperature rise below 1 °C, the design budgets less than 1 mW for the shank and less than 8.5 mW for the body.

#### 5.3.1 Pixel amplifier

- The pixel uses a common-source amplifier with closed-loop feedback.

![Cerebro pixel amplifier and the switch for rapid recovery from saturation](figures/figure-37.png "[Mora Lopez, 2012, Fig. 5.6, p. 107](https://lirias.kuleuven.be/1732726)")

- The nominal gain is fixed at 20. The single-transistor stage has a finite open-loop gain of 217, so parasitic capacitances and the feedback network influence the actual closed-loop gain.

- To balance noise against area, input transistor M1 operates in subthreshold to maximize its transconductance, while load transistor M2 operates in strong inversion to minimize its transconductance. Metal–insulator–metal (MIM) capacitors are stacked above the transistors to save area.

- Two MOS–bipolar pseudoresistors provide a very low high-pass corner and define the amplifier’s output bias. A PMOS switch controlled by the Short signal allows rapid recovery from saturation, which would otherwise be slow because of the amplifier’s long time constant.

#### 5.3.2 Switch matrix on the shank

- Fifty-two parallel metal lines run along the shank. Each pixel amplifier output can be switched onto one of four of those lines.

- Addressing supports group and subgroup (tetrode) selection. Up to 52 electrodes can be active at once. Selecting four consecutive groups covers about 1 mm, while selecting 13 different subgroups allows the sites to be distributed along the shank.

![Pixel grouping, subgroup selection and parallel electrode addressing](figures/figure-38.png "[Mora Lopez, 2012, Fig. 5.7, p. 110](https://lirias.kuleuven.be/1732726)")

#### 5.3.3–5.3.5 Recording channel, buffer and ADC

- Each channel contains a folded-cascode OTA-based PGA with eight gains (1.5, 2.5, 5, 10, 25, 50, 100 and 200), programmable high- and low-pass filters, and an output buffer. Filter settings support wideband signals (0.5–6,000 Hz), LFPs (0.5–200 Hz) or APs (300–6,000 Hz).

- The rail-to-rail, two-stage OTA buffer drives the ADC capacitor array and must settle to within 0.1% in 4.16 µs.

![Two-stage output buffer that drives the ADC](figures/figure-39.png "[Mora Lopez, 2012, Fig. 5.9, p. 113](https://lirias.kuleuven.be/1732726)")

- Thirteen 10-bit SAR ADCs (Fig. 5.10) use bottom-plate sampling and self-timed bit cycling. Common-centroid layout improves matching in the capacitive DAC. The thesis gives the control logic.

![Sampling network, comparator and digital control of the 10-bit SAR ADC](figures/figure-40.png "[Mora Lopez, 2012, Fig. 5.10, p. 115](https://lirias.kuleuven.be/1732726). Adapted in the thesis from [R. F. Yazicioglu’s doctoral dissertation](https://lirias.kuleuven.be/1731793) (KU Leuven, 2008, thesis ref. 213).")

#### 5.3.6 Impedance measurement

- An impedance-test circuit screens for damaged electrodes before recording. It bypasses the pixel amplifier, injects a 1 kHz square-wave current of ±500 nA into the selected electrode and measures the resulting voltage to estimate the impedance.

![Electrode impedance measurement using a square-wave test current and a recording channel](figures/figure-41.png "[Mora Lopez, 2012, Fig. 5.12, p. 118](https://lirias.kuleuven.be/1732726)")

#### 5.3.7–5.3.9 Digital control, bias and stimulation

- Four operating modes cover configuration, test, impedance measurement and recording. A 60 MHz SPI link transfers the data.

- An on-chip bandgap reference generates a temperature-compensated bias current.

- The tip and two square electrodes can be connected directly to pads for external stimulation. The other square electrodes can share a switched stimulation line with a 3.3 V limit. The pixel amplifier at a selected stimulation site is disabled during stimulation.

![Connections to the probe tip and selectable stimulation electrodes](figures/figure-42.png "[Mora Lopez, 2012, Fig. 5.16, p. 123](https://lirias.kuleuven.be/1732726)")

### 5.4 Experimental results

![Cerebro die micrograph and layout identifying the shank, 52 recording channels, ADCs and digital logic](figures/figure-43.png "[Mora Lopez, 2012, Fig. 5.17, p. 124](https://lirias.kuleuven.be/1732726)")

![Relative sizes of the Cerebro probe and the recording headstage](figures/figure-44.png "[Mora Lopez, 2012, Fig. 5.24, p. 133](https://lirias.kuleuven.be/1732726)")

- The chip was fabricated in TSMC 0.18 µm CMOS. The shank measures 100 µm × 10 mm and the body 2.9 × 3.3 mm (Fig. 5.17).

- Total power was 925 µW, comprising 104 µW on the shank and 821 µW on the body. Finite-element thermal simulations predicted a maximum tissue temperature rise of 0.4 °C under the modeled conditions (Appendix B), below the design criterion of 1 °C.

- The principal measured results were:

    - Input-referred noise density was 41 nV/√Hz. With the channel in AP mode, integration over the measured 0.5 Hz–50 kHz range gave 3.2 µV rms (Fig. 5.19 and Section 5.4.1).

    - NEF was 2.62 and PEF was 12.35, despite the tight area constraint.

    - Measured crosstalk was −44.8 dB, 13.6 dB below the value calculated for an equivalent passive shank.

    - The ADC achieved 9.2 effective bits and a figure of merit of 219.7 fJ per conversion step.

    - The cross-sectional area coefficient was 11 µm² per electrode.

- A custom 3.8 g headstage used an FPGA and a USB link. The probe recorded simultaneously from 52 channels in the rat thalamus and cortex, with a mean noise level of about 18 µV rms and signals as large as 750 µV peak-to-peak. Wave_clus resolved distinct units, with a maximum SNR of 9.2.

### 5.5 Summary

Mora Lopez reports Cerebro as the first full-CMOS active implantable neural probe. It addressed the interconnect limits of passive shanks by fitting 455 addressable electrodes on a 100 µm-wide shank and recording from 52 sites simultaneously. The results show how much crosstalk can be reduced by amplifying the signals at the electrodes, an important step toward denser recording arrays.

## 6 Conclusions and suggestions for future work

### 6.1 General conclusions

> This section looks back over the whole dissertation. It is where I would start when rereading it.

### 6.2 Suggestions for future work

1. **Materials and biocompatibility.** Investigate materials such as PEDOT and carbon nanotubes to lower site impedance, reduce electrode size and improve biocompatibility.

2. **Noise across frequency bands.** The noise study concentrated on the AP band. Future work could characterize the LFP band and examine how encapsulating tissue changes noise and impedance over long implant durations. The physical or electrochemical reasons for the noise difference between Pt and TiN electrodes also deserve investigation.

3. **Analysis of large neural datasets.** Arrays with hundreds or thousands of channels generate much larger datasets and many possible interactions between neurons. Population analysis, dimensionality reduction and regularization could help reveal how information is encoded across those recordings.

4. **On-chip data compression and detection.** The work records raw waveforms. Future devices could incorporate digital signal processing for spike detection, feature extraction and compression to lower the power cost of wireless transmission.

5. **Wireless links.** High-data-rate, low-power wireless telemetry could remove the headstage tether and allow recording while an animal moves freely.

6. **Miniaturization and floating electrodes.** The long-term idea draws on “smart dust”: freely floating, untethered neural microsensors that independently acquire, digitize and transmit signals. Such small, self-contained devices could reduce the brain’s foreign-body response and eventually allow stable long-term recording from thousands of sites.
