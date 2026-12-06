---
type: Source
title: "ApexLM：固定算力预算下从零预训练 10.8GB 基础语言模型"
title_en: "ApexLM: Pre-training a 1.06B-parameter base language model from scratch under a fixed H100 compute budget"
description: "介绍 ApexLM 项目：在 16 块 H100 GPU、24 小时固定算力预算下，从零预训练一个 10.8 GB、10.6 亿活跃参数的自包含基础语言模型，并以字节级 BPB 和多域基准评估其性能。"
description_en: "Introduces ApexLM, a self-contained 1.06B-parameter base language model pre-trained from scratch under a 24-hour, 16-GPU H100 budget, evaluated via byte-level BPB and standard base-model benchmarks."
resource: https://pretrainbench.org/papers/1123-192759-70e0
tags: [language-model, pretraining, h100, bpb, moe, muon]
sources:
  - id: apexlm-fixed-budget-pretraining
    resource: https://pretrainbench.org/papers/1123-192759-70e0
    title: "ApexLM: Pre-training a 1.06B-parameter base language model from scratch under a fixed H100 compute budget"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:13:52+08:00
---

# ApexLM：固定算力预算下从零预训练 10.8GB 基础语言模型

*ApexLM: Pre-training a 1.06B-parameter base language model from scratch under a fixed H100 compute budget*

「帖文称」ApexLM 是一个在固定 24 小时、16 块 NVIDIA H100 算力预算下从零预训练的基础语言模型，最终检查点为 10.8 GB BF16、10.6 亿活跃参数，100% 基于标准 PyTorch/HuggingFace 自包含。项目采用字节级 BPE 分词器（bpe_65k）、665 亿唯一 token 的 11 域去污语料、混合 Muon/AdamW 优化器，并通过严格留出的 8 域 BPB 验证套件与 10 项下游基准评估模型能力。[^apexlm-fixed-budget-pretraining]

The article describes ApexLM, a base language model pre-trained from scratch under a fixed 24-hour, 16-GPU NVIDIA H100 compute budget, yielding a 10.8 GB BF16 checkpoint with 1.06B active parameters and 100% self-contained standard PyTorch/HuggingFace implementation. It uses a byte-level BPE tokenizer (bpe_65k), a 66.5B-unique-token 11-domain decontaminated corpus, a hybrid Muon/AdamW optimizer, and evaluates with a strictly held-out 8-domain BPB suite plus 10 downstream base-model benchmarks.[^apexlm-fixed-budget-pretraining]

## 摘要 / Summary

- 使用 16 × NVIDIA H100 80GB SXM5（2 节点，EFA RDMA），24 小时墙钟时限，标准化原生 BF16 前向/反向并搭配 ZeRO-1 FP32 主权重，16 GPU 吞吐达 606.9k token/s。[^apexlm-fixed-budget-pretraining]
- Uses 16 × NVIDIA H100 80GB SXM5 (2 nodes, EFA RDMA) under a 24-hour wall-clock limit, standardizing on native BF16 forward/backward with ZeRO-1 FP32 master weights; 16-GPU throughput reaches 606.9k tokens/s.[^apexlm-fixed-budget-pretraining]
- 模型为 10.6 亿活跃参数、10.8 GB BF16 检查点的 GQA Transformer，包含 V-Res 残差、头门控注意力、等参数 ReLU2 前馈网络，以及 32 路专家、每 token 激活 4 路并带共享专家的细粒度 MoE。[^apexlm-fixed-budget-pretraining]
- The model is a 1.06B-active-parameter, 10.8 GB BF16 GQA Transformer featuring V-Res residual learning, headwise gated attention, iso-parameter ReLU2 FFN, and fine-grained MoE with 32 routed experts, k=4 active per token, plus one always-active shared expert.[^apexlm-fixed-budget-pretraining]
- 训练两款无归一化、字节级无损 BPE 分词器（bpe_32k 与 bpe_65k），bpe_65k 词表 65,536、兼容 uint16，整体压缩比 bpe_32k 提升 6.6%（4.031 vs 3.781 B/tok）。[^apexlm-fixed-budget-pretraining]
- Trains two normalization-free, byte-level lossless BPE tokenizers (bpe_32k and bpe_65k); bpe_65k has V=65,536, is uint16-compatible, and improves overall compression by 6.6% over bpe_32k (4.031 vs 3.781 bytes/token).[^apexlm-fixed-budget-pretraining]
- 构建 665 亿唯一 token（127.5 GB uint16）的 11 源去污多域语料，并严格留出 8 域、20.54 MB、每文档截断至 18,000 字符的保留验证集，用于 BPB 评估。[^apexlm-fixed-budget-pretraining]
- Builds a 66.5B-unique-token (127.5 GB uint16) 11-source decontaminated multi-domain corpus, and strictly reserves an 8-domain, 20.54 MB held-out validation set with documents truncated to 18,000 characters for BPB evaluation.[^apexlm-fixed-budget-pretraining]
- 混合优化器对 2D 矩阵使用 Muon (NS-5)，对嵌入、lm_head、路由器和 1D 归一化使用 fused AdamW，8 到 16 GPU 弱扩展效率达 97.4%。[^apexlm-fixed-budget-pretraining]
- The hybrid optimizer applies Muon (NS-5) to all 2D hidden attention/MLP/MoE matrices and fused AdamW to embeddings, lm_head, routers, and 1D norms/scalars, achieving 97.4% weak-scaling efficiency from 8 to 16 GPUs.[^apexlm-fixed-budget-pretraining]
- 分两阶段训练并采用 WSD 冷却与模型汤（Model Souping），RoPE 上下文从 4096 扩展至 8192，训练使用精确文档掩码与确定性因果推理，保证 BF16 下因果差异为 0.000000。[^apexlm-fixed-budget-pretraining]
- Training uses two stages with WSD cooldown and Model Souping, extends RoPE context from 4096 to 8192, and employs exact document-masked training with deterministic causal inference to guarantee a 0.000000 causality difference in BF16.[^apexlm-fixed-budget-pretraining]

## 相关 / Related

- 原文：[链接](https://pretrainbench.org/papers/1123-192759-70e0)。 / Original: [link](https://pretrainbench.org/papers/1123-192759-70e0).
- Topic: [工具产品自建模型抢话语权 / Tool products building own models for discourse power](../../topics/tools-building-own-models.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [AI 媒体内容回灌训练语料 / AI media content looping into training corpora](../../topics/ai-media-training-corpus-loop.md)

[^apexlm-fixed-budget-pretraining]: ApexLM: Pre-training a 1.06B-parameter base language model from scratch under a fixed H100 compute budget
