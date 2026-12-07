---
type: Source
title: "万字实战：手把手教你用 Orca 把 Claude、Codex 和 Antigravity 编成 9 人团队自动跑起来"
title_en: "10,000-word hands-on guide: building a 9-person AI team with Orca, Claude, Codex and Antigravity running 24/7"
description: "用 Orca 搭建 1 个总管 + 8 个业务 Bot 的多智能体工作台，实现只读巡检、定时简报、独立复核与 Grok Bot 桥接"
description_en: "Build a multi-agent workbench with Orca—1 manager plus 8 business bots—for read-only inspections, scheduled briefings, independent review, and Grok Bot bridging"
resource: https://x.com/servasyy_ai/status/2129886436451356963
tags: [orca, ade, multi-agent, claude, codex, antigravity, automation]
sources:
  - id: 6a78293bc5756b4b
    resource: https://x.com/servasyy_ai/status/2129886436451356963
    title: "10,000-word hands-on guide: building a 9-person AI team with Orca, Claude, Codex and Antigravity running 24/7"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T20:02:22+08:00
---

# 万字实战：手把手教你用 Orca 把 Claude、Codex 和 Antigravity 编成 9 人团队自动跑起来

*10,000-word hands-on guide: building a 9-person AI team with Orca, Claude, Codex and Antigravity running 24/7*

帖文称，作者用 Orca（ADE，智能体开发环境）在本机搭起 1 个总管（Claude）与 8 个业务 Bot（Antigravity）的 9 人团队，接入 44 个本地仓库并运行 13 条定时自动化，通过 SOUL.md/MEMORY.md 固化岗位红线，并以 handoff 与独立复核机制替代人肉调度；文中还披露了 Grok Bot 无 CLI 时的协议桥接教训，以及磁盘清理和媒体压缩的真实派工战绩。[^6a78293bc5756b4b]

The post claims the author used Orca (ADE, Agent Development Environment) to build a 9-person team on their local machine—1 manager (Claude) and 8 business bots (Antigravity)—connecting 44 local repositories and running 13 scheduled automations, with SOUL.md/MEMORY.md fixing role red lines and handoff plus independent review replacing manual scheduling; it also reveals lessons from bridging Grok Bot without a CLI via protocol links, and real dispatch results for disk cleanup and media compression.[^6a78293bc5756b4b]

## 摘要 / Summary

- Orca 是 MIT 开源免费的 ADE，不卖模型，调度本机已登录的 Claude Code、Codex、Antigravity 订阅额度。[^6a78293bc5756b4b]
- Orca is MIT open-source and free, sells no models, and schedules subscriptions for Claude Code, Codex, and Antigravity already logged in on the local machine.[^6a78293bc5756b4b]
- 作者电脑上运行 1 个总管 Bot（Claude）与 8 个业务 Bot（Antigravity），共 9 个常驻 Bot，接入 44 个本地仓库与项目目录。[^6a78293bc5756b4b]
- The author runs 1 manager Bot (Claude) and 8 business Bots (Antigravity), 9 standing bots total, connected to 44 local repositories and project directories.[^6a78293bc5756b4b]
- 启用 13 条定时自动化，包括每 30 分钟 Mac 与 4090 只读巡检、每天 08:30 全局简报、周一商单周报等，正常时保持安静、异常才汇报。[^6a78293bc5756b4b]
- 13 scheduled automations are enabled, including read-only Mac and 4090 inspections every 30 minutes, a 08:30 global briefing daily, and Monday business order weekly reports, staying silent when normal and reporting only on exceptions.[^6a78293bc5756b4b]
- 每个 Bot 目录包含 SOUL.md、MEMORY.md、AGENTS.md、bot.json，业务 Bot 发现故障必须 handoff 转给总管，不得自行恢复老板关掉的开关。[^6a78293bc5756b4b]
- Each Bot directory contains SOUL.md, MEMORY.md, AGENTS.md, and bot.json; business bots must handoff faults to the manager and must not restore switches the owner turned off.[^6a78293bc5756b4b]
- 真实派工记录显示 Codex 工人两次将 Mac 磁盘从 95% 降至 86%（净增 37.49 GiB）和从 91% 降至 85%（净增 26.32 GiB）。[^6a78293bc5756b4b]
- Real dispatch records show Codex workers twice reduced Mac disk usage from 95% to 86% (net +37.49 GiB) and from 91% to 85% (net +26.32 GiB).[^6a78293bc5756b4b]
- Grok Bot 无 CLI 时通过 grokbot:// 协议链接桥接，但自动化回车存在误切开关风险，需回车前强制设焦并前后只读比对开关状态。[^6a78293bc5756b4b]
- When Grok Bot has no CLI, it is bridged via the grokbot:// protocol link, but automated Enter key presses risk toggling the wrong switch, so focus must be forced before Enter and switch states compared read-only before and after.[^6a78293bc5756b4b]

## 相关 / Related

- 原文：[链接](https://x.com/servasyy_ai/status/2129886436451356963)。 / Original: [link](https://x.com/servasyy_ai/status/2129886436451356963).
- Topic: [个人 Agent 当包工头调度编程 Agent / Personal agent as foreman over coding agents](../../topics/personal-agent-foreman-over-coding-agents.md)
- Topic: [多 Harness 路由基建 ≠ 个人助手派活 / Multi-harness routing infra ≠ personal-assistant dispatch](../../topics/multi-harness-router-vs-personal-dispatch.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [用 Grok Bot 内置额度桥接 Agent 查 X / Bridge agents to X via Grok Bot built-in quota](../../topics/grok-bot-x-api-substitute.md)

[^6a78293bc5756b4b]: 10,000-word hands-on guide: building a 9-person AI team with Orca, Claude, Codex and Antigravity running 24/7
