---
type: Source
title: "亚马逊发布开放权重模型 Ergo：主打代码与 Agent，Bedrock 输入 1 美元/百万 token"
title_en: "Amazon releases open-weight model Ergo, focused on coding and agents, Bedrock input $1 per million tokens"
description: "亚马逊 12 月 1 日发布 Ergo，主打写代码和跑 agent，Bedrock 上每百万 token 输入 1 美元、输出 3 美元，权重免费可商用。"
description_en: "Amazon released Ergo on December 1, focused on coding and agents, with Bedrock pricing at $1 input and $3 output per million tokens, weights free for commercial use."
resource: https://x.com/dotey/status/2127885185647579533
tags: [amazon, ergo, open-weight, bedrock, agents, coding]
sources:
  - id: dccedee847447c72
    resource: https://x.com/dotey/status/2127885185647579533
    title: "Amazon releases open-weight model Ergo, focused on coding and agents, Bedrock input $1 per million tokens"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:52:12+08:00
---

# 亚马逊发布开放权重模型 Ergo：主打代码与 Agent，Bedrock 输入 1 美元/百万 token

*Amazon releases open-weight model Ergo, focused on coding and agents, Bedrock input $1 per million tokens*

帖文称，亚马逊 12 月 1 日发布开放权重推理模型 Amazon Ergo，主打写代码和跑 agent，权重在 Hugging Face 发布并可在 Bedrock 按量调用，Kiro 付费用户也在陆续开通；亚马逊称在其公布的 7 项编程测试中，Ergo 在美国公司开放权重模型中全部第一，算上中国模型 4 项第一、3 项第二，三次被月之暗面 Kimi K3.1 Pro 压过。[^dccedee847447c72]

The post says Amazon released open-weight reasoning model Amazon Ergo on December 1, focused on coding and agents, with weights on Hugging Face and on-demand access via Bedrock, and Kiro paid users rolling in; Amazon claims Ergo ranked first among US companies' open-weight models in all 7 published coding tests, and including Chinese models 4 firsts and 3 seconds, losing three times to Moonshot's Kimi K3.1 Pro.[^dccedee847447c72]

## 摘要 / Summary

- Bedrock 定价为每百万 token 输入 1 美元、输出 3 美元，缓存命中的输入 0.03 美元；指定只在美国机房处理为 1.1 / 3.3 美元。[^dccedee847447c72]
- Bedrock pricing is $1 input and $3 output per million tokens, $0.03 input for cache hits; US-only routing is $1.1 / $3.3.[^dccedee847447c72]
- Ergo 为混合专家结构，总计 1.1 万亿参数，每个 token 仅激活 550 亿，上下文 100 万 token，单次最多输出 12.8 万 token，仅支持文字。[^dccedee847447c72]
- Ergo is a MoE model with 1.1 trillion total parameters, 55 billion active per token, 1 million token context window, up to 128k output tokens per turn, text-only.[^dccedee847447c72]
- Bedrock 上每秒输出 400 多个 token，运行在 Trainium3 芯片上；限量预览 Turbo 模式可达每秒 2200 个 token，价格未公布。[^dccedee847447c72]
- Bedrock outputs 400+ tokens per second on Trainium3 chips; limited Turbo preview reaches 2200 tokens per second, pricing not yet announced.[^dccedee847447c72]
- 许可免费可商用，可运行、微调、修改、再分发；月收入超 2000 万美元的“模型即服务”业务需另签协议，不面向 18 岁以下用户，禁止反推训练数据。[^dccedee847447c72]
- License is free for commercial use, allowing run/fine-tune/modify/redistribute; Model-as-a-Service businesses over $20M revenue need a separate agreement, not for under-18 users, no reverse-engineering training data.[^dccedee847447c72]
- Artificial Analysis 综合智能指数 Ergo 38 分，同体量开放权重模型排第二，Kimi K3.1 Pro 47 分第一；官方自测多为亚马逊内部数据，外人难以复现。[^dccedee847447c72]
- Artificial Analysis general intelligence index gives Ergo 38 points, second among same-size open-weight models behind Kimi K3.1 Pro's 47; most official tests are Amazon internal data and hard to reproduce.[^dccedee847447c72]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2127885185647579533)。 / Original: [link](https://x.com/dotey/status/2127885185647579533).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)

[^dccedee847447c72]: Amazon releases open-weight model Ergo, focused on coding and agents, Bedrock input $1 per million tokens
