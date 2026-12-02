---
type: Source
title: "Mac Studio 桌面部署 1.1T 开源模型：Magnitude 估算 65–100 tok/s"
title_en: "Mac Studio Desktop Deployment of a 1.1T Open Model: Magnitude Estimates 65–100 tok/s"
description: "帖文讨论 Amazon Ergo 1.1T 开源模型在 Mac Studio 等桌面设备上的 Magnitude 流式推理与速度估算。"
description_en: "The post discusses Magnitude streaming inference and speed estimates for Amazon Ergo, a 1.1T open model, on desktop devices such as Mac Studio."
resource: https://x.com/servasyy_ai/status/2127987702247403944
tags: [open-weight, desktop-inference, local-inference, mac-studio, ssd-streaming]
sources:
  - id: mac-studio-desktop-ergo-inference
    resource: https://x.com/servasyy_ai/status/2127987702247403944
    title: "Mac Studio Desktop Deployment of a 1.1T Open Model: Magnitude Estimates 65–100 tok/s"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T21:01:39+08:00
---

# Mac Studio 桌面部署 1.1T 开源模型：Magnitude 估算 65–100 tok/s

*Mac Studio Desktop Deployment of a 1.1T Open Model: Magnitude Estimates 65–100 tok/s*

帖文称，Amazon Ergo 1.1T 开源模型可借助开源引擎 Magnitude 的 SSD Expert Streaming，在 Mac Studio 等桌面设备上以 2-bit 量化权重运行，并给出从约 65-100 tok/s 到约 6-12 tok/s 的多档硬件估算速度。[^mac-studio-desktop-ergo-inference]

The post says Amazon Ergo, a 1.1T open model, can run on desktop devices such as Mac Studio through Magnitude's SSD Expert Streaming with 2-bit quantized weights, and gives estimated speeds ranging from about 65-100 tok/s to about 6-12 tok/s across hardware tiers.[^mac-studio-desktop-ergo-inference]

## 摘要 / Summary

- 帖文称 Amazon Ergo 是 1.1T 参数开源模型，每 token 激活 55B 参数，可在自有硬件或 Bedrock 上运行。[^mac-studio-desktop-ergo-inference]
- The post says Amazon Ergo is a 1.1T-parameter open model with 55B active parameters per token, runnable on own hardware or Bedrock.[^mac-studio-desktop-ergo-inference]
- 帖文称开源引擎 Magnitude 可在桌面运行 Ergo，无需数据中心 GPU。[^mac-studio-desktop-ergo-inference]
- The post says the open-source engine Magnitude can run Ergo on the desktop without data-center GPUs.[^mac-studio-desktop-ergo-inference]
- 帖文称 SSD Expert Streaming 将约 310 GB 的 2-bit 量化权重在 GPU、内存和 SSD 间按需调度，以绕开显存墙。[^mac-studio-desktop-ergo-inference]
- The post says SSD Expert Streaming schedules roughly 310 GB of 2-bit quantized weights on demand across GPU, memory, and SSD to bypass the VRAM wall.[^mac-studio-desktop-ergo-inference]
- 帖文给出的 2-bit 估算速度包括：Mac Studio M5 Ultra 512GB 约 65-100 tok/s，M5 Ultra 256GB 约 28-48 tok/s，M5 Max 128GB 约 9-16 tok/s。[^mac-studio-desktop-ergo-inference]
- The post's 2-bit estimates include about 65-100 tok/s for Mac Studio M5 Ultra 512GB, 28-48 tok/s for M5 Ultra 256GB, and 9-16 tok/s for M5 Max 128GB.[^mac-studio-desktop-ergo-inference]
- 帖文还给出 RTX 5090 32GB 加 128GB RAM 约 8-14 tok/s，以及 DGX Spark / Strix Halo 128GB 约 6-12 tok/s 的估算。[^mac-studio-desktop-ergo-inference]
- The post also estimates about 8-14 tok/s for an RTX 5090 32GB with 128GB RAM, and 6-12 tok/s for DGX Spark / Strix Halo 128GB.[^mac-studio-desktop-ergo-inference]
- 帖文称正式支持将在本周晚些时候上线，真实基准数据会很快放出。[^mac-studio-desktop-ergo-inference]
- The post says official support will arrive later this week and real benchmark data will be released soon.[^mac-studio-desktop-ergo-inference]

## 相关 / Related

- 原文：[链接](https://x.com/servasyy_ai/status/2127987702247403944)。 / Original: [link](https://x.com/servasyy_ai/status/2127987702247403944).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)

[^mac-studio-desktop-ergo-inference]: Mac Studio Desktop Deployment of a 1.1T Open Model: Magnitude Estimates 65–100 tok/s
