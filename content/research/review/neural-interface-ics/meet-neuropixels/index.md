---
type: lab-reading-note
preview_figure: figures/intraoperative-neuropixels.png
reviewed_work:
  title: "Meet Neuropixels: how probes that track hundreds of brain cells at once are revolutionizing neuroscience"
  authors: "Diana Kwon"
  publication: "Nature"
  year: 2026
  locator: "659(8139), 259–261"
  url: "https://doi.org/10.1038/d41586-026-03511-3"
short_title: "从实验室到手术室：读《Nature》的 Neuropixels 特写"
title: "文章评述：Meet Neuropixels: how probes that track hundreds of brain cells at once are revolutionizing neuroscience"
reviewer: "劳嘉杰"
authors: [jiajie]
date: 2026-12-08
summary: "从神经科学家的使用体验出发，了解高密度探针能回答哪些问题，以及把动物实验中的记录方法带进手术室要面对哪些限制。"
tags: [Neural Interface Review, Neural Recording, Neuropixels]
---

一篇《Nature》的技术特写（Technology Feature）文章。从应用的角度再看Neuropixels，是一种截然不同的视角。也让我们作为设计者更好的了解神经探针是如何在临床上应用的。

![Neuropixels 在手术中用于人脑的照片。](figures/intraoperative-neuropixels.png "[Mihaly Kollo / UCLH 摄影，见《Nature》原图](https://media.nature.com/lw767/magazine-assets/d41586-026-03511-3/d41586-026-03511-3_53916532.jpg)")

## 一、核心技术优势

1. 高密度与高精度：相比传统电极（几十个通道），Neuropixels 的探针柄上集成了上千个记录点，可并行读取数百个通道，精准捕捉单个神经元的动作电位。（“在繁忙的十字路口试图用单个麦克风破译对话”与“通过夹在说话人衣领上的独立麦克风来聆听同样的对话”之间的区别）

2. 多脑区同步：能同时覆盖大脑多个区域，揭示神经信号在脑内的广泛分布和“神经流形”（群体活动模式）。

3. 对比其他技术：

    - 比钙成像（追踪每次神经元放电时发生的钙离子运动。速度慢、需基因改造）更适合捕捉快速电信号；

    - 比表面电极（如皮层脑电图）分辨率高得多。

## 二、发展历程与版本迭代

- 2008年起源：生物医学工程师Tim Harris从研究人员那里发现他们缺少用于进行长期、大规模电生理学实验的探针

- 2017年（Neuropixels 1.0）：由Harris与比利时微电子中心（Imec）合作推出。探针上包含960个电极，384通道并行读取，最初用于小鼠。报道所列价格为每支 1700 美元。

- 2021年（Neuropixels 2.0）：更小更轻的四柄探针，5120 个记录位点，384 个通道同时读取。1536 个同时读取通道对应独立型号 Neuropixels 2.0 Quad Base。报道所列价格为每支 1800 美元。[Neuropixels 2.0 原始论文](https://doi.org/10.1126/science.abf4588)

- 非人灵长类版（Neuropixels 1.0 NHP）：加长加粗（4厘米），可穿透坚韧脑膜记录深层结构，使灵长类单次记录神经元数量从约24个跃升至100个以上。报道所列价格约为每支 4200 美元。

- 人类应用：2022 年，麻省总医院和加州大学旧金山分校的团队分别发表了在人类脑外科手术中使用 Neuropixels 的研究（包括麻醉和清醒状态），从手术（如切除引起癫痫的组织或植入治疗运动障碍的脑深部电刺激器）过程中将要损坏或移除的脑组织中收集记录，用于研究语言感知等高级认知功能。[Paulk 等的人体记录研究](https://doi.org/10.1038/s41593-021-00997-0) · [Chung 等的人体记录研究](https://doi.org/10.1016/j.neuron.2022.05.007)

## 三、人类应用的现状与挑战

### 1、主要挑战

- 人类大脑变异大：啮齿动物可以通过基因工程使其基因完全相同，并在相同的条件下饲养

- 人类大脑的移动大：随心跳搏动明显

- 手术室电子噪声干扰

- 英国团队花了两年才拿到监管审批

- 探针柄断裂是主要安全风险。

### 2、目前局限

仅限手术中短暂的一次性记录，长期植入仍需依赖薄膜电极（如 Neuralink 的技术），但后者分辨率较低。

## 四、未来展望

1. Neuropixels 3.0：目标在啮齿动物记录1-2万个神经元，在非人灵长类记录3-5万个。

2. 读写一体：开发如 Neuropixels-Opto 的探针，结合光遗传学，实现“边记录边刺激”。

3. 临床融合：计划与立体定向脑电图（sEEG）结合，用于监测癫痫数天，并最终实现在人类清醒思考时记录大规模神经元活动。
