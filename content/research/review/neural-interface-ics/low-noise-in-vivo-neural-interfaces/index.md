---
type: lab-reading-note
short_title: "在体神经接口的低噪声集成电路"
title: "博士论文评述：Design of Low-Noise Integrated Circuits for In Vivo Neural Interfaces"
reviewer: "劳嘉杰"
authors: [jiajie]
date: 2026-12-08
summary: "沿着电极与组织的界面、放大器和两款实测芯片，阅读 Carolina Mora López 关于在体神经记录的博士论文。"
tags: [Neural Interface Review, Neural Recording, Neural Probe, CMOS]
---

## 阅读文献

Carolina Mora López，*Design of Low-Noise Integrated Circuits for In Vivo Neural Interfaces*，博士学位论文，KU Leuven，2012。[鲁汶大学论文馆藏](https://lirias.kuleuven.be/1732726)

## 从电极界面读到芯片

设计神经放大器之前，先要知道噪声从哪里来。论文从电极与组织接触时的阻抗入手，用模型和测量分析界面噪声，再把这些结论带回电路，讨论输入阻抗、带宽和功耗该如何取舍。

| 论文中的系统 | 阅读重点 |
| --- | --- |
| 16 通道可编程神经记录芯片 | 各通道独立设置增益与滤波带宽。沿着前置放大器、滤波器和输出级，可以看清一个记录通道如何适应不同神经信号。 |
| Cerebro 有源神经探针 | 在 455 个电极下方就地放大，通过开关矩阵连接 52 个记录通道。电路面积、串扰和功耗都受到细长探针柄的约束。 |

## 怎样读这篇学位论文

完整笔记保留了原论文六章的顺序。关注模拟前端的读者可以从第三章的电极噪声模型读到第四章的放大与滤波，再用第五章的有源探针对照同样的问题在片上集成后发生了什么变化。劳嘉杰也记下了对学位论文写作的观察，包括引言怎样用调研数据交代动机，以及两套原型的实验怎样回应前文提出的问题。
