---
type: Source
title: "MiniMax 开源 MFlashKV，将 KV 缓存下放至 SSD 以匹配 HBM 推理延迟"
title_en: "MiniMax open-sources MFlashKV, offloading KV cache to SSD to match HBM inference latency"
description: "MiniMax 开源高性能 NVMe I/O 引擎 MFlashKV，用 SSD 缓存 KV 实现与全 HBM 相当的每输出 token 延迟，成本大幅降低。"
description_en: "MiniMax open-sources MFlashKV, a high-performance NVMe I/O engine that caches KV on SSDs to match all-HBM inference latency at far lower cost."
resource: https://x.com/oran_ge/status/2129874795571589364
tags: [minimax, mflashkv, kv-cache, ssd, open-source, inference]
sources:
  - id: 25c68d58f357e350
    resource: https://x.com/oran_ge/status/2129874795571589364
    title: "MiniMax open-sources MFlashKV, offloading KV cache to SSD to match HBM inference latency"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T19:50:27+08:00
---

# MiniMax 开源 MFlashKV，将 KV 缓存下放至 SSD 以匹配 HBM 推理延迟

*MiniMax open-sources MFlashKV, offloading KV cache to SSD to match HBM inference latency*

「帖文称」MiniMax 开源的 MFlashKV 重要程度堪比 DeepSeek 那次 KV cache 开源，是“业界良心”；该工具是面向 SSD 的高性能 NVMe I/O 引擎，用于 KV 缓存。[^25c68d58f357e350]

The post claims MiniMax's open-sourced MFlashKV is as significant as DeepSeek's KV cache open release and calls it an "industry conscience"; it is a high-performance NVMe I/O engine for SSD-based KV caching.[^25c68d58f357e350]

## 摘要 / Summary

- MiniMax 今日开源 MFlashKV，定位为高性能 NVMe I/O 引擎，用于 SSD 上的 KV 缓存。[^25c68d58f357e350]
- MiniMax today open-sourced MFlashKV, positioned as a high-performance NVMe I/O engine for KV caching on SSDs.[^25c68d58f357e350]
- 估算存储成本中，HBM 每 GB 220 美元，DRAM 每 GB 10–34 美元，SSD 每 GB 仅 1.25 美元。[^25c68d58f357e350]
- Estimated storage cost per GB: HBM $220, DRAM $10–34, SSD $1.25.[^25c68d58f357e350]
- 在 768 会话的 MiniMax-M4 回放中，SSD 缓存 KV 的每输出 token 中位延迟为 14.2 毫秒，与全 HBM 方案相当。[^25c68d58f357e350]
- In a 768-session MiniMax-M4 replay, SSD-backed KV matched all-HBM at 14.2 ms median per output token.[^25c68d58f357e350]
- 引用帖文将其重要性比作 DeepSeek 之前的 KV cache 开源，并称其为“业界良心”。[^25c68d58f357e350]
- The quoting post likened its significance to DeepSeek's earlier KV cache open release and called it an "industry conscience."[^25c68d58f357e350]

## 相关 / Related

- 原文：[链接](https://x.com/oran_ge/status/2129874795571589364)。 / Original: [link](https://x.com/oran_ge/status/2129874795571589364).
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)
- Topic: [DeepSeek 自营推理相对聚合平台 / DeepSeek first-party inference vs aggregators](../../topics/deepseek-inference-vs-aggregators.md)
- Topic: [长对话默认压缩低于模型窗口 / Long-conversation default compression below model window](../../topics/long-conversation-default-compression.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)

[^25c68d58f357e350]: MiniMax open-sources MFlashKV, offloading KV cache to SSD to match HBM inference latency
