---
type: Source
title: "Plannotator 插件补丁：本地批注与 Agent 收件箱"
title_en: "Plannotator Plugin Patch: Local Annotation and Agent Inbox"
description: "Plannotator 通过插件、钩子和命令把本地浏览器批注与收件箱接入多种编程 Agent。"
description_en: "Plannotator connects local browser annotation and an inbox to multiple coding agents through plugins, hooks, and commands."
resource: https://github.com/backnotprop/plannotator
tags: [agents, coding-agents, plugins, review, inbox]
sources:
  - id: plannotator-plugin-patch-local-review
    resource: https://github.com/backnotprop/plannotator
    title: "Plannotator Plugin Patch: Local Annotation and Agent Inbox"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T20:07:53+08:00
---

# Plannotator 插件补丁：本地批注与 Agent 收件箱

*Plannotator Plugin Patch: Local Annotation and Agent Inbox*

帖文称，Plannotator 是一个本地、基于浏览器的 AI 编程 Agent 评审界面，支持 Claude Code、Codex、Copilot CLI、Gemini CLI、OpenCode、Kiro、Droid、Amp、DeepSeek Harness 和 Pi；它通过插件、钩子和命令接入 Agent，在 Agent 提出计划、HTML 或完成工作时打开浏览器供用户批注、评论并反馈。[^plannotator-plugin-patch-local-review]

The post describes Plannotator as a local, browser-based review surface for AI coding agents such as Claude Code, Codex, Copilot CLI, Gemini CLI, OpenCode, Kiro, Droid, Amp, DeepSeek Harness, and Pi; it plugs into agents through plugins, hooks, and commands so users can annotate plans, HTML, or completed work and send feedback back.[^plannotator-plugin-patch-local-review]

## 摘要 / Summary

- Plannotator 是本地浏览器评审面，面向 Claude Code、Codex、Copilot CLI、Gemini CLI、OpenCode、Kiro、Droid、Amp、DeepSeek Harness 与 Pi；Inbox 也支持个人助手。[^plannotator-plugin-patch-local-review]
- Plannotator is a local browser-based review surface for Claude Code, Codex, Copilot CLI, Gemini CLI, OpenCode, Kiro, Droid, Amp, DeepSeek Harness, and Pi; its Inbox also works with personal assistants.[^plannotator-plugin-patch-local-review]
- 它通过插件、钩子和命令接入 Agent；当 Agent 提出决定、计划、HTML 或完成工作时，应用会在浏览器打开，用户可标注、评论并发送反馈。[^plannotator-plugin-patch-local-review]
- It plugs into agents through plugins, hooks, and commands; when an agent proposes a decision, plan, HTML, or finishes work, the app opens in the browser for markup, comments, and feedback.[^plannotator-plugin-patch-local-review]
- Plannotator Inbox 是一个本地窗口，Agent 可留下消息、问题、文件和引导式评审；回复会回到发起会话，Claude Code、Pi、OpenCode 通过插件连接，其他 Agent 可通过 MCP 接入。[^plannotator-plugin-patch-local-review]
- Plannotator Inbox is a local window where agents leave messages, questions, files, and guided reviews; replies return to the originating session, with Claude Code, Pi, and OpenCode connecting via plugins and other agents via MCP.[^plannotator-plugin-patch-local-review]
- 代码评审支持本地变更或远程 PR，兼容 Git、GitButler、Jujutsu、Perforce、GitHub 和 GitLab；引导式评审会把 diff 按章节排序。[^plannotator-plugin-patch-local-review]
- Code review supports local changes or remote PRs across Git, GitButler, Jujutsu, Perforce, GitHub, and GitLab; guided reviews sort the diff into chapters.[^plannotator-plugin-patch-local-review]
- 安装器可自动检测已安装 Agent 并配置钩子、技能和斜杠命令；--minimal 只安装 plannotator 二进制。[^plannotator-plugin-patch-local-review]
- The installer auto-detects installed agents and configures hooks, skills, and slash commands; --minimal installs only the plannotator binary.[^plannotator-plugin-patch-local-review]

## 相关 / Related

- 原文：[链接](https://github.com/backnotprop/plannotator)。 / Original: [link](https://github.com/backnotprop/plannotator).
- Topic: [Agent 进收件箱 / Agents in the inbox](../../topics/agent-in-inbox.md)
- Topic: [个人 Agent 当包工头调度编程 Agent / Personal agent as foreman over coding agents](../../topics/personal-agent-foreman-over-coding-agents.md)
- Topic: [发散任务先人审设计 / Human design gate for divergent tasks](../../topics/divergent-tasks-human-design-gate.md)

[^plannotator-plugin-patch-local-review]: Plannotator Plugin Patch: Local Annotation and Agent Inbox
