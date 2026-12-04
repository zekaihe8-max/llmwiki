---
type: Source
title: "阿里通义千问开源 Qwen4-35B-A3B，Apache 2.0 权重与 1M 原生上下文"
title_en: "Alibaba Tongyi Qianwen Open-Sources Qwen4-35B-A3B Under Apache 2.0 With 1M Native Context"
description: "阿里通义千问发布开源权重模型 Qwen4-35B-A3B，35B 总参数、3B 激活，原生支持 1M 上下文与多模态输入。"
description_en: "Alibaba Tongyi Qianwen releases open-weight model Qwen4-35B-A3B with 35B total parameters, 3B activated, native 1M context and multimodal input."
resource: https://x.com/shao__meng/status/2128687306794283366
tags: [qwen, open-weight, moe, alibaba]
sources:
  - id: qwen4-35b-a3b-open-weight
    resource: https://x.com/shao__meng/status/2128687306794283366
    title: "Alibaba Tongyi Qianwen Open-Sources Qwen4-35B-A3B Under Apache 2.0 With 1M Native Context"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:10:13+08:00
---

# 阿里通义千问开源 Qwen4-35B-A3B，Apache 2.0 权重与 1M 原生上下文

*Alibaba Tongyi Qianwen Open-Sources Qwen4-35B-A3B Under Apache 2.0 With 1M Native Context*

「帖文称」阿里通义千问开源 Qwen4-35B-A3B，采用 Apache 2.0 权重，总参数 35B、每步激活 3B，原生多模态 MoE 架构，支持 1,048,576 token 原生上下文，并可在量化后单卡运行；帖文还称其在多数基准上优于稠密 Qwen3.8-27B，并在约三分之一体量下对标 Qwen3.8-Flash-Next。[^qwen4-35b-a3b-open-weight]

The post says Alibaba Tongyi Qianwen has open-sourced Qwen4-35B-A3B under Apache 2.0 weights, with 35B total parameters and 3B activated per step, a native multimodal MoE architecture, and native 1,048,576-token context, runnable on a single card after quantization; the post also claims it outperforms dense Qwen3.8-27B on most benchmarks and matches Qwen3.8-Flash-Next at about one-third the size.[^qwen4-35b-a3b-open-weight]

## 摘要 / Summary

- 权重与许可：Qwen4-35B-A3B 在 Hugging Face 与 ModelScope 上线，许可为 Apache 2.0，另有官方 FP8 仓库。[^qwen4-35b-a3b-open-weight]
- Weights and license: Qwen4-35B-A3B is available on Hugging Face and ModelScope under Apache 2.0, with an official FP8 repository also provided.[^qwen4-35b-a3b-open-weight]
- 模型规格：35B 总参数、3B 激活，原生 1M（1,048,576）token 上下文，原生多模态 MoE，输入覆盖文本、图像和视频。[^qwen4-35b-a3b-open-weight]
- Model specs: 35B total parameters, 3B activated, native 1M (1,048,576) token context, native multimodal MoE, input covering text, images, and video.[^qwen4-35b-a3b-open-weight]
- 推理与部署：量化后可在单卡运行；生产推理推荐 SGLang、vLLM、TokenSpeed，本地支持 llama.cpp、Ollama、Unsloth、MLX 和 LiteRT-LM。[^qwen4-35b-a3b-open-weight]
- Inference and deployment: runnable on a single card after quantization; production inference recommends SGLang, vLLM, TokenSpeed, local supports llama.cpp, Ollama, Unsloth, MLX, and LiteRT-LM.[^qwen4-35b-a3b-open-weight]
- 架构细节：文本解码器 40 层，256 个专家每次激活 8 个路由专家加 1 个共享专家；QSA 按 4 个 token 分组检索，最多 512 组，回看预算 2048 个 token。[^qwen4-35b-a3b-open-weight]
- Architecture details: 40-layer text decoder, 256 experts with 8 routed plus 1 shared activated per step; QSA retrieves in groups of 4 tokens, up to 512 groups, lookback budget 2048 tokens.[^qwen4-35b-a3b-open-weight]
- 评测表现：对 Qwen3.8-27B 在 12 项基准中 10 项领先、Chartography 持平、仅 GPQA 落后；对 Flash-Next 6 项更高、6 项更低，整体接近。[^qwen4-35b-a3b-open-weight]
- Benchmark performance: leads Qwen3.8-27B on 10 of 12 benchmarks, ties Chartography, trails only GPQA; vs Flash-Next 6 higher and 6 lower, overall comparable.[^qwen4-35b-a3b-open-weight]
- 云端定价：Qwen Cloud 输入每百万 token 0.06 美元、输出 0.36 美元，普通请求最大输入 991K、最大输出 128K。[^qwen4-35b-a3b-open-weight]
- Cloud pricing: Qwen Cloud input $0.06 per million tokens, output $0.36 per million tokens; regular requests max input 991K, max output 128K.[^qwen4-35b-a3b-open-weight]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2128687306794283366)。 / Original: [link](https://x.com/shao__meng/status/2128687306794283366).
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [Pro 与 Flash 模型策略 / Pro vs Flash model strategy](../../topics/pro-vs-flash-model-strategy.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)

[^qwen4-35b-a3b-open-weight]: Alibaba Tongyi Qianwen Open-Sources Qwen4-35B-A3B Under Apache 2.0 With 1M Native Context
