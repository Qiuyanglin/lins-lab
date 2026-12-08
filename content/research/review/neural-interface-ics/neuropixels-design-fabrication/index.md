---
type: lab-reading-note
short_title: "Neuropixels 探针的电路设计与制造"
title: "论文评述：Design and fabrication of CMOS-based neural probes for large-scale electrophysiology"
reviewer: "劳嘉杰"
authors: [jiajie]
date: 2026-12-08
summary: "对照两代 Neuropixels 的读出架构，并沿着制造流程理解探针柄的宽度、应力和电极阻抗如何限制电路设计。"
tags: [Neural Interface Review, Neural Probe, Neuropixels, CMOS]
---

## 阅读文献

C. Mora Lopez、A. Andrei、S. Wang、R. Van Hoof、S. Severi、N. Van Helleputte，*Design and fabrication of CMOS-based neural probes for large-scale electrophysiology*，IEEE International Electron Devices Meeting（IEDM），2019，论文 18.4。[原文 DOI](https://doi.org/10.1109/IEDM19573.2019.8993529)

## 两代探针的读出选择

在无源硅探针上，每增加一个电极，通常就要在细长的探针柄内增加一条连线。Neuropixels 将开关集成到柄上，使多个位点能够共享有限的读出通道。笔记沿信号路径比较了两代设计。

| 设计 | 电极排列 | 读出方式 |
| --- | --- | --- |
| Neuropixels 1.0 | 单柄 960 个位点，纵向间距 20 μm | 384 个通道将动作电位与局部场电位分开处理，再经 10 位 ADC 数字化 |
| Neuropixels 2.0 | 每柄 1,280 个位点，纵向间距 15 μm | 采用全频带固定增益放大与 14 位 ADC |

## 探针做细以后

位点更密，每个像素能放下的电路就更少。减小晶体管尺寸会影响闪烁噪声，提高偏置电流又会增加发热。笔记讨论了哪些功能适合留在电极附近，哪些可以移到基座，以及提高 ADC 分辨率能在多大程度上放宽前置放大器的要求。

同样的约束也体现在制造中。金属互连层的残余应力会使释放后的探针弯曲，多孔氮化钛电极有助于降低界面阻抗，正反面深硅刻蚀则决定了探针柄与尖端的形状。完整笔记附有工艺流程、实物照片及扫描电镜图，可与电路架构对照阅读。
