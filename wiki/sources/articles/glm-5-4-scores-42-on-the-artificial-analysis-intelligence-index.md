---
type: Source
title: "GLM-5.4 登 Artificial Analysis 智能指数 42 分"
title_en: "GLM-5.4 Scores 42 on the Artificial Analysis Intelligence Index"
description: "Artificial Analysis 评测称 GLM-5.4 智能指数升至 42（较 GLM-5.3 涨 10 分），新增图像/视频输入且单任务成本几乎不变。"
description_en: "Artificial Analysis reports GLM-5.4 rising to 42 on its Intelligence Index (up 10 from GLM-5.3), adding image/video input at nearly the same cost per task."
resource: https://x.com/ArtificialAnlys/status/2128925339179221033
tags: [benchmark, evals, glm, artificial-analysis, multimodal, pricing]
sources:
  - id: glm-5-4-aa-intelligence-index-42
    resource: https://x.com/ArtificialAnlys/status/2128925339179221033
    title: "GLM-5.4 Scores 42 on the Artificial Analysis Intelligence Index"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T08:22:17+08:00
---

# GLM-5.4 登 Artificial Analysis 智能指数 42 分

*GLM-5.4 Scores 42 on the Artificial Analysis Intelligence Index*

Artificial Analysis 在帖文称，智谱（@Zai_org）刚发布旗舰模型 GLM-5.4，新增图像与视频输入，在其智能指数（Intelligence Index）上以最高推理强度取得 42 分，较 GLM-5.3 的 32 分提升 10 分，介于 Qwen4 Max（xhigh，43）与 Step 5（40）之间；首发为闭源，仅通过官方 API 提供。[^glm-5-4-aa-intelligence-index-42]

In the post, Artificial Analysis says Z.ai (@Zai_org) has just released flagship GLM-5.4, which adds image and video input and scores 42 at max reasoning effort on its Intelligence Index—up 10 points from GLM-5.3's 32, placing it between Qwen4 Max (xhigh, 43) and Step 5 (40); it launches closed-weight, available only via the first-party API.[^glm-5-4-aa-intelligence-index-42]

## 摘要 / Summary

- 在两项使用图像的评测上分数翻倍：HLE-Diamond 从 18% 升至 37%，GDP.pdf 从 11% 升至 22%，得益于模型可查看图表与文档页面。[^glm-5-4-aa-intelligence-index-42]
- Scores double on two image-based evaluations: HLE-Diamond rises from 18% to 37% and GDP.pdf from 11% to 22%, as the model can inspect figures and document pages.[^glm-5-4-aa-intelligence-index-42]
- 物理与仓库级编程表现强劲：CritPt v2（hard 子集）52%、FrontierCode-AA 2.0 达 28%，两项均领先 Kimi K3.1 Pro、Qwen4 Max 与 Step 5；但 Kimi 在 Terminal-Bench 4.1 上以 68% 对 46% 保持大幅领先。[^glm-5-4-aa-intelligence-index-42]
- Strong in physics and repository coding: 52% on CritPt v2 (hard subset) and 28% on FrontierCode-AA 2.0, ahead of Kimi K3.1 Pro, Qwen4 Max and Step 5 on both; Kimi keeps a wide Terminal-Bench 4.1 lead, 68% vs 46%.[^glm-5-4-aa-intelligence-index-42]
- 幻觉率从 39% 降到 12%，但帖文指出这在一定程度上源于模型答题更少（回答率从 60% 降至 36%）；AA-Omniscience 总分从 6 升到 17，尽管准确率从 32% 降到 26%。[^glm-5-4-aa-intelligence-index-42]
- Hallucination rate falls from 39% to 12%, but the post notes this is partly because the model answers fewer questions (answer rate 60%→36%); its AA-Omniscience score rises from 6 to 17 even as accuracy drops from 32% to 26%.[^glm-5-4-aa-intelligence-index-42]
- 单任务成本几乎不变：GLM-5.4 为 5.08 美元，GLM-5.3 为 5.01 美元，token 价格相同；输入占总成本 93%，平均输入从 1620 万升至 1700 万 token（AA-Briefcase 输入总量由 16 亿升至 39 亿，增加 24 美分），更短的输出（7.9 万 vs 11.9 万 token）省下 17 美分。[^glm-5-4-aa-intelligence-index-42]
- Cost per task is nearly unchanged: $5.08 vs $5.01 for GLM-5.3 at identical token prices; input is 93% of task cost, average input rose from 16.2M to 17.0M tokens (AA-Briefcase total input grew from 1.6B to 3.9B, adding 24¢), while shorter outputs (79k vs 119k tokens) saved 17¢.[^glm-5-4-aa-intelligence-index-42]
- 模型细节：7500 亿参数 Loop Transformer，100 万 token 上下文；支持文本、图像、视频输入，仅文本输出；定价为每百万输入 token 1.40 美元、缓存输入 0.26 美元、输出 4.40 美元；首发闭源，通过 Z.ai API 提供。[^glm-5-4-aa-intelligence-index-42]
- Model details: a 750B-parameter Loop Transformer with a 1M-token context; text/image/video input and text output; priced at $1.40 per million input tokens, $0.26 per million cached input, and $4.40 per million output; proprietary at launch, served via Z.ai's API.[^glm-5-4-aa-intelligence-index-42]

## 相关 / Related

- 原文：[链接](https://x.com/ArtificialAnlys/status/2128925339179221033)。 / Original: [link](https://x.com/ArtificialAnlys/status/2128925339179221033).
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)

[^glm-5-4-aa-intelligence-index-42]: GLM-5.4 Scores 42 on the Artificial Analysis Intelligence Index
