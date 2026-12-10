---
type: Source
title: "cv/pi-action：在 GitHub 问题与拉取请求中运行持久化 pi 编程 Agent"
title_en: "cv/pi-action: Run a durable pi coding agent on GitHub issues and pull requests"
description: "在 GitHub 仓库中通过 @pi 触发，让 pi 代理在问题和拉取请求中持续执行任务并以评论回复。"
description_en: "Trigger pi via @pi in a GitHub repository to let the pi coding agent continuously execute tasks on issues and pull requests and reply with comments."
resource: https://github.com/cv/pi-action
tags: [github-action, coding-agent, pi-agent, automation]
sources:
  - id: cv-pi-action
    resource: https://github.com/cv/pi-action
    title: "cv/pi-action: Run a durable pi coding agent on GitHub issues and pull requests"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-10T09:43:57+08:00
---

# cv/pi-action：在 GitHub 问题与拉取请求中运行持久化 pi 编程 Agent

*cv/pi-action: Run a durable pi coding agent on GitHub issues and pull requests*

「cv/pi-action」是一个 GitHub Actions，在仓库中运行持久化的 pi 编程代理：在问题、拉取请求或评论中 @pi 即可启动任务，pi 执行后将答案作为评论发布。每个问题或拉取请求对应一个会话，会话以 Git 提交形式存储在 refs/pi/threads/`number`，因此可跨运行和运行器继续。默认仅仓库所有者和组织成员可启动 pi，支持允许列表、自定义模型提供商、pi-durable 扩展以及输出模式等配置。[^cv-pi-action]

"cv/pi-action" is a GitHub Action that runs a durable pi coding agent in a repository: mentioning @pi in an issue, pull request, or comment starts a task, and pi posts its answer as a comment. Each issue or pull request corresponds to one conversation, stored as Git commits on refs/pi/threads/`number`, so the thread continues across runs and runners. By default only repository owners and organization members can start pi, with support for allowlists, custom model providers, pi-durable extensions, and output modes.[^cv-pi-action]

## 摘要 / Summary

- 每个议题或拉取请求对应一个对话线程，pi-action 将其以 Git 提交形式保存在仓库的 refs/pi/threads/`number` 下，无需外部存储。[^cv-pi-action]
- Each issue or pull request has one conversation thread, stored by pi-action as Git commits under refs/pi/threads/`number` in the repository, requiring no external storage.[^cv-pi-action]
- 默认仅仓库所有者和组织成员可以启动 pi，也可通过 allowed_users、allowed_associations 和 allowed_bots 调整允许列表。[^cv-pi-action]
- By default only repository owners and organization members can start pi, adjustable via allowed_users, allowed_associations, and allowed_bots allowlists.[^cv-pi-action]
- 支持 Anthropic、OpenAI、Google 等内置提供商，也可使用自定义 OpenAI- 或 Anthropic-compatible 端点，以及 pi 扩展中的提供商。[^cv-pi-action]
- Supports built-in providers such as Anthropic, OpenAI, and Google, as well as custom OpenAI- or Anthropic-compatible endpoints and providers from pi extensions.[^cv-pi-action]
- pi-action 会把 AGENTS.md、CLAUDE.md 等上下文文件放入系统提示词，并在拉取请求首次提示中包含差异和现有评审评论。[^cv-pi-action]
- pi-action puts AGENTS.md, CLAUDE.md, and other context files into the system prompt, and includes the diff and existing review comments in the first prompt for a pull request.[^cv-pi-action]
- 输出模式可设为 comment 在问题或拉取请求中发布答案，或设为 output 仅将答案作为步骤输出。[^cv-pi-action]
- Output mode can be set to comment to post the answer on the issue or pull request, or to output to set the step outputs only.[^cv-pi-action]

## 相关 / Related

- 原文：[链接](https://github.com/cv/pi-action)。 / Original: [link](https://github.com/cv/pi-action).
- Topic: [智能体自动模式 / Agent auto mode](../../topics/agent-auto-mode.md)
- Topic: [Agent 对话内问题反馈 / In-conversation agent bug feedback](../../topics/agent-in-chat-bug-feedback.md)
- Topic: [编程 Agent 体验与额度 / Coding agent UX vs quota](../../topics/coding-agent-ux-vs-quota.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)

[^cv-pi-action]: cv/pi-action: Run a durable pi coding agent on GitHub issues and pull requests
