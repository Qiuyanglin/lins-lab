---
type: lab-reading-note
preview_figure: figures/figure-03.png
reviewed_work:
  title: "A 0.5-ppm/°C Voltage Reference With Sub-Ranging On-Chip Self-Heating and Second-Order Compensation in 65-nm CMOS"
  authors: "Wenzhao Lv, Yu Sun, Jin Xu, Dan Ye, Rongmei Chen, Lei Liao, Zhuojun Chen"
  publication: "IEEE Journal of Solid-State Circuits"
  year: 2026
  locator: "61(7), 3636–3647"
  url: "https://doi.org/10.1109/JSSC.2025.3642879"
short_title: "片上自加热与二阶曲率补偿带隙基准"
title: "论文评述：A 0.5-ppm/°C Voltage Reference With Sub-Ranging On-Chip Self-Heating and Second-Order Compensation in 65-nm CMOS"
reviewer: "袁思怡"
authors: [siyi]
date: 2026-12-10
summary: "低温时用片上加热器将带隙核心维持在约 10 °C，较高温区用电路补偿曲率。15 颗样品在 −40 至 85 °C 的平均温度系数为 0.50 ppm/°C。"
tags: [Analog Circuit Review, Bandgap Reference, Temperature Compensation]
---

## 一、文章的研究背景与核心问题

传统一阶补偿无法完全消除温度漂移，特别是在较宽温度范围内，输出电压仍然会出现明显变化。

文章主要针对三个问题。

1. 一阶温度补偿无法消除高阶非线性。
2. 二阶补偿虽然可以降低温漂，但在宽温度范围内仍然存在局限。
3. 传统全温区片上自加热功耗较大，而且多温区补偿容易受到工艺偏差影响。

## 二、文章的核心创新：两种温度补偿技术相结合

作者提出了一种混合补偿方案。

![低温区片上自加热与高温区二阶电学补偿的工作区间及平均温度系数。](figures/figure-01.png "袁思怡整理，载于读书笔记第 1 页，依据 [Lv 等，2026](https://doi.org/10.1109/JSSC.2025.3642879)。")

### 1. 低温区：片上自加热补偿

![温度锁定环路、金属加热器的平面布置及截面。](figures/figure-02.png "[Lv 等，2026，图 8](https://doi.org/10.1109/JSSC.2025.3642879)。")

其工作过程是

- 当环境温度低于 10 °C 时，TLL 控制片上加热器工作。
- 通过温度检测信号与参考电压进行比较，控制加热晶体管的驱动。
- 随着芯片温度升高，检测电压逐渐接近参考值。
- 当芯片温度达到约 10 °C 时，负反馈环路达到热平衡，维持抵消散热所需的平均加热功率。

这样，虽然外界温度可以从 −40 °C 变化到 10 °C，但 BGR 核心电路的实际工作温度基本维持在 10 °C。

其优势是：不需要让整个芯片始终工作在高温状态，只需要在低温区加热，降低了自加热功耗。

### 2. 高温区：二阶温度补偿

![分流式带隙核心与加热环路。较高温区依靠核心内的二阶补偿。](figures/figure-03.png "[Lv 等，2026，图 4](https://doi.org/10.1109/JSSC.2025.3642879)。")

在 10 ～ 85 °C 范围内，作者不再使用加热器，而是采用二阶温度补偿。

这里要重点介绍论文中的电路改进。传统 BGR 主要通过 PTAT 电流和 CTAT 电流叠加实现一阶补偿。作者在电路中引入了额外的电阻 R₂，利用其对 PTAT 电流温度特性的影响，产生互补非线性补偿电流。

![I_PTAT 的隐式表达式，其中 R₂ 决定分流电流 V_BE2/R₂。](figures/figure-04.png "[Lv 等，2026](https://doi.org/10.1109/JSSC.2025.3642879)，见笔记第 3 页。")

I<sub>PTAT</sub> = (V<sub>T</sub>/R₁) ln N + (V<sub>T</sub>/R₁) ln[I<sub>PTAT</sub> / (I<sub>PTAT</sub> − V<sub>BE2</sub>/R₂)]。

![用泰勒展开得到 PTAT 电流的近似解。](figures/figure-05.png "[Lv 等，2026，式 (8)](https://doi.org/10.1109/JSSC.2025.3642879)。")

I<sub>PTAT</sub> ≈ (V<sub>T</sub> ln N)/R₁ + V<sub>BE2</sub>/(R₂ ln N)。

![两支电流在 R₅ 上相加，形成基准电压。](figures/figure-06.png "[Lv 等，2026，式 (9)](https://doi.org/10.1109/JSSC.2025.3642879)。")

V<sub>REF</sub> = (I<sub>PTAT</sub> + V<sub>BE1</sub>/R₃) R₅。

通过合理选择 R₁、R₂ 和 R₃ 的比例，使 PTAT 电流的二阶温度特性与 V<sub>BE</sub> 的高阶非线性相互抵消。

论文仿真结果显示

- 一阶补偿 TC：3.05 ppm/°C。
- 二阶补偿 TC：0.29 ppm/°C（10 ～ 85 °C）。

这里体现了二阶补偿对温度稳定性的显著改善。

## 三、关键电路实现与辅助技术

### 1. 论文所提出的电路管级实现

![温度传感器、偏置、带隙核心和温度锁定环路的晶体管级电路。](figures/figure-07.png "[Lv 等，2026，图 11](https://doi.org/10.1109/JSSC.2025.3642879)。")

为降低最低电源电压 V<sub>DD,MIN</sub>，R₃ 和 R₄ 分别被拆分为 R<sub>3A</sub>、R<sub>3B</sub> 和 R<sub>4A</sub>、R<sub>4B</sub>。由输入 OTA 决定的 V<sub>DD,MIN</sub> 被降低至 1.2 V。

### 2. 启动电路

![启动支路及上电时几个内部节点的电压变化。](figures/figure-08.png "[Lv 等，2026](https://doi.org/10.1109/JSSC.2025.3642879)，见笔记第 5 页。")

### 3. 其余辅助技术

| 技术 | 主要解决的问题 |
|---|---|
| DEM | 电流镜晶体管失配 |
| Chopper | OTA 输入失调 |
| TC Trimming | 工艺偏差引起的温度系数偏差 |

电阻修调网络：10 位二进制加权。

## 四、实验结果与性能分析

袁思怡根据 Lv 等在原论文中报告的芯片测量结果整理了下表。[原论文（IEEE JSSC）](https://doi.org/10.1109/JSSC.2025.3642879)

| 性能指标 | 实验结果 |
|---|---|
| CMOS 工艺 | 65 nm |
| 芯片面积 | 0.12 mm² |
| 输出基准电压 | 0.65 V |
| 电源电压范围 | 1.2 ～ 1.8 V |
| 工作温度范围 | −40 ～ 85 °C |
| 最佳 TC | 0.34 ppm/°C |
| 平均 TC | 0.50 ppm/°C |
| 线性调整率 | 0.105 %/V |
| 低频噪声 | 9.6 μV（0.1 ～ 10 Hz） |
| 测试样品数 | 15 颗 |

## 五、文章的突出贡献与不足

主要贡献有三个。

1. **补偿架构创新。** 将二阶电学温度补偿与分段片上自加热结合，解决宽温度范围内的高阶温度漂移问题。
2. **功耗优化。** 通过温度锁定环路，只在低温区启动加热，避免传统全温区加热带来的高功耗。
3. **精度与工艺兼容性。** 结合 DEM、Chopper 和 TC 修调，降低失配和工艺偏差的影响，并采用标准 65 nm CMOS 工艺及 substrate-PNP 实现电路。

存在的局限

- −40 °C 时仍需要 81 mA 的较大加热电流。
- 加热功耗高度依赖芯片封装的热阻。
- 加热器与核心电路之间的温度梯度会引入额外误差。
- 文章主要验证了 −40 ～ 85 °C 工业温度范围，更宽温度范围仍需进一步验证。
