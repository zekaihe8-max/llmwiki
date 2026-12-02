---
type: Source
title: "许愿式复刻：Gemini 4 Carbon 调用工具链重制短视频"
title_en: "Wishful Replication: Gemini 4 Carbon Recreates a Short Video by Calling Tools"
description: "帖文称作者让 Gemini 4 Carbon 以许愿式方式调用多种工具复刻陶阿狗视频，并反思效果、耗时与 token 成本。"
description_en: "The post says the author had Gemini 4 Carbon wishfully recreate Tao A Gou's video with multiple tools, while reflecting on quality, runtime, and token cost."
resource: https://x.com/leaf_sanren/status/2127673140700742092
tags: [agents, video-editing, gemini, tool-use, token-cost]
sources:
  - id: gemini-4-carbon-wishful-video-replication
    resource: https://x.com/leaf_sanren/status/2127673140700742092
    title: "Wishful Replication: Gemini 4 Carbon Recreates a Short Video by Calling Tools"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:08:14+08:00
---

# 许愿式复刻：Gemini 4 Carbon 调用工具链重制短视频

*Wishful Replication: Gemini 4 Carbon Recreates a Short Video by Calling Tools*

帖文称作者用 Gemini 4 Carbon 发起“许愿式”复刻任务，让智能体自动调用拆片、生图、抠像、图生视频和动效合成工具重制陶阿狗的视频，并承认成品仍不及原作。[^gemini-4-carbon-wishful-video-replication]

The post says the author used Gemini 4 Carbon to wishfully recreate Tao A Gou's video, letting an agent call tools for clip splitting, image generation, matting, image-to-video, and motion compositing, while admitting the result still falls short.[^gemini-4-carbon-wishful-video-replication]

## 摘要 / Summary

- 帖文称第一步通过多模态拆片与音频节拍测算，实测原片 24.125 秒、鼓点间隔 0.5454 秒（110.0 BPM），生成 96 帧时间戳分镜表并拆成 8 个时间窗。[^gemini-4-carbon-wishful-video-replication]
- The post says the first step used multimodal clip analysis and beat detection, measuring the original as 24.125 seconds with 0.5454-second drum intervals (110.0 BPM), producing a 96-frame timestamp storyboard split into eight time windows.[^gemini-4-carbon-wishful-video-replication]
- 帖文称生图阶段用内置 image-generator、Google Flow Nano Banana 2.1 i2i 和 Grok CLI image_edit 做三通道接力锁脸。[^gemini-4-carbon-wishful-video-replication]
- For image generation, the post says the workflow combined built-in image-generator, Google Flow Nano Banana 2.1 i2i, and Grok CLI image_edit in a three-channel face-consistency relay.[^gemini-4-carbon-wishful-video-replication]
- 帖文称本地抠像使用 RMBG-1.4 ONNX 与 OpenCV，目的是处理人物与场景边缘、减少穿帮。[^gemini-4-carbon-wishful-video-replication]
- The post says local matting used RMBG-1.4 ONNX and OpenCV to handle subject-scene edges and reduce visual artifacts.[^gemini-4-carbon-wishful-video-replication]
- 帖文称实拍呼吸感开场由 Google Flow Veo 3.1 Fast 图生视频生成，后期交互动效由 HyperFrames 0.10.0 与 GSAP 合成并自检拦截。[^gemini-4-carbon-wishful-video-replication]
- The post says the live-action-style opening was generated with Google Flow Veo 3.1 Fast image-to-video, while interactive motion and subtitles were composited with HyperFrames 0.10.0 and GSAP with self-check interception.[^gemini-4-carbon-wishful-video-replication]
- 帖文称作者认为结果仍不及原作，等待运行约一小时，且 Gemini 4 Carbon 的 token 消耗量太大，Gemini 4 Neon 也许不差。[^gemini-4-carbon-wishful-video-replication]
- The author says the result still falls short of the original, the run took nearly an hour, and Gemini 4 Carbon consumes too many tokens while Gemini 4 Neon might be sufficient.[^gemini-4-carbon-wishful-video-replication]

## 相关 / Related

- 原文：[链接](https://x.com/leaf_sanren/status/2127673140700742092)。 / Original: [link](https://x.com/leaf_sanren/status/2127673140700742092).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [开源工具装进 AI 助手做自然语言剪辑 / Open-source tools in AI assistants for natural-language editing](../../topics/open-source-in-ai-assistant-editing.md)

[^gemini-4-carbon-wishful-video-replication]: Wishful Replication: Gemini 4 Carbon Recreates a Short Video by Calling Tools
