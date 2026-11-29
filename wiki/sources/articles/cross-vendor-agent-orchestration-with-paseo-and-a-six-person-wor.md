---
type: Source
title: "Paseo 跨厂商 Agent 编排与六人工作区实践"
title_en: "Cross-vendor Agent orchestration with Paseo and a six-person workspace"
description: "帖文称 Paseo 通过本地 Daemon、CLI/MCP 与 Git worktree 统一调度多家原生 Agent，保留登录态与工具链。"
description_en: "The post claims Paseo unifies scheduling of multiple native Agents via local Daemon, CLI/MCP, and Git worktree while preserving login state and toolchains."
resource: https://x.com/0xlangeai/status/2126954453181833478
tags: [agents, paseo, multi-agent-orchestration, cross-vendor-ai]
sources:
  - id: paseo-agent-orchestration
    resource: https://x.com/0xlangeai/status/2126954453181833478
    title: "Cross-vendor Agent orchestration with Paseo and a six-person workspace"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T19:59:18+08:00
---

# Paseo 跨厂商 Agent 编排与六人工作区实践

*Cross-vendor Agent orchestration with Paseo and a six-person workspace*

「帖文称」Paseo 可在同一工作区搭建 6 人跨厂商编排，按运行时能力选型，涵盖总控写作、社交检索与工程核查等角色，底层靠本地 Daemon 拉起原装子进程、CLI + MCP 统一派工，以及目录共享与 Git worktree 隔离作业。[^paseo-agent-orchestration]

The post claims Paseo can build a six-person cross-vendor orchestration in one workspace, selecting by runtime capability and covering control/writing, social retrieval, and engineering verification roles, with a local Daemon launching original subprocesses, CLI + MCP unified dispatch, and directory sharing plus Git worktree isolation.[^paseo-agent-orchestration]

## 摘要 / Summary

- 帖文称 Paseo 支持在同一工作区搭建 6 人跨厂商编排，按运行时能力选型。[^paseo-agent-orchestration]
- The post claims Paseo supports a six-person cross-vendor orchestration in one workspace, selecting agents by runtime capability.[^paseo-agent-orchestration]
- 配置涉及 Google Antigravity（Gemini 4 Neon/Hydrogen）、xAI Grok Build（Grok 4.7）与 OpenAI Pi（GPT-6.2/6.1）等模型与角色。[^paseo-agent-orchestration]
- The configuration involves Google Antigravity (Gemini 4 Neon/Hydrogen), xAI Grok Build (Grok 4.7), and OpenAI Pi (GPT-6.2/6.1) models and roles.[^paseo-agent-orchestration]
- 底层依靠本地 Daemon 拉起已登录的原装子进程，保留原有订阅、登录态和原生工具链。[^paseo-agent-orchestration]
- The underlying layer relies on a local Daemon to launch already-logged-in original subprocesses, preserving existing subscriptions, login state, and native toolchains.[^paseo-agent-orchestration]
- Daemon 通过 CLI + MCP 统一派工，分配唯一 agentId 并维护父子关系，支持 paseo send、wait、logs。[^paseo-agent-orchestration]
- The Daemon dispatches work via CLI + MCP, assigns unique agentIds and maintains parent-child relationships, supporting paseo send, wait, and logs.[^paseo-agent-orchestration]
- 内容写作共享项目目录，并行代码修改切换独立 Git worktree，在隔离分支作业互不覆盖。[^paseo-agent-orchestration]
- Content writing shares the project directory, while parallel code changes switch to independent Git worktrees on isolated branches without overwriting each other.[^paseo-agent-orchestration]

## 相关 / Related

- 原文：[链接](https://x.com/0xlangeai/status/2126954453181833478)。 / Original: [link](https://x.com/0xlangeai/status/2126954453181833478).
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [云平台 Auto 跨模型编排 / Cloud Auto cross-model routing](../../topics/cloud-auto-model-routing.md)
- Topic: [多 Harness 路由基建 ≠ 个人助手派活 / Multi-harness routing infra ≠ personal-assistant dispatch](../../topics/multi-harness-router-vs-personal-dispatch.md)

[^paseo-agent-orchestration]: Cross-vendor Agent orchestration with Paseo and a six-person workspace
