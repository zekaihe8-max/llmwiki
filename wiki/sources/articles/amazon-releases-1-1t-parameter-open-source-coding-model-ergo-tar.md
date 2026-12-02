---
type: Source
title: "亚马逊发布 1.1T 参数开源编程模型 Ergo，主打低成本高吞吐 Agent 工作负载"
title_en: "Amazon releases 1.1T-parameter open-source coding model Ergo, targeting low-cost high-throughput Agent workloads"
description: "帖文称亚马逊 re:Invent 发布 1.1T 参数 MoE 开源编程模型 Ergo，主打 1M 上下文、$1/百万输入 token 定价及 400+ tps 推理速度，适合作为编程 Agent 的高性价比子模型。"
description_en: "The post claims Amazon unveiled the 1.1T-parameter MoE open-source coding model Ergo at re:Invent, featuring 1M context, $1 per million input tokens, and 400+ tps inference, positioned as a cost-effective sub-model for coding Agents."
resource: https://x.com/servasyy_ai/status/2127920316374769683
tags: [amazon, ergo, open-weight, coding-agent, aws, inference-cost]
sources:
  - id: amazon-ergo-open-weight-coding-model
    resource: https://x.com/servasyy_ai/status/2127920316374769683
    title: "Amazon releases 1.1T-parameter open-source coding model Ergo, targeting low-cost high-throughput Agent workloads"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T21:01:19+08:00
---

# 亚马逊发布 1.1T 参数开源编程模型 Ergo，主打低成本高吞吐 Agent 工作负载

*Amazon releases 1.1T-parameter open-source coding model Ergo, targeting low-cost high-throughput Agent workloads*

帖文称，亚马逊在 re:Invent 上突然发布 1.1T 总参数、55B 激活参数的 MoE 开源编程大模型 Amazon Ergo，支持 1M 上下文与 128K 最大输出，权重已在 Hugging Face 开源并可免费商用，Day-1 原生适配 vLLM 与 SGLang。帖文还列出定价与速度：标准版 400+ tokens/s，配合 Trainium3SR 的 Turbo 模式可达 2,200 tokens/s；输入 $1/百万、输出 $3/百万、缓存命中 $0.03。在编程基准上，帖文称其在 DeepSWE、AutomationBench-AA、FrontierSWE v2 及内部 AI SWE 上表现领先开源阵营，但最难长程工程题仍与顶配闭源模型存在 20~40 分差距，且 2,200 tps 目前限量预览、1.1T 模型不适合个人本地运行。[^amazon-ergo-open-weight-coding-model]

The post claims Amazon suddenly released Amazon Ergo, a 1.1T total-parameter / 55B active-parameter MoE open-source coding model, at re:Invent, supporting 1M context and 128K max output, with weights open-sourced on Hugging Face for free commercial use and Day-1 native vLLM/SGLang support. It also lists pricing and speed: standard version 400+ tokens/s, Turbo mode with Trainium3SR up to 2,200 tokens/s; input $1/million, output $3/million, cache hit $0.03. On coding benchmarks, the post claims it leads the open-source camp on DeepSWE, AutomationBench-AA, FrontierSWE v2, and internal AI SWE, but still trails top closed-source models by 20–40 points on the hardest long-horizon engineering tasks; 2,200 tps is currently limited preview, and the 1.1T model is not suited for personal local execution.[^amazon-ergo-open-weight-coding-model]

## 摘要 / Summary

- 1.1T 总参数 / 55B 激活，MoE 架构；1M 上下文 + 128K 最大输出；Hugging Face 开源权重，免费商用，Day-1 支持 vLLM / SGLang。[^amazon-ergo-open-weight-coding-model]
- 1.1T total / 55B active MoE architecture; 1M context + 128K max output; open weights on Hugging Face, free commercial use, Day-1 vLLM/SGLang support.[^amazon-ergo-open-weight-coding-model]
- 定价：$1/百万输入，$3/百万输出，缓存命中 $0.03；承诺零数据留存。[^amazon-ergo-open-weight-coding-model]
- Pricing: $1 per million input, $3 per million output, $0.03 cache hit; claims zero data retention.[^amazon-ergo-open-weight-coding-model]
- 标准版 400+ tokens/s，Trainium3SR Turbo 模式 2,200 tokens/s（目前限量预览，价格未公布）。[^amazon-ergo-open-weight-coding-model]
- Standard 400+ tokens/s; Trainium3SR Turbo 2,200 tokens/s (currently limited preview, price unpublished).[^amazon-ergo-open-weight-coding-model]
- 帖文称 DeepSWE 74.2%、AutomationBench-AA 70.0、FrontierSWE v2 31.5%、内部 AI SWE 65.4，均为开源阵营第 1；AI SWE 平均 14.3 分钟、$1.41 成本，比 Kimi K3.1 Pro 快 50%、省约 10%。[^amazon-ergo-open-weight-coding-model]
- Post claims DeepSWE 74.2%, AutomationBench-AA 70.0, FrontierSWE v2 31.5%, internal AI SWE 65.4, all #1 in open-source camp; AI SWE averages 14.3 minutes and $1.41 cost, 50% faster and ~10% cheaper than Kimi K3.1 Pro.[^amazon-ergo-open-weight-coding-model]
- 最难长程工程题上与 Opus 5.5 / GPT-6 Astra 仍有 20~40 分差距；1.1T 模型不适合个人本地跑，建议直接接 API 或用 Bedrock/Kiro。[^amazon-ergo-open-weight-coding-model]
- Still 20–40 points behind Opus 5.5 / GPT-6 Astra on hardest long-horizon engineering tasks; 1.1T model not suitable for local personal use, recommend API or Bedrock/Kiro.[^amazon-ergo-open-weight-coding-model]

## 相关 / Related

- 原文：[链接](https://x.com/servasyy_ai/status/2127920316374769683)。 / Original: [link](https://x.com/servasyy_ai/status/2127920316374769683).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [云平台 Auto 跨模型编排 / Cloud Auto cross-model routing](../../topics/cloud-auto-model-routing.md)

[^amazon-ergo-open-weight-coding-model]: Amazon releases 1.1T-parameter open-source coding model Ergo, targeting low-cost high-throughput Agent workloads
