---
type: Source
title: "Antigravity 插件补丁：EGM 设计与评审工作流"
title_en: "Antigravity Plugin Patch: EGM Design and Review Workflow"
description: "EGM 是一个面向 AI 助手的开源插件，用保留上下文的大象起草规格，并用无先前对话的金鱼评审暴露盲点。"
description_en: "EGM is an open-source plugin for AI assistants that uses a context-holding elephant to draft specifications and fresh goldfish reviewers to expose blind spots."
resource: https://github.com/google/elephant-goldfish-model
tags: [agents, plugins, design-review, open-source, antigravity]
sources:
  - id: antigravity-plugin-patch-egm
    resource: https://github.com/google/elephant-goldfish-model
    title: "Antigravity Plugin Patch: EGM Design and Review Workflow"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T20:07:35+08:00
---

# Antigravity 插件补丁：EGM 设计与评审工作流

*Antigravity Plugin Patch: EGM Design and Review Workflow*

项目页称，EGM（Elephant Goldfish Model）是面向 AI 助手的开源插件：Elephant 保存项目上下文并起草规格，Goldfish 评审者在没有先前对话的情况下检查草稿和引用材料，帮助暴露未说明的假设与盲点。用户负责架构取舍并在实施前批准规格。文章给出 Antigravity CLI、Claude Code、Codex CLI 等安装方式，并说明可用技能对已有文档做评审或漂移检查。[^antigravity-plugin-patch-egm]

The project page says EGM (Elephant Goldfish Model) is an open-source plugin for AI assistants: Elephant holds project context and drafts the specification, while Goldfish reviewers examine the draft and referenced source material without the earlier conversation to expose unstated assumptions and blind spots. The user resolves architectural trade-offs and approves the specification before implementation. The article lists installation paths for Antigravity CLI, Claude Code, Codex CLI, and others, and describes skills for reviewing existing documents or checking drift.[^antigravity-plugin-patch-egm]

## 摘要 / Summary

- EGM 将角色分为 Elephant、Goldfish 和用户：Elephant 探索问题并起草规格，Goldfish 在无先前对话的新上下文中找缺失假设、模糊需求和实现风险，用户做取舍并批准设计。[^antigravity-plugin-patch-egm]
- EGM separates roles into Elephant, Goldfish, and the user: Elephant explores the problem and drafts the specification, Goldfish finds missing assumptions, unclear requirements, and implementation risks in a fresh context without the earlier conversation, and the user resolves trade-offs and approves the design.[^antigravity-plugin-patch-egm]
- 安装部分给出 Antigravity CLI 命令 `agy plugin install https://github.com/google/elephant-goldfish-model`，并提到 ChatGPT/Codex desktop、Claude Code、Codex CLI 以及 Antigravity App/IDE 的安装入口。[^antigravity-plugin-patch-egm]
- The install section gives the Antigravity CLI command `agy plugin install https://github.com/google/elephant-goldfish-model` and mentions installation entry points for ChatGPT/Codex desktop, Claude Code, Codex CLI, and Antigravity App/IDEs.[^antigravity-plugin-patch-egm]
- EGM 提供 brainstorm、draft、resolve、bootstrap、lite、review、review-loop、drift-report 等技能，可按需单独使用，不必走完整序列。[^antigravity-plugin-patch-egm]
- EGM provides skills such as brainstorm, draft, resolve, bootstrap, lite, review, review-loop, and drift-report, which can be used individually rather than following the full sequence.[^antigravity-plugin-patch-egm]
- 对已有设计文档、README 或 PR 计划，可用 `/egm:egm-review` 让新评审者检查设计、清晰度、与代码的契合度和实施计划；`/egm:egm-drift-report` 会比较文档与当前源码并报告分歧。[^antigravity-plugin-patch-egm]
- For an existing design document, README, or PR plan, `/egm:egm-review` lets fresh reviewers check the design, clarity, fit with the code, and implementation plan; `/egm:egm-drift-report` compares documents with current source code and reports divergence.[^antigravity-plugin-patch-egm]
- 文章说明 Goldfish 评审需要能创建 fresh subagent contexts；若代理无法创建，EGM 会停止评审，且评审不替代测试或人工判断。[^antigravity-plugin-patch-egm]
- The article states that Goldfish reviews require fresh subagent contexts; if the agent cannot create them, EGM stops the review, and a review does not replace tests or human judgment.[^antigravity-plugin-patch-egm]

## 相关 / Related

- 原文：[链接](https://github.com/google/elephant-goldfish-model)。 / Original: [link](https://github.com/google/elephant-goldfish-model).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)
- Topic: [发散任务先人审设计 / Human design gate for divergent tasks](../../topics/divergent-tasks-human-design-gate.md)

[^antigravity-plugin-patch-egm]: Antigravity Plugin Patch: EGM Design and Review Workflow
