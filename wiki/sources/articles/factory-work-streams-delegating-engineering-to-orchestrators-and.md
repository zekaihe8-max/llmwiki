---
type: Source
title: "Factory Work Streams：把工程委派给 Orchestrator 与 Agent 群"
title_en: "Factory Work Streams: Delegating Engineering to Orchestrators and Agent Swarms"
description: "帖文称 Factory 在 AI Engineer Code Summit 2026 介绍 Work Streams，用 orchestrator 协调一组 Agent 完成长程工程任务。"
description_en: "According to the post, Factory introduced Work Streams at AI Engineer Code Summit 2026, using orchestrators to coordinate groups of agents for long-horizon engineering work."
resource: https://x.com/shao__meng/status/2129006398013112551
tags: [agents, orchestration, coding-agents, software-factory, agent-swarms]
sources:
  - id: 90ee20151f68a07c
    resource: https://x.com/shao__meng/status/2129006398013112551
    title: "Factory Work Streams: Delegating Engineering to Orchestrators and Agent Swarms"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T20:05:38+08:00
---

# Factory Work Streams：把工程委派给 Orchestrator 与 Agent 群

*Factory Work Streams: Delegating Engineering to Orchestrators and Agent Swarms*

帖文称，meng shao 记录了 Factory 的 Ross Cefalu 与 Dex Horthy 在 AI Engineer Code Summit 2026 上介绍 Work Streams：它把单次 Prompt 转向长程委派，由 orchestrator 拆解任务、派出 Agent、切分 PR，人负责引导方向与搭好脚手架。[^90ee20151f68a07c]

According to the post, Meng Shao recaps Factory’s Ross Cefalu and Dex Horthy introducing Work Streams at AI Engineer Code Summit 2026: a shift from one-off prompting to long-horizon delegation, where an orchestrator decomposes work, dispatches agents, and splits PRs while humans set direction and scaffold.[^90ee20151f68a07c]

## 摘要 / Summary

- Work Streams 的核心是让用户与 orchestrator 对话，由它把工作拆给一组 Agent；用户可以放手，也可以进入 founder mode 直接盯每个 Agent。[^90ee20151f68a07c]
- At the core of Work Streams, users talk to an orchestrator that breaks work into a group of agents; they can be hands-off or enter founder mode to watch each agent directly.[^90ee20151f68a07c]
- Orchestrator 尽量协调而不自己动手，可创建 Agent、询问进度、接收消息、中途介入并创建自动化；工作 Agent 可配置模型、Skills 和 MCP，并可存活约一周的工作量。[^90ee20151f68a07c]
- The orchestrator tries to coordinate without doing much itself: it can create agents, ask about progress, receive messages, intervene mid-stream, and create automations; worker agents can be configured with models, Skills, and MCP, and may last about a week’s worth of work.[^90ee20151f68a07c]
- 文中列出五类核心工作流：核心开发伙伴、漏洞发现与修复、迁移、自动化研究与探索、AI 开发自动化；最大瓶颈仍是 PR 审查。[^90ee20151f68a07c]
- The post lists five core workflows: core development partner, vulnerability discovery and repair, migration, automated research and exploration, and AI development automation; the biggest bottleneck remains PR review.[^90ee20151f68a07c]
- Work Stream 可组合 BYOM、短时云沙箱或本地算力，常摊到 10 到 40 个 Agent，并通过共享文件夹保存计划、笔记、规格和审查偏好作为可信来源。[^90ee20151f68a07c]
- Work Streams can combine BYOM, short-lived cloud sandboxes, or local compute; work is often spread across 10 to 40 agents, with a shared folder holding plans, notes, specs, and review preferences as the source of truth.[^90ee20151f68a07c]
- Factory 用 walkthrough、语义 diff 和前端验证录像改进审查；规则与 linter 能处理重复问题，但 Dex 认为 AI 审查还撑不起半年后不必推倒重来的设计。[^90ee20151f68a07c]
- Factory improves review with walkthroughs, semantic diffs, and frontend verification videos; rules and linters handle repeated issues, but Dex argues AI review is still not enough to support a design that won’t need to be rebuilt six months later.[^90ee20151f68a07c]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2129006398013112551)。 / Original: [link](https://x.com/shao__meng/status/2129006398013112551).
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [个人 Agent 当包工头调度编程 Agent / Personal agent as foreman over coding agents](../../topics/personal-agent-foreman-over-coding-agents.md)
- Topic: [AI 任务时界增长 / AI task horizon growth](../../topics/ai-task-horizon-growth.md)

[^90ee20151f68a07c]: Factory Work Streams: Delegating Engineering to Orchestrators and Agent Swarms
