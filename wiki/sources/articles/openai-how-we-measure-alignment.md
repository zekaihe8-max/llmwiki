---
type: Source
title: "OpenAI：如何测量模型对齐"
title_en: "OpenAI: How We Measure Alignment"
description: "OpenAI 称通过固定任务评测、训练与部署监控及对抗性审计组合评估模型不对齐风险。"
description_en: "OpenAI says it combines fixed-task evaluations, training and deployment monitoring, and adversarial auditing to assess model misalignment risk."
resource: https://x.com/OpenAI/status/2128551052429635794
tags: [alignment, openai, ai-safety, model-evaluation]
sources:
  - id: openai-how-we-measure-alignment
    resource: https://x.com/OpenAI/status/2128551052429635794
    title: "OpenAI: How We Measure Alignment"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T08:25:20+08:00
---

# OpenAI：如何测量模型对齐

*OpenAI: How We Measure Alignment*

帖文称，测量对齐很困难，因为模型要在远超可测试范围的更多情境中按预期行事。OpenAI 表示其结合固定任务评测、训练与内部部署期间的监控，以及对抗性审计来诱发失败；每种方法都有局限，但合起来可为其评估不对齐风险、决定何时与如何发布新模型提供更强证据。帖文还称，随着模型能力进步，来自上一代的对齐证据可能不足以覆盖下一代，因此会继续投入研究以发展更可靠的对齐测量方式。[^openai-how-we-measure-alignment]

The post says measuring alignment is difficult because models must behave as intended across far more situations than can be tested. OpenAI says it combines evaluations on fixed tasks, monitoring during training and internal deployment, and adversarial auditing to elicit failures; each method has limitations, but together they provide stronger evidence for assessing misalignment risk and deciding when and how to release new models. It adds that as model capabilities advance, alignment evidence from one generation may no longer be enough for the next, so OpenAI continues investing in research for more reliable ways to measure alignment.[^openai-how-we-measure-alignment]

## 摘要 / Summary

- OpenAI 在固定任务上开展对齐评测。[^openai-how-we-measure-alignment]
- OpenAI runs alignment evaluations on fixed tasks.[^openai-how-we-measure-alignment]
- OpenAI 在模型训练和内部部署期间进行监控。[^openai-how-we-measure-alignment]
- OpenAI monitors models during training and internal deployment.[^openai-how-we-measure-alignment]
- OpenAI 使用对抗性审计来诱发模型失败。[^openai-how-we-measure-alignment]
- OpenAI uses adversarial auditing to elicit model failures.[^openai-how-we-measure-alignment]
- 帖文称每种方法都有局限，但组合使用能为评估不对齐风险提供更强证据。[^openai-how-we-measure-alignment]
- The post says each method has limitations, but combining them provides stronger evidence for assessing misalignment risk.[^openai-how-we-measure-alignment]
- 这些证据被用于决定何时以及如何发布新模型。[^openai-how-we-measure-alignment]
- This evidence is used to decide when and how to release new models.[^openai-how-we-measure-alignment]
- 帖文称随着能力进步，上一代模型的对齐证据可能不再足够。[^openai-how-we-measure-alignment]
- The post says that as capabilities advance, alignment evidence from one generation may no longer be enough.[^openai-how-we-measure-alignment]

## 相关 / Related

- 原文：[链接](https://x.com/OpenAI/status/2128551052429635794)。 / Original: [link](https://x.com/OpenAI/status/2128551052429635794).
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)
- Topic: [网络能力测评越权事件的对齐评估 / Alignment assessment after cyber-eval incidents](../../topics/cyber-eval-incident-alignment.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)

[^openai-how-we-measure-alignment]: OpenAI: How We Measure Alignment
