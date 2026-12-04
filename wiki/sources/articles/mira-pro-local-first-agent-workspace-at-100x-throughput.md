---
type: Source
title: "Mira.pro：本地运行的 100x 吞吐量智能体工作区"
title_en: "Mira.pro: Local-First Agent Workspace at 100x Throughput"
description: "Mira.pro 是一款主张本地运行、不限并发智能体并以 plain files 保存全部数据的智能体工作区。"
description_en: "Mira.pro is an agent workspace that runs locally, supports unlimited concurrent agents, and saves all data as plain files on your own disk."
resource: https://mira.pro/
tags: [agents, local-first, ai-workspace, token-pricing]
sources:
  - id: mira-pro
    resource: https://mira.pro/
    title: "Mira.pro: Local-First Agent Workspace at 100x Throughput"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:15:06+08:00
---

# Mira.pro：本地运行的 100x 吞吐量智能体工作区

*Mira.pro: Local-First Agent Workspace at 100x Throughput*

「帖文称」Mira.pro 提供“以任何人共同构建任何东西、吞吐量提升 100 倍”的智能体工作区，支持 Bot 模式与经典多会话模式，并声称可一次将 50 条指令交给 12 个助手并行执行。定价方面，它主张 token 费用最高降至官方价格 90% 折扣，支持 Claude、GPT、Gemini、Grok、Kimi、DeepSeek、GLM 等模型，且起步价为 10 美元按量付费。在数据隐私上，文章强调“一切皆文件、数据留在本机”，通过 AFV（智能体文件虚拟化）将聊天、语音、会话与文档写入 ~/.mirasim/ 下的纯文本文件，不经过第三方云，支持私有部署。[^mira-pro]

The post claims Mira.pro offers an agent workspace to “build anything with anyone” at 100x throughput, with Bot mode and classic multi-session mode, and says it can hand 50 sequential instructions to 12 assistants working at once. Pricing claims up to 90% off official token prices, pay-as-you-go from $10, covering Claude, GPT, Gemini, Grok, Kimi, DeepSeek, and GLM. On privacy, it stresses “everything is a file on your own disk,” using AFV (Agentic File Virtualization) to write chats, voice, sessions, and docs as plain files under ~/.mirasim/, with no third-party cloud and private deployment support.[^mira-pro]

## 摘要 / Summary

- 支持 Bot 模式与经典多会话模式，Mira Bot 可将 50 条指令交给 12 个助手同时执行。[^mira-pro]
- Supports Bot mode and classic multi-session mode; Mira Bot can hand 50 instructions to 12 assistants working at once.[^mira-pro]
- 声称 Claude Opus & Sonnet 降价 50%、GPT 降价 90%，覆盖 Claude、OpenAI、Gemini、Grok、Kimi、DeepSeek、GLM 等前沿模型。[^mira-pro]
- Claims 50% off Claude Opus & Sonnet and 90% off GPT for a limited time, covering Claude, OpenAI, Gemini, Grok, Kimi, DeepSeek, and GLM.[^mira-pro]
- 定价从 10 美元起按量付费，Cursor 对比显示其 Premium 为每月 30 美元。[^mira-pro]
- Pricing starts at $10 pay-as-you-go; a Cursor comparison lists Cursor Premium at $30/month.[^mira-pro]
- 主张所有聊天、语音、会话与文档均写入本机磁盘的纯文件，路径示例包括 `~/.mirasim/chat/rooms/<room>/log/*.json` 等。[^mira-pro]
- Claims all chats, voice, sessions, and docs are written as plain files to the local disk, with example paths under ~/.mirasim/.[^mira-pro]
- 强调数据不经过第三方云、用户独享，支持私有部署，机器即服务器。[^mira-pro]
- Stresses no third-party cloud, data belongs to the user alone, supports private deployment, and the user's machine is the server.[^mira-pro]

## 相关 / Related

- 原文：[链接](https://mira.pro/)。 / Original: [link](https://mira.pro/).
- Topic: [智能体自动模式 / Agent auto mode](../../topics/agent-auto-mode.md)
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)
- Topic: [发模型前本地脱敏 / Local desensitization before sending to models](../../topics/local-desensitization-before-models.md)
- Topic: [个人 Agent 云环境的备份、隔离与定时检查 / Personal-agent cloud env: backup, isolation, and schedule checks](../../topics/personal-agent-cloud-env-pitfalls.md)

[^mira-pro]: Mira.pro: Local-First Agent Workspace at 100x Throughput
