---
type: Source
title: "Mac 上 1 小时音频 9 秒转完：Cohere Transcribe 2.0 Nano 在 M5 Pro 跑 397 倍实时"
title_en: "One Hour of Audio Transcribed in 9 Seconds on Mac: Cohere Transcribe 2.0 Nano Runs at 397x Real-Time on M5 Pro"
description: "Cohere Transcribe 2.0 Nano 以 Metal 原生重写，在 M5 Pro Mac GPU 上实现 1 小时音频约 9 秒转写，但去掉词级时间戳且未见热词注入。"
description_en: "Cohere Transcribe 2.0 Nano rewritten in Metal runs on Mac GPU, transcribing one hour of audio in about 9 seconds on M5 Pro, though word-level timestamps are removed and hotword injection is not visible."
resource: https://x.com/vista8/status/2130325704911024452
tags: [cohere, transcribe-2-0-nano, metal, mac-gpu, speech-to-text]
sources:
  - id: e243fec0d1b3bb6f
    resource: https://x.com/vista8/status/2130325704911024452
    title: "One Hour of Audio Transcribed in 9 Seconds on Mac: Cohere Transcribe 2.0 Nano Runs at 397x Real-Time on M5 Pro"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-10T09:46:30+08:00
---

# Mac 上 1 小时音频 9 秒转完：Cohere Transcribe 2.0 Nano 在 M5 Pro 跑 397 倍实时

*One Hour of Audio Transcribed in 9 Seconds on Mac: Cohere Transcribe 2.0 Nano Runs at 397x Real-Time on M5 Pro*

帖文称，Cohere 发布 Transcribe 2.0 Nano，并由 Claude 与开发者 Bradley 用 Metal 从头重写，可在 Mac GPU 上运行而无需 PyTorch 或 Core ML；在 M5 Pro 上号称 397 倍实时、1 小时音频约 9 秒转完，WER 为 1.77%，比 PyTorch 版本快 5.9 倍，但去掉了词级时间戳，也未看到热词注入，另有用户认为中文识别仍以 Qwen 0.6B 更稳当。[^e243fec0d1b3bb6f]

The post says Cohere released Transcribe 2.0 Nano, rewritten from scratch in Metal by Claude and developer Bradley to run on Mac GPU without PyTorch or Core ML; on M5 Pro it claims 397x real-time speed, about 9 seconds for one hour of audio, 1.77% WER matching Cohere's own code, and 5.9x faster than the PyTorch version, though word-level timestamps are removed and no hotword injection is seen, with some users still considering Qwen 0.6B more stable for Chinese.[^e243fec0d1b3bb6f]

## 摘要 / Summary

- Cohere 发布 Transcribe 2.0 Nano，由 Claude 与开发者 Bradley 用 Metal 从头重写，在 Mac GPU 上运行，无需 PyTorch 或 Core ML。[^e243fec0d1b3bb6f]
- Cohere released Transcribe 2.0 Nano, rewritten from scratch in Metal by Claude and developer Bradley, running on Mac GPU without PyTorch or Core ML.[^e243fec0d1b3bb6f]
- 帖文称在 M5 Pro 上实现 397 倍实时转录，1 小时音频约 9 秒转完，WER 为 1.77%，与 Cohere 官方代码一致。[^e243fec0d1b3bb6f]
- The post claims 397x real-time transcription on M5 Pro, about 9 seconds for one hour of audio, with 1.77% WER matching Cohere's own code.[^e243fec0d1b3bb6f]
- 比 Cohere 自身 PyTorch 版本快 5.9 倍。[^e243fec0d1b3bb6f]
- 5.9x faster than Cohere's own PyTorch version.[^e243fec0d1b3bb6f]
- 转写去掉了词级时间戳，且未观察到热词注入功能。[^e243fec0d1b3bb6f]
- Word-level timestamps are removed, and no hotword injection feature is observed.[^e243fec0d1b3bb6f]
- 有用户指出中文识别仍不如 Qwen 0.6B 稳当。[^e243fec0d1b3bb6f]
- Some users note Chinese recognition is still more stable with Qwen 0.6B.[^e243fec0d1b3bb6f]

## 相关 / Related

- 原文：[链接](https://x.com/vista8/status/2130325704911024452)。 / Original: [link](https://x.com/vista8/status/2130325704911024452).
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [播客 AI 精细转写精读 / Podcast AI fine-transcription close reads](../../topics/podcast-ai-fine-transcription-close-reads.md)
- Topic: [语音输入的口头转述与文书整理 / Oral transcript vs document polish in voice input](../../topics/voice-input-oral-vs-document-for-agents.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)

[^e243fec0d1b3bb6f]: One Hour of Audio Transcribed in 9 Seconds on Mac: Cohere Transcribe 2.0 Nano Runs at 397x Real-Time on M5 Pro
