---
type: Source
title: "nihui 将 MiniMax H3 塞进 ncnn + Vulkan，6GB 显存可本地跑未量化 BF16 视频模型"
title_en: "nihui ports MiniMax H3 to ncnn + Vulkan, enabling unquantized BF16 video model on 6GB VRAM locally"
description: "开发者 nihui 将 MiniMax H3 移植至 ncnn + Vulkan，实现零依赖单文件本地运行，支持多平台显卡与文生视频立体声输出。"
description_en: "Developer nihui ports MiniMax H3 to ncnn + Vulkan, enabling zero-dependency single-file local execution across multiple GPU platforms with text-to-video and stereo audio output."
resource: https://x.com/servasyy_ai/status/2127208065791668526
tags: [ai, local-inference, ncnn, vulkan, minimax-h3, video-generation, bf16]
sources:
  - id: nihui-minimax-h3-ncnn-vulkan
    resource: https://x.com/servasyy_ai/status/2127208065791668526
    title: "nihui ports MiniMax H3 to ncnn + Vulkan, enabling unquantized BF16 video model on 6GB VRAM locally"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T19:58:40+08:00
---

# nihui 将 MiniMax H3 塞进 ncnn + Vulkan，6GB 显存可本地跑未量化 BF16 视频模型

*nihui ports MiniMax H3 to ncnn + Vulkan, enabling unquantized BF16 video model on 6GB VRAM locally*

「帖文称」开源作者 nihui 把 MiniMax H3 塞进了 ncnn 和 Vulkan，仅需 4GB 内存加 6GB 显存即可在本地运行未量化 BF16 版本，视频与立体声音频同步输出，且无需 CUDA、Python、PyTorch 或 FFmpeg，支持 N 卡、AMD、Intel 及 Mac。[^nihui-minimax-h3-ncnn-vulkan]

The post claims that open-source author nihui has ported MiniMax H3 into ncnn and Vulkan, allowing the unquantized BF16 version to run locally with just 4GB memory and 6GB VRAM, outputting video and stereo audio simultaneously, without CUDA, Python, PyTorch, or FFmpeg, and supporting NVIDIA, AMD, Intel, and Mac.[^nihui-minimax-h3-ncnn-vulkan]

## 摘要 / Summary

- 基础 BF16 权重约占 128GB 硬盘空间，带多模态参考全套约 206GB，流式加载还需额外缓存空间。[^nihui-minimax-h3-ncnn-vulkan]
- Base BF16 weights occupy about 128GB disk space, the full set with multimodal reference about 206GB, and streaming loading requires additional cache space.[^nihui-minimax-h3-ncnn-vulkan]
- 官方实测 RTX 3060 单步从 sd.cpp 的 375 秒降至 138.9 秒，提速约 2.7 倍；AMD RX 9060 XT rough 模式可压至 24 秒/步。[^nihui-minimax-h3-ncnn-vulkan]
- Official testing shows RTX 3060 per-step time dropped from 375 seconds in sd.cpp to 138.9 seconds, about 2.7x faster; AMD RX 9060 XT rough mode can reach 24 seconds per step.[^nihui-minimax-h3-ncnn-vulkan]
- 支持文生视频+立体声、首尾帧、长视频中间关键帧、多模态参考和 LoRA，提供 pi-H3 2/4 步加速或 Pika Turbo。[^nihui-minimax-h3-ncnn-vulkan]
- Supports text-to-video with stereo audio, first-last frames, intermediate keyframes for long video, multimodal reference, and LoRA, with built-in pi-H3 2/4-step acceleration or Pika Turbo.[^nihui-minimax-h3-ncnn-vulkan]
- 启动方式为下载对应系统便携包、将权重放入 models/h3，再运行 h3-ncnn-vulkan 命令生成 output.webm。[^nihui-minimax-h3-ncnn-vulkan]
- Launch by downloading the portable package for the system, placing weights into models/h3, and running the h3-ncnn-vulkan command to generate output.webm.[^nihui-minimax-h3-ncnn-vulkan]

## 相关 / Related

- 原文：[链接](https://x.com/servasyy_ai/status/2127208065791668526)。 / Original: [link](https://x.com/servasyy_ai/status/2127208065791668526).
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)

[^nihui-minimax-h3-ncnn-vulkan]: nihui ports MiniMax H3 to ncnn + Vulkan, enabling unquantized BF16 video model on 6GB VRAM locally
