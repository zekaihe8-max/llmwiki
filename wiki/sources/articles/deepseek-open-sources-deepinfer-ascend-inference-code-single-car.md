---
type: Source
title: "DeepSeek 开源 DeepInfer 昇腾推理代码，单卡推理可盈利"
title_en: "DeepSeek Open-Sources DeepInfer Ascend Inference Code, Single-Card Inference Turns Profitable"
description: "帖文称 DeepSeek 开源自研推理框架 DeepInfer 的昇腾生产代码，并披露 950DT 单卡推理可盈利、代码兼容英伟达与昇腾、推理先于预训练落地国产替代。"
description_en: "The post claims DeepSeek open-sourced its self-developed DeepInfer inference framework's Ascend production code, disclosing that 950DT single-card inference is profitable, code is compatible with both NVIDIA and Ascend, and inference leads pre-training in domestic substitution."
resource: https://x.com/xiaomovps/status/2128008259848298880
tags: [deepseek, deepinfer, ascend, inference, ai-infrastructure]
sources:
  - id: xiaomovps-deepseek-deepinfer-ascend-open-source
    resource: https://x.com/xiaomovps/status/2128008259848298880
    title: "DeepSeek Open-Sources DeepInfer Ascend Inference Code, Single-Card Inference Turns Profitable"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:56:36+08:00
---

# DeepSeek 开源 DeepInfer 昇腾推理代码，单卡推理可盈利

*DeepSeek Open-Sources DeepInfer Ascend Inference Code, Single-Card Inference Turns Profitable*

「帖文称」DeepSeek 昨晚开源自研推理框架 DeepInfer 的昇腾生产代码，并披露昇腾 950DT 已扛下 V4.1 Flash 的线上大规模推理。帖文列出三个信号：98K 超长输入下 950DT 首字延迟 277 毫秒，闲时半价单卡每小时净赚 118 元，而海外顶级卡每小时赚 318 元；DeepInfer 一套代码兼容英伟达与昇腾，改环境变量即可切换，相当于解耦 CUDA；推理已率先站稳国产卡，预训练仍是最后硬骨头。[^xiaomovps-deepseek-deepinfer-ascend-open-source]

The post claims DeepSeek open-sourced its self-developed DeepInfer inference framework's Ascend production code last night, disclosing that Ascend 950DT has taken over V4.1 Flash's large-scale online inference. It lists three signals: under 98K super-long input, 950DT first-token latency is 277 ms, and at off-peak half price a single card nets 118 yuan per hour versus 318 yuan for an overseas top card; DeepInfer uses one codebase compatible with both NVIDIA and Ascend, switchable via an environment variable, effectively decoupling CUDA; inference has taken the lead on domestic chips while pre-training remains the final hard problem.[^xiaomovps-deepseek-deepinfer-ascend-open-source]

## 摘要 / Summary

- 帖文称 DeepSeek 开源 DeepInfer 昇腾生产代码，已用于 V4.1 Flash 线上大规模推理，而非从头预训练。[^xiaomovps-deepseek-deepinfer-ascend-open-source]
- The post claims DeepSeek open-sourced DeepInfer's Ascend production code, already used for V4.1 Flash large-scale online inference rather than from-scratch pre-training.[^xiaomovps-deepseek-deepinfer-ascend-open-source]
- 98K 超长输入下，昇腾 950DT 首字延迟 277 毫秒，闲时半价单卡每小时净赚 118 元，海外顶级卡每小时赚 318 元。[^xiaomovps-deepseek-deepinfer-ascend-open-source]
- Under 98K super-long input, Ascend 950DT first-token latency is 277 ms; at off-peak half price, a single card nets 118 yuan per hour versus 318 yuan for an overseas top card.[^xiaomovps-deepseek-deepinfer-ascend-open-source]
- DeepInfer 一套代码同时兼容英伟达和昇腾，改环境变量即可切换，相当于把 CUDA 解耦。[^xiaomovps-deepseek-deepinfer-ascend-open-source]
- DeepInfer uses one codebase compatible with both NVIDIA and Ascend, switchable via an environment variable, effectively decoupling CUDA.[^xiaomovps-deepseek-deepinfer-ascend-open-source]
- 帖文称此前 V4 权重被海外扒出 Blackwell 初始化指纹，昇腾 910C 年中跑通千卡后训练，现在推理靠 950DT 站稳，年底看能否打通从零预训练。[^xiaomovps-deepseek-deepinfer-ascend-open-source]
- The post claims V4 weights previously showed Blackwell initialization fingerprints overseas, Ascend 910C ran thousand-card post-training mid-year, and now inference is stable on 950DT while year-end will test whether zero pre-training can be broken.[^xiaomovps-deepseek-deepinfer-ascend-open-source]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2128008259848298880)。 / Original: [link](https://x.com/xiaomovps/status/2128008259848298880).
- Topic: [DeepSeek 自营推理相对聚合平台 / DeepSeek first-party inference vs aggregators](../../topics/deepseek-inference-vs-aggregators.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)
- Topic: [中国开源领先与美国算力优势 / China open-source lead and US compute advantage](../../topics/china-open-source-lead-us-compute.md)
- Topic: [Pro 与 Flash 模型策略 / Pro vs Flash model strategy](../../topics/pro-vs-flash-model-strategy.md)

[^xiaomovps-deepseek-deepinfer-ascend-open-source]: DeepSeek Open-Sources DeepInfer Ascend Inference Code, Single-Card Inference Turns Profitable
