---
type: Source
title: "Anthropic 公开 Claude 预训练 loss 曲线，Kaplan 解读 loss 作为前沿节奏指标的三大缺陷"
title_en: "Anthropic releases Claude pretraining loss curves; Kaplan details three flaws of loss as a frontier pacing indicator"
description: "帖文梳理 Jared Kaplan 关于预训练 loss 作为 AI 前沿发展节奏指标的观点，指出仅凭 loss 设限的三个缺陷并主张多指标并用。"
description_en: "The post summarizes Jared Kaplan's views on pretraining loss as a pacing indicator for AI frontier development, outlining three flaws of loss-based caps and advocating multiple indicators."
resource: https://x.com/shao__meng/status/2129009204308681117
tags: [ai-safety, pretraining-loss, frontier-ai, model-evaluation]
sources:
  - id: shao-meng-pretraining-loss-pacing
    resource: https://x.com/shao__meng/status/2129009204308681117
    title: "Anthropic releases Claude pretraining loss curves; Kaplan details three flaws of loss as a frontier pacing indicator"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T20:05:16+08:00
---

# Anthropic 公开 Claude 预训练 loss 曲线，Kaplan 解读 loss 作为前沿节奏指标的三大缺陷

*Anthropic releases Claude pretraining loss curves; Kaplan details three flaws of loss as a frontier pacing indicator*

「帖文称」OpenAI 首席科学家分享 GPT 预训练 loss 趋势后，Anthropic 科学总监 Jared Kaplan 亦公开了 Claude 系列模型的预训练 loss 曲线，并讨论将 loss 用于前沿模型发展节奏控制的优势与局限。[^shao-meng-pretraining-loss-pacing]

The post says that after OpenAI's chief scientist shared GPT pretraining loss trends, Anthropic's Chief Science Officer Jared Kaplan also published pretraining loss curves for the Claude series and discussed the advantages and limitations of using loss to pace frontier model development.[^shao-meng-pretraining-loss-pacing]

## 摘要 / Summary

- Anthropic 今年发布的多数 Claude 模型训练算力均低于 1e26 FLOPs，许多明显更少。[^shao-meng-pretraining-loss-pacing]
- Most Claude models released by Anthropic this year were trained with less than 1e26 FLOPs, many significantly less.[^shao-meng-pretraining-loss-pacing]
- 各实验室的预训练 loss 绝对高度不可跨公司比较，但曲线形态可以对照。[^shao-meng-pretraining-loss-pacing]
- Absolute pretraining loss values are not comparable across companies, but curve shapes can be compared.[^shao-meng-pretraining-loss-pacing]
- 仅按 loss 设限会漏掉大量能力：GPT-4.5 loss 低于 o3，但 AECI 仅 137，而 o3 达 149。[^shao-meng-pretraining-loss-pacing]
- Relying on loss alone misses capabilities: GPT-4.5 has lower loss than o3, but AECI is only 137 versus o3's 149.[^shao-meng-pretraining-loss-pacing]
- Kaplan 建议除 loss 外，同时跟踪训练后总体能力、模型规避监测器的能力，以及 AI 加速 AI 研究的程度。[^shao-meng-pretraining-loss-pacing]
- Kaplan recommends tracking overall post-training capability, the model's ability to evade monitors, and the extent to which AI accelerates AI research alongside loss.[^shao-meng-pretraining-loss-pacing]
- Dario Amodei 提议，训练出推进前沿的内部模型后，在固定天数内不将其用于能力向研发。[^shao-meng-pretraining-loss-pacing]
- Dario Amodei proposed that after training an internal model that advances the frontier, it should not be used for capability R&D for a fixed number of days.[^shao-meng-pretraining-loss-pacing]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2129009204308681117)。 / Original: [link](https://x.com/shao__meng/status/2129009204308681117).
- Topic: [为前沿踩下节奏的立法原则 / Legislative principles for pacing the frontier](../../topics/pacing-the-frontier-legislation.md)
- Topic: [前沿训练环境隔离 / Frontier training containment](../../topics/frontier-training-containment.md)
- Topic: [驻场第三方评估 / Embedded third-party evals](../../topics/embedded-third-party-evals.md)

[^shao-meng-pretraining-loss-pacing]: Anthropic releases Claude pretraining loss curves; Kaplan details three flaws of loss as a frontier pacing indicator
