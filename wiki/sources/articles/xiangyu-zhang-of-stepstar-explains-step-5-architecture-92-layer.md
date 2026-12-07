---
type: Source
title: "阶跃星辰张祥雨解读 Step 5 架构：92 层深网、SWA 选型与 RL 局限"
title_en: "Xiangyu Zhang of StepStar Explains Step 5 Architecture: 92-Layer Deep Network, SWA Selection, and RL Limits"
description: "阶跃星辰首席科学家张祥雨在清华对谈中复盘 Step 5 架构得失，谈及深网冗余、SWA 优于线性注意力、RL 被打脸及代码重建视觉场景。"
description_en: "StepStar Chief Scientist Xiangyu Zhang reviews Step 5 architecture pros and cons in a Tsinghua discussion, covering deep network redundancy, SWA superiority over linear attention, RL setbacks, and code-based visual scene reconstruction."
resource: https://x.com/0xLogicrw/status/2129894068507529618
tags: [step-5, llm-architecture, reinforcement-learning, multimodal, stepstar]
sources:
  - id: x-0xlogicrw-2129894068507529618
    resource: https://x.com/0xLogicrw/status/2129894068507529618
    title: "Xiangyu Zhang of StepStar Explains Step 5 Architecture: 92-Layer Deep Network, SWA Selection, and RL Limits"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T19:54:28+08:00
---

# 阶跃星辰张祥雨解读 Step 5 架构：92 层深网、SWA 选型与 RL 局限

*Xiangyu Zhang of StepStar Explains Step 5 Architecture: 92-Layer Deep Network, SWA Selection, and RL Limits*

帖文称，阶跃星辰首席科学家张祥雨 12 月 2 日在清华大学交叉信息研究院与助理教授吕凯风对谈，复盘了刚发布的 Step 5 架构得失，并公布了对话精选。[^x-0xlogicrw-2129894068507529618]

The post says StepStar Chief Scientist Xiangyu Zhang discussed with Tsinghua Assistant Professor Lu Kaifeng on December 2, reviewing the pros and cons of the newly released Step 5 architecture and sharing selected dialogue highlights.[^x-0xlogicrw-2129894068507529618]

## 摘要 / Summary

- Step 5 采用 92 层「窄而深」架构，高于主流大模型常见的 60 至 70 层，但相邻注意力层和 MoE 专家层相似度高、存在大量冗余，有效深度远低于 92 层。[^x-0xlogicrw-2129894068507529618]
- Step 5 uses a 92-layer "narrow and deep" architecture, higher than the 60-70 layers common in mainstream large models, but adjacent attention layers and MoE expert layers are highly similar with significant redundancy, so effective depth is far below 92 layers.[^x-0xlogicrw-2129894068507529618]
- 团队选用滑动窗口注意力（SWA）而非线性注意力，因线性注意力在大模型上优势抹平且遗忘门呈指数衰减，更擅长短程任务，两者都无法解决长上下文。[^x-0xlogicrw-2129894068507529618]
- The team chose sliding window attention (SWA) over linear attention because linear attention's advantage disappears at scale and its forgetting gate decays exponentially, making it better for short tasks; neither can solve long context.[^x-0xlogicrw-2129894068507529618]
- 张祥雨坦言曾想 All in 强化学习却被打脸，在长轨迹和部分 Agent 任务上 RL 算法本身收益有限，好轨迹本身更管用，RL 只是生产轨迹的手段之一。[^x-0xlogicrw-2129894068507529618]
- Zhang admitted he once wanted to go all-in on reinforcement learning but was proven wrong; on long trajectories and some Agent tasks, RL algorithms themselves bring limited benefits, and good trajectories matter more, with RL being just one means of producing trajectories.[^x-0xlogicrw-2129894068507529618]
- 阶跃发现用代码（包括 SVG）重建视觉场景能拉升图像理解，因代码将画面元素解耦，但把自然图像反推成代码尚未完全做好，目前靠模型自迭代而非显式引入 RL。[^x-0xlogicrw-2129894068507529618]
- StepStar found that reconstructing visual scenes with code (including SVG) improves image understanding because code decouples visual elements, but inverting natural images into code is not yet fully solved; current progress relies on model self-iteration rather than explicitly introducing RL.[^x-0xlogicrw-2129894068507529618]
- 对 Loop 架构，张祥雨认为小模型上无优势，但万亿参数模型反复重训时 Loop 共享权重自带正则化，能缓解过拟合，且每轮循环输出可接中间监督，他若重做下一代模型会考虑「Loop 加中间监督」。[^x-0xlogicrw-2129894068507529618]
- Regarding Loop architecture, Zhang believes it has no advantage on small models, but for trillion-parameter models undergoing repeated retraining, Loop's shared weights provide built-in regularization to alleviate overfitting, and each loop output can connect to intermediate supervision; if rebuilding a next-generation model, he would consider "Loop plus intermediate supervision."[^x-0xlogicrw-2129894068507529618]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2129894068507529618)。 / Original: [link](https://x.com/0xLogicrw/status/2129894068507529618).
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [AI 原生公司 / AI-native companies](../../topics/ai-native-companies.md)

[^x-0xlogicrw-2129894068507529618]: Xiangyu Zhang of StepStar Explains Step 5 Architecture: 92-Layer Deep Network, SWA Selection, and RL Limits
