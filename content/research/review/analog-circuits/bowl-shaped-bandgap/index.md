---
type: lab-reading-note
preview_figure: figures/p1-1.png
reviewed_work:
  title: "A 3.0 μVrms, 2.4 ppm/°C BGR With Feedback Coefficient Enhancement and Bowl-Shaped Curvature Compensation"
  authors: "Xufeng Liao, Yuxiang Zhang, Shaohua Zhang, Lianxi Liu"
  publication: "IEEE Transactions on Circuits and Systems I: Regular Papers"
  year: 2024
  locator: "71(5), 2424–2433"
  url: "https://doi.org/10.1109/TCSI.2024.3373788"
short_title: "反馈系数增强与碗形曲率补偿带隙基准"
title: "论文评述：A 3.0 μVrms, 2.4 ppm/°C BGR With Feedback Coefficient Enhancement and Bowl-Shaped Curvature Compensation"
reviewer: "袁思怡"
authors: [siyi]
date: 2026-12-10
summary: "从电流型带隙的取样节点出发，分析误差放大器的噪声增益，以及低温和高温指数补偿支路如何分别校正温漂。"
tags: [Analog Circuit Review, Bandgap Reference, Curvature Compensation]
---

**工艺**　180 nm 深 N 阱 CMOS

**研究方向**　电流型带隙基准、低频噪声与失调抑制、分段指数曲率补偿

**核心结论**　作者改变电流型 BGR 的反馈取样方式，增大误差放大器输出到其差分输入的低频反馈系数，从而减小放大器噪声和失调传到基准输出时的增益。低温和高温各用一路指数电流补偿，中间温区关闭补偿。1.2 V 供电下，基准输出约 0.6 V，功耗 60 μW，0.1–10 Hz 实测积分噪声为 3.0 μV RMS。10 颗样品修调后在 −45～125 °C 的平均 TC 为 2.4 ppm/°C。

## 一、研究背景与核心问题

面向 ECG、EEG 等便携式生物电采集系统，ADC 的基准要兼顾低频噪声、输出精度和宽温区稳定性。传统电流型 BGR 可以在较低电源下输出低于 1 V 的基准电压，但误差放大器（EA）的输入等效失调和闪烁噪声会经闭环放大到输出。斩波或自动调零可抑制这些误差，同时会引入开关馈通和电荷注入。

**本文目标**　用连续时间反馈降低 EA 误差到输出的传递，再用可分别调节的低温、高温指数补偿抵消一阶补偿留下的非对称曲率。

## 二、核心原理与创新

### 1. 电流型带隙核心与一阶温度补偿

![启动电路、带隙核心与误差放大器](figures/p1-1.png "[Liao 等, 2024, 图 2](https://doi.org/10.1109/TCSI.2024.3373788)")

图 2 中，EA 稳态时使 V<sub>X</sub> ≈ V<sub>Y</sub>。M<sub>3</sub>、R<sub>7</sub>、Q<sub>3</sub> 所在支路是 M<sub>1</sub>、R<sub>5</sub>、Q<sub>1</sub> 支路的副本，匹配条件下 V<sub>Z</sub> ≈ V<sub>X</sub>。Q<sub>3</sub> 为二极管连接，给 Q<sub>2</sub> 的基极定电位。忽略基极电流差，并假设镜像支路匹配，Q<sub>2</sub> 与 Q<sub>3</sub> 的发射极面积比 n = 7 使两者的 V<sub>BE</sub> 之差在 R<sub>2</sub> 上产生 PTAT 电流。R<sub>1</sub> 上的 V<sub>BE1</sub> 产生 CTAT 电流，两者镜像到 R<sub>3</sub> 上合成一阶补偿输出。以下 V<sub>REF1</sub> 表示未加曲率补偿的等效输出。

I<sub>PTAT</sub> ≈ (V<sub>T</sub> ln n)/R<sub>2</sub>,　V<sub>T</sub> = kT/q,　I<sub>CTAT</sub> ≈ V<sub>BE1</sub>/R<sub>1</sub>.

V<sub>REF1</sub> ≈ R<sub>3</sub> [(V<sub>T</sub> ln n)/R<sub>2</sub> + V<sub>BE1</sub>/R<sub>1</sub>].

### 2. 增强反馈系数，压低 EA 噪声增益

![传统与增强型电流带隙的小信号电路和反馈模型](figures/p2-1.png "[Liao 等, 2024, 图 3、4](https://doi.org/10.1109/TCSI.2024.3373788)")

令 V<sub>O</sub> 为 EA 输出，F 为从 V<sub>O</sub> 到 EA 差分输入的反馈系数，A 为从 V<sub>O</sub> 到基准输出的前向增益。在低频且 EA 环路增益足够大时，输入等效误差到基准输出的增益幅值约为 |A/F|。传统结构中，EA 两个输入节点的扰动差主要由 R<sub>2</sub> 上的增量压降决定。忽略晶体管输出电阻的影响，传统核心有 F<sub>1</sub> ≈ −g<sub>mp</sub>R<sub>2</sub>、A<sub>1</sub> ≈ −g<sub>mp</sub>R<sub>3</sub>，所以 EA 噪声和失调的传递系数约为 R<sub>3</sub>/R<sub>2</sub>。

本文结构保留 V<sub>Z</sub> 用于设置 PTAT 支路的直流偏置，并改为在 V<sub>X</sub>、V<sub>Y</sub> 取差反馈。按论文的小信号模型，忽略 BJT 基极电流，利用 R<sub>X</sub> ≈ R<sub>Y</sub> ≈ R<sub>1</sub>、R<sub>Z</sub> ≈ 1/g<sub>mQ</sub>。对 V<sub>O</sub> 注入扰动时，M<sub>2</sub> 使 V<sub>Y</sub> 下降。V<sub>Y</sub> 再通过以 Q<sub>1</sub> 为输入的共射路径改变 V<sub>X</sub>，这一路带有约 g<sub>mQ</sub>R<sub>1</sub> 的电压增益。论文保留该主导项，得到以下的近似结果，其中 g<sub>mp</sub> 和 g<sub>mQ</sub> 分别为镜像 PMOS 和核心 BJT 的跨导。

F<sub>2</sub> = (ΔV<sub>Y</sub> − ΔV<sub>X</sub>)/ΔV<sub>O</sub> ≈ −g<sub>mp</sub>g<sub>mQ</sub>R<sub>1</sub>².

|A<sub>2</sub>/F<sub>2</sub>| ≈ R<sub>3</sub>/(g<sub>mQ</sub>R<sub>1</sub>²),　|A<sub>2</sub>/F<sub>2</sub>| / |A<sub>1</sub>/F<sub>1</sub>| ≈ R<sub>2</sub>/(g<sub>mQ</sub>R<sub>1</sub>²).

镜像 PMOS 的噪声和失配有自己的注入路径。作者在 M<sub>1</sub>–M<sub>4</sub> 源极加入退化电阻 R<sub>5</sub>–R<sub>8</sub>，使输出镜像的有效跨导约由 g<sub>mp</sub> 降为 g<sub>mp</sub>/(1 + g<sub>mp</sub>R<sub>8</sub>)，从而降低镜像误差到输出的传递。匹配退化条件下，A<sub>2</sub> 和 F<sub>2</sub> 约按同一因子下降，EA 误差的传递比 |A<sub>2</sub>/F<sub>2</sub>| 基本保持。代价是源极退化占用电压余量。

### 3. 碗形曲率补偿

![不同曲率校正方法与碗形补偿的构成](figures/p3-1.png "[Liao 等, 2024, 图 7、8](https://doi.org/10.1109/TCSI.2024.3373788)")

一阶补偿主要抵消 V<sub>BE</sub> 的线性温度项，剩余的 V<sub>REF1</sub>(T) 在中间温度附近较高，且两侧曲率不对称。理想补偿应逼近 C − V<sub>REF1</sub>(T)，其中 C 是目标常数。作者用低温指数上翘、中间平底、高温指数上翘的三段曲线逼近这个形状，两侧的幅度可单独修调。

![指数电流发生器的核心、缓冲器与电流镜](figures/p3-2.png "[Liao 等, 2024, 图 9](https://doi.org/10.1109/TCSI.2024.3373788)")

以低温支路为例，匹配的 M<sub>16</sub>、M<sub>17</sub> 工作在亚阈值区，共源且由共源共栅支路减小沟道长度调制。两路电流相除后，共源电位和匹配器件的阈值项抵消。若只用定总电流的差分对，得到的是带分母 1 + exp(·) 的电流分配关系。图 9 的缓冲器与电流镜把 I<sub>EXP1</sub> 复制并注回共源节点 V<sub>S1</sub>，由 KCL 得到 M<sub>17</sub> 的电流近似固定为 I<sub>REF1</sub>，于是 M<sub>16</sub> 支路电流近似呈指数关系。高温支路交换两种输入的角色，得到相反的温度变化趋势。

I<sub>EXP1</sub> ≈ I<sub>REF1</sub> exp[(V<sub>CTAT1</sub> − V<sub>REF1</sub>)/(ηV<sub>T</sub>)].

I<sub>EXP2</sub> ≈ I<sub>REF2</sub> exp[(V<sub>REF2</sub> − V<sub>CTAT2</sub>)/(ηV<sub>T</sub>)].

这里 η 是亚阈值因子。其中 V<sub>REF1</sub>、V<sub>REF2</sub> 是图 2 中从 R<sub>3</sub> 不同位置取出的两个发生器输入。做局部温度分析时，把参考抽头电压近似看成常数、CTAT 抽头电压近似看成温度的一次函数，指数项可整理成 m/T + b。由于 T 用开尔文表示，设计使低温支路 m > 0、高温支路 m < 0，两个电流便分别随温度下降和上升而增大。

电流减法器在指数电流超过对应门槛时才输出正电流，两路结果相加，作用到输出电阻的 R<sub>3−4</sub> 段（3 kΩ）。下面用 V<sub>REF,1st</sub> 和 V<sub>REF,comp</sub> 表示补偿关闭和开启时的等效输出，以便与图 2 中的抽头名称区分。

I<sub>CP</sub> = max(I<sub>EXP1</sub> − I<sub>REF3</sub>, 0) + max(I<sub>EXP2</sub> − I<sub>REF4</sub>, 0).

V<sub>REF,comp</sub> ≈ V<sub>REF,1st</sub> + R<sub>3−4</sub>I<sub>CP</sub>.

![两路补偿电流的后仿真温度特性](figures/p4-1.png "[Liao 等, 2024, 图 13(a)](https://doi.org/10.1109/TCSI.2024.3373788)")

- **低温区（低于约 22 °C）。** 低温支路导通，温度越低，补偿电压越大。
- **中间温区（约 22～48 °C）。** 两路差值均不为正，补偿电流为零。
- **高温区（高于约 48 °C）。** 高温支路导通，补偿电压随温度上升。

22 °C 和 48 °C 是图 13(a) 的后仿真转折温度，由指数支路与对应参考电流的交点决定。约 40 °C 是一阶输出斜率修调的目标温度。

## 三、电路实现与修调

### 1. 晶体管级实现与辅助电路

袁思怡根据 Liao 等在原论文中给出的电路图整理了下表。

| 模块 | 电路实现与作用 |
| --- | --- |
| 启动电路 | 刚上电时，M<sub>5</sub>、M<sub>6</sub> 支路拉低 V<sub>ST</sub>，M<sub>7</sub> 向 V<sub>X</sub> 提供启动电流。正常偏置建立后，M<sub>8</sub> 抬高 V<sub>ST</sub> 并关断 M<sub>7</sub> |
| 误差放大器 | 图 2 的 Q<sub>4</sub>、Q<sub>5</sub> 组成 NPN 输入对，检测 V<sub>X</sub> − V<sub>Y</sub>，输出控制核心 PMOS 的共栅节点 V<sub>O</sub> |
| 电流镜 | 核心 PMOS 镜像加源极退化。指数发生器及其复制支路使用共源共栅电流镜，提高电流复制精度 |
| 补偿开关 | S<sub>1</sub> 由片外信号控制，用于修调时分别测量关闭和开启补偿的输出 |

### 2. 修调流程

1. **修调一阶斜率。** 关断 S<sub>1</sub>，在 −40 °C 与 120 °C 测量基准输出。结合仿真选择 R<sub>2−1</sub>，使一阶曲线的零斜率点接近 40 °C。电阻修调范围为 4.6～5.3 kΩ，步进 0.1 kΩ。
2. **修调室温直流值。** 保持补偿关闭，在室温调整 R<sub>3−1</sub>，使输出接近 601 mV。论文表 I 与第 V 节给出的 R<sub>3−1</sub> 修调上限不同，两处下限均为 36.7 kΩ，第 V 节给出的步进为 0.1 kΩ。
3. **分别修调两端补偿。** 在 −40 °C 与 120 °C 分别测量 S<sub>1</sub> 关闭和开启时的输出差，结合仿真估计各端所需的补偿量，调整 I<sub>REF1</sub> 和 I<sub>REF2</sub>。两路修调范围均为 3.2～4.8 μA，步进 0.2 μA。

## 四、实验结果与性能

袁思怡根据 Liao 等在原论文中报告的测量结果整理了下表。

| 性能指标 | 实测结果 |
| --- | --- |
| 工艺与有源面积 | 180 nm 深 N 阱 CMOS，0.088 mm² |
| 供电电压 | 1.1～1.8 V，典型值 1.2 V |
| 标称输出 | 0.6 V |
| 典型功耗 | 60 μW（1.2 V，27 °C） |
| 输出积分噪声 | 3.0 μV RMS（0.1–10 Hz，室温） |
| 平均 TC（修调后） | 2.4 ppm/°C（−45～125 °C，10 颗） |
| 单颗 TC 范围（修调后） | 0.87～2.95 ppm/°C |
| 相对输出离散度（修调后） | 0.21%（表 II 报告的 σ/μ） |
| 线性调整率（室温） | 0.003 %/V |
| 电源抑制（直流，表 II 口径） | −76 dB |
| 启动时间（室温） | <50 μs |

![十颗样品在一阶补偿、碗形补偿及修调后的输出](figures/p6-1.png "[Liao 等, 2024, 图 20](https://doi.org/10.1109/TCSI.2024.3373788)")

**温漂实测（图 20）。** 10 颗样品在 1.2 V 供电下，平均 TC 由仅一阶补偿时的 17.6 ppm/°C，降至开启碗形补偿但尚未修调时的 6.76 ppm/°C，修调后进一步降至 2.4 ppm/°C。论文给出的后仿真结果为 12.5 降至 0.33 ppm/°C。

![两种架构的仿真噪声频谱与所提芯片的实测频谱](figures/p6-2.png "[Liao 等, 2024, 图 19(a)、(b)](https://doi.org/10.1109/TCSI.2024.3373788)")

**低频噪声与失调。** 对采用相同元件、源极退化和近似功耗的两种架构，仿真中给 EA 输入施加 1 mV 失调，传统核心输出偏移 6.25 mV，本文核心偏移 0.14 mV，降低约 45 倍（图 18）。0.1–10 Hz 积分噪声仿真由 69.9 降至 2.18 μV RMS，本文芯片在 1.2 V 电池供电时实测为 3.0 μV RMS（图 19）。

## 五、主要贡献与局限

### 主要贡献

1. **在电流型核心中增强差分反馈。** 利用 V<sub>Y</sub> 经 Q<sub>1</sub> 到 V<sub>X</sub> 的小信号通路压低 EA 失调和低频噪声的闭环传递，同时保留约 0.6 V 的低压输出。
2. **用两路亚阈值指数电流拟合非对称曲率。** 低温和高温支路分别调节，经电流减法形成中间零补偿区，避免在中间温区引入额外校正量。
3. **展示同一芯片上的低频噪声和宽温区实测。** 在 1.2 V 供电、60 μW 功耗下，实现 3.0 μV RMS 的低频积分噪声和 2.4 ppm/°C 的修调后平均 TC。

### 局限

- 反馈系数增强主要压低 EA 贡献，镜像噪声和失配仍需依靠源极退化等电路处理，源极退化会占用电压余量。
- 两个温度点和室温直流值都参与修调，还需要用 S<sub>1</sub> 切换补偿状态，增加校准步骤。开启补偿但修调前，10 颗样品的 TC 离散为 1.74～11.69 ppm/°C。
- 后仿真的 0.33 ppm/°C 与修调后的实测平均 2.4 ppm/°C 存在差距。SS 到 FF 仿真所得约 7.3 mV 的输出变化也说明，EA 失调降低之后，BJT 的 V<sub>BE</sub> 工艺变化仍会影响初始精度。
