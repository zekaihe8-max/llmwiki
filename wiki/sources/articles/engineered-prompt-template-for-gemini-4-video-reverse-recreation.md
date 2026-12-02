---
type: Source
title: "Gemini 4 逆向视频复刻工程化 Prompt 模板"
title_en: "Engineered Prompt Template for Gemini 4 Video Reverse Recreation"
description: "帖文称，直接让 Agent 代码 1:1 复刻视频易翻车，建议按 Gemini 4 工程化 Prompt 模板分步逆向测绘与渲染验收。"
description_en: "The post claims directly asking an agent to code a 1:1 video recreation often fails, and recommends an engineered Gemini 4 prompt template with stepwise reverse surveying and render acceptance."
resource: https://x.com/leaf_sanren/status/2127700121794359434
tags: [gemini-4, video-recreation, prompt-template, ai-agent, canvas2d]
sources:
  - id: leaf-sanren-gemini-4-video-recreation-template
    resource: https://x.com/leaf_sanren/status/2127700121794359434
    title: "Engineered Prompt Template for Gemini 4 Video Reverse Recreation"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:07:24+08:00
---

# Gemini 4 逆向视频复刻工程化 Prompt 模板

*Engineered Prompt Template for Gemini 4 Video Reverse Recreation*

帖文称，Gemini 4 的逆向视频能力“恐怖如斯”，但直接要求 Agent 用代码 1:1 复刻视频，90% 会翻车。作者 @leaf_sanren 提供一份 5 步工程化 Prompt 模板，涵盖 ffprobe/ffmpeg 精确时间测绘、Canvas2D 纯代码赛璐璐风格绘制、固定种子确定性物理、快照自检与 V2 修正，以及 ffmpeg 左右同屏对比渲染交付。[^leaf-sanren-gemini-4-video-recreation-template]

The post claims Gemini 4 has formidable reverse-video capabilities, but directly asking an agent to code a 1:1 recreation fails 90% of the time. Author @leaf_sanren shares a five-step engineered prompt template covering ffprobe/ffmpeg precise timing surveying, Canvas2D pure-code cel-shaded rendering, deterministic fixed-seed physics, snapshot self-check and V2 correction, and ffmpeg side-by-side comparison delivery.[^leaf-sanren-gemini-4-video-recreation-template]

## 摘要 / Summary

- 帖文建议不要直接说“帮我用代码 1:1 复刻这个视频”，因为 Agent 90% 会翻车。[^leaf-sanren-gemini-4-video-recreation-template]
- The post advises against directly asking an agent to “use code to 1:1 recreate this video,” claiming 90% of such attempts fail.[^leaf-sanren-gemini-4-video-recreation-template]
- 模板第 1 步要求用 ffprobe 读出分辨率、帧率、精确时长，并用 ffmpeg 按 2fps 抽取带时间戳接触表。[^leaf-sanren-gemini-4-video-recreation-template]
- Step 1 of the template requires ffprobe to read resolution, frame rate, and exact duration, and ffmpeg to extract a 2 fps timestamped contact sheet.[^leaf-sanren-gemini-4-video-recreation-template]
- 第 3 步要求所有粒子与物理效果使用固定种子 PRNG（如 Mulberry32）预计算为 simStates[step]，渲染回调内禁止调用 Math.random()。[^leaf-sanren-gemini-4-video-recreation-template]
- Step 3 requires all particle and physics effects to use a fixed-seed PRNG such as Mulberry32, precomputed into simStates[step], and bans Math.random() inside render callbacks.[^leaf-sanren-gemini-4-video-recreation-template]
- 第 5 步要求渲染 1080×1920 或原片同比例 30fps MP4，并用 ffmpeg 拼成“左：原片｜右：纯代码复刻版”的同步对比视频。[^leaf-sanren-gemini-4-video-recreation-template]
- Step 5 requires rendering a 1080×1920 or same-as-source 30 fps MP4 and using ffmpeg to stitch a synchronized left-original / right-code-recreation comparison video.[^leaf-sanren-gemini-4-video-recreation-template]
- 作者还提到另一篇关于 Antigravity + Gemini 4 自动化剪辑教程的帖文，全文约 5000 字。[^leaf-sanren-gemini-4-video-recreation-template]
- The author also references another post on an Antigravity + Gemini 4 automated editing tutorial, said to be about 5,000 words.[^leaf-sanren-gemini-4-video-recreation-template]

## 相关 / Related

- 原文：[链接](https://x.com/leaf_sanren/status/2127700121794359434)。 / Original: [link](https://x.com/leaf_sanren/status/2127700121794359434).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)

[^leaf-sanren-gemini-4-video-recreation-template]: Engineered Prompt Template for Gemini 4 Video Reverse Recreation
