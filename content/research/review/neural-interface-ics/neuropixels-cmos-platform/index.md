---
type: lab-reading-note
short_title: "Neuropixels 探针的 CMOS 微系统平台"
title: "论文评述：The Neuropixels probe: A CMOS based integrated microsystems platform for neuroscience and brain-computer interfaces"
reviewer: "劳嘉杰"
authors: [jiajie]
date: 2026-12-08
summary: "从一根探针跨脑区记录的实验出发，理解电极选通、低噪声读出和晶圆级制造如何共同支撑高密度神经记录。"
tags: [Neural Interface Review, Neural Probe, Neuropixels, CMOS]
---

## 阅读文献

B. Dutta 等，*The Neuropixels probe: A CMOS based integrated microsystems platform for neuroscience and brain-computer interfaces*，IEEE International Electron Devices Meeting（IEDM），2019，论文 10.1。[原文 DOI](https://doi.org/10.1109/IEDM19573.2019.8993611)

## 一根探针如何记录多个脑区

在清醒小鼠的实验中，一根探针穿过初级视觉皮层、海马和丘脑等区域，研究者从记录中分离出 206 个推定的单神经元。理解这一结果，需要分清两个数字：探针上的电极位点决定可以在哪里取样，并行读出通道决定同一时刻可以听到哪些位置的信号。

沿探针柄密集排列的氮化钛电极接入可编程开关。研究者可以从不同深度选出 384 个位点，同时把信号送到基座上的低噪声放大器、多路复用器和模数转换器。这样，一根细探针就能在同一时间轴上观察多个脑区的活动。

## 从电路到探针

读出电路只是平台的一部分。电极阻抗及其一致性影响微弱信号的质量，功耗限制组织温升，薄膜应力则会让细长的探针柄弯曲。笔记结合原文插图，梳理了这些约束怎样影响材料、工艺与电路的选择，也讨论了将这类探针用于长期脑机接口时仍需解决的器件寿命和组织反应问题。
