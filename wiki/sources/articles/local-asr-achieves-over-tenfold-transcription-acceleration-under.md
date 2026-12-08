---
type: Source
title: "本地 ASR 在 Agent“100x 许愿”下实现十几倍转写加速"
title_en: "Local ASR achieves over tenfold transcription acceleration under Agent '100x wish'"
description: "张立行未换设备或模型，仅让 Agent 许愿 100x 更快，便让本地 Qwen3-ASR 在 Mac Studio 和 RTX 3060 上大幅提速，甚至超越 FunASR。"
description_en: "Without changing devices or models, Zhang Lixing simply asked an Agent for 100x faster performance, dramatically speeding up local Qwen3-ASR on Mac Studio and RTX 3060, even surpassing FunASR."
resource: https://x.com/bylixing/status/2129846225344373155
tags: [asr, local-ai, agent, gpu, transcription, ambition]
sources:
  - id: bylixing-100x-asr-wish
    resource: https://x.com/bylixing/status/2129846225344373155
    title: "Local ASR achieves over tenfold transcription acceleration under Agent '100x wish'"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-08T08:43:41+08:00
---

# 本地 ASR 在 Agent“100x 许愿”下实现十几倍转写加速

*Local ASR achieves over tenfold transcription acceleration under Agent '100x wish'*

「帖文称」张立行在 X 上发布，未更换设备、小模型或降低准确率，仅给 Agent 许愿“需要 100x faster”。两个此前开源的本地 ASR 服务在 Qwen3-ASR 上实现大幅加速：Mac Studio 纯转写 1 小时音频从 7.5 分钟降至 18.7 秒（约 192x 实时），加说话人区分降至 41.6 秒并反超 FunASR，RTX 3060 12G 带字级时间戳从 3 分钟降至 29.8 秒（约 121x 实时）。他将此归因于底层模型能力进步及自身野心提升。[^bylixing-100x-asr-wish]

According to the post, Zhang Lixing (@bylixing) did not change devices, small models, or accuracy, but simply asked an Agent for '100x faster' performance. Two previously open-sourced local ASR services running Qwen3-ASR were dramatically accelerated: on Mac Studio, pure transcription of one hour of audio dropped from 7.5 minutes to 18.7 seconds (~192x real-time); with speaker diarization it dropped to 41.6 seconds (~86.5x real-time), surpassing FunASR; on a consumer RTX 3060 12G with word-level timestamps, it dropped from 3 minutes to 29.8 seconds (~121x real-time). He attributes the gains to improved underlying model capabilities and greater personal ambition.[^bylixing-100x-asr-wish]

## 摘要 / Summary

- Mac Studio 跑 Qwen3-ASR 纯转写：1 小时音频从 7.5 分钟压到 18.7 秒，提速约 24 倍，192x 实时。[^bylixing-100x-asr-wish]
- Mac Studio Qwen3-ASR pure transcription: 1 hour audio reduced from 7.5 minutes to 18.7 seconds, ~24x speedup, 192x real-time.[^bylixing-100x-asr-wish]
- Mac Studio 跑 Qwen3 + 说话人区分：从 7.5 分钟压到 41.6 秒，提速约 11 倍，86.5x 实时，反超 FunASR。[^bylixing-100x-asr-wish]
- Mac Studio Qwen3 + speaker diarization: from 7.5 minutes to 41.6 seconds, ~11x speedup, 86.5x real-time, surpassing FunASR.[^bylixing-100x-asr-wish]
- RTX 3060 12G 跑 Qwen3 + 字级时间戳：从 3 分钟压到 29.8 秒，提速约 6 倍，121x 实时。[^bylixing-100x-asr-wish]
- Consumer RTX 3060 12G Qwen3 + word-level timestamps: from 3 minutes to 29.8 seconds, ~6x speedup, 121x real-time.[^bylixing-100x-asr-wish]
- 未换设备、未换小模型、未降准确率，仅给 Agent 许愿“100x faster”。[^bylixing-100x-asr-wish]
- No device, small model, or accuracy changes; only asked the Agent for '100x faster'.[^bylixing-100x-asr-wish]
- 归因于两个 ASR 项目底层从 opus4.6 演进，以及现代 SOTA 模型能力快速进步。[^bylixing-100x-asr-wish]
- Attributed to the two ASR projects evolving from an opus4.6 foundation and rapid progress in modern SOTA model capabilities.[^bylixing-100x-asr-wish]
- 野心逐渐变大；隐藏瓶颈是人的野心而非仅注意力。[^bylixing-100x-asr-wish]
- Ambition is growing; the hidden bottleneck is human ambition, not just attention.[^bylixing-100x-asr-wish]

## 相关 / Related

- 原文：[链接](https://x.com/bylixing/status/2129846225344373155)。 / Original: [link](https://x.com/bylixing/status/2129846225344373155).
- Topic: [把目标抬到更野心直到摸清 AI 前沿 / Raise ambition until you find the AI frontier](../../topics/raise-ambition-until-ai-frontier.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [播客 AI 精细转写精读 / Podcast AI fine-transcription close reads](../../topics/podcast-ai-fine-transcription-close-reads.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)

[^bylixing-100x-asr-wish]: Local ASR achieves over tenfold transcription acceleration under Agent '100x wish'
