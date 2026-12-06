---
type: Source
title: "无审查 Qwen4 流量榜与实测榜倒挂"
title_en: "Uncensored Qwen4: Download Traffic Inverts Against Measured Quality"
description: "帖文称下载热度最高的 Qwen4 无审查版本并非实测最强，dealignai 在 Q4 横评中分数领先。"
description_en: "The post claims the most downloaded uncensored Qwen4 model is not the strongest, while dealignai leads a Q4 quantized comparison."
resource: https://x.com/wquguru/status/2129430894322794936
tags: [qwen4, uncensored, model-eval, quantization, huggingface]
sources:
  - id: wquguru-qwen4-uncensored-traffic-vs-quality
    resource: https://x.com/wquguru/status/2129430894322794936
    title: "Uncensored Qwen4: Download Traffic Inverts Against Measured Quality"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T19:55:50+08:00
---

# 无审查 Qwen4 流量榜与实测榜倒挂

*Uncensored Qwen4: Download Traffic Inverts Against Measured Quality*

帖文称，时间线热转的 AtomicChat Qwen4 无审查版本并不是实测最强者。作者翻查 Hugging Face 上 47 个衍生仓库和独立横评后，认为流量榜与实测榜完全倒挂，并列出 7 个同条件 Q4 量化版本的结果。[^wquguru-qwen4-uncensored-traffic-vs-quality]

The post claims the trending AtomicChat uncensored Qwen4 model is not the top performer in practice. After reviewing 47 derivative Hugging Face repositories and independent comparisons, the author says download popularity and measured scores are inverted, and lists seven Q4-quantized variants under comparable conditions.[^wquguru-qwen4-uncensored-traffic-vs-quality]

## 摘要 / Summary

- 帖文称，自己翻查了 Hugging Face 上 47 个衍生仓库和独立横评，发现流量榜和实测榜完全倒挂。[^wquguru-qwen4-uncensored-traffic-vs-quality]
- The post says it reviewed 47 derivative Hugging Face repositories and independent comparisons, finding download traffic and measured rankings completely inverted.[^wquguru-qwen4-uncensored-traffic-vs-quality]
- 帖文称，在 Yamada_Ryoooo 的 70 题 Q4 量化横评里，最火的两家 AtomicChat 和 synthetic0x 都在 53 分档；真正排第一的是 dealignai，得 73.62 分，下载量只有 6.7 万。[^wquguru-qwen4-uncensored-traffic-vs-quality]
- According to the post, in Yamada_Ryoooo's 70-question Q4 quantized comparison, the two most popular variants, AtomicChat and synthetic0x, sit in the 53-point band; dealignai ranks first with 73.62 points and only 67,000 downloads.[^wquguru-qwen4-uncensored-traffic-vs-quality]
- 帖文称，dealignai 在 10 个维度中拿下 6 个第一，细节分 79.37 为全场最高。[^wquguru-qwen4-uncensored-traffic-vs-quality]
- The post states that dealignai takes first place in 6 of 10 dimensions, with a detail score of 79.37, the highest in the comparison.[^wquguru-qwen4-uncensored-traffic-vs-quality]
- 帖文称，AtomicChat 得 53.63 分，初版效果较一般且作者已紧急重发；Tenet-Unslop-v3 得 40.14 分，70 题中 25 题拒答。[^wquguru-qwen4-uncensored-traffic-vs-quality]
- The post says AtomicChat scores 53.63, its initial version was middling and the author has urgently reissued it; Tenet-Unslop-v3 scores 40.14 and refuses 25 of 70 questions.[^wquguru-qwen4-uncensored-traffic-vs-quality]
- 帖文称，dealignai 在工程上重跑全量 imatrix 校准，保留无损 BF16 mmproj 和重新校准的原生 MTP 投机解码头，并适配可换出的 --ple Engram 查表层。[^wquguru-qwen4-uncensored-traffic-vs-quality]
- The post claims dealignai reruns full imatrix calibration, preserves lossless BF16 mmproj and recalibrated native MTP speculative decoding heads, and adapts a swappable --ple Engram lookup layer.[^wquguru-qwen4-uncensored-traffic-vs-quality]

## 相关 / Related

- 原文：[链接](https://x.com/wquguru/status/2129430894322794936)。 / Original: [link](https://x.com/wquguru/status/2129430894322794936).
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)

[^wquguru-qwen4-uncensored-traffic-vs-quality]: Uncensored Qwen4: Download Traffic Inverts Against Measured Quality
