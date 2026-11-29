---
type: Source
title: "中国电信开源 Xing4.1-Preview：32 页报告直陈昇腾短板"
title_en: "China Telecom Open-Sources Xing4.1-Preview With a Candid Ascend Technical Report"
description: "帖文称中国电信开源 285B 昇腾大模型 Xing4.1-Preview，其技术报告罕见地直面芯片短板并给出务实优化。"
description_en: "The post says China Telecom open-sourced the 285B Ascend model Xing4.1-Preview, whose technical report unusually confronts chip limitations and describes practical optimizations."
resource: https://x.com/lxfater/status/2126911557523173460
tags: [china-telecom, ascend, open-source, llm, technical-report]
sources:
  - id: a858975803a35bc5-china-telecom-xing41-preview
    resource: https://x.com/lxfater/status/2126911557523173460
    title: "China Telecom Open-Sources Xing4.1-Preview With a Candid Ascend Technical Report"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T19:57:50+08:00
---

# 中国电信开源 Xing4.1-Preview：32 页报告直陈昇腾短板

*China Telecom Open-Sources Xing4.1-Preview With a Candid Ascend Technical Report*

帖文称，中国电信开源了 Xing4.1-Preview：285B 总参数、17B 激活、支持百万上下文，使用 8192 张昇腾 910C 与 MindSpore 训练，并以 Apache 2.0 发布。作者认为其 32 页技术报告难得没有吹牛，直接说明昇腾 910C 的向量计算与显存带宽短板，以及为适配硬件所做的架构、并行和 CPU 绑核优化。[^a858975803a35bc5-china-telecom-xing41-preview]

The post says China Telecom open-sourced Xing4.1-Preview, a 285B-total/17B-active model with million-token context trained on 8,192 Ascend 910C chips with MindSpore under Apache 2.0. The author praises its 32-page report for being unusually candid about Ascend 910C bottlenecks and the architecture, parallelism, and CPU-pinning changes made to improve throughput.[^a858975803a35bc5-china-telecom-xing41-preview]

## 摘要 / Summary

- 帖文称，Xing4.1-Preview 总参数 285B、激活 17B，支持百万上下文，使用 8192 张昇腾 910C 和 MindSpore 训练，并以 Apache 2.0 开源。[^a858975803a35bc5-china-telecom-xing41-preview]
- The post says Xing4.1-Preview has 285B total parameters, 17B active parameters, million-token context, was trained on 8,192 Ascend 910C chips with MindSpore, and is open-sourced under Apache 2.0.[^a858975803a35bc5-china-telecom-xing41-preview]
- 报告称昇腾 910C 矩阵算力强，但向量计算和显存带宽吃紧，直接照搬英伟达深层架构会导致逐层调度拖慢集群。[^a858975803a35bc5-china-telecom-xing41-preview]
- The report says Ascend 910C has strong matrix compute but constrained vector compute and memory bandwidth, and directly copying NVIDIA-style deep architectures would slow the cluster through layer-by-layer scheduling.[^a858975803a35bc5-china-telecom-xing41-preview]
- 为适配硬件，报告称模型从 60 层压到 45 层并把专家做宽，训练吞吐提升约 10%；用超节点内混合分片 HSDP 替代流水线并行，吞吐提升 16.1%；宿主机 CPU 绑核隔离系统服务，带来 5% 到 10% 吞吐提升。[^a858975803a35bc5-china-telecom-xing41-preview]
- To fit the hardware, the report says the model was compressed from 60 layers to 45 layers with wider experts, improving training throughput by about 10%; hybrid sharding within supernodes replaced pipeline parallelism for a 16.1% throughput gain; and host CPU pinning isolated system services for another 5% to 10% throughput gain.[^a858975803a35bc5-china-telecom-xing41-preview]
- 帖文称报告对自家数据表述保守：4.68 倍长文本提速被注明为仿真器估算，线上实测可能更保守，省显存和改通信也标清仍有开销。[^a858975803a35bc5-china-telecom-xing41-preview]
- The post says the report is conservative about its own numbers: the 4.68x long-text speedup is noted as a simulator estimate and may be lower in production, while memory savings and communication changes are described with remaining costs.[^a858975803a35bc5-china-telecom-xing41-preview]
- 开源交付方面，帖文称提供转好的 PyTorch 权重，SGLang 原生支持、vLLM 有官方插件；评测提到 SWE-Bench Pro V2 74.5 分，超过 DeepSeek-V4-Flash。[^a858975803a35bc5-china-telecom-xing41-preview]
- For open-source delivery, the post says converted PyTorch weights are provided, with native SGLang support and an official vLLM plugin; the evaluation mentions a SWE-Bench Pro V2 score of 74.5, above DeepSeek-V4-Flash.[^a858975803a35bc5-china-telecom-xing41-preview]

## 相关 / Related

- 原文：[链接](https://x.com/lxfater/status/2126911557523173460)。 / Original: [link](https://x.com/lxfater/status/2126911557523173460).
- Topic: [中国开源领先与美国算力优势 / China open-source lead and US compute advantage](../../topics/china-open-source-lead-us-compute.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)

[^a858975803a35bc5-china-telecom-xing41-preview]: China Telecom Open-Sources Xing4.1-Preview With a Candid Ascend Technical Report
