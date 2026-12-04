---
type: Source
title: "Qwen4-35B-A3B 本地档"
title_en: "Qwen4-35B-A3B Local Archive"
description: "千问开源的 35B 稀疏多模态模型号称可在 18GB 显存本地运行，并成为 150B 以下最强模型。"
description_en: "Alibaba's open-source 35B sparse multimodal model is claimed to run locally on 18GB VRAM and become the strongest model under 150B."
resource: https://x.com/lxfater/status/2128721016138444832
tags: [qwen, open-weight, local-llm, multimodal, moe]
sources:
  - id: qwen4-35b-a3b-local-archive
    resource: https://x.com/lxfater/status/2128721016138444832
    title: "Qwen4-35B-A3B Local Archive"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:14:17+08:00
---

# Qwen4-35B-A3B 本地档

*Qwen4-35B-A3B Local Archive*

「帖文称」千问刚开源 Qwen4-35B-A3B，总参数约 57B，主干 35B 为 MoE 架构，每 token 仅激活约 3.8B 参数，可在 18GB 内存加 RTX 5090 上本地运行，并号称在 Artificial Analysis 上拿 25 分，成为 150B 以下最智能模型。[^qwen4-35b-a3b-local-archive]

The post claims Alibaba has just open-sourced Qwen4-35B-A3B, with about 57B total parameters and a 35B MoE backbone activating only about 3.8B parameters per token; it can reportedly run locally on 18GB memory with an RTX 5090 and scored 25 on Artificial Analysis, making it the smartest model under 150B.[^qwen4-35b-a3b-local-archive]

## 摘要 / Summary

- 「帖文称」Qwen4-35B-A3B 总参数约 57B，由 35B 主干 MoE、20B 查表和 2B 预测模块组成，主干含 256 个专家，每次仅激活 9 个。[^qwen4-35b-a3b-local-archive]
- The post claims Qwen4-35B-A3B totals about 57B parameters, consisting of a 35B MoE backbone, a 20B lookup table, and a 2B prediction module; the backbone has 256 experts with only 9 activated at a time.[^qwen4-35b-a3b-local-archive]
- 模型原生支持图文视频输入，原生上下文窗口为 1M token，并在 Apache 2.0 协议下开放权重。[^qwen4-35b-a3b-local-archive]
- The model natively supports image and video input, has a native 1M-token context window, and releases weights under Apache 2.0.[^qwen4-35b-a3b-local-archive]
- 「帖文称」Artificial Analysis 评测得分 25 分，超越同级 Inkling 2 Mini（20 分）和 124B 的 Ling-3.2-air（23 分），是 150B 以下最智能模型。[^qwen4-35b-a3b-local-archive]
- The post claims an Artificial Analysis score of 25, surpassing Inkling 2 Mini (20) and 124B Ling-3.2-air (23), making it the smartest model under 150B.[^qwen4-35b-a3b-local-archive]
- 可在 18GB 内存配合 RTX 5090 本地运行，「帖文称」速度可达 512.1 token/秒，并提供 Unsloth 本地部署指南。[^qwen4-35b-a3b-local-archive]
- It can run locally with 18GB memory and an RTX 5090; the post claims a speed of 512.1 tokens/second and links an Unsloth local deployment guide.[^qwen4-35b-a3b-local-archive]
- 20B 查表每生成 1 个 token 仅抽查 16 行，几乎不增加计算开销。[^qwen4-35b-a3b-local-archive]
- The 20B lookup table reads only 16 rows per generated token, adding almost no compute overhead.[^qwen4-35b-a3b-local-archive]

## 相关 / Related

- 原文：[链接](https://x.com/lxfater/status/2128721016138444832)。 / Original: [link](https://x.com/lxfater/status/2128721016138444832).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)

[^qwen4-35b-a3b-local-archive]: Qwen4-35B-A3B Local Archive
