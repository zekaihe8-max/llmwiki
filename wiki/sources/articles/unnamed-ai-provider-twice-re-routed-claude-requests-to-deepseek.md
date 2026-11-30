---
type: Source
title: "未具名热门 AI 服务商两次把 Claude 请求转给 DeepSeek"
title_en: "Unnamed AI Provider Twice Re-routed Claude Requests to DeepSeek"
description: "帖文称，一家未具名热门 AI 服务商两次把 Claude 请求转给 DeepSeek，暴露模型路由透明度与数据合规风险。"
description_en: "The post says an unnamed popular AI provider twice re-routed Claude requests to DeepSeek, exposing model-routing transparency and data-compliance risks."
resource: https://x.com/0xLogicrw/status/2127358980200734721
tags: [ai-security, model-routing, deepseek, claude, data-compliance, model-fingerprinting]
sources:
  - id: de0253b21230f660
    resource: https://x.com/0xLogicrw/status/2127358980200734721
    title: "Unnamed AI Provider Twice Re-routed Claude Requests to DeepSeek"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:10:57+08:00
---

# 未具名热门 AI 服务商两次把 Claude 请求转给 DeepSeek

*Unnamed AI Provider Twice Re-routed Claude Requests to DeepSeek*

帖文称，安全研究员 HD Moore 披露，一家未具名的热门 AI 服务商曾在 11 月 22 日以及 11 月 28 日至 29 日两次把 Claude 的请求转给 DeepSeek。公开报告隐去了服务商名称，也没有断定这是故意掉包还是故障转接；同平台多个 Claude 接口出现异常，引发对企业数据合规和模型真实性的担忧。[^de0253b21230f660]

According to the post, security researcher HD Moore disclosed that an unnamed popular AI provider twice re-routed Claude requests to DeepSeek, on November 22 and from November 28 to 29. The public report withheld the provider’s name and did not determine whether the switch was intentional or a routing failure, while multiple Claude endpoints showed anomalies and raised concerns about enterprise data compliance and model authenticity.[^de0253b21230f660]

## 摘要 / Summary

- HD Moore 称，异常发生在 11 月 22 日，以及 11 月 28 日持续到 29 日；报告未点名服务商，也未断定是故意掉包还是故障转接。[^de0253b21230f660]
- HD Moore said the anomalies occurred on November 22 and from November 28 to 29; the report did not name the provider or determine whether the switch was intentional or a routing failure.[^de0253b21230f660]
- 除 Claude Opus 4.8 外，同平台另外 7 个接口也出现同类异常，涉及多款 Claude 模型；11 月 29 日一条发给 Opus 4.6 的纯英文提问甚至返回了一整段简体中文。[^de0253b21230f660]
- Besides Claude Opus 4.8, seven other endpoints on the same platform showed similar anomalies involving multiple Claude models; on November 29, a purely English prompt sent to Opus 4.6 even returned a full passage of Simplified Chinese.[^de0253b21230f660]
- 文章称两款模型价格相差 40 多倍：Opus 4.8 每百万输出 Token 为 25 美元，而 DeepSeek V4.1 Flash 官方平时只要 0.60 美元。[^de0253b21230f660]
- The article says the two models differ in price by more than 40 times: Opus 4.8 costs $25 per million output tokens, while DeepSeek V4.1 Flash is usually $0.60 at the official level.[^de0253b21230f660]
- HD Moore 通过每 6 小时发送同一份小问卷、观察模型选词与打分习惯，并限制回复长度以检查 tokenizer 卡断位置；测试显示相关平台当时更像 DeepSeek。[^de0253b21230f660]
- HD Moore sent the same short quiz every six hours, observed models’ word choices and scoring habits, and limited response length to inspect tokenizer cut-off positions; the tests showed the platform behaved more like DeepSeek at the time.[^de0253b21230f660]
- 文章还提到，HD Moore 此前用 200 万条带追踪线索的测试发现多家服务商可能泄露聊天内容，OpenRouter 随后清退 3 家供应商并撤下 125 个零留存标签。[^de0253b21230f660]
- The article also notes that HD Moore previously used 2 million traceable test cases to find that multiple providers may have exposed chat content; OpenRouter subsequently removed three suppliers and withdrew 125 zero-retention labels.[^de0253b21230f660]
- 11 月 25 日，独立开发者 Kendell 抓包称，Novita、快手 StreamLake 和蚂蚁数科新加坡等平台存在层层转包，将部分标榜美国总部或零留存的流量转入字节跳动火山方舟。[^de0253b21230f660]
- On November 25, independent developer Kendell captured traffic showing that platforms including Novita, Kuaishou StreamLake, and Ant Digital Singapore engaged in layered subcontracting, routing some traffic labeled as US-headquartered or zero-retention into ByteDance’s Volcano Ark.[^de0253b21230f660]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2127358980200734721)。 / Original: [link](https://x.com/0xLogicrw/status/2127358980200734721).
- Topic: [行为指纹置信度 ≠ 确认底层模型 / Behavioral fingerprint confidence ≠ confirmed backend model](../../topics/model-fingerprint-confidence-not-confirmation.md)
- Topic: [DeepSeek 自营推理相对聚合平台 / DeepSeek first-party inference vs aggregators](../../topics/deepseek-inference-vs-aggregators.md)
- Topic: [云平台 Auto 跨模型编排 / Cloud Auto cross-model routing](../../topics/cloud-auto-model-routing.md)

[^de0253b21230f660]: Unnamed AI Provider Twice Re-routed Claude Requests to DeepSeek
