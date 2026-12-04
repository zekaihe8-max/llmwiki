---
type: Source
title: "实测MiniMax的2.7万亿大模型M4：至暗之后，终见曙光"
title_en: "Hands-on MiniMax's 2.7-Trillion-Parameter Model M4: Light After Darkness"
description: "帖文称，MiniMax 的开放权重 M4 在算力受限下以 2.74T 参数、低价、国产卡推理与强审美/编程长板重回开源第一梯队。"
description_en: "The post claims MiniMax's open-weight M4 is a compute-constrained 2.74T model with low pricing, domestic-chip inference, and strong taste/coding strengths that return it to the top open-source tier."
resource: https://x.com/Khazix0918/status/2128706398884348009
tags: [minimax, m4, open-weight, moe, inference, china-ai, agents]
sources:
  - id: 3e1390e38ece2f8b
    resource: https://x.com/Khazix0918/status/2128706398884348009
    title: "Hands-on MiniMax's 2.7-Trillion-Parameter Model M4: Light After Darkness"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:03:21+08:00
---

# 实测MiniMax的2.7万亿大模型M4：至暗之后，终见曙光

*Hands-on MiniMax's 2.7-Trillion-Parameter Model M4: Light After Darkness*

帖文称，MiniMax 发布开放权重原生多模态 MoE 模型 M4，总参数 2.74T、激活参数 66B、上下文窗口 100 万 Token，并将开源。作者通宵实测后认为，在国产算力约束下，M4 的审美、3D/前端/视频生成与编程能力已回到开源与国产第一梯队，但较海外前沿仍有明显差距。[^3e1390e38ece2f8b]

According to the post, MiniMax released M4, an open-weight native multimodal MoE with 2.74T total parameters, 66B active parameters, a 1M-token context window, and plans to open-source it. After overnight testing, the author argues that M4 is back at the top tier of open-source and Chinese models in taste, 3D/frontend/video generation, and coding, though it still trails frontier overseas models.[^3e1390e38ece2f8b]

## 摘要 / Summary

- 帖文称，M4 总参数 2.74T、激活参数 66B，支持 100 万 Token 上下文和文字、图片、视频输入。[^3e1390e38ece2f8b]
- The post states M4 has 2.74T total parameters, 66B active parameters, a 1M-token context window, and text, image, and video input.[^3e1390e38ece2f8b]
- 帖文称，MiniMax 技术报告列出的 30 项评测中有 27 项拿到开源模型第一，Coding 的 11 项评测中拿到 10 项第一。[^3e1390e38ece2f8b]
- The post says M4 ranked first among open-source models in 27 of 30 benchmarks in MiniMax's technical report, and first in 10 of 11 coding benchmarks.[^3e1390e38ece2f8b]
- 帖文给出 API 价格为每百万 Token 输入 5 元、输出 20 元、缓存命中 0.3 元，并称 469 元订阅周期约合 1400 元额度。[^3e1390e38ece2f8b]
- The post lists API pricing at 5 yuan per million input tokens, 20 yuan per million output tokens, and 0.3 yuan for cache hits, and says the 469-yuan subscription is worth about 1400 yuan over its period.[^3e1390e38ece2f8b]
- 帖文称，M4 在华为昇腾 950DT 上实现单芯片每秒 1589 Token 吞吐，并能在国产卡推理下稳定超过每秒 100 Token。[^3e1390e38ece2f8b]
- The post claims M4 achieved 1,589 tokens per second per chip on Huawei Ascend 950DT and sustained over 100 tokens per second on domestic-chip inference.[^3e1390e38ece2f8b]
- 帖文称，M4 通过 MSA2 稀疏注意力、MFlashKV/SSD 和提前两层取数的索引器，把部分昂贵显存需求转化为较廉价的存储需求。[^3e1390e38ece2f8b]
- The post says M4 uses MSA2 sparse attention, MFlashKV/SSD, and an indexer that fetches data two layers ahead, turning some expensive memory needs into cheaper storage needs.[^3e1390e38ece2f8b]

## 相关 / Related

- 原文：[链接](https://x.com/Khazix0918/status/2128706398884348009)。 / Original: [link](https://x.com/Khazix0918/status/2128706398884348009).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [中国开源领先与美国算力优势 / China open-source lead and US compute advantage](../../topics/china-open-source-lead-us-compute.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)

[^3e1390e38ece2f8b]: Hands-on MiniMax's 2.7-Trillion-Parameter Model M4: Light After Darkness
