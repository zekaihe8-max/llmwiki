---
type: Source
title: "把 Leaf 百万阅读长文拆成 8 分钟全自动剪辑教程"
title_en: "Turning Leaf's million-read long article into an 8-minute fully automatic editing tutorial"
description: "帖文称通过 Mira、Opus 5.5 与 Gemini 4 Neon 等模型分工，将 Leaf 的百万阅读长文拆成一条 8 分钟全自动 AI 视频剪辑实操教程。"
description_en: "The post claims that by dividing labor among models such as Mira, Opus 5.5, and Gemini 4 Neon, Leaf's million-read long article was turned into an 8-minute fully automatic AI video editing hands-on tutorial."
resource: https://x.com/servasyy_ai/status/2129946303459401945
tags: [ai-video-editing, agentic-workflow, open-source-tools, mcp]
sources:
  - id: servasyy-ai-leaf-auto-editing-tutorial
    resource: https://x.com/servasyy_ai/status/2129946303459401945
    title: "Turning Leaf's million-read long article into an 8-minute fully automatic editing tutorial"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-08T20:04:28+08:00
---

# 把 Leaf 百万阅读长文拆成 8 分钟全自动剪辑教程

*Turning Leaf's million-read long article into an 8-minute fully automatic editing tutorial*

帖文称，作者把 @leaf_sanren 的百万阅读长文拆成一条 8 分钟 0-1 全自动剪辑实操教程，从环境配置、MCP 接口到截图自检全在本机跑通；关键动效和审美交给 Opus 5.5，自动剪辑、卡点和看片挑错交给 Antigravity + Gemini 4 Neon，全部在 Mira 里把不同模型配起来。[^servasyy-ai-leaf-auto-editing-tutorial]

The post says the author turned @leaf_sanren's million-read long article into an 8-minute 0-to-1 fully automatic editing hands-on tutorial, running environment setup, MCP interfaces, and screenshot self-checks locally; key effects and aesthetics go to Opus 5.5, while auto editing, beat matching, and review go to Antigravity + Gemini 4 Neon, all wired together in Mira.[^servasyy-ai-leaf-auto-editing-tutorial]

## 摘要 / Summary

- 帖文称使用 Editroom 自动剪时间轴：26MB 开源剪辑器直连 44 个 MCP 按钮，5 到 10 个 AI 光标并发铺满 7 条音视频轨道，剪完还能手动微调。[^servasyy-ai-leaf-auto-editing-tutorial]
- The post says Editroom auto-cuts the timeline: a 26MB open-source editor connects directly to 44 MCP buttons, with 5 to 10 AI cursors concurrently filling 7 audio/video tracks, and manual fine-tuning is still possible after cutting.[^servasyy-ai-leaf-auto-editing-tutorial]
- Vibe Motion 动效闭环：代码画 60 帧动效，自己截图查文字溢出和挡脸再返工，8G 老电脑用 2D 画布也能跑。[^servasyy-ai-leaf-auto-editing-tutorial]
- Vibe Motion effect loop: code draws 60fps effects, self-screenshots to check text overflow and face occlusion then reworks, and can run on an 8GB old computer using a 2D canvas.[^servasyy-ai-leaf-auto-editing-tutorial]
- 网感口播抄风格：直接喂一条对标视频，自动拆色板和 A/B-roll 切镜节奏，按关键词毫秒级卡点、配音效并自动压低 BGM。[^servasyy-ai-leaf-auto-editing-tutorial]
- Net-sense voiceover style copying: feed one reference video to automatically extract color boards and A/B-roll cutting rhythm, millisecond beat-matching by keyword, sound effects, and automatic BGM ducking during speech.[^servasyy-ai-leaf-auto-editing-tutorial]
- 文中列出 Editroom、HyperFrames、vibe-motion/skills、hyperframes-launches、video-shotcraft、Motion Face、gbro-collage-broll、SeeCut 等开源项目与参考。[^servasyy-ai-leaf-auto-editing-tutorial]
- The article lists open-source projects and references including Editroom, HyperFrames, vibe-motion/skills, hyperframes-launches, video-shotcraft, Motion Face, gbro-collage-broll, and SeeCut.[^servasyy-ai-leaf-auto-editing-tutorial]
- 帖文称 Gemini 4 Neon 能原生直接读整段视频，剪完自己还能看成片找毛病返工，而多数模型只是抽帧看截图。[^servasyy-ai-leaf-auto-editing-tutorial]
- The post claims Gemini 4 Neon can natively read an entire video directly, review the finished cut itself to find flaws and rework, while most models only sample frames and look at screenshots.[^servasyy-ai-leaf-auto-editing-tutorial]
- 一键配置命令：echo "alias neon='agy --model gemini-4-neon-high --dangerously-skip-permissions'" >> ~/.zshrc && source ~/.zshrc。[^servasyy-ai-leaf-auto-editing-tutorial]
- One-click config command: echo "alias neon='agy --model gemini-4-neon-high --dangerously-skip-permissions'" >> ~/.zshrc && source ~/.zshrc.[^servasyy-ai-leaf-auto-editing-tutorial]

## 相关 / Related

- 原文：[链接](https://x.com/servasyy_ai/status/2129946303459401945)。 / Original: [link](https://x.com/servasyy_ai/status/2129946303459401945).
- Topic: [智能体视频剪辑 / Agentic video editing](../../topics/agentic-video-editing.md)
- Topic: [开源工具装进 AI 助手做自然语言剪辑 / Open-source tools in AI assistants for natural-language editing](../../topics/open-source-in-ai-assistant-editing.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)

[^servasyy-ai-leaf-auto-editing-tutorial]: Turning Leaf's million-read long article into an 8-minute fully automatic editing tutorial
