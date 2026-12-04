---
type: Source
title: "面壁开源端侧智能体模型 MiniCPM5-15B-A2.5B"
title_en: "OpenBMB Open-Sources On-Device Agent Model MiniCPM5-15B-A2.5B"
description: "帖文称面壁智能开源稀疏 MoE 端侧智能体模型 MiniCPM5-15B-A2.5B，15B 总参数、单次激活 2.5B、支持 524K 上下文，主打手机本地推理。"
description_en: "According to the post, OpenBMB released the sparse-MoE on-device agent model MiniCPM5-15B-A2.5B, with 15B total / 2.5B active parameters and 524K context, aimed at on-phone local inference."
resource: https://x.com/0xLogicrw/status/2128795193499595014
tags: [on-device, open-weights, sparse-moe, benchmark, agents, phone]
sources:
  - id: minicpm5-15b-a2-5b-on-device-agent
    resource: https://x.com/0xLogicrw/status/2128795193499595014
    title: "OpenBMB Open-Sources On-Device Agent Model MiniCPM5-15B-A2.5B"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:11:41+08:00
---

# 面壁开源端侧智能体模型 MiniCPM5-15B-A2.5B

*OpenBMB Open-Sources On-Device Agent Model MiniCPM5-15B-A2.5B*

帖文称面壁智能开源了面向端侧智能体的基础模型 MiniCPM5-15B-A2.5B，采用稀疏混合专家（MoE）架构，总参数 15B、单次推理仅激活 2.5B，支持 524K 上下文。帖文引用 Artificial Analysis 独立评测与面壁自测数据，称其在 20B 以下模型的能力密度上排名第一，并展示在手机端运行的量化表现与权重开放情况；相关分数多为厂商或帖文自述，未独立核实。[^minicpm5-15b-a2-5b-on-device-agent]

According to the post, OpenBMB open-sourced MiniCPM5-15B-A2.5B, an on-device agent foundation model using a sparse mixture-of-experts (MoE) design with 15B total parameters, 2.5B active per inference, and 524K context. The post cites Artificial Analysis and OpenBMB self-tests claiming top capability density under 20B, and highlights quantized on-phone performance and open weights; these figures are largely self-reported and not independently verified.[^minicpm5-15b-a2-5b-on-device-agent]

## 摘要 / Summary

- 架构为稀疏 MoE：总参数 15B，单次推理仅激活 2.5B，支持 524K 上下文。[^minicpm5-15b-a2-5b-on-device-agent]
- Sparse MoE design: 15B total parameters, only 2.5B active per inference, with 524K context.[^minicpm5-15b-a2-5b-on-device-agent]
- 帖文称 Artificial Analysis 的 Intelligence Index v5.0.2 得 11 分，排 20B 以下第一，高于 30B 的 Meta Muse Glimmer（6 分）与 Google Gemma 4 31B（4 分）。[^minicpm5-15b-a2-5b-on-device-agent]
- The post claims a score of 11 on Artificial Analysis's Intelligence Index v5.0.2, ranking first under 20B and above 30B-scale Meta Muse Glimmer (6) and Google Gemma 4 31B (4).[^minicpm5-15b-a2-5b-on-device-agent]
- 面壁对 10 款 9B–35B 开源模型的 36 项自测中，它以 64.4 均分居首，高于 Qwen3.6-35B-A3B（59.9）与 Qwen3.6-27B（63.0），SWE-Bench Pro Verified（52.2）和 IMO-ProofBench（64.1）均为对比组最高。[^minicpm5-15b-a2-5b-on-device-agent]
- In OpenBMB's own 36-test run over 10 open models (9B–35B), it led with a 64.4 average, above Qwen3.6-35B-A3B (59.9) and Qwen3.6-27B (63.0), with the top SWE-Bench Pro Verified (52.2) and IMO-ProofBench (64.1) in the group.[^minicpm5-15b-a2-5b-on-device-agent]
- 帖文称它在 CMO 2026 决赛得 123 分（满分 126）获官方金牌，并在 IMO 2026 自测未接触赛题下得 32 分，超过 29 分金牌线，成为首个达 IMO 金牌水准的端侧模型；推理阶段用「生成、验证、优化」闭环多轮自检修错。[^minicpm5-15b-a2-5b-on-device-agent]
- The post says it scored 123/126 at the CMO 2026 final for an official gold, and 32 on an IMO 2026 self-test without seeing the problems, above the 29-point gold line—claimed as the first on-device model at IMO-gold level—using a generate/verify/optimize loop with multi-round self-repair.[^minicpm5-15b-a2-5b-on-device-agent]
- 4-bit 量化版仍有 8.49 GB，手机难装全量；面壁把专家预取写进训练阶段，预测准确率平均提高约 11 个百分点，iPhone 18 Pro Max 内存不限时达 52 tokens/s，压到约 3 GB 仍可跑到 30 tokens/s。[^minicpm5-15b-a2-5b-on-device-agent]
- The 4-bit quantized version is still 8.49 GB and hard to fit on a phone; OpenBMB baked expert prefetching into training, improving prediction accuracy by ~11 percentage points on average, with iPhone 18 Pro Max hitting 52 tokens/s unlimited and 30 tokens/s at ~3 GB memory use.[^minicpm5-15b-a2-5b-on-device-agent]
- 权重以 Apache 2.0 在 Hugging Face 和魔搭社区开放，支持 llama.cpp、Ollama 本地部署，可接入 Claude Code、Codex、OpenCode 在个人设备上处理代码与文档。[^minicpm5-15b-a2-5b-on-device-agent]
- Weights are released under Apache 2.0 on Hugging Face and ModelScope, supporting local deployment via llama.cpp and Ollama, and can plug into Claude Code, Codex, and OpenCode for code and documents on personal devices.[^minicpm5-15b-a2-5b-on-device-agent]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2128795193499595014)。 / Original: [link](https://x.com/0xLogicrw/status/2128795193499595014).
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [芯片上的 Agent Runtime / On-chip Agent runtime](../../topics/on-chip-agent-runtime.md)
- Topic: [中国开源领先与美国算力优势 / China open-source lead and US compute advantage](../../topics/china-open-source-lead-us-compute.md)

[^minicpm5-15b-a2-5b-on-device-agent]: OpenBMB Open-Sources On-Device Agent Model MiniCPM5-15B-A2.5B
