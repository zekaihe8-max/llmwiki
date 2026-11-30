---
type: Source
title: "Moeru AI 开源 Verre-26B-A3B-Preview，把 Inkling 2 Mini 调成不说教的聊天模型"
title_en: "Moeru AI Open-Sources Verre-26B-A3B-Preview, Turning Inkling 2 Mini into an Unpreachy Chat Model"
description: "Moeru AI 发布基于 Inkling 2 Mini 的 Verre-26B-A3B-Preview 预览模型，通过去说教后训练提升角色扮演与陪聊体验，并提供 14GB 量化版本地运行。"
description_en: "Moeru AI releases Verre-26B-A3B-Preview, a preview post-train of Inkling 2 Mini that removes preaching and disclaimers for roleplay and companionship, with a 14GB quantized version for local execution."
resource: https://x.com/dotey/status/2127141460021506415
tags: [open-weight-models, local-ai, ai-companions, moeru-ai]
sources:
  - id: 25b2366de8fdcb9c
    resource: https://x.com/dotey/status/2127141460021506415
    title: "Moeru AI Open-Sources Verre-26B-A3B-Preview, Turning Inkling 2 Mini into an Unpreachy Chat Model"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:12:16+08:00
---

# Moeru AI 开源 Verre-26B-A3B-Preview，把 Inkling 2 Mini 调成不说教的聊天模型

*Moeru AI Open-Sources Verre-26B-A3B-Preview, Turning Inkling 2 Mini into an Unpreachy Chat Model*

帖文称，Moeru AI 于 11 月 29 日开源 Verre 系列首个预览模型 Verre-26B-A3B-Preview-1129，基于 Thinking Machines Lab 的 Inkling 2 Mini 进行后训练，旨在消除聊天中的客服腔、说教和免责声明；权重免费下载并沿用 Apache 2.0 许可，可商用，并提供 14GB GGUF 量化版等可在本地运行的文件。[^25b2366de8fdcb9c]

The post says Moeru AI open-sourced the first Verre preview model, Verre-26B-A3B-Preview-1129, on November 29, post-training Thinking Machines Lab's Inkling 2 Mini to eliminate customer-service tone, preaching, and disclaimers in chat; weights are free to download under Apache 2.0 for commercial use, with a 14GB GGUF quantized version and other files for local execution.[^25b2366de8fdcb9c]

## 摘要 / Summary

- 基于 Inkling 2 Mini，MoE 架构，总参数 264 亿，每生成一个 Token 只用 34 亿。[^25b2366de8fdcb9c]
- Based on Inkling 2 Mini, an MoE model with 26.4B total parameters and 3.4B active parameters per token.[^25b2366de8fdcb9c]
- 后训练仅发布 67MB LoRA 适配器，只调了注意力层，未动专家层、视觉模块和 100 万 Token 上下文。[^25b2366de8fdcb9c]
- Post-training releases only a 67MB LoRA adapter that adjusts attention layers, leaving expert layers, vision modules, and the 1M-token context untouched.[^25b2366de8fdcb9c]
- 提供 20.2GB 完整版、14GB MXFP4 量化版和 17GB Q4_K_M 量化版，视觉文件另需约 600MB。[^25b2366de8fdcb9c]
- Offers a 20.2GB full version, 14GB MXFP4 quantized version, and 17GB Q4_K_M quantized version, plus a ~600MB vision file.[^25b2366de8fdcb9c]
- 沿用 Apache 2.0 许可，可商用，官方建议不要加系统提示词。[^25b2366de8fdcb9c]
- Uses Apache 2.0 license, allows commercial use, and official guidance recommends not adding system prompts.[^25b2366de8fdcb9c]
- 这是预览版，官方仅放 10 组自选对比，无跑分也无第三方测评，安全表现变化未公布。[^25b2366de8fdcb9c]
- This is a preview; the official release includes only 10 self-selected comparisons, no benchmarks or third-party evaluations, and no published safety impact assessment.[^25b2366de8fdcb9c]
- Moeru AI 主项目是 Project AIRI，目标复刻 Neuro-sama 风格的 AI 虚拟主播，Verre 可作为角色陪聊与打游戏的大脑。[^25b2366de8fdcb9c]
- Moeru AI's main project is Project AIRI, aiming to recreate a Neuro-sama-style AI virtual streamer, with Verre serving as the brain for character chatting and gaming.[^25b2366de8fdcb9c]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2127141460021506415)。 / Original: [link](https://x.com/dotey/status/2127141460021506415).
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)

[^25b2366de8fdcb9c]: Moeru AI Open-Sources Verre-26B-A3B-Preview, Turning Inkling 2 Mini into an Unpreachy Chat Model
