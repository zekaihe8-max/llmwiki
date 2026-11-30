---
type: Source
title: "Gemini Developer API 定价"
title_en: "Gemini Developer API pricing"
description: "概述 Gemini Developer API 的免费、付费与企业层级，以及 Gemini 4 系列模型的输入、输出、缓存和工具计费。"
description_en: "Summarizes Gemini Developer API free, paid, and enterprise tiers plus Gemini 4 model input, output, caching, and tool pricing."
resource: https://ai.google.dev/gemini-api/docs/pricing
tags: [gemini, google, api, pricing, tokens]
sources:
  - id: gemini-developer-api-pricing-b88c4950bbf39196
    resource: https://ai.google.dev/gemini-api/docs/pricing
    title: "Gemini Developer API pricing"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T08:29:24+08:00
---

# Gemini Developer API 定价

*Gemini Developer API pricing*

帖文称，Gemini Developer API 提供免费、付费和企业三种层级：免费层面向开发者与小项目，付费层面向生产应用，企业层在付费能力上增加支持、合规、吞吐与折扣等选项。文章列出 Gemini 4 Carbon、Argon 等模型按每百万 token 计价的输入、输出、上下文缓存与搜索/地图 grounding 费用，并强调 Carbon 与 Argon 不提供免费层，所有 token（含 thinking token 和 grounding 的内部工具指令）都会计费。[^gemini-developer-api-pricing-b88c4950bbf39196]

The article states that Gemini Developer API offers Free, Paid, and Enterprise tiers, with the Paid tier targeting production workloads and the Enterprise tier adding support, security, throughput, and discount options. It lists per-million-token input, output, context-caching, and grounding prices for Gemini 4 Carbon and Argon, noting that neither model is available on the Free tier and that all processed tokens, including thinking tokens and internal grounding tool instructions, are billed.[^gemini-developer-api-pricing-b88c4950bbf39196]

## 摘要 / Summary

- 免费层提供有限模型访问、免费输入与输出 token、Google AI Studio 访问，且内容会被用于改进产品；付费层提供更高生产速率限制、上下文缓存、Batch API（成本降低 50%）和更先进模型，且内容不用于改进产品。[^gemini-developer-api-pricing-b88c4950bbf39196]
- The Free tier offers limited model access, free input and output tokens, Google AI Studio access, and content used to improve products; the Paid tier offers higher production rate limits, context caching, Batch API with 50% cost reduction, and more advanced models, with content not used to improve products.[^gemini-developer-api-pricing-b88c4950bbf39196]
- Gemini 4 Carbon 标准付费输入价为 2026 年 11 月 30 日前每百万 token 2 美元、之后 4 美元；输出价（含 thinking token）为 10 美元、之后 20 美元；上下文缓存为 0.10 美元、之后 0.20 美元，且仅支持隐式缓存。[^gemini-developer-api-pricing-b88c4950bbf39196]
- Gemini 4 Carbon Standard paid input is $2 per 1M tokens through November 30, 2026 and $4 afterward; output including thinking tokens is $10 then $20; context caching is $0.10 then $0.20, with implicit caching only.[^gemini-developer-api-pricing-b88c4950bbf39196]
- Gemini 4 Carbon 的 Batch 与 Flex 输入价为每百万 token 1 美元、之后 2 美元，输出价为 5 美元、之后 10 美元；Priority 输入价为 3.60 美元、之后 7.20 美元，输出价为 18 美元、之后 36 美元。[^gemini-developer-api-pricing-b88c4950bbf39196]
- Gemini 4 Carbon Batch and Flex input is $1 then $2 per 1M tokens, and output is $5 then $10; Priority input is $3.60 then $7.20, and output is $18 then $36.[^gemini-developer-api-pricing-b88c4950bbf39196]
- 使用 Google Search grounding 时，Gemini 3 及更新模型共享每月 5,000 次免费搜索请求，之后按每 1,000 次请求 14 美元计费，并受每日 1,500 次请求上限约束；Google Maps grounding 同样每月 5,000 次免费，之后按每 1,000 次查询 14 美元计费。[^gemini-developer-api-pricing-b88c4950bbf39196]
- For Grounding with Google Search, Gemini 3 and newer models share 5,000 free search requests per month, then $14 per 1,000 requests, subject to a daily cap of 1,500 requests; Grounding with Google Maps similarly includes 5,000 free requests per month, then $14 per 1,000 queries.[^gemini-developer-api-pricing-b88c4950bbf39196]
- Gemini 4 Argon 在展示的 Standard、Batch、Flex、Priority 价格与 Carbon 相同；其 Contributor 层为邀请制私有预览，输入 1 美元、输出 5 美元、缓存 0.05 美元，且内容会用于改进产品。[^gemini-developer-api-pricing-b88c4950bbf39196]
- Gemini 4 Argon has the same shown Standard, Batch, Flex, and Priority prices as Carbon; its Contributor tier is an invite-only private preview with $1 input, $5 output, $0.05 caching, and content used to improve products.[^gemini-developer-api-pricing-b88c4950bbf39196]
- 企业层包含付费层全部功能，并可选专用支持渠道、高级安全与合规、预配吞吐、基于用量的折扣以及 ML ops、模型库等。[^gemini-developer-api-pricing-b88c4950bbf39196]
- The Enterprise tier includes all Paid features and optionally adds dedicated support channels, advanced security and compliance, provisioned throughput, usage-based discounts, and ML ops, model garden, and more.[^gemini-developer-api-pricing-b88c4950bbf39196]

## 相关 / Related

- 原文：[链接](https://ai.google.dev/gemini-api/docs/pricing)。 / Original: [link](https://ai.google.dev/gemini-api/docs/pricing).
- Topic: [高端 AI 订阅价值 / Premium AI subscription value](../../topics/premium-ai-subscription-value.md)
- Topic: [Pro 与 Flash 模型策略 / Pro vs Flash model strategy](../../topics/pro-vs-flash-model-strategy.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)
- Topic: [用量上限 A/B 测试 / Usage limit A/B tests](../../topics/usage-limit-ab-tests.md)

[^gemini-developer-api-pricing-b88c4950bbf39196]: Gemini Developer API pricing
