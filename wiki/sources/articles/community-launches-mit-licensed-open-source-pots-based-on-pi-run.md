---
type: Source
title: "社区基于 Pi 推出 MIT 开源平替 Pots，本地运行对标 Grok Bot"
title_en: "Community launches MIT-licensed open-source Pots based on Pi, running locally as a Grok Bot alternative"
description: "社区基于 Pi 底层开发了 MIT 协议的开源平替 pi-durable-bot（Pots），全跑在本机并对标 Grok Bot。"
description_en: "The community developed pi-durable-bot (Pots), an MIT-licensed open-source alternative based on Pi that runs locally and targets Grok Bot."
resource: https://x.com/xiaomovps/status/2127993663598809386
tags: [agents, open-source, self-hosted, grok-bot]
sources:
  - id: pi-durable-bot-pots
    resource: https://x.com/xiaomovps/status/2127993663598809386
    title: "Community launches MIT-licensed open-source Pots based on Pi, running locally as a Grok Bot alternative"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:55:21+08:00
---

# 社区基于 Pi 推出 MIT 开源平替 Pots，本地运行对标 Grok Bot

*Community launches MIT-licensed open-source Pots based on Pi, running locally as a Grok Bot alternative*

「帖文称」社区基于 Pi 底层搓了 MIT 开源平替 pi-durable-bot（简称 Pots），专门对标 xAI 的 Grok Bot，且全部运行在用户自己的机器上，避免把工作群和代码权限交给云端。[^pi-durable-bot-pots]

The post claims the community built pi-durable-bot (Pots), an MIT-licensed open-source alternative based on Pi targeting xAI's Grok Bot, running entirely on the user's own machine to avoid handing work-group and code permissions to the cloud.[^pi-durable-bot-pots]

## 摘要 / Summary

- Pots（pi-durable-bot）是社区基于 Pi 底层搭建的 MIT 开源平替，专门对标 xAI 的 Grok Bot，全部运行在用户本机。[^pi-durable-bot-pots]
- Pots (pi-durable-bot) is a community-built MIT-licensed open-source alternative based on Pi, targeting xAI's Grok Bot, and runs entirely on the user's local machine.[^pi-durable-bot-pots]
- 机器人拉进 Slack、Discord 或 Telegram 后会将消息实时存入本机 SQLite，平时默认闭嘴，先由轻量小模型判断是否介入。[^pi-durable-bot-pots]
- After being added to Slack, Discord, or Telegram, the bot stores messages in real time to local SQLite and stays silent by default, using a lightweight small model to decide whether to intervene.[^pi-durable-bot-pots]
- 用户可直接复用已有的 Claude、ChatGPT、Grok 订阅或本地 Ollama；主进程用中等思考档回复，重活后台最多可拉起 50 个子 Agent。[^pi-durable-bot-pots]
- Users can reuse existing Claude, ChatGPT, or Grok subscriptions or local Ollama; the main process replies with medium thinking effort, and up to 50 sub-agents can be launched in the background for heavy tasks.[^pi-durable-bot-pots]
- 底层每步操作落盘日志，支持崩溃后按断点续跑，复杂方案会自动生成交互网页并发链接供审阅。[^pi-durable-bot-pots]
- Every step is logged to disk for crash recovery from breakpoints, and complex solutions are automatically rendered as interactive web pages with links for review.[^pi-durable-bot-pots]
- 帖文提醒，Pots 默认拿本机完整权限且没有二次确认，不建议裸跑在主力电脑，应使用独立虚拟机或闲置小主机。[^pi-durable-bot-pots]
- The post warns that Pots defaults to full local machine permissions with no secondary confirmation, and should not be run bare on a primary computer; an isolated VM or spare mini host is recommended.[^pi-durable-bot-pots]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2127993663598809386)。 / Original: [link](https://x.com/xiaomovps/status/2127993663598809386).
- Topic: [用 Grok Bot 内置额度桥接 Agent 查 X / Bridge agents to X via Grok Bot built-in quota](../../topics/grok-bot-x-api-substitute.md)
- Topic: [Computer Use / Computer Use](../../topics/computer-use.md)
- Topic: [把子 Agent 折进主循环 / Fold sub-agents into the main loop](../../topics/fold-subagents-into-main-loop.md)
- Topic: [智能体自动模式 / Agent auto mode](../../topics/agent-auto-mode.md)

[^pi-durable-bot-pots]: Community launches MIT-licensed open-source Pots based on Pi, running locally as a Grok Bot alternative
