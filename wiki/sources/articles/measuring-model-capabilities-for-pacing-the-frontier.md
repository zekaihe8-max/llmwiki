---
type: Source
title: "测量模型能力以调节前沿节奏"
title_en: "Measuring model capabilities for pacing the frontier"
description: "文章讨论预训练损失作为前沿节奏指标的用途与局限。"
description_en: "The article discusses the usefulness and limitations of pretraining loss as a frontier-pacing metric."
resource: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
tags: [scaling-laws, benchmarks, alignment]
sources:
  - id: a01aee818330be8c
    resource: https://www.anthropic.com/research/measuring-capabilities-pacing-frontier
    title: "Measuring model capabilities for pacing the frontier"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T08:20:10+08:00
---

# 测量模型能力以调节前沿节奏

*Measuring model capabilities for pacing the frontier*

帖文称，Anthropic 分享自己的预训练损失曲线，回应以损失趋势帮助实验室设置“共同限制”的提议。文章认为损失是优秀的研究工具，但作为限制指标有三个缺点：无法反映强化学习带来的能力提升、容易被刷差或 Goodhart 化、只限制预训练会激励实验室加码强化学习。[^a01aee818330be8c]

The post says Anthropic shares its pretraining loss curve in response to proposals for using loss trends to set common pacing limits. It argues loss is a strong research tool but has three drawbacks as a limit: it misses RL-driven capability gains, can be gamed or Goodharted, and may incentivize more RL if only pretraining is limited.[^a01aee818330be8c]

## 摘要 / Summary

- 帖文称，Anthropic 公布预训练损失曲线，以回应 OpenAI 提出的用损失等指标帮助各实验室 pacing frontier 的思路。[^a01aee818330be8c]
- The post says Anthropic published its pretraining loss curve in response to OpenAI's proposal to use loss and other measures to help pace the frontier.[^a01aee818330be8c]
- 预训练损失常以困惑度表示，衡量原始预训练模型压缩文本信息的能力，不依赖强化学习阶段。[^a01aee818330be8c]
- Pretraining loss, often expressed as perplexity, measures the ability of raw pretrained models to compress text and does not depend on the RL stage.[^a01aee818330be8c]
- 文章列出损失作为限制指标的三个缺点：漏掉非预训练进展、容易被 game 或 Goodhart、只限预训练会促使实验室转向更多 RL。[^a01aee818330be8c]
- The article lists three drawbacks of loss as a limit: it misses progress outside pretraining, it can be gamed or Goodharted, and limiting only pretraining would incentivize labs to do more RL.[^a01aee818330be8c]
- 帖文称，AECI 显示相近的预训练损失可以对应不同能力，例如 Claude 3.5、3.6、3.7 Sonnet 的损失接近，但 AECI 分别为 130、133、140。[^a01aee818330be8c]
- The post says AECI shows near-identical pretraining losses can correspond to different capabilities: Claude 3.5, 3.6, and 3.7 Sonnet have similar losses but AECI scores of 130, 133, and 140.[^a01aee818330be8c]

## 相关 / Related

- 原文：[链接](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)。 / Original: [link](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier).
- Topic: [为前沿踩下节奏的立法原则 / Legislative principles for pacing the frontier](../../topics/pacing-the-frontier-legislation.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)
- Topic: [驻场第三方评估 / Embedded third-party evals](../../topics/embedded-third-party-evals.md)

[^a01aee818330be8c]: Measuring model capabilities for pacing the frontier
