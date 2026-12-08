---
type: Source
title: "极简 Harness 搜原始日志 4.73 美元，准确率反超 96 美元 Mem0"
title_en: "Minimal Harness searches raw logs for $4.73, accuracy beats $96 Mem0"
description: "帖文称，无需向量库或复杂记忆框架，直接搜原始聊天日志在 600 道记忆测试中取得 85.7% 准确率，成本仅 4.73 美元，远低于 Mem0 的 96.21 美元。"
description_en: "The post claims that without vector databases or complex memory frameworks, directly searching raw chat logs achieved 85.7% accuracy on 600 memory tests at just $4.73, far below Mem0's $96.21."
resource: https://x.com/xiaomovps/status/2130238560121020913
tags: [agents, memory, context-engineering, raw-logs, cost-comparison]
sources:
  - id: 060c28f649e82c78
    resource: https://x.com/xiaomovps/status/2130238560121020913
    title: "Minimal Harness searches raw logs for $4.73, accuracy beats $96 Mem0"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-08T19:57:24+08:00
---

# 极简 Harness 搜原始日志 4.73 美元，准确率反超 96 美元 Mem0

*Minimal Harness searches raw logs for $4.73, accuracy beats $96 Mem0*

「帖文称」极简 Harness 只保留 4 个工具，把聊天记录原封不动存成原始日志，让模型自行用搜索和简单查询翻阅；在 600 道记忆测试题中，该方案以 85.7% 准确率和 4.73 美元总成本，击败了花费 96.21 美元却仅得 70.7% 的 Mem0。作者还复现了“后台自动整理成 Wiki 笔记”，发现只对中小模型有效，顶级旗舰模型加整理反而轻微掉分，主张不要过早压缩记忆，而应保留热缓存、轻量目录和不可篡改的原始日志三层。[^060c28f649e82c78]

The post claims a minimal Harness with only four tools stores chat records verbatim as raw logs and lets models search them directly; on 600 memory test questions it scored 85.7% accuracy at a total cost of $4.73, beating Mem0's 70.7% at $96.21. The author also replicated background auto-organization into wiki notes, finding it helps only smaller models while slightly lowering scores for top flagship models, and argues against premature memory compression in favor of three layers: hot cache, lightweight directory, and immutable raw logs.[^060c28f649e82c78]

## 摘要 / Summary

- 纯搜原始日志在 600 道记忆测试中准确率 85.7%，总成本 4.73 美元。[^060c28f649e82c78]
- Direct raw-log search scored 85.7% accuracy on 600 memory tests at a total cost of $4.73.[^060c28f649e82c78]
- Mem0 准确率 70.7%，成本 96.21 美元，花费约二十倍却低 15 个百分点。[^060c28f649e82c78]
- Mem0 scored 70.7% at $96.21, costing about 20x more while trailing by 15 percentage points.[^060c28f649e82c78]
- 500K 超大上下文成本比搜日志贵八到十倍。[^060c28f649e82c78]
- A 500K super-large context costs 8–10x more than log search.[^060c28f649e82c78]
- 后台自动整理成 Wiki 笔记仅对中小模型有效，顶级旗舰模型加整理反而轻微掉分。[^060c28f649e82c78]
- Background auto-organization into wiki notes helps only small/medium models; top flagship models score slightly lower with it.[^060c28f649e82c78]
- 主张三层存储：最高频个人偏好放热缓存，中间留轻目录，底下保留不可删改原始日志。[^060c28f649e82c78]
- Proposes three layers: hot cache for top preferences, a light directory in the middle, and immutable raw logs at the bottom.[^060c28f649e82c78]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2130238560121020913)。 / Original: [link](https://x.com/xiaomovps/status/2130238560121020913).
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [长对话默认压缩低于模型窗口 / Long-conversation default compression below model window](../../topics/long-conversation-default-compression.md)
- Topic: [Vibe Coding 的记忆悖论 / Vibe-coding memory paradox](../../topics/vibe-coding-memory-paradox.md)

[^060c28f649e82c78]: Minimal Harness searches raw logs for $4.73, accuracy beats $96 Mem0
