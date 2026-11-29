---
type: Source
title: "开源转写工具 WhisperX"
title_en: "WhisperX Open-Source Transcription Tool"
description: "WhisperX 是一个提供快速语音识别、词级时间戳和说话人分离的开源转写工具。"
description_en: "WhisperX is an open-source transcription tool offering fast speech recognition, word-level timestamps, and speaker diarization."
resource: https://github.com/m-bain/whisperX
tags: [whisperx, speech-recognition, open-source, speaker-diarization, transcription]
sources:
  - id: whisperx
    resource: https://github.com/m-bain/whisperX
    title: "WhisperX Open-Source Transcription Tool"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T20:04:21+08:00
---

# 开源转写工具 WhisperX

*WhisperX Open-Source Transcription Tool*

帖文称，WhisperX 是一个开源自动语音识别项目，主打使用 faster-whisper 后端进行批量推理，并提供词级时间戳、说话人分离和 VAD 预处理，适合需要更精细转写结果的场景。[^whisperx]

The post presents WhisperX as an open-source automatic speech recognition project that uses a faster-whisper backend for batched inference and provides word-level timestamps, speaker diarization, and VAD preprocessing for more precise transcription workflows.[^whisperx]

## 摘要 / Summary

- WhisperX 仓库称其可在 large-v2 模型下达到约 70 倍实时速度的自动语音识别。[^whisperx]
- The WhisperX repository states that it can achieve about 70x realtime automatic speech recognition with large-v2.[^whisperx]
- 它使用 faster-whisper 后端，并称 large-v2 在 beam_size=5 时所需 GPU 显存低于 8GB。[^whisperx]
- It uses the faster-whisper backend and states that large-v2 requires less than 8GB of GPU memory with beam_size=5.[^whisperx]
- WhisperX 通过 wav2vec2 对齐生成更准确的词级时间戳，并可结合 pyannote-audio 做多说话人识别。[^whisperx]
- WhisperX uses wav2vec2 alignment to produce more accurate word-level timestamps and can combine with pyannote-audio for multispeaker ASR.[^whisperx]
- 项目提供 VAD 预处理，用于减少幻觉并支持批处理，同时不降低词错误率。[^whisperx]
- The project includes VAD preprocessing to reduce hallucination and enable batching without WER degradation.[^whisperx]
- 安装方式包括通过 PyPI 执行 pip install whisperx，或使用 uvx whisperx。[^whisperx]
- Installation options include running pip install whisperx through PyPI or using uvx whisperx.[^whisperx]
- 启用说话人分离需要提供 Hugging Face 访问令牌，并接受 speaker-diarization-community-1 模型的用户协议。[^whisperx]
- Enabling speaker diarization requires a Hugging Face access token and acceptance of the user agreement for the speaker-diarization-community-1 model.[^whisperx]

## 相关 / Related

- 原文：[链接](https://github.com/m-bain/whisperX)。 / Original: [link](https://github.com/m-bain/whisperX).
- Topic: [播客 AI 精细转写精读 / Podcast AI fine-transcription close reads](../../topics/podcast-ai-fine-transcription-close-reads.md)
- Topic: [语音输入的口头转述与文书整理 / Oral transcript vs document polish in voice input](../../topics/voice-input-oral-vs-document-for-agents.md)
- Topic: [AI 辅助剪藏与媒体笔记 / AI-assisted clipping and media notes](../../topics/ai-assisted-clipping-and-notes.md)

[^whisperx]: WhisperX Open-Source Transcription Tool
