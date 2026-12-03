---
type: Source
title: "SGLang Paged Experts"
title_en: "SGLang Paged Experts"
description: "帖文称 SGLang 合入 Paged Experts，让 16GB 显存消费卡借助内存与 NVMe 运行大 MoE 模型。"
description_en: "The post says SGLang merged Paged Experts to let 16GB consumer GPUs run large MoE models using RAM and optional NVMe."
resource: https://x.com/lxfater/status/2128391126742683860
tags: [sglang, paged-experts, moe, inference, consumer-gpu]
sources:
  - id: sglang-paged-experts
    resource: https://x.com/lxfater/status/2128391126742683860
    title: "SGLang Paged Experts"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T20:17:28+08:00
---

# SGLang Paged Experts

*SGLang Paged Experts*

帖文称，SGLang 已将 Paged Experts 合入主干，可通过启动参数 --enable-paged-experts 开启。官方在 16GB RTX 5070 Ti 配 62GB 内存的环境下实测，帖文称其可运行包括 167GB DeepSeek-V4-Flash 在内的大 MoE 模型。[^sglang-paged-experts]

The post says SGLang has merged Paged Experts into its main branch and it can be enabled with --enable-paged-experts. It reports official tests on a 16GB RTX 5070 Ti with 62GB of RAM, claiming that large MoE models such as the 167GB DeepSeek-V4-Flash can run.[^sglang-paged-experts]

## 摘要 / Summary

- 帖文称 SGLang 已将 Paged Experts 合入主干，启动时加 --enable-paged-experts 即可开启；官方实测环境为 16GB RTX 5070 Ti 配 62GB 内存。[^sglang-paged-experts]
- The post says SGLang has merged Paged Experts into its main branch and it can be enabled with --enable-paged-experts; the reported test setup used a 16GB RTX 5070 Ti with 62GB of system memory.[^sglang-paged-experts]
- 帖文给出的单请求生成速度为：Qwen3-30B（17GB）241.5 tok/s，Qwen3-Next-80B（48GB）116.2 tok/s，DeepSeek-V4-Flash（167GB，加 NVMe）13.0 tok/s。[^sglang-paged-experts]
- The post reports single-request generation speeds of 241.5 tok/s for Qwen3-30B (17GB), 116.2 tok/s for Qwen3-Next-80B (48GB), and 13.0 tok/s for DeepSeek-V4-Flash (167GB, with NVMe).[^sglang-paged-experts]
- 帖文称传统卸载方案可能需要为每个 token 反复搬运卸出的权重，而 Paged Experts 把显存当作专家缓存：热专家留在显存，全量权重放在内存，装不下再使用 NVMe。[^sglang-paged-experts]
- The post says traditional offloading may repeatedly move offloaded weights for each token, while Paged Experts treats GPU memory as an expert cache: hot experts stay on the GPU, full weights live in RAM, and overflow can use NVMe.[^sglang-paged-experts]
- 帖文称推理时未命中的专家由 GPU 内完成查找和搬入，并顶掉最久未使用的专家，不需要等待 CPU，计算也留在显卡上。[^sglang-paged-experts]
- The post says cache misses are looked up and moved by the GPU, replacing the least recently used expert, without waiting for the CPU and while computation remains on the GPU.[^sglang-paged-experts]
- 帖文称以 Qwen3-30B 为例，每层有 128 个专家，其中 91 个可留在显存，未命中需要临时搬运的比例只有 0.8%。[^sglang-paged-experts]
- The post gives Qwen3-30B as an example: each layer has 128 experts, 91 can remain in GPU memory, and only 0.8% are reported to require temporary movement due to misses.[^sglang-paged-experts]
- 帖文称即便模型原本能装进显存，也可以少留一些专家，把省出的显存用于 KV cache，从而支持更长上下文或更高并发。[^sglang-paged-experts]
- The post says that even when the model could fit in GPU memory, keeping fewer experts can free memory for KV cache, enabling longer context or higher concurrency.[^sglang-paged-experts]

## 相关 / Related

- 原文：[链接](https://x.com/lxfater/status/2128391126742683860)。 / Original: [link](https://x.com/lxfater/status/2128391126742683860).
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)

[^sglang-paged-experts]: SGLang Paged Experts
