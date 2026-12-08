---
type: lab-reading-note
preview_figure: figures/figure-01.png
reviewed_work:
  title: "The Neuropixels probe: A CMOS based integrated microsystems platform for neuroscience and brain-computer interfaces"
  authors: "B. Dutta"
  et_al: true
  publication: "IEEE International Electron Devices Meeting (IEDM)"
  year: 2019
  locator: "10.1.1–10.1.4"
  url: "https://doi.org/10.1109/IEDM19573.2019.8993611"
short_title: "Neuropixels 探针的 CMOS 微系统平台"
title: "论文评述：The Neuropixels probe: A CMOS based integrated microsystems platform for neuroscience and brain-computer interfaces"
reviewer: "劳嘉杰"
authors: [jiajie]
date: 2026-12-08
summary: "从一根探针跨脑区记录的实验出发，理解电极选通、低噪声读出和晶圆级制造如何共同支撑高密度神经记录。"
tags: [Neural Interface Review, Neural Probe, Neuropixels, CMOS]
---

## 一、Background

传统神经探针每个柄只能记录几十个神经元，难以理解大规模神经群体活动；光学 Ca²⁺成像深度访问有限（≤500μm），缺乏可靠区分单个锋电位所需的时间分辨率，并且不测量局部场电位。因此需要高密度、高通道数、可长期植入的硅微电极阵列。

## 二、本文重点：Neuropixels 平台

采用 200 mm 晶圆级 130 nm CMOS SOI（silicon on insulator） 工艺 + 铝 BEOL（back-end of line），片上低噪声模拟放大器、多路复用器和数字化器位于探针基座，形成独立集成电生理记录系统。

### 1、关键能力

- 片上模拟和数字电路（0.13μm 节点，5 层金属，450K 晶体管/mm²），包括 10 位或 14 位低功耗 ADC，将每通道噪声和功耗限制在约 7.5*μV* 和 25–50μW，从而限制功率耗散使组织升温 <1°C；

- 电极采用 TiN：生物相容，与 CMOS 工艺兼容，具有低而均匀的阻抗；

- 应力补偿层，将弯曲限制在 ±100μm；

- 原理图布局设计工具，可实现针对不同动物模型的探针几何变体。

![Neuropixels 探针的硅结构、制造截面与电极扫描电镜图](figures/figure-01.png "[Dutta 等，2019，图 1](https://doi.org/10.1109/IEDM19573.2019.8993611)")

### 2、探针设计与性能

- （a）支持数千个密集记录位点，以分离大脑大片区域中的许多神经元；

- （b）小截面积，以最小化组织损伤和异物排斥

- （c）用户可编程开关允许记录通道同时寻址 960–5120 个总位点中的 384 个；

- （d）低噪声读出电路；

- （e）抗串扰或其他干扰；

- （f）高效数据传输。

- （g）长期记录稳定性与均匀阻抗（149±6kΩ，均值 ±标准差）；

- （h）使用 CMOS 兼容材料的低成本可扩展制造；

- （i）平台模块化，以支持针对不同动物模型的多种探针变体

![Neuropixels 读出架构、针尖、电极布局及噪声与阻抗实测](figures/figure-02.png "[Dutta 等，2019，图 2](https://doi.org/10.1109/IEDM19573.2019.8993611)")

我们的目标是扩展 Neuropixels 技术，使用同一大脑中的多个探针同时记录 50000–100000 个神经元。

### 3、应用结果

在清醒小鼠中，单根探针可跨初级视觉皮层、海马、丘脑外侧后核等区域记录，并分离出 206 个推定单神经元

### 4、对脑机接口（BCI）的意义

Neuropixels 提供 高密度、可扩展 记录平台，适合未来临床 BCI 所需的高通道数记录。但仍有两大未解问题：

- 器件在大脑恶劣环境中的寿命；

- 周围组织健康是否允许长期与大脑接口。迄今为止，Neuropixels 在灵长类中的最长记录为 160 天
