---
type: lab-reading-note
preview_figure: figures/figure-02.png
reviewed_work:
  title: "A 0.95-ppm/°C Voltage Reference With Second-Order Core-Injection Sub-Ranging Compensation"
  authors: "Wenzhao Lv, Pengxu Ren, Dan Ye, Chao Jiang, Zhuojun Chen"
  publication: "IEEE Transactions on Circuits and Systems II: Express Briefs"
  year: 2026
  locator: "73(5), 543–547"
  url: "https://doi.org/10.1109/TCSII.2026.3681102"
short_title: "核心注入式分段补偿带隙基准"
title: "论文评述：A 0.95-ppm/°C Voltage Reference With Second-Order Core-Injection Sub-Ranging Compensation"
reviewer: "袁思怡"
authors: [siyi]
date: 2026-12-10
summary: "在带隙基准的低温和高温支路分别注入负、正补偿电压。10 颗样品在 −60 至 85 °C 的平均温度系数为 0.95 ppm/°C，27 °C 的电流为 29 μA。"
tags: [Analog Circuit Review, Bandgap Reference, Temperature Compensation]
---

**工艺**　65 nm CMOS

**研究方向**　二阶曲率补偿、核心注入式分段补偿

**核心结论**　在分流式 PTAT 二阶补偿基础上，作者提出核心注入式分段补偿，在低温区和高温区分别注入负、正补偿电压，使电路在 −60 ～ 85 °C 范围内实现 0.95 ppm/°C 的平均温度系数，且不需要大电流片上自加热。

## 一、研究背景与核心问题

传统 BGR 利用 PTAT 量补偿 CTAT 电压 V<sub>BE</sub>，但 V<sub>BE</sub> 含有 T ln(T) 等高阶非线性项，因此一阶补偿后仍存在温度曲率。已有二阶补偿和分段补偿方案也面临宽温区补偿不足、工艺敏感或自加热功耗较大的问题。

**本文目标**　在不采用大功率片上自加热的情况下，进一步降低宽温区温度漂移，并减小分段补偿对工艺变化的敏感性。

## 二、核心原理与创新

### 1. 分流式 PTAT 二阶补偿

![带隙基准核心中的 PTAT 与 CTAT 支路，R₂ 跨接在 Q₂ 两端。](figures/figure-01.png "[Lv 等，2026](https://doi.org/10.1109/TCSII.2026.3681102)，见笔记第 2 页。")

作者在 PTAT 支路中引入电阻 R₂，形成额外的非线性电流分量，使 I<sub>PTAT</sub> 的二阶温度特性可通过 R₂ 调节。论文原始关系式为

I<sub>PTAT</sub> = (V<sub>T</sub>/R₁) ln N + (V<sub>T</sub>/R₁) ln[I<sub>PTAT</sub> / (I<sub>PTAT</sub> − V<sub>BE2</sub>/R₂)]。

泰勒展开后得到近似式

I<sub>PTAT</sub> ≈ (V<sub>T</sub> ln N)/R₁ + V<sub>BE2</sub>/(R₂ ln N)。

其中 R₂ 是调节 I<sub>PTAT</sub> 二阶温度特性的关键参数。论文对温度系数的分析基于原始隐式方程及其求导结果，近似式主要用于说明电流构成。

基础二阶补偿仍会受到工艺角变化影响，宽温区内的残余温度误差难以完全消除。

### 2. 核心注入式分段补偿

作者在基础 BGR 核心电路上增加分段补偿支路，根据温度区间注入不同方向的补偿电压。

![蓝色支路提供低温负补偿，红色支路提供高温正补偿。](figures/figure-02.png "[Lv 等，2026，图 3](https://doi.org/10.1109/TCSII.2026.3681102)。")

- **低温区**（T < T<sub>L</sub>）注入负补偿电压 V<sub>L</sub>。
- **中间温区**（T<sub>L</sub> < T < T<sub>H</sub>）不注入额外补偿电压。
- **高温区**（T > T<sub>H</sub>）注入正补偿电压 V<sub>H</sub>。

输出电压为

| 温区 | V<sup>∗</sup><sub>REF</sub> |
|---|---|
| T < T<sub>L</sub> | V<sub>REF</sub> + V<sub>L</sub> |
| T<sub>L</sub> < T < T<sub>H</sub> | V<sub>REF</sub> |
| T > T<sub>H</sub> | V<sub>REF</sub> + V<sub>H</sub> |

高温区补偿电压为 V<sub>H</sub> = (R<sub>H</sub>/R<sub>S</sub>)(V<sub>REF</sub> − V<sub>BE2</sub>)。

低温区补偿电压为 V<sub>L</sub> = −[R<sub>L</sub>(R₅ + R<sub>H</sub>)]/[R<sub>S</sub>(R₃ + R<sub>L</sub>)] × (V<sub>BE</sub> − V<sub>REF</sub>)。

两种补偿电压主要由电阻比例决定，而非电阻绝对值，有助于降低绝对电阻工艺偏差的影响。论文仿真设置的温度分界点为 T<sub>L</sub> = −35 °C、T<sub>H</sub> = 45 °C。启用分段补偿后，输出温度曲线在分界点附近保持连续。

## 三、电路实现与修调

### 1. 晶体管级实现

![完整电路包含 BGR 核心、源极退化 OTA、补偿电流镜和两条注入支路。](figures/figure-03.png "[Lv 等，2026，图 6](https://doi.org/10.1109/TCSII.2026.3681102)。")

图 6 为完整电路，主要由 BGR 核心、源极退化 OTA、补偿电流镜和低温/高温注入支路组成。

- 源极退化 OTA 通过电阻 R<sub>S</sub> 设置跨导，并参与温度区间检测。
- 电流镜产生低温补偿电流 I<sub>L</sub> 和高温补偿电流 I<sub>H</sub>。
- 低温补偿采用 PMOS 电流镜注入，避免小补偿电压下 NMOS 电流镜进入深三极管区。
- 低温注入支路设置在 R₂ 支路，而非 R₃ 支路，以降低对 R₃、R₄ 匹配精度的依赖。
- 为降低最低供电电压，R₃、R₄ 分别拆分为 A、B 两段。

### 2. 辅助技术

| 技术 | 作用 |
|---|---|
| 40 kHz Chopper | 抑制 OTA 输入失调和 1/f 噪声 |
| 10 位电阻修调 | 调节 BGR 温度系数。分段补偿电流由下述电流镜修调设置。 |
| 启动电路 | 保证基准电路可靠启动 |

### 3. 修调流程

![TC1 的电阻修调网络与低温补偿支路的可调电流镜。](figures/figure-04.png "[Lv 等，2026](https://doi.org/10.1109/TCSII.2026.3681102)，见笔记第 5 页。")

论文采用两类修调。

1. **分段补偿修调。** 调整电流镜 M₉、M₁₁，设定分段补偿电流；确定修调码后，对所有样品使用相同设置。
2. **TC1 修调。** 同时调整 R<sub>3B</sub> 和 R<sub>4B</sub>。每颗芯片分别在 −20 °C 和 85 °C 扫描修调码，选择使两个温度点输出电压差最小的代码。

## 四、实验结果与性能

袁思怡根据 Lv 等在原论文中报告的芯片测量结果整理了下表。[原论文（IEEE TCAS II）](https://doi.org/10.1109/TCSII.2026.3681102)

| 性能指标 | 实测结果 |
|---|---|
| CMOS 工艺 | 65 nm |
| 芯片面积 | 0.09 mm² |
| 标称输出电压 | 0.65 V |
| 电源电压范围 | 1.2–1.8 V |
| 工作温度范围 | −60 ～ 85 °C |
| 平均温度系数 | 0.95 ppm/°C |
| TC 标准差 | 0.16 ppm/°C |
| 最差 TC | 1.17 ppm/°C |
| 10 颗样品 TC 范围 | 0.77–1.17 ppm/°C |
| 27 °C 电流消耗 | 29 μA |
| 线性调整率 | 0.061 %/V |
| 低频噪声（1–10 Hz） | 9.4 μV |
| 全温区输出精度 | ±0.32%（3σ） |
| 测试样品数 | 10 |

**关键结果**　启用核心注入式分段补偿后，实测 TC 由 3.58 ppm/°C 降至 0.84 ppm/°C；逐颗 TC1 修调后，10 颗样品在 −60 ～ 85 °C 范围内的平均 TC 为 0.95 ppm/°C。仿真中，TC1 修调后的 TT 角和最差 FF 角 TC 分别为 0.33 和 0.37 ppm/°C。

## 五、主要贡献与局限

### 主要贡献

1. **提出核心注入式分段补偿。** 低温区注入负补偿、高温区注入正补偿，进一步修正二阶补偿后的残余温度误差。
2. **降低工艺敏感性。** 补偿电压主要由电阻比例决定，减小对电阻绝对值偏差的依赖。
3. **改善低温注入实现。** 采用 PMOS 电流镜，并将低温注入设置在 R₂ 支路，降低低温补偿对器件工作区和电阻匹配的要求。
4. **实现低温漂和低功耗。** 65 nm CMOS 下，−60 ～ 85 °C 平均 TC 为 0.95 ppm/°C，27 °C 电流消耗为 29 μA，面积为 0.09 mm²。

### 局限

- 实测 TC 高于部分仿真结果，主要与工艺模型误差导致的 T<sub>L</sub>、T<sub>H</sub> 阈值偏移有关。
- 最差样品 TC 为 1.17 ppm/°C，尚未全部达到亚 ppm/°C。
- 分段补偿码需先确定并固定，再对每颗芯片进行 TC1 修调，增加了测试校准步骤。
- 作者指出，可进一步增加 T<sub>L</sub> 和 T<sub>H</sub> 阈值修调，以改善工艺模型误差带来的影响。

## 六、与片上自加热 + 二阶补偿方案对比

袁思怡根据两篇论文各自报告的测试条件和结果整理了下表。[片上自加热方案（IEEE JSSC）](https://doi.org/10.1109/JSSC.2025.3642879)、[核心注入方案（IEEE TCAS II）](https://doi.org/10.1109/TCSII.2026.3681102)

| 对比项目 | 片上自加热 + 二阶补偿（JSSC 2026） | 核心注入 + 二阶分段补偿（TCSII 2026） |
|---|---|---|
| 分段方式 | 低温区片上自加热，高温区二阶电学补偿 | 低温区负补偿注入，高温区正补偿注入 |
| 关键电路 | 温度锁定环路、加热器 | 源极退化 OTA、补偿电流镜 |
| 温度范围 | −40 ～ 85 °C | −60 ～ 85 °C |
| 平均 TC | 0.50 ppm/°C | 0.95 ppm/°C |
| 芯片面积 | 0.12 mm² | 0.09 mm² |
| 常温电流消耗 | 约 23 μA | 29 μA |
| 低温功耗 | −40 °C 时加热电流最高约 81 mA | 不需要大电流片上加热 |

**对比结论**　自加热方案的平均 TC 更低，但低温加热电流较大；核心注入方案不依赖大电流加热，面积更小，且工作温度下限扩展至 −60 °C。两篇论文的测试温度范围和功耗条件不同，性能不宜仅按单一指标直接比较。
