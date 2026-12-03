---
type: Source
title: "SubQ Savant 的公开预览 API 今天向所有开发者开放，也同步上了 Baseten"
title_en: "SubQ Savant public preview API opens to all developers and lists on Baseten"
description: "美国 AI 初创 Subquadratic 向所有开发者开放长上下文模型 SubQ Savant 的公开预览 API，主打 400 万 token 窗口和极低推理价格，但自测基准未经独立验证且用户反馈存在隐藏思考扣费与空白返回等问题。"
description_en: "US AI startup Subquadratic opens its long-context model SubQ Savant public preview API to all developers, touting a 4M-token window and ultra-low inference prices, though self-reported benchmarks lack independent verification and users report hidden-thinking charges and blank responses."
resource: https://x.com/0xLogicrw/status/2128439059756593621
tags: [subquadratic, subq-savant, ai-inference, long-context, baseten, api-pricing]
sources:
  - id: subq-savant-public-preview-api
    resource: https://x.com/0xLogicrw/status/2128439059756593621
    title: "SubQ Savant public preview API opens to all developers and lists on Baseten"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T20:14:31+08:00
---

# SubQ Savant 的公开预览 API 今天向所有开发者开放，也同步上了 Baseten

*SubQ Savant public preview API opens to all developers and lists on Baseten*

「帖文称」美国 AI 初创公司 Subquadratic 终于将此前仅限白名单的长上下文模型 SubQ Savant 公开预览 API 面向所有开发者开放，并同步上架推理平台 Baseten；帖文称模型单次最多输入 400 万 token，输入每百万 token 0.1 美元、输出 0.5 美元且不收长文本加价，综合成本约为 Claude Sonnet 的二十分之一，前 1 万名注册者还送 15 美元额度。但真实版本较今年 5 月预告的 1200 万上下文和 0.08 美元定价明显缩水，官方自测代码基准 DeepSWE 得分 66.4%，低于 Claude Sonnet 5.5 的 71.0%，且底层基座与参数规模未公开、缺乏第三方独立评测。[^subq-savant-public-preview-api]

The post says US AI startup Subquadratic has finally opened its previously whitelist-only long-context model SubQ Savant public preview API to all developers, and listed it simultaneously on inference platform Baseten; the post claims the model supports up to 4 million input tokens per request, priced at $0.10 per million input tokens and $0.50 per million output tokens with no long-context surcharge, about one-twentieth the comprehensive cost of Claude Sonnet, with $15 credits for the first 10,000 registrants. However, the released version is significantly scaled back from the May preview of 12 million context and $0.08 pricing; the official self-tested code benchmark DeepSWE scores 66.4%, below Claude Sonnet 5.5's 71.0%, and the underlying base model and parameter scale remain undisclosed with no independent third-party evaluation.[^subq-savant-public-preview-api]

## 摘要 / Summary

- API 开放与定价：单次最多输入 400 万 token，输入 0.1 美元/百万 token、输出 0.5 美元/百万 token，无长文本加价，官方称综合成本约为 Claude Sonnet 的二十分之一。[^subq-savant-public-preview-api]
- API availability and pricing: up to 4 million input tokens per request, $0.10 per million input tokens and $0.50 per million output tokens, no long-context surcharge; official claim of roughly one-twentieth the comprehensive cost of Claude Sonnet.[^subq-savant-public-preview-api]
- 首发优惠与缩水：前 1 万名注册送 15 美元额度；相比 5 月预告的 1200 万上下文和 0.08 美元定价，正式版明显缩水。[^subq-savant-public-preview-api]
- Launch incentive and scaling back: $15 credit for first 10,000 registrants; compared to the May preview of 12 million context and $0.08 pricing, the official version is significantly scaled back.[^subq-savant-public-preview-api]
- 自测基准与披露：官方自测代码基准 DeepSWE 得分 66.4%，低于 Claude Sonnet 5.5 的 71.0%；底层基座和参数规模未公开，无第三方独立评测。[^subq-savant-public-preview-api]
- Self-tested benchmark and disclosure: official self-tested code benchmark DeepSWE scores 66.4%, below Claude Sonnet 5.5's 71.0%; underlying base model and parameter scale undisclosed, no third-party independent evaluation.[^subq-savant-public-preview-api]
- 用户实测与问题：有团队用 47.2 万 token 代码库加 3.2 万 token 输出，账单仅约 6 美分；但 API 强制开启高强度推理且不可关闭，思考过程按输出计费，多位测试者遇到隐藏思考烧完额度后返回空白仍扣费，近 50 万 token 代码问答动辄数分钟甚至断连并漏掉部分目录源码。[^subq-savant-public-preview-api]
- User testing and issues: one team tested a 472k-token codebase plus 32k tokens of output for a bill of only about 6 cents; however, the API forces high-intensity reasoning that cannot be disabled and bills thinking as output, with multiple testers reporting hidden thinking exhausting quotas then returning blank results while still charging, and near-500k-token code QA taking minutes or disconnecting while missing source code in some directories.[^subq-savant-public-preview-api]
- 平台上架：API 同步上架推理平台 Baseten。[^subq-savant-public-preview-api]
- Platform listing: the API is simultaneously listed on inference platform Baseten.[^subq-savant-public-preview-api]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2128439059756593621)。 / Original: [link](https://x.com/0xLogicrw/status/2128439059756593621).
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)

[^subq-savant-public-preview-api]: SubQ Savant public preview API opens to all developers and lists on Baseten
