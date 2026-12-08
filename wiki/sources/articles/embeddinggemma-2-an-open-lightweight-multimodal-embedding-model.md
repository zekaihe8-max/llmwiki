---
type: Source
title: "EmbeddingGemma 2：面向端侧的开源轻量多模态嵌入模型"
title_en: "EmbeddingGemma 2: an open, lightweight multimodal embedding model"
description: "Google 发布基于 Gemma 4、Apache 2.0 许可的 7.4 亿参数多模态嵌入模型，统一文本、图像、音频与视频向量空间，可在端侧运行。"
description_en: "Google releases EmbeddingGemma 2, a 740-million-parameter open multimodal embedding model based on Gemma 4 under Apache 2.0, unifying text, image, audio, and video in a shared embedding space for on-device inference."
resource: https://blog.google/innovation-and-ai/technology/developers-tools/embeddinggemma-2
tags: [google, gemma, embedding, multimodal, on-device, open-weight]
sources:
  - id: google-embeddinggemma-2
    resource: https://blog.google/innovation-and-ai/technology/developers-tools/embeddinggemma-2
    title: "EmbeddingGemma 2: an open, lightweight multimodal embedding model"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-08T19:46:11+08:00
---

# EmbeddingGemma 2：面向端侧的开源轻量多模态嵌入模型

*EmbeddingGemma 2: an open, lightweight multimodal embedding model*

「Google 博客」称，EmbeddingGemma 2 是面向端侧多模态嵌入的最强模型，原生将文本、图像、音频和视频映射到统一嵌入空间，基于 Gemma 4 架构并采用商业友好的 Apache 2.0 许可发布，参数量为 7.4 亿。[^google-embeddinggemma-2]

The Google blog says EmbeddingGemma 2 is the most capable model for on-device multimodal embeddings, natively mapping text, images, audio, and video into a unified embedding space. Built on the Gemma 4 architecture and released under a commercially permissive Apache 2.0 license, it has 740 million parameters.[^google-embeddinggemma-2]

## 摘要 / Summary

- 模型共 7.4 亿参数，基于 Gemma 4 架构；文本仅需 2.7 亿参数，可选视觉（1.7 亿）和音频（3 亿）编码器实现全多模态支持。[^google-embeddinggemma-2]
- 740 million parameters, built on Gemma 4; text-only workloads need as little as 270M parameters, with optional vision (170M) and audio (300M) encoders for full multimodal support.[^google-embeddinggemma-2]
- 采用 Matryoshka 表示学习，输出向量可从 768 维动态截断至 512、256 或 128 维，最高可节省 6 倍存储；上下文窗口为 8K 标记，是前代 4 倍。[^google-embeddinggemma-2]
- Uses Matryoshka Representation Learning to truncate output vectors from 768 dimensions to 512, 256, or 128, saving up to 6x storage; 8K token context window, 4x larger than EmbeddingGemma 1.[^google-embeddinggemma-2]
- 在 Google Pixel 11 Pro 上，量化后文本权重约需 191 MB 活跃内存，全多模态模型约需 567 MB。[^google-embeddinggemma-2]
- On a Google Pixel 11 Pro with quantization, text-only weights require about 191 MB active RAM and the full multimodal model about 567 MB.[^google-embeddinggemma-2]
- 在 MTEB Code 上代码性能提升 9.92 分（从 68.76 到 78.68），适合本地代码库索引与语义代码搜索。[^google-embeddinggemma-2]
- Code performance improves by 9.92 points on MTEB Code (from 68.76 to 78.68), suiting local codebase indexing and semantic code search.[^google-embeddinggemma-2]
- 采用 Apache 2.0 许可，模型权重在 Hugging Face 和 Kaggle 提供，并支持 transformers、sentence-transformers、vLLM、llama.cpp、Ollama 等工具。[^google-embeddinggemma-2]
- Released under Apache 2.0; weights available on Hugging Face and Kaggle, with support for transformers, sentence-transformers, vLLM, llama.cpp, Ollama, and other tools.[^google-embeddinggemma-2]

## 相关 / Related

- 原文：[链接](https://blog.google/innovation-and-ai/technology/developers-tools/embeddinggemma-2)。 / Original: [link](https://blog.google/innovation-and-ai/technology/developers-tools/embeddinggemma-2).
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [可编程边缘计算 / Programmable edge compute](../../topics/programmable-edge-compute.md)

[^google-embeddinggemma-2]: EmbeddingGemma 2: an open, lightweight multimodal embedding model
