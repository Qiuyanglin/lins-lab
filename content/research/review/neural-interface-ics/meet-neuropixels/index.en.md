---
type: lab-reading-note
original_note_language: zh
short_title: "Neuropixels in the operating room"
title: "Review notes on Meet Neuropixels: how probes that track hundreds of brain cells at once are revolutionizing neuroscience"
reviewer: "Jiajie Lao"
authors: [jiajie]
date: 2026-12-08
summary: "What can a neuroscientist learn from hundreds of neurons at once? Diana Kwon’s Nature feature follows Neuropixels from rodent experiments into human neurosurgery."
tags: [Neural Interface Review, Neural Recording, Neuropixels]
---

As a circuit designer, I usually start with the probe. Diana Kwon’s *Nature* feature starts with the people who use it. Reading their accounts gave me a better sense of what a neural probe can tell a researcher and what happens when the experiment moves into an operating room.

![A Neuropixels probe being used to record from the human brain during surgery.](figures/intraoperative-neuropixels.png "[Photograph by Mihaly Kollo / UCLH, published in Nature](https://media.nature.com/lw767/magazine-assets/d41586-026-03511-3/d41586-026-03511-3_53916532.jpg)")

## What dense recording makes possible

1. **Distinguishing individual neurons.** A conventional probe might offer a few dozen channels. A Neuropixels shank can carry more than a thousand recording sites, with hundreds of channels read at once. The feature’s analogy helped me understand the difference: a microphone at a busy junction picks up many conversations together, while a microphone close to each speaker makes individual voices easier to follow.
2. **Listening to several brain regions at once.** Simultaneous recordings show how widely a signal is distributed. They also reveal patterns in how a population of neurons changes activity together, sometimes described as *neural manifolds*.
3. **Comparing recording methods.** Calcium imaging tracks the movement of calcium ions associated with firing. Its response is slower than an electrical spike, and common genetically encoded indicators require genetic modification. Surface electrodes used in electrocorticography (ECoG) record over a larger area of tissue. An intracortical probe can distinguish activity on a much finer spatial scale.

## How the probes developed

- **2008.** Through conversations with researchers, biomedical engineer Tim Harris identified a missing tool: a probe that could record from a large population of neurons over a long period.
- **2017, Neuropixels 1.0.** Harris and collaborators including imec introduced a probe with 960 sites and 384 simultaneous readout channels. Early experiments used it in mice. Kwon reports a price of US$1,700 per probe. [Jun et al., “Fully integrated silicon probes for high-density recording of neural activity,” Nature (2017)](https://doi.org/10.1038/nature24636)
- **2021, Neuropixels 2.0.** The smaller, lighter four-shank version offers 5,120 sites, of which 384 can be read simultaneously. Kwon reports a price of US$1,800. The separately released **Quad Base** model supports 1,536 simultaneous channels. [Steinmetz et al., “Neuropixels 2.0: A miniaturized high-density probe for stable, long-term brain recordings,” Science (2021)](https://doi.org/10.1126/science.abf4588) · [Neuropixels 2.0 Quad Base specifications](https://www.neuropixels.org/probe2-0-qb-multi-shank)
- **Non-human primates.** Neuropixels 1.0 NHP has a longer, thicker shank, about 4 cm long, for reaching deeper structures through the tough meningeal covering. The feature describes an increase from about 24 neurons to more than 100 in one recording and gives a price of roughly US$4,200 per probe.
- **Human recordings.** In 2022, teams at Massachusetts General Hospital and the University of California, San Francisco published recordings made during human neurosurgery, including procedures performed under anaesthesia and with patients awake. Tissue already in the surgical path, for example during epilepsy surgery or placement of a deep-brain stimulation electrode, offered an opportunity to study individual neurons and functions such as speech perception. [Paulk et al., “Large-scale neural recordings with single neuron resolution using Neuropixels probes in human cortex,” Nature Neuroscience (2022)](https://doi.org/10.1038/s41593-021-00997-0) · [Chung et al., “High-density single-unit human cortical recordings using the Neuropixels probe,” Neuron (2022)](https://doi.org/10.1016/j.neuron.2022.05.007)

## Recording in humans

### Practical challenges

- People vary considerably in anatomy and physiology. Rodent experiments can use genetically matched animals raised under controlled conditions.
- The human brain moves with every heartbeat. Even a small displacement can change which neurons a recording site picks up.
- Electrical equipment adds noise in the operating room.
- The UK team profiled in the feature spent two years obtaining regulatory approval.
- A fracture of the slender probe shank is a particular safety concern.

### The limit of a surgical recording

The human Neuropixels sessions described in the feature were brief and took place during a single operation. Chronic implants can use thin-film electrodes, including those developed by Neuralink. The systems compared in the feature offer coarser spatial resolution.

## Where this could lead

1. **Larger populations.** The targets discussed for Neuropixels 3.0 are 10,000–20,000 neurons in rodents and 30,000–50,000 in non-human primates.
2. **Recording and stimulation together.** Probes such as Neuropixels-Opto pair electrical recording with optogenetic stimulation so that an experiment can track a population’s response as it is stimulated.
3. **Longer clinical observations.** One proposal combines Neuropixels with stereoelectroencephalography (sEEG), which is already used to monitor epilepsy over several days. That would give researchers more time to follow individual neurons in awake patients as they think and respond.
