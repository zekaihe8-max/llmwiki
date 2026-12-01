---
type: Source
title: "Qwen-Audio-3.1-Live 全双工实时语音模型"
title_en: "Qwen-Audio-3.1-Live: A Full-Duplex Real-Time Speech Model"
description: "阿里 Qwen 账号帖文称推出 Qwen-Audio-3.1-Live，主打实时对话与任务协作，并可接入自定义后端模型和业务智能体系统。"
description_en: "An Alibaba Qwen post announces Qwen-Audio-3.1-Live, a real-time speech model aimed at live conversations and task collaboration with custom backends and agent integrations."
resource: https://x.com/Alibaba_Qwen/status/2127335657353969688
tags: [voice, full-duplex, real-time, qwen, task-execution]
sources:
  - id: qwen-audio-31-live-7213684e18706899
    resource: https://x.com/Alibaba_Qwen/status/2127335657353969688
    title: "Qwen-Audio-3.1-Live: A Full-Duplex Real-Time Speech Model"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-01T08:31:09+08:00
---

# Qwen-Audio-3.1-Live 全双工实时语音模型

*Qwen-Audio-3.1-Live: A Full-Duplex Real-Time Speech Model*

据阿里 Qwen 官方账号（@Alibaba_Qwen）于 2026 年 11 月 30 日发布的一条帖文，其推出了名为 Qwen-Audio-3.1-Live 的模型，定位是用于实时对话和任务协作的全双工语音模型。帖文称该模型支持自定义后端模型，并可接入用户自己的业务智能体（agent）系统，面向的落地场景包括客服、移动生产力、教育、车载助手和数字人等，可在 QwenCloud 上试用。[^qwen-audio-31-live-7213684e18706899]

According to a November 30, 2026 post from Alibaba's official Qwen account (@Alibaba_Qwen), the company has introduced Qwen-Audio-3.1-Live, a full-duplex real-time speech model for live conversations and task collaboration. The post says it supports custom backend models and integration with business agent systems, targets uses such as customer service, mobile productivity, education, in-vehicle assistants, and digital humans, and can be tried on QwenCloud.[^qwen-audio-31-live-7213684e18706899]

## 摘要 / Summary

- 帖文称 Qwen-Audio-3.1-Live 采用交错的双流架构：用户语音与助手状态对齐在同一条时间轴上，模型联合学习“说什么”与“何时说”。[^qwen-audio-31-live-7213684e18706899]
- The post says Qwen-Audio-3.1-Live uses an interleaved dual-stream architecture: user audio and assistant states are aligned on a shared timeline, and the model jointly learns what to say and when to say it.[^qwen-audio-31-live-7213684e18706899]
- 帖文称其轮替（turn-taking）更智能：随着新语音到来，模型会纠正被打断（barge-in）和错误停顿的情况，并会追问用户刚提到的细节。[^qwen-audio-31-live-7213684e18706899]
- According to the post, turn-taking is smarter: as new audio arrives, the model corrects barge-ins and false stops, and follows up on details the user has just mentioned.[^qwen-audio-31-live-7213684e18706899]
- 帖文称该模型支持连续生成与流式执行：口译、影子跟读和音色调整可与输入语音并行进行，推理和工具调用也无需停顿。[^qwen-audio-31-live-7213684e18706899]
- The post says the model supports continuous generation and streaming execution: interpretation, shadowing, and voice adjustments run alongside incoming speech, while reasoning and tool calls continue without pauses.[^qwen-audio-31-live-7213684e18706899]
- 帖文称其“实时任务 harness”整合语音、后端模型或自定义智能体、工具、上下文与任务管理，以支持对话与任务的并行执行。[^qwen-audio-31-live-7213684e18706899]
- The post describes a "real-time task harness" that integrates speech, a backend model or custom agent, tools, context, and task management to enable parallel conversation and task execution.[^qwen-audio-31-live-7213684e18706899]
- 帖文称其支持自定义后端模型和业务智能体系统集成，适用场景包括客服、移动生产力、教育、车载助手、数字人等。[^qwen-audio-31-live-7213684e18706899]
- The post says it supports custom backend models and integration with business agent systems, for customer service, mobile productivity, education, in-vehicle assistants, digital humans, and more.[^qwen-audio-31-live-7213684e18706899]
- 帖文称可在 QwenCloud 试用，链接指向 qwencloud.com/models/qwen-au…（原文截断）。[^qwen-audio-31-live-7213684e18706899]
- The post says it can be tried on QwenCloud, with a link to qwencloud.com/models/qwen-au… (truncated in the source).[^qwen-audio-31-live-7213684e18706899]

## 相关 / Related

- 原文：[链接](https://x.com/Alibaba_Qwen/status/2127335657353969688)。 / Original: [link](https://x.com/Alibaba_Qwen/status/2127335657353969688).
- Topic: [纯语音全双工与情绪可听 / Pure-speech full-duplex and audible emotion](../../topics/pure-speech-full-duplex.md)
- Topic: [语音输入的口头转述与文书整理 / Oral transcript vs document polish in voice input](../../topics/voice-input-oral-vs-document-for-agents.md)
- Topic: [近实时决策 API / Near real-time decisions API](../../topics/near-real-time-decisions-api.md)
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)

[^qwen-audio-31-live-7213684e18706899]: Qwen-Audio-3.1-Live: A Full-Duplex Real-Time Speech Model
