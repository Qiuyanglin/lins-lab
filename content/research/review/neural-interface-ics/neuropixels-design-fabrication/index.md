---
type: lab-reading-note
preview_figure: figures/figure-03.png
reviewed_work:
  title: "Design and fabrication of CMOS-based neural probes for large-scale electrophysiology"
  authors: "C. Mora López, A. Andrei, S. Wang, R. Van Hoof, S. Severi, N. Van Helleputte"
  publication: "IEEE International Electron Devices Meeting (IEDM)"
  year: 2019
  locator: "18.4.1–18.4.4"
  url: "https://doi.org/10.1109/IEDM19573.2019.8993529"
short_title: "Neuropixels 探针的电路设计与制造"
title: "论文评述：Design and fabrication of CMOS-based neural probes for large-scale electrophysiology"
reviewer: "劳嘉杰"
authors: [jiajie]
date: 2026-12-08
summary: "对照两代 Neuropixels 的读出架构，并沿着制造流程理解探针柄的宽度、应力和电极阻抗如何限制电路设计。"
tags: [Neural Interface Review, Neural Probe, Neuropixels, CMOS]
---

## 一、基本内容

大规模神经记录需要更先进、更密集的脑接口。本文介绍基于 CMOS 的 Neuropixels 神经探针的设计与制造。该探针集成了高密度微电极阵列和高通道数，从而能够在小型动物中实现大规模电生理记录。本文还讨论了小型化和可扩展性方面的问题。

## 二、Background

- 大规模电生理记录需要高密度、高通道数、可植入的脑接口，但传统工具面临多重挑战：生物相容性、神经特征尺寸尺度、在体温潮湿环境中的稳定性和寿命，以及神经信号的极小幅度

- 植入式神经探针是在单细胞水平监测电神经活动的最广泛使用工具。

- 无源硅探针的瓶颈：电极密度受柄内金属导线数限制。柄宽必须控制在几十微米以内以避免组织损伤，因此记录位点通常只能做到几十到几百个。

- 有源 CMOS 神经探针：在柄上实现电极开关/多路复用，并把放大电路靠近信号源，从而提高电极密度、通道数和信号质量。

## 三、本文重点：Neuropixels 探针

Neuropixels 有源探针将放大、滤波、多路复用和数字化所需的所有电路集成在同一硅衬底上，实现了比类似器件更高水平的集成。

论文介绍了两代 CMOS 有源探针的设计与制造：

### 1、Neuropixels 1.0

架构包括:

- 960 个可切换电极（即像素，pixel），间距为 20μm

- 384 个双频带记录通道

- 这些通道经时间多路复用并由 32 个 10 位模数转换器（ADC）数字化

- 通道将大幅值低频信号（即局部场电位，local field potentials，LFP_Out）与小幅值高频信号（即动作电位，action potentials，AP_Out）分离到两条独立信号路径，以最佳利用 ADC 动态范围

- 像素包含 1 位编程存储器（programming memory）

- 可伪随机选择沿柄的像素组合，从而同时记录多个脑区（这是神经科学领域的一项变革性特性）

缺点：基座面积约 48mm²，适合大鼠等较大动物，用于小鼠时实验受限。

![Neuropixels 1.0 的电极开关与双频带信号读出通路](figures/figure-01.png "[Mora López 等，2019，图 1](https://doi.org/10.1109/IEDM19573.2019.8993529)")

### 2、Neuropixels 2.0

改进点：

- 全频带固定增益放大；

- 14 位 ADC，更高分辨率；

- 更密集的柄，像素间距为15μm，电极数为 1280；

- 实现了神经探针中迄今报道的最佳横截面积系数（CSAC）；

![Neuropixels 2.0 的像素、全带宽放大器与数字化通路](figures/figure-02.png "[Mora López 等，2019，图 2](https://doi.org/10.1109/IEDM19573.2019.8993529)")

### 3、实物照片

![两代实物探针的针柄、基座和尺寸对照](figures/figure-03.png "[Mora López 等，2019，图 4](https://doi.org/10.1109/IEDM19573.2019.8993529)")

## 四、未来缩放挑战

### 1、目前像素间距节点

|像素间距|可容纳电路|
|---|---|
|70μm|完整 ΔΣ 记录通道|
|35μm|增益 20V/V的像素放大器|
|20μm|仅够单位增益源跟随器中的一个晶体管|

### 2、进一步缩小间距带来的问题

- 面积约束：原位电路可用面积越来越小。面积太小会存在闪烁噪声的问题

- 噪声约束：需要足够功耗降低热噪声，需要足够器件尺寸抑制闪烁噪声

- 热约束：探针内功率密度上升，可能使脑组织过热

- 串扰问题：有源电路可降低串扰

### 3、可能的方向

- 混合信号直流伺服环路：用数字电路做积分，但通道数增大后模拟/数字双向布线复杂；

- Δ−ΔΣ 结构：目前仅在 ECoG 中验证，因电极大、阻抗低、带宽窄，可通过过采样降噪；

- 电极信号多路复用：可减面积，但电极噪声与脑噪声的折叠问题尚未解决；

- 仅 ADC 通道结构：ADC 最受益于 CMOS 缩放。但将电极直接与 ADC 接口在技术上具有挑战性：ADC 需要高分辨率和高输入阻抗，需要应对由电极直流偏移随机性导致的不确定输入范围，并且需要能够由脑组织和电极驱动。一种尚未被证明最优的中间方案是简化 ADC 前的模拟模块，而不是完全移除。保留预放大、阻抗匹配和抗混叠等基本信号调理功能以放松 ADC 设计挑战，同时可通过适度提高 ADC 分辨率来降低预放大增益，并且增益和带宽可编程性可进行折中，因为这些规格正随着神经科学界的持续反馈而得到更好的界定。

## 五、制造技术与挑战

### 1、探针制造工艺旨在实现

i）整个流程中与代工厂兼容的晶圆级加工；

ii）自动拾取和放置封装；

iii）非常好的柄厚度和弯曲控制；

iv）低阻抗记录电极；

v）经证明超过 6 个月体内使用的生物相容性和稳定性。

### 2、特殊工艺和加工步骤

![探针柄材料截面与制造后的探针实物](figures/figure-04.png "[Mora López 等，2019，图 5](https://doi.org/10.1109/IEDM19573.2019.8993529)")

- 正面：后端线（BEOL）应力工程，back-end-of-line (BEOL) stress engineering

- 背部：选择性停在 SOI 埋氧层上的背面深硅刻蚀工艺，deep-silicon-etch process landing selectively on the SOI buried oxide

探针制造工艺流程主要步骤：

a）应力补偿；b）电极沉积；c）–d）正面和背面深硅刻蚀；e）激光切割。

![探针制造流程中的应力补偿、电极沉积、硅刻蚀和激光切割](figures/figure-05.png "[Mora López 等，2019，图 6](https://doi.org/10.1109/IEDM19573.2019.8993529)")

- 使用 0.13μm 6 层金属铝工艺，其 BEOL 叠层针对低应力进行了优化

- 顶部钝化是平坦化 SiO₂ 表面，覆盖应力调谐的 SiN 层

- 记录电极使用专门为此应用开发的多孔 600nm 厚 TiN 层（在磷酸盐缓冲盐水中，它们在 1kHz 下实现低于 200kΩ 的阻抗）

SEM 图像：a）TiN 电极；b）正面深硅刻蚀；c）释放后的探针柄；d）背面深硅刻蚀；e）–f）单柄和多柄探针尖端；g）–h）多柄背面深硅刻蚀

![TiN 电极、刻蚀结构及探针尖端的扫描电镜图](figures/figure-06.png "[Mora López 等，2019，图 7](https://doi.org/10.1109/IEDM19573.2019.8993529)")

- 探针轮廓在一个光刻步骤中定义，其中完整 BEOL 叠层、17μm 有源硅和 0.5μm 埋氧层通过一系列介质干法刻蚀和 Bosch 型深硅刻蚀迭代进行图案化，以获得非常光滑的刻蚀壁。

- 将操作晶圆减薄至 420μm 后，通过背面深硅刻蚀释放柄，并使用无水切割工艺分离探针以避免粘连
