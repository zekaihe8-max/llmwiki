---
type: Source
title: "富士通 PHOTON 架构到底有多猛？"
title_en: "How Strong Is Fujitsu's PHOTON Architecture?"
description: "帖文追问富士通 PHOTON 架构的真实性，并转述其提升推理吞吐、降低算力与内存占用的说法。"
description_en: "The post questions Fujitsu's PHOTON architecture and relays claims of higher inference throughput and lower compute and memory usage."
resource: https://x.com/Gorden_Sun/status/2128774061396459630
tags: [fujitsu, photon, llm-inference, benchmark, model-trial]
sources:
  - id: fujitsu-photon-architecture-claims
    resource: https://x.com/Gorden_Sun/status/2128774061396459630
    title: "How Strong Is Fujitsu's PHOTON Architecture?"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:11:58+08:00
---

# 富士通 PHOTON 架构到底有多猛？

*How Strong Is Fujitsu's PHOTON Architecture?*

帖文称，富士通推出 PHOTON 架构并启动相关模型试运行；该架构可将现有开源 Transformer 模型转为层级结构，按语义单元理解文本，帖文声称其在约百万 token 长文本上推理吞吐量最高达 11.4 倍，原本需要 10 台 GPU 服务器的系统开发任务可缩减至 1 台。[^fujitsu-photon-architecture-claims]

The post says Fujitsu has launched a trial of models based on its PHOTON architecture, which it claims converts existing open-source Transformers into hierarchical, semantic-unit structures and can raise inference throughput by up to 11.4x on roughly million-token inputs while reducing a 10-GPU-server development task to one.[^fujitsu-photon-architecture-claims]

## 摘要 / Summary

- 帖文称，富士通的文章宣布启动基于 PHOTON 架构的模型试运行。[^fujitsu-photon-architecture-claims]
- The post says Fujitsu's article announces a model trial based on the PHOTON architecture.[^fujitsu-photon-architecture-claims]
- 帖文称，该架构可将现有开源 Transformer 模型转化为层级结构，按语义单元理解文本，从而降低推理算力与内存占用。[^fujitsu-photon-architecture-claims]
- The post says the architecture converts existing open-source Transformer models into hierarchical structures, understands text by semantic units, and thereby lowers inference compute and memory usage.[^fujitsu-photon-architecture-claims]
- 帖文称，在处理约百万 token 的长文本时，转换后的模型推理吞吐量最高达到原来的 11.4 倍，原本需要 10 台 GPU 服务器的系统开发任务可缩减至 1 台。[^fujitsu-photon-architecture-claims]
- The post says that for roughly million-token long text, the converted model's inference throughput reaches up to 11.4x the original, and a system-development task that required 10 GPU servers can be reduced to one.[^fujitsu-photon-architecture-claims]
- 帖文称，富士通基于该架构从头训练了一个 35B 参数模型，在 26 项主流基准测试中平均分达到 56.5%，超过 Gemma 4 的 37.6%。[^fujitsu-photon-architecture-claims]
- The post says Fujitsu trained a 35B-parameter model from scratch on this architecture, scoring an average 56.5% across 26 mainstream benchmarks, above Gemma 4's 37.6%.[^fujitsu-photon-architecture-claims]
- 帖文还链接了富士通公告和去年 12 月发布的论文。[^fujitsu-photon-architecture-claims]
- The post also links to Fujitsu's announcement and a paper released last December.[^fujitsu-photon-architecture-claims]

## 相关 / Related

- 原文：[链接](https://x.com/Gorden_Sun/status/2128774061396459630)。 / Original: [link](https://x.com/Gorden_Sun/status/2128774061396459630).
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)
- Topic: [大厂推理成本效率被低估 / Big-lab inference cost efficiency is underestimated](../../topics/lab-inference-serving-cost-efficiency.md)

[^fujitsu-photon-architecture-claims]: How Strong Is Fujitsu's PHOTON Architecture?
