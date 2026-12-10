---
type: lab-reading-note
preview_figure: figures/p3-1.png
reviewed_work:
  title: "A 1.9 μVrms 7.7 ppm/°C ADC Reference with 20 mA Output Current and Single-Trim Inaccuracy of ±0.03% (3σ) from −40 °C to 125 °C"
  authors: "Hongyu Tian, Tianxiang Qu, Ting Yi, Zhiliang Hong, Jiawei Xu"
  publication: "49th IEEE European Solid State Circuits Conference (ESSCIRC)"
  year: 2023
  locator: "93–96"
  url: "https://doi.org/10.1109/ESSCIRC59616.2023.10268754"
short_title: "低噪声带隙与 20 mA ADC 基准驱动"
title: "论文评述：A 1.9 μVrms 7.7 ppm/°C ADC Reference with 20 mA Output Current and Single-Trim Inaccuracy of ±0.03% (3σ) from −40 °C to 125 °C"
reviewer: "袁思怡"
authors: [siyi]
date: 2026-12-10
summary: "从斩波带隙、双向分段补偿和乒乓自动调零 LDO，理解 ADC 基准的低频噪声、温漂与负载驱动。"
tags: [Analog Circuit Review, Bandgap Reference, ADC Reference]
---

**工艺**　40 nm 低功耗 CMOS

**研究方向**　高精度 ADC 参考电压、分段温度补偿、动态失调消除、LDO 负载驱动

**核心结论**　用斩波电流型带隙设定基准，经 RC 滤波后交给乒乓自动调零 LDO 驱动负载。在 1.8 V 供电下，电路输出约 1.2 V，可向外提供 20 mA。片外滤波电容和输出电容均为 1 μF 时，0.1–10 Hz 积分输出噪声为 1.9 μV RMS。10 颗样品经 27 °C 单点修调后，在 −40～125 °C 的平均 TC 为 7.7 ppm/°C，论文报告的 3σ 不精确度为 ±0.03%。

## 一、研究背景与核心问题

SAR ADC 和离散时间 ΣΔ ADC 的参考端往往连接开关电容网络。每次切换都会从参考端抽取或回送电荷，使参考电压短时波动。带隙核心通常只提供微安量级的电流，适合设定电压。ADC 参考端还需要毫安级驱动能力和足够快的电压恢复，同时控制低频噪声、温漂和初始偏差。

**本文目标**　用带隙和 LDO 分别承担基准生成与大电流驱动，在两级分别消除主要的低频误差，再通过室温修调校准 ADC 端的输出电平。

## 二、核心原理与创新

### 1. 双 OTA 电流型带隙与双向分段补偿

![双 OTA 电流型带隙与双向分段曲率补偿](figures/p1-1.png "[Tian 等, 2023, 笔记第 1 页](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

**PTAT 支路。** A<sub>1</sub> 使 V<sub>1</sub> ≈ V<sub>2</sub>。Q<sub>1</sub> 的发射极面积是 Q<sub>2</sub> 的 N 倍。在两支路镜像电流近似相等、基极电流可忽略时，小面积 Q<sub>2</sub> 的正向压降更大，差值落在 R<sub>1,BG</sub> 上，产生 PTAT 电流。

**CTAT 支路。** A<sub>2</sub> 使 V<sub>3</sub> ≈ V<sub>2</sub>，将 Q<sub>2</sub> 的正向压降复制到 R<sub>2,BG</sub> 上，生成具有负温度系数的电流。两路电流镜像到求和电阻 R<sub>O</sub>。约定 I<sub>comp</sub> > 0 表示补偿支路向 V<sub>BG</sub> 注入电流，忽略镜像比例误差和后级直流输入电流，可写为

I<sub>PTAT</sub> ≈ (kT ln N)/(qR<sub>1,BG</sub>),　I<sub>CTAT</sub> ≈ V<sub>BE,Q2</sub>/R<sub>2,BG</sub>,　V<sub>BG</sub> ≈ R<sub>O</sub>(I<sub>PTAT</sub> + I<sub>CTAT</sub> + I<sub>comp</sub>).

一阶 PTAT/CTAT 加权之后，输出仍有温度曲率。补偿模块利用 V<sub>P</sub>、V<sub>C</sub> 镜像 PTAT 和 CTAT 支路电流。两类电流随温度反向变化，经不同权重比较后，可在指定温度交叉。每侧设置三个阈值，支路跨过阈值后才贡献斜率，各段可选向 V<sub>BG</sub> 注入或从该节点抽走电流。这样可以分别处理低温和高温的弯曲，也能处理同一条曲线中方向相反的弯曲。

把导通后的支路电流在各自工作温区近似为线性函数，可用下式理解各段如何叠加。

I<sub>comp</sub>(T) ≈ ∑<sup>3</sup><sub>i=1</sub> (a<sub>L,i</sub>[T<sub>L,i</sub> − T]<sub>+</sub> + a<sub>H,i</sub>[T − T<sub>H,i</sub>]<sub>+</sub>).

[x]<sub>+</sub> = max(x, 0)，T<sub>L,i</sub>、T<sub>H,i</sub> 为低温和高温阈值，a<sub>L,i</sub>、a<sub>H,i</sub> 是含注入方向的斜率系数。

### 2. BGR 斩波、DEM 与纹波抑制环

![斩波放大器的纹波抑制环及其晶体管级实现](figures/p2-1.png "[Tian 等, 2023, 笔记第 2 页](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

- **10 kHz 斩波。** 两个 OTA 将输入信号调制后放大，再解调回基带，OTA 自身的输入失调和低频噪声则被搬移到斩波频率附近。
- **动态元件匹配（DEM）。** 周期性交换电流镜单元，减小固定镜像失配及低频噪声对 I<sub>PTAT</sub>、I<sub>CTAT</sub> 的影响。
- **纹波抑制环（RRL）。** 感测电容 C<sub>S</sub> 隔离直流并将斩波纹波转换为交流电流。纹波同步解调后在 C<sub>int</sub> 上积分，辅助跨导 G<sub>m2</sub> 再注入校正电流，抵消主输入级 G<sub>m1</sub> 的失调。作者报告 V<sub>BG</sub> 的纹波约为 5 μV。主路径后面的 RC 继续衰减残余纹波和噪声。

### 3. 乒乓自动调零 LDO 与动态负载

![从带隙核心到 ADC 负载的基准架构](figures/p3-1.png "[Tian 等, 2023, 笔记第 3 页](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

C<sub>1</sub> 位于 BGR 和 LDO 之间，用来滤除传到 LDO 输入端的噪声。C<sub>2</sub> 位于最终输出端，影响输出主极点，并在 ADC 负载突然加重时为其供给电荷。忽略电容 ESR 和布线寄生，在负载跃升初期，V<sub>REF</sub> 的变化由功率管电流还未补足的差额决定。随着 LDO 闭环调节，功率管补上持续增加的负载电流。

C<sub>2</sub> d(ΔV<sub>REF</sub>)/dt ≈ ΔI<sub>pass</sub> − ΔI<sub>load</sub>.

两套误差放大通道交替工作。一套比较滤波后的带隙电压和反馈电压，并驱动功率管。另一套把两个输入接到同一电位，在 C<sub>AZ</sub> 上存下校正量，下一相再带着该校正量接入闭环。自动调零频率为 10 kHz。交替接管使负载持续得到闭环调节，也减小了对功率管栅压进行斩波所带来的纹波和摆率压力。

![乒乓自动调零 LDO 与带修调电阻的反馈网络](figures/p3-2.png "[Tian 等, 2023, 笔记第 3 页](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

每套通道串联五个约 4～5 倍增益的放大级，中间级极点约 50 MHz。后接超级源极跟随器（SSF）驱动 PMOS 功率管。设计将输出端作为主极点，内部级保留较高的极点频率。论文给出的 LDO 开环增益、相位裕度为 75 dB、90°（空载）和 60 dB、60°（20 mA）。

## 三、电路实现与修调

LDO 的上臂由 R<sub>1,LDO</sub> 与可调电阻 R<sub>T</sub> 串联，下臂为 R<sub>2,LDO</sub>。自动调零有效且 DC 环路增益足够大时，V<sub>FB</sub> 近似等于滤波后的 V<sub>BG</sub>。忽略输入偏置电流和滤波电阻上的直流压降，调节 R<sub>T</sub> 就能改变最终输出电平。

V<sub>REF</sub> ≈ V<sub>BG</sub> [1 + (R<sub>1,LDO</sub> + R<sub>T</sub>)/R<sub>2,LDO</sub>].

1. **室温测量。** 在 27 °C 测最终的 V<sub>REF</sub>，以约 1.2 V 为目标。
2. **调整反馈分压。** 用开关旁路 R<sub>T</sub> 阵列中的部分二进制加权电阻，改变反馈上臂总阻值。这样可在 ADC 端校准带隙与 LDO 叠加后的初始偏差。
3. **扫温验证。** 固定室温修调设置，测 −40～125 °C 输出曲线。分段补偿负责塑造全温曲线，单点分压修调主要让各芯片在室温的输出电平靠拢。

## 四、实验结果与性能

袁思怡根据 Tian 等在原论文中报告的实测数据与测试条件整理了下表。

| 性能指标 | 实测结果与条件 |
| --- | --- |
| 工艺与有源面积 | 40 nm 低功耗 CMOS，0.18 mm²（含偏置与时钟） |
| 供电与标称输出 | 1.4～1.8 V 供电，输出约 1.2 V |
| 静态电流 | 56 μA（1.8 V），其中带隙 25 μA、LDO 29 μA、其余 2 μA |
| 最大源电流 | +20 mA |
| 负载调整率 | 0.25 mV/mA（1.8 V，27 °C，C<sub>1</sub> = C<sub>2</sub> = 1 μF） |
| 负载阶跃压降 | 约 5 mV（0 ↔ 20 mA） |
| 供电调整 | 供电从 1.4 扫到 1.8 V，输出变化为空载 0.19%、20 mA 时 2.25% |
| 10 Hz 电源抑制幅度 | 空载 77 dB，20 mA 时 56 dB |
| 低频积分输出噪声 | 1.9 μV RMS（0.1–10 Hz，1.8 V，C<sub>1</sub> = C<sub>2</sub> = 1 μF，动态失调消除开启） |
| 温度系数 | 平均 7.7 ppm/°C，范围 6.5～9.6 ppm/°C（−40～125 °C，10 颗） |
| 论文报告的 3σ 不精确度 | 修调前 ±0.26%，27 °C 单点修调后 ±0.03%（10 颗） |

![十颗样品单点修调前后的温度曲线](figures/p5-1.png "[Tian 等, 2023, 笔记第 5 页](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

修调后，十条曲线在每个温度点的间距缩小，统计包络仍随温度一起移动。±0.03% 描述修调后的样品散布，固定 1.2 V 的绝对误差预算还要计入各颗样品共有的温度漂移。TC 用单颗样品的全温峰谷差计算。以 1.2 V 和 165 °C 温差估算，7.7 ppm/°C 对应约 1.5 mV 的全温峰谷差。

TC<sub>box</sub> = (V<sub>max</sub> − V<sub>min</sub>)/[V<sub>nom</sub>(T<sub>max</sub> − T<sub>min</sub>)] × 10<sup>6</sup> (ppm/°C).

![动态失调消除方式和滤波电容对输出噪声的影响。笔记记载的积分带宽为 0.1–10 Hz，图中仅标出积分上限 10 Hz。](figures/p5-2.png "[Tian 等, 2023, 笔记第 5 页](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

在 C<sub>1</sub> = 0.1 μF、C<sub>2</sub> = 1 μF 时，斩波、DEM 和自动调零一起开启，将积分噪声由 61.7 降至 3.3 μV RMS。动态消除保持开启、C<sub>2</sub> 固定为 1 μF 时，C<sub>1</sub> 增为 1 μF 后降至 1.9 μV RMS，增为 10 μF 后为 1.7 μV RMS。

![直流负载扫描与 0–20 mA 负载阶跃响应](figures/p6-1.png "[Tian 等, 2023, 笔记第 6 页](https://doi.org/10.1109/ESSCIRC59616.2023.10268754)")

负载扫描中，0.25 mV/mA 对应约 0.25 Ω 的静态等效输出电阻。乘以 20 mA 得到约 5 mV 的带载压降，与阶跃波形在两档负载之间的电压差相当。

## 五、主要贡献与局限

### 主要贡献

1. **把低噪声生成和 20 mA 驱动放在两个环路中。** 双 OTA 带隙负责设定基准，带 SSF 和 PMOS 功率管的 LDO 负责驱动 ADC。两个外接电容分别处理前级滤波和输出储能。
2. **允许高、低温支路各自注入或抽取电流。** 每侧三个阈值和独立斜率可以拟合先后出现的不同曲率，灵活调整各温段的残差。
3. **在最终输出端做室温单点修调。** 反馈分压校准将 10 颗样品报告的 3σ 不精确度从 ±0.26% 收窄到 ±0.03%。

### 局限

- 噪声和瞬态数据依赖测试中的外接电容。采用较小的 C<sub>1</sub> 时积分噪声可见上升。C<sub>2</sub> 参与 LDO 补偿与瞬态供电，实际 ADC 去耦条件会影响带载表现。
- 重载时电源扰动更容易传到输出。20 mA 时，供电扫描对应的输出变化从 0.19% 增至 2.25%，10 Hz 电源抑制从 77 dB 降至 56 dB。
- 室温单点修调后仍有温漂和样品间 TC 差异。10 颗样品的最差 TC 为 9.6 ppm/°C。论文将两点修调作为减小 TC 离散的进一步改进方向。
