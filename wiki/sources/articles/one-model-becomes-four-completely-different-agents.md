---
type: Source
title: "同一模型会变成四种完全不同的 Agents"
title_en: "One Model Becomes Four Completely Different Agents"
description: "帖文称 Maarten Grootendorst 用三十多张图拆解 Pi、OpenCode、Hermes 与 OpenClaw 的 Harness 设计差异。"
description_en: "The post says Maarten Grootendorst uses more than thirty visuals to compare the harness designs of Pi, OpenCode, Hermes, and OpenClaw."
resource: https://x.com/shao__meng/status/2127593142543388967
tags: [agent-harness, llm-agents, context-engineering]
sources:
  - id: 4e6dcf9f738499a0
    resource: https://x.com/shao__meng/status/2127593142543388967
    title: "One Model Becomes Four Completely Different Agents"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:21:00+08:00
---

# 同一模型会变成四种完全不同的 Agents

*One Model Becomes Four Completely Different Agents*

帖文称，《Hands-On Large Language Models》作者之一 Maarten Grootendorst 用三十多张图拆解 Pi、OpenCode、Hermes 和 OpenClaw 四种 Agent 框架：同一个模型因为外围 Harness 不同，会呈现完全不同的行为。帖文把 Harness 描述为组装提示、执行工具、保存会话并加上护栏的层；模型本身只读写 token 且无状态，两者合在一起才是 Agent。[^4e6dcf9f738499a0]

The post says Maarten Grootendorst, co-author of Hands-On Large Language Models, uses more than thirty visuals to compare four agent frameworks: Pi, OpenCode, Hermes, and OpenClaw. It argues that the same model becomes a different agent depending on the surrounding harness, which assembles prompts, executes tools, saves sessions, and adds guardrails, while the model itself only reads and writes tokens.[^4e6dcf9f738499a0]

## 摘要 / Summary

- 帖文称模型本身只读写 token 且无状态，Harness 负责组装提示、执行工具、保存会话和加护栏；两者合在一起才是 Agent。[^4e6dcf9f738499a0]
- The post says the model itself only reads and writes tokens and is stateless, while the harness assembles prompts, executes tools, saves sessions, and adds guardrails; together they form the agent.[^4e6dcf9f738499a0]
- 文章以约 600 行的 TinyAgent 展示 ReAct 循环：推理、调用工具、观察结果，后续四个框架也沿用类似的循环。[^4e6dcf9f738499a0]
- The article uses a roughly 600-line TinyAgent to show the ReAct loop: reason, call a tool, observe the result, and notes that the four frameworks also use similar loops.[^4e6dcf9f738499a0]
- Pi 面向极简终端，默认工具是 read、write、edit 和 bash；上下文压缩时保留最近 2 万 token，并用 JSONL 会话支持回退与分叉。[^4e6dcf9f738499a0]
- Pi targets a minimal terminal interface with default tools of read, write, edit, and bash; it compresses context while preserving the latest 20,000 tokens and uses JSONL sessions for rollback and forking.[^4e6dcf9f738499a0]
- OpenCode 增加 HTTP 服务器与 SQLite 会话，支持终端、桌面和网页接续；Code Mode 让模型写短脚本，一次编排多次工具调用。[^4e6dcf9f738499a0]
- OpenCode adds an HTTP server and SQLite sessions, allowing terminal, desktop, and web continuity; its Code Mode lets the model write a short script to orchestrate multiple tool calls at once.[^4e6dcf9f738499a0]
- Hermes 偏个人助理，提供多聊天网关、工具与技能、审批评判模型和可插拔沙箱，并用 MEMORY.md 与 USER.md 保存环境事实和用户偏好。[^4e6dcf9f738499a0]
- Hermes is oriented toward personal assistance, offering multiple chat gateways, tools and skills, an approval judge model, and pluggable sandboxes, while storing environment facts and user preferences in MEMORY.md and USER.md.[^4e6dcf9f738499a0]
- OpenClaw 更庞大，接入三十多个聊天渠道并区分主会话与群会话；心跳每 30 分钟触发，夜间“做梦”分浅睡、深睡和快速眼动写入长期记忆。[^4e6dcf9f738499a0]
- OpenClaw is the largest framework, connecting to more than thirty chat channels and separating main and group sessions; its heartbeat runs every 30 minutes, and its nighttime “dreaming” has light sleep, deep sleep, and REM stages that write into long-term memory.[^4e6dcf9f738499a0]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2127593142543388967)。 / Original: [link](https://x.com/shao__meng/status/2127593142543388967).
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)

[^4e6dcf9f738499a0]: One Model Becomes Four Completely Different Agents
