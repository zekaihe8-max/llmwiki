---
type: Source
title: "MiniMax M4：算力约束下的智能前沿"
title_en: "MiniMax M4: The Intelligence Frontier Under Compute Constraints"
description: "帖文介绍 MiniMax M4 在算力约束下通过稀疏注意力、异构芯片适配与强化学习扩展提升智能，并展示其代码生成与工程能力。"
description_en: "The post introduces how MiniMax M4 advances the intelligence frontier under compute constraints through sparse attention, heterogeneous-chip adaptation, and large-scale reinforcement learning, while showcasing code generation and engineering capabilities."
resource: https://www.minimax.io/blog/m4
tags: [minimax, model-architecture, sparse-attention, reinforcement-learning, compute-efficiency, china-chips]
sources:
  - id: minimax-m4-compute-frontier
    resource: https://www.minimax.io/blog/m4
    title: "MiniMax M4: The Intelligence Frontier Under Compute Constraints"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T08:20:54+08:00
---

# MiniMax M4：算力约束下的智能前沿

*MiniMax M4: The Intelligence Frontier Under Compute Constraints*

帖文称，MiniMax M4 是 MiniMax 迄今训练的最智能模型，在算力约束下通过 MSA2 稀疏注意力、MFlashKV、异构芯片适配和大规模强化学习推进前沿能力，并展示其从代码到浏览器、视频、游戏与 3D 建模的产出能力。[^minimax-m4-compute-frontier]

The post claims MiniMax M4 is the most intelligent model MiniMax has ever trained, advancing the frontier under compute constraints through MSA2 sparse attention, MFlashKV, heterogeneous-chip adaptation, and large-scale reinforcement learning, while showcasing outputs ranging from code to browsers, video, games, and 3D modeling.[^minimax-m4-compute-frontier]

## 摘要 / Summary

- 帖文称，MiniMax M4 原生多模态，总参数 2.74 万亿，每 token 激活参数 660 亿，上下文窗口为 100 万 token。[^minimax-m4-compute-frontier]
- The post says MiniMax M4 is natively multimodal with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window.[^minimax-m4-compute-frontier]
- 帖文称，M4 的全部 68 个注意力层采用 MSA2 稀疏注意力，将每 token KV cache 需求降低 4 倍，并将预填充和解码吞吐分别提升 4.48 倍和 8 倍。[^minimax-m4-compute-frontier]
- The post says all 68 attention layers of M4 adopt MSA2 sparse attention, reducing per-token KV cache requirements by 4× and increasing prefilling and decoding throughput by 4.48× and 8×, respectively.[^minimax-m4-compute-frontier]
- 帖文称，MFlashKV 在解码时把大部分 KV cache 卸载到 SSD，仅在 HBM 中保留热块和索引，以降低 HBM 使用。[^minimax-m4-compute-frontier]
- The post says MFlashKV offloads the vast majority of the KV cache to SSDs during decoding, keeping only hot blocks and indices in HBM to reduce HBM usage.[^minimax-m4-compute-frontier]
- 帖文称，在 100 TPS 输出速度下，部署于华为 950DT 的 M4 吞吐量是部署于 NVIDIA GB300 的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量只有 GB300 的 50%、算力只有 13%。[^minimax-m4-compute-frontier]
- The post claims that at 100 TPS output speed, M4 deployed on Huawei's 950DT delivers 3× the throughput of Kimi K3.1 deployed on NVIDIA GB300, even though the 950DT has only 50% of GB300's HBM capacity and 13% of its compute.[^minimax-m4-compute-frontier]
- 帖文称，M4 的强化学习投入相当于预训练算力的 20%，并训练了覆盖 28 个不同领域的专家模型，最终合并为单一统一模型。[^minimax-m4-compute-frontier]
- The post says M4's reinforcement learning used compute equivalent to 20% of pre-training compute, and it trained specialist models across 28 distinct domains before merging them into a single unified model.[^minimax-m4-compute-frontier]
- 帖文展示 M4 在 24 小时工程窗口内从零构建图形桌面浏览器，产生超过 4000 次工具调用并编写 12 万行纯 Rust 代码。[^minimax-m4-compute-frontier]
- The post showcases M4 building a graphical desktop browser from scratch within a 24-hour engineering window, making over 4,000 tool calls and writing 120,000 lines of pure Rust.[^minimax-m4-compute-frontier]

## 相关 / Related

- 原文：[链接](https://www.minimax.io/blog/m4)。 / Original: [link](https://www.minimax.io/blog/m4).
- Topic: [中国开源领先与美国算力优势 / China open-source lead and US compute advantage](../../topics/china-open-source-lead-us-compute.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)

[^minimax-m4-compute-frontier]: MiniMax M4: The Intelligence Frontier Under Compute Constraints
