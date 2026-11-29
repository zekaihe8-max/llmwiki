---
type: Source
title: "中国电信开源 Xing4.1-Preview：国产芯片上的智能体模型"
title_en: "China Telecom Open-Sources Xing4.1-Preview: An Agentic Model on Domestic Chips"
description: "中国电信开源 Xing4.1-Preview，基于 8192 张 Ascend 910C 与 MindSpore 训练，主打智能体编码、长上下文与国产软硬件协同。"
description_en: "China Telecom open-sources Xing4.1-Preview, an agentic MoE model trained on 8,192 Ascend 910C chips with MindSpore, targeting coding, long-context, and domestic hardware-software co-design."
resource: https://github.com/XingChen-AGI/Xing4.1-Preview
tags: [china, open-source, agents, ascend, mindspore, long-context]
sources:
  - id: xing41-preview-ascend-mindspore
    resource: https://github.com/XingChen-AGI/Xing4.1-Preview
    title: "China Telecom Open-Sources Xing4.1-Preview: An Agentic Model on Domestic Chips"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T20:04:38+08:00
---

# 中国电信开源 Xing4.1-Preview：国产芯片上的智能体模型

*China Telecom Open-Sources Xing4.1-Preview: An Agentic Model on Domestic Chips*

帖文称，中国电信人工智能科技公司开源 Xing4.1-Preview，这是 Xing 系列（原 TeleChat）的新模型，采用稀疏 MoE、MLA 与 DSA，原生支持 1M 上下文，面向智能体编码和长时程复杂任务。文章强调其并非简单移植现有模型，而是围绕 Ascend 910C 的 Cube 算力、向量算力约束和超节点互联做软硬件协同设计，并使用 8192 张 Ascend 910C 与 MindSpore 训练。[^xing41-preview-ascend-mindspore]

The post says China Telecom AI Technology has open-sourced Xing4.1-Preview, a sparse MoE model in the Xing series (formerly TeleChat) with MLA and DSA, native 1M context, and a focus on agentic coding and long-horizon tasks. The article emphasizes hardware-software co-design for Ascend 910C, using 8,192 chips and MindSpore rather than simply porting an existing model.[^xing41-preview-ascend-mindspore]

## 摘要 / Summary

- 帖文称，Xing4.1-Preview 是 285B 总参数、17B 激活参数的稀疏 MoE 模型，使用 8192 张 Ascend 910C 芯片和 MindSpore 训练，并原生支持 1M 上下文。[^xing41-preview-ascend-mindspore]
- The post says Xing4.1-Preview is a sparse MoE model with 285B total and 17B active parameters, trained on 8,192 Ascend 910C chips with MindSpore, and natively supports a 1M context.[^xing41-preview-ascend-mindspore]
- 文章称其架构围绕 Ascend 910C 的 Cube 算力与向量算力约束做协同设计，包括选择 DSA、采用 45 层宽浅结构，以及“超节点内分片、超节点间复制”的并行策略。[^xing41-preview-ascend-mindspore]
- The article says the architecture is co-designed around Ascend 910C’s Cube compute and vector constraints, including choosing DSA, a wide-and-shallow 45-layer design, and a “shard within super-pods, replicate across super-pods” parallelism strategy.[^xing41-preview-ascend-mindspore]
- 为提升智能体与编码场景效率，团队定制词表，在词表大小不变时使 agent 场景 token 数减少 16%、coding 场景减少 23%。[^xing41-preview-ascend-mindspore]
- To improve agent and coding efficiency, the team customized the vocabulary; with vocabulary size held constant, token counts drop by 16% for agent scenarios and 23% for coding scenarios.[^xing41-preview-ascend-mindspore]
- 训练侧列出 Owner-based Muon 优化器、细粒度选择性重计算、长序列稀疏注意力优化和主机侧调度；后训练使用自研 TeleGym 平台。[^xing41-preview-ascend-mindspore]
- Training-side contributions include an Owner-based Muon optimizer, fine-grained selective recomputation, long-sequence sparse attention optimization, and host-side scheduling; post-training uses the in-house TeleGym platform.[^xing41-preview-ascend-mindspore]
- 评测表给出 MMLU-Pro 85.2、GPQA Diamond 89.34、SWE-Bench Pro V2 Hard51 74.5、Terminal-Bench 2.1 80.8 等结果，并提供多个开源平台与 OpenAI 兼容 API 入口。[^xing41-preview-ascend-mindspore]
- The evaluation table lists scores such as 85.2 on MMLU-Pro, 89.34 on GPQA Diamond, 74.5 on SWE-Bench Pro V2 Hard51, and 80.8 on Terminal-Bench 2.1, with availability across open-source platforms and an OpenAI-compatible API.[^xing41-preview-ascend-mindspore]

## 相关 / Related

- 原文：[链接](https://github.com/XingChen-AGI/Xing4.1-Preview)。 / Original: [link](https://github.com/XingChen-AGI/Xing4.1-Preview).
- Topic: [中国开源领先与美国算力优势 / China open-source lead and US compute advantage](../../topics/china-open-source-lead-us-compute.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)

[^xing41-preview-ascend-mindspore]: China Telecom Open-Sources Xing4.1-Preview: An Agentic Model on Domestic Chips
