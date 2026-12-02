---
type: Source
title: "Qwen4 开源三档型号被硬件厂商提前剧透"
title_en: "Qwen4 Open-Source Three-Tier Models Leaked Early by Hardware Vendors"
description: "AMD 与 Intel 代码仓库意外现身 Qwen4-4B、Qwen4-27B 和 Qwen4-35B-A3B，三款开源模型均已在消费级显卡上跑通 INT4 部署。"
description_en: "AMD and Intel code repositories accidentally revealed Qwen4-4B, Qwen4-27B, and Qwen4-35B-A3B; all three open-source models have reportedly run INT4 deployment on consumer-grade GPUs."
resource: https://x.com/lxfater/status/2127968668684308680
tags: [qwen4, open-weight-models, ai-leak, consumer-gpu, local-inference]
sources:
  - id: qwen4-open-source-models-hardware-leak
    resource: https://x.com/lxfater/status/2127968668684308680
    title: "Qwen4 Open-Source Three-Tier Models Leaked Early by Hardware Vendors"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T21:08:40+08:00
---

# Qwen4 开源三档型号被硬件厂商提前剧透

*Qwen4 Open-Source Three-Tier Models Leaked Early by Hardware Vendors*

「帖文称」AMD SGLang 仓库曾短暂出现 Qwen4-35B-A3B，Intel OpenVINO 又暴露 Qwen4-27B 和 Qwen4-4B，相关 PR 与提交随后 404，但三档开源模型的规格与显存占用已被提前剧透；文中还提到云端 Qwen4-Max API 已达每秒 100+ Token，底层为 2.4 万亿参数 MoE 模型。[^qwen4-open-source-models-hardware-leak]

The post claims that AMD's SGLang repository briefly showed Qwen4-35B-A3B, while Intel's OpenVINO exposed Qwen4-27B and Qwen4-4B; related PRs and commits soon returned 404, but specifications and VRAM usage for the three open-source tiers were already leaked. It also notes that cloud Qwen4-Max API has reached over 100 tokens per second, with a 2.4-trillion-parameter MoE base model.[^qwen4-open-source-models-hardware-leak]

## 摘要 / Summary

- Qwen4-4B 定位笔记本端侧模型，OpenVINO 测试的是 INT4 量化版，带 QSA 稀疏注意力，普通核显或 8G 小卡即可运行。[^qwen4-open-source-models-hardware-leak]
- Qwen4-4B is positioned as a laptop edge model; OpenVINO tested its INT4 quantized version with QSA sparse attention, runnable on integrated graphics or 8 GB cards.[^qwen4-open-source-models-hardware-leak]
- Qwen4-27B 定位单卡主力稠密模型，在 Intel Arc Pro B70 32G 上跑通 INT4，权重十几 G，24G 显卡或 32G Mac 可装下。[^qwen4-open-source-models-hardware-leak]
- Qwen4-27B is positioned as a single-card dense workhorse; it ran INT4 on Intel Arc Pro B70 32G, with weights around ten-plus GB, fitting 24 GB cards or 32 GB Macs.[^qwen4-open-source-models-hardware-leak]
- Qwen4-35B-A3B 是拼速度的 MoE 模型，总参数 35B、每次激活 3B，带稀疏注意力和 100 万上下文，INT4 权重约 20G，24G 显卡或 32G Mac 可塞下。[^qwen4-open-source-models-hardware-leak]
- Qwen4-35B-A3B is a speed-oriented MoE model with 35B total parameters and 3B activated per forward, featuring sparse attention and 1M context; INT4 weights are around 20 GB, fitting 24 GB cards or 32 GB Macs.[^qwen4-open-source-models-hardware-leak]
- AMD SGLang 与 Intel OpenVINO 中的相关 PR 和提交很快都返回 404，但泄露信息已被截图传播。[^qwen4-open-source-models-hardware-leak]
- Related PRs and commits in AMD SGLang and Intel OpenVINO quickly returned 404, but the leaked information had already been screenshotted and circulated.[^qwen4-open-source-models-hardware-leak]
- 文中提到云端 Qwen4-Max API 吐字速度已达每秒 100+ Token且未涨价，底子是 2.4 万亿参数的 MoE 模型。[^qwen4-open-source-models-hardware-leak]
- The post also mentions that cloud Qwen4-Max API speed has reached over 100 tokens per second without a price increase, based on a 2.4-trillion-parameter MoE model.[^qwen4-open-source-models-hardware-leak]
- AMD、Intel 和国产 GPU 都在赶首发适配，暗示内部已联调，开源发布可能已近在眼前。[^qwen4-open-source-models-hardware-leak]
- AMD, Intel, and domestic GPU vendors are rushing first-release adaptation, suggesting internal joint debugging is underway and open-source release may be imminent.[^qwen4-open-source-models-hardware-leak]

## 相关 / Related

- 原文：[链接](https://x.com/lxfater/status/2127968668684308680)。 / Original: [link](https://x.com/lxfater/status/2127968668684308680).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)

[^qwen4-open-source-models-hardware-leak]: Qwen4 Open-Source Three-Tier Models Leaked Early by Hardware Vendors
