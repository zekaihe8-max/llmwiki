---
type: Source
title: "ReelCue 仓库：参考视频风格 AI 配乐技能"
title_en: "ReelCue repository: reference-style AI scoring skill"
description: "ReelCue 是一个让 AI 助手参考示例视频风格为素材生成原创配乐、音效并保留对白与画质的技能包。"
description_en: "ReelCue is a skill package that guides an AI assistant to compose an original score inspired by a reference video, add sound effects, preserve dialogue, and keep picture quality intact."
resource: https://github.com/bmz404/ReelCue
tags: [agents, agent-skills, video-editing, music, ffmpeg]
sources:
  - id: reelcue-ai-video-scoring
    resource: https://github.com/bmz404/ReelCue
    title: "ReelCue repository: reference-style AI scoring skill"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T19:57:34+08:00
---

# ReelCue 仓库：参考视频风格 AI 配乐技能

*ReelCue repository: reference-style AI scoring skill*

帖文称，ReelCue 是一个轻量 Skill，向 AI 助手提供从参考视频提取音乐风格、为自制素材编排原创配乐、对齐音效并保留对白与原始画质的流程；默认保持画面、时长与帧率不变，且无需预设或音乐生成账号。[^reelcue-ai-video-scoring]

According to the post, ReelCue is a lightweight skill that guides an AI assistant to compose an original score inspired by a reference video, time sound effects to key actions, preserve dialogue, and keep picture, duration, and frame rate intact by default.[^reelcue-ai-video-scoring]

## 摘要 / Summary

- 帖文称，使用者将 reelcue 文件夹放入项目根目录，并让能读写文件、检查视频帧、运行 Python 和调用 FFmpeg 的助手读取 reelcue/SKILL.md 后即可开始配乐。[^reelcue-ai-video-scoring]
- According to the post, the user places the reelcue folder in the project root and asks an assistant that can read files, inspect video frames, run Python, and invoke FFmpeg to read reelcue/SKILL.md before scoring.[^reelcue-ai-video-scoring]
- 安装要求包括 Python 3.10+、FFmpeg，以及用于变调/变速的 rubberband 滤镜；Demucs 与 faster-whisper 为可选工具。[^reelcue-ai-video-scoring]
- Setup requires Python 3.10+, FFmpeg, and an FFmpeg build with the rubberband filter for tempo or pitch changes; Demucs and faster-whisper are optional tools.[^reelcue-ai-video-scoring]
- 输出文件包括带配乐、音效和保留原声的 full.mp4/full.wav，以及仅配乐的 music.mp4/music.wav，还有编排计划、提示表、脚本、分轨和检查记录。[^reelcue-ai-video-scoring]
- Outputs include full.mp4/full.wav with score, effects, and retained production audio; music.mp4/music.wav with score only; plus arrangement plans, cue sheets, composition scripts, stems, and check records.[^reelcue-ai-video-scoring]
- 工作流由助手分别分析参考与素材、标记关键事件、编写谱曲脚本，并在混音和编码后进行检查。[^reelcue-ai-video-scoring]
- The workflow has the assistant analyze the reference and target separately, mark key events, write a composition script, and review the mix and encoded video.[^reelcue-ai-video-scoring]
- ReelCue 自身代码与文档使用 MIT License；示例视频、缩略图及第三方素材、模型和用户素材保留各自条款。[^reelcue-ai-video-scoring]
- ReelCue’s own code and documentation use the MIT License, while example videos, thumbnails, third-party assets, models, dependencies, and user footage retain their own terms.[^reelcue-ai-video-scoring]
- 帖文称媒体处理脚本本地运行，但样例检索需联网；速度/剪辑估计为临时值，发布前应完整观看、试听并核实素材权利。[^reelcue-ai-video-scoring]
- According to the post, media processing scripts run locally, but sample retrieval requires network access; tempo and cut estimates are provisional, and users should watch, listen, and verify rights before release.[^reelcue-ai-video-scoring]

## 相关 / Related

- 原文：[链接](https://github.com/bmz404/ReelCue)。 / Original: [link](https://github.com/bmz404/ReelCue).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [开源工具装进 AI 助手做自然语言剪辑 / Open-source tools in AI assistants for natural-language editing](../../topics/open-source-in-ai-assistant-editing.md)

[^reelcue-ai-video-scoring]: ReelCue repository: reference-style AI scoring skill
