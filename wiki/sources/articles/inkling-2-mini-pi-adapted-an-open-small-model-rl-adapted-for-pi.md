---
type: Source
title: "Inkling-2-Mini-pi-adapted：为 Pi 1.7.0 做强化学习适配的开源小模型"
title_en: "Inkling-2-Mini-pi-adapted: an open small model RL-adapted for Pi 1.7.0"
description: "帖文称 Hugging Face Harness Hub 为 Pi 1.7.0 强化学习训练了 Inkling-2-Mini-pi-adapted，在省 Token 和工具调用上有提升，但本地 GGUF 尚未完整复测。"
description_en: "The post says Hugging Face Harness Hub RL-tuned Inkling-2-Mini-pi-adapted for Pi 1.7.0, improving token and tool-call efficiency, though local GGUF results are not fully retested."
resource: https://x.com/xiaomovps/status/2128062618015301660
tags: [agents, local-models, pi-harness, token-efficiency]
sources:
  - id: inkling-2-mini-pi-adapted
    resource: https://x.com/xiaomovps/status/2128062618015301660
    title: "Inkling-2-Mini-pi-adapted: an open small model RL-adapted for Pi 1.7.0"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:55:44+08:00
---

# Inkling-2-Mini-pi-adapted：为 Pi 1.7.0 做强化学习适配的开源小模型

*Inkling-2-Mini-pi-adapted: an open small model RL-adapted for Pi 1.7.0*

帖文称，Hugging Face Harness Hub 针对 Pi 1.7.0 用强化学习训出 Inkling-2-Mini-pi-adapted；其底模是 26.4B 总参、3.4B 激活的开源模型，按 Apache 2.0 发布。帖文还称其在一小时 Terminal-Bench 2.1 里通过率提升、工具调用和输出 Token 下降，但漂亮跑分来自 vLLM，GGUF 量化版尚未完整复测。[^inkling-2-mini-pi-adapted]

The post says Hugging Face Harness Hub RL-trained Inkling-2-Mini-pi-adapted for Pi 1.7.0, using an open base model with 26.4B total and 3.4B active parameters under Apache 2.0. It also says the adapted model improved one-hour Terminal-Bench 2.1 pass rates while cutting tool calls and output tokens, but the strong scores come from vLLM and the GGUF build is not fully retested.[^inkling-2-mini-pi-adapted]

## 摘要 / Summary

- Inkling-2-Mini-pi-adapted 是 Hugging Face Harness Hub 为 Pi 1.7.0 用强化学习训练的模型，底模总参 26.4B、激活 3.4B，按 Apache 2.0 放出。[^inkling-2-mini-pi-adapted]
- Inkling-2-Mini-pi-adapted is a model RL-trained by Hugging Face Harness Hub for Pi 1.7.0; the base has 26.4B total parameters and 3.4B active parameters, released under Apache 2.0.[^inkling-2-mini-pi-adapted]
- 本地可挂 27MB GGUF LoRA 补丁，或下载 28GB Q8 合并版；帖文称 32GB 内存的 Mac 可以运行。[^inkling-2-mini-pi-adapted]
- Locally, users can apply a 27MB GGUF LoRA patch or download the 28GB Q8 merged version; the post says a 32GB-memory Mac can run it.[^inkling-2-mini-pi-adapted]
- 在 Terminal-Bench 2.1 一小时限时测里，平均通过率从 44.2% 升到 56.9%，pass@3 从 56.2% 升到 70.8%，且 25 分钟追平原版 1 小时成绩，超时次数减半。[^inkling-2-mini-pi-adapted]
- In the one-hour Terminal-Bench 2.1 test, average pass rate rose from 44.2% to 56.9% and pass@3 rose from 56.2% to 70.8%; the adapted model matched the original model's full one-hour result in 25 minutes and halved timeouts.[^inkling-2-mini-pi-adapted]
- 在两种版本都能解出的题上，Pi 工具调用减少 22% 到 33%，输出 Token 节省 38% 到 40%。[^inkling-2-mini-pi-adapted]
- On problems both versions can solve, Pi tool calls dropped by 22% to 33% and output tokens fell by 38% to 40%.[^inkling-2-mini-pi-adapted]
- 把时限放宽到 4 小时后，原版 58.1%、适配版 61.0%；帖文认为专属训练主要是让模型在有限时间和步数里少走弯路，并非提升智商上限，且训练脚本和完整评估轨迹未全放。[^inkling-2-mini-pi-adapted]
- With a four-hour limit, the original reached 58.1% and the adapted version 61.0%; the post argues the dedicated training mainly reduces detours under limited time and steps rather than raising the intelligence ceiling, and training scripts and full evaluation traces are not all released.[^inkling-2-mini-pi-adapted]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2128062618015301660)。 / Original: [link](https://x.com/xiaomovps/status/2128062618015301660).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)

[^inkling-2-mini-pi-adapted]: Inkling-2-Mini-pi-adapted: an open small model RL-adapted for Pi 1.7.0
