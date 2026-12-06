---
type: Source
title: "PreTrainBench gemini-4-neon-seed2 模型"
title_en: "PreTrainBench gemini-4-neon-seed2 Model"
description: "一个由 PreTrainBench 从零训练的 53.8 亿参数文本生成模型，采用 ApexLM 稀疏专家混合架构。"
description_en: "A 5.38B-parameter text-generation model trained from scratch by PreTrainBench, using the ApexLM sparse mixture-of-experts decoder architecture."
resource: https://huggingface.co/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0
tags: [model, text-generation, transformers, safetensors, mixture-of-experts, from-scratch]
sources:
  - id: 5be75bc66d4cbc5d
    resource: https://huggingface.co/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0
    title: "PreTrainBench gemini-4-neon-seed2 Model"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:14:41+08:00
---

# PreTrainBench gemini-4-neon-seed2 模型

*PreTrainBench gemini-4-neon-seed2 Model*

「帖文称」PreTrainBench 发布了 gemini-4-neon-seed2-1123-192759-70e0，这是一个文本生成模型，总参数量 53.8 亿，每 token 激活约 11.9 亿参数，使用 BF16 权重。该模型由 ApexLM 稀疏专家混合解码器组成，共 24 层，上下文窗口 8192 标记，词表 65536，并声称从零开始训练，使用了 370 亿个标记。[^5be75bc66d4cbc5d]

The page presents PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0, a text-generation model with 5.38B total parameters and about 1.19B active per token, in BF16 weights. It is built on the ApexLM sparse mixture-of-experts decoder with 24 layers, an 8192-token context window, and a 65536 vocabulary, and is described as trained from scratch on 37.0B tokens.[^5be75bc66d4cbc5d]

## 摘要 / Summary

- 模型 ID 为 PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0，作者组织为 PreTrainBench，管道标签为文本生成，使用 Transformers 和 Safetensors。[^5be75bc66d4cbc5d]
- Model ID is PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0, authored by the PreTrainBench organization, with pipeline tag text-generation and libraries Transformers and Safetensors.[^5be75bc66d4cbc5d]
- 总参数量 53.8 亿（BF16），每 token 使用约 11.9 亿参数；模型文件总大小约 10.76 GB，未分片。[^5be75bc66d4cbc5d]
- Total parameters 5.38B in BF16, about 1.19B used per token; total model file size about 10.76 GB, unsharded.[^5be75bc66d4cbc5d]
- 架构为 24 层 ApexLM 专家混合解码器，每层 32 个专家，每 token 选 4 个并加 1 个共享专家，第 0 层为密集层，上下文 8192 标记，词表 65536。[^5be75bc66d4cbc5d]
- Architecture is a 24-layer ApexLM mixture-of-experts decoder with 32 experts per layer, 4 selected per token plus one shared expert; layer 0 is dense, context is 8192 tokens, vocabulary is 65536.[^5be75bc66d4cbc5d]
- 帖文称该模型从零开始训练，使用两台 8 卡 H100 机器运行约 24 小时，训练标记 370 亿个，未使用预训练权重。[^5be75bc66d4cbc5d]
- The post claims the model was trained from scratch on two 8-GPU H100 machines for about 24 hours, training on 37.0B tokens with no pretrained weights.[^5be75bc66d4cbc5d]
- 验证困惑度相关指标：标准权重下 BPB 0.730，等权重下 0.769；少样本基准 v3 得分 36.3，v2 得分 33.6；过去一个月下载量 1,004。[^5be75bc66d4cbc5d]
- Validation metrics: BPB 0.730 under standard weighting and 0.769 under equal weighting; few-shot benchmark scores 36.3 on v3 and 33.6 on v2; downloads in the last month 1,004.[^5be75bc66d4cbc5d]

## 相关 / Related

- 原文：[链接](https://huggingface.co/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0)。 / Original: [link](https://huggingface.co/PreTrainBench/gemini-4-neon-seed2-1123-192759-70e0).
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [工具产品自建模型抢话语权 / Tool products building own models for discourse power](../../topics/tools-building-own-models.md)

[^5be75bc66d4cbc5d]: PreTrainBench gemini-4-neon-seed2 Model
