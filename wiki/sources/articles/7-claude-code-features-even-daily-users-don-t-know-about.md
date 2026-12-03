---
type: Source
title: "Claude Code 七个日常使用者也不知道的功能"
title_en: "7 Claude Code features even daily users don't know about"
description: "帖文称 Vox 整理了 Claude Code 七个冷门功能：云端 /schedule、旁路提问 /btw、/autocompact 200k、/loop 循环、Esc 两轮回退，以及 ? 快捷键与 Tab 补全建议提示。"
description_en: "Vox lists seven lesser-known Claude Code features: cloud /schedule, side questions with /btw, /autocompact 200k, /loop, double-Esc rewind, the ? shortcuts panel, and Tab to fill suggested prompts."
resource: https://x.com/Voxyz_ai/status/2128232759021674605
tags: [claude-code, cli-features, context-management, token-efficiency, scheduled-tasks, keyboard-shortcuts]
sources:
  - id: claude-code-seven-undocumented-features
    resource: https://x.com/Voxyz_ai/status/2128232759021674605
    title: "7 Claude Code features even daily users don't know about"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T08:30:42+08:00
---

# Claude Code 七个日常使用者也不知道的功能

*7 Claude Code features even daily users don't know about*

帖文称，Vox 在 X 上分享了「即使每天用 Claude Code 的人也不知道」的七个功能，覆盖定时任务、旁路提问、上下文压缩、循环执行与几处键盘快捷操作。其中 /schedule 让任务在云端按计划运行，帖文称「就算关掉笔记本也照跑」；/autocompact 200k 可在默认更晚的自动压缩点之前提前压缩，帖文称这样每轮消耗 token 会大幅减少；Esc 两轮回退菜单则号称同时回滚代码与对话。[^claude-code-seven-undocumented-features]

According to the post, Vox shared on X seven Claude Code features that "even people who use Claude Code every day don't know about," spanning scheduled tasks, side questions, context compaction, looping and keyboard shortcuts. /schedule runs tasks in the cloud on a schedule — "runs even if you close your laptop" — while /autocompact 200k compacts earlier than the default point, which the post says burns far fewer tokens per turn. Esc twice (on empty input) opens a rewind menu that reportedly rolls back both code and conversation.[^claude-code-seven-undocumented-features]

## 摘要 / Summary

- 帖文称 /schedule 用于设定云端定时任务（例如每天早上 9 点总结 AI 新闻），关掉笔记本也会继续运行。[^claude-code-seven-undocumented-features]
- Per the post, /schedule sets cloud scheduled tasks (e.g. "summarize AI news at 9am daily") that run even if you close your laptop.[^claude-code-seven-undocumented-features]
- 帖文称 /btw 可在 Claude 工作时插入一个旁路问题，不打断当前工作，也不会写入对话历史。[^claude-code-seven-undocumented-features]
- Per the post, /btw asks a side question while Claude works without interrupting it and never hits the conversation history.[^claude-code-seven-undocumented-features]
- 帖文称 100 万 token 上下文模型如今默认在约 40 万 token 附近自动压缩，用 /autocompact 200k 可设得更早压缩，每轮消耗的 token 会大幅减少。[^claude-code-seven-undocumented-features]
- Per the post, 1M-context models now auto-compact near 400k tokens by default; /autocompact 200k sets an earlier point and burns a lot fewer tokens per turn.[^claude-code-seven-undocumented-features]
- 帖文称 /loop 可按间隔循环执行（如 /loop 5m 检查部署是否完成），但只在会话开启期间运行，关掉会话即停止。[^claude-code-seven-undocumented-features]
- Per the post, /loop repeats on an interval (e.g. /loop 5m check if the deploy finished), but runs only while the session is open and stops when it closes.[^claude-code-seven-undocumented-features]
- 帖文称在空输入下连按两次 Esc 会调出回退菜单，可选择一个时间点，同时回滚代码与对话。[^claude-code-seven-undocumented-features]
- Per the post, pressing Esc twice on empty input opens a rewind menu where you can pick a point to roll back both code and conversation.[^claude-code-seven-undocumented-features]
- 帖文称空输入下按 ? 可打开完整键盘快捷键面板；Claude 回复后按 Tab（或右方向键）可填入灰色的建议下一条提示，再按 Enter 发送。[^claude-code-seven-undocumented-features]
- Per the post, ? on empty input opens the full keyboard shortcuts panel, and after Claude replies, Tab (or the right arrow) fills in the gray suggested next prompt, which you send with Enter.[^claude-code-seven-undocumented-features]

## 相关 / Related

- 原文：[链接](https://x.com/Voxyz_ai/status/2128232759021674605)。 / Original: [link](https://x.com/Voxyz_ai/status/2128232759021674605).
- Topic: [长对话默认压缩低于模型窗口 / Long-conversation default compression below model window](../../topics/long-conversation-default-compression.md)
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [Claude Code 作者与社区话筒 / Claude Code authorship and community voice](../../topics/claude-code-authorship-and-voice.md)
- Topic: [编程 Agent 体验与额度 / Coding agent UX vs quota](../../topics/coding-agent-ux-vs-quota.md)

[^claude-code-seven-undocumented-features]: 7 Claude Code features even daily users don't know about
