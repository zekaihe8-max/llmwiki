---
type: Source
title: "SubQ Savant：400 万上下文的稀疏注意力模型"
title_en: "SubQ Savant: Sparse Attention Model with 4M Context"
description: "帖文称 SubQ Savant 采用二次方稀疏注意力，实现 400 万 token 上下文，输入每百万仅 $0.1、输出 $0.5，长上下文不加价。"
description_en: "The post claims SubQ Savant uses quadratic sparse attention to support a 4M-token context at $0.1 per million input tokens and $0.5 per million output tokens, with no long-context surcharge."
resource: https://x.com/op7418/status/2128333256882065771
tags: [subq-savant, long-context, sparse-attention, llm-inference]
sources:
  - id: subq-savant-4m-context
    resource: https://x.com/op7418/status/2128333256882065771
    title: "SubQ Savant: Sparse Attention Model with 4M Context"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T20:03:26+08:00
---

# SubQ Savant：400 万上下文的稀疏注意力模型

*SubQ Savant: Sparse Attention Model with 4M Context*

「帖文称」SubQ Savant 是一个新模型，号称拥有 400 万 token 上下文长度，并通过二次方稀疏注意力将注意力计算从稠密 Transformer 的平方级增长降为线性增长，使每个 token 的计算量随上下文基本不变。帖文还给出定价：每百万输入 $0.1、输出 $0.5，长上下文不加价；声称即使塞满 400 万 token，首个 token 也能在 45 秒以内输出。目前尚无第三方能力评估。[^subq-savant-4m-context]

The post introduces SubQ Savant, a model claimed to have a 4-million-token context window using quadratic sparse attention, which the author says makes attention computation grow linearly rather than quadratically with context length. Pricing is listed at $0.10 per million input tokens and $0.50 per million output tokens with no long-context surcharge, and first-token latency is claimed to stay under 45 seconds even at full 4M context. No third-party capability evaluations are available yet.[^subq-savant-4m-context]

## 摘要 / Summary

- SubQ Savant 声称上下文长度达 400 万 token。[^subq-savant-4m-context]
- SubQ Savant is claimed to support a 4-million-token context window.[^subq-savant-4m-context]
- 采用二次方稀疏注意力，仅计算模型挑出的值得关注位置，计算量随上下文线性增长。[^subq-savant-4m-context]
- It uses quadratic sparse attention, computing only selected positions so cost grows linearly with context length.[^subq-savant-4m-context]
- 在 400 万 token 上下文下，每层注意力计算量比稠密 Transformer 低 575 倍，且每个 token 计算量基本不随上下文增长。[^subq-savant-4m-context]
- At 4M tokens, per-layer attention compute is claimed 575× lower than dense Transformer attention, with per-token compute essentially unchanged as context grows.[^subq-savant-4m-context]
- 定价为每百万输入 $0.1、输出 $0.5，长上下文价格不变。[^subq-savant-4m-context]
- Pricing is $0.1 per million input tokens and $0.5 per million output tokens, with no long-context price increase.[^subq-savant-4m-context]
- 声称即使填满 400 万 token，首个 token 也能在 45 秒以内输出。[^subq-savant-4m-context]
- First-token output is claimed within 45 seconds even with a full 4M-token context.[^subq-savant-4m-context]
- 帖文提到目前还没有三方关于模型能力的评估结果。[^subq-savant-4m-context]
- The post notes there are no third-party model capability evaluations yet.[^subq-savant-4m-context]

## 相关 / Related

- 原文：[链接](https://x.com/op7418/status/2128333256882065771)。 / Original: [link](https://x.com/op7418/status/2128333256882065771).
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [DeepSeek 自营推理相对聚合平台 / DeepSeek first-party inference vs aggregators](../../topics/deepseek-inference-vs-aggregators.md)

[^subq-savant-4m-context]: SubQ Savant: Sparse Attention Model with 4M Context
