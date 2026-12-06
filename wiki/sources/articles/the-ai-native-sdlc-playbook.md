---
type: Source
title: "AI 原生 SDLC 手册"
title_en: "The AI-native SDLC Playbook"
description: "本手册说明如何在计划、设计、构建、测试、部署、维护六个阶段嵌入 AI，构建以智能体为核心的软件开发生命周期。"
description_en: "This playbook explains how to embed AI across the plan, design, build, test, deploy, and maintain stages to build an agent-native software development lifecycle."
resource: https://claude.com/resources/articles/the-ai-native-sdlc-playbook
tags: [ai-native-sdlc, agents, software-development-lifecycle, claude-code, governance]
sources:
  - id: ai-native-sdlc-playbook
    resource: https://claude.com/resources/articles/the-ai-native-sdlc-playbook
    title: "The AI-native SDLC Playbook"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T19:58:24+08:00
---

# AI 原生 SDLC 手册

*The AI-native SDLC Playbook*

「帖文称」AI 原生 SDLC 将传统的线性开发流程重塑为以智能体为核心的闭环，在计划、设计、构建、测试、部署、维护六个阶段嵌入 Claude，并以 intent.md、spec.md 等版本控制的文档作为阶段间的交付物与审计线索。[^ai-native-sdlc-playbook]

The AI-native SDLC reimagines the traditional linear software development lifecycle as an agent-centric loop, embedding Claude across plan, design, build, test, deploy, and maintain, with version-controlled artifacts such as intent.md and spec.md serving as stage handoffs and audit trails.[^ai-native-sdlc-playbook]

## 摘要 / Summary

- 文章将传统 SDLC 分为计划、设计、构建、测试、部署、维护六个阶段，并主张以 AI 嵌入每个阶段形成闭环。[^ai-native-sdlc-playbook]
- The article divides the traditional SDLC into six stages—plan, design, build, test, deploy, and maintain—and advocates embedding AI in each stage to form a loop.[^ai-native-sdlc-playbook]
- 计划阶段的交付物是 intent.md，由发起人与 Claude 共同撰写，产品负责人审核后提交到版本控制仓库。[^ai-native-sdlc-playbook]
- The plan stage delivers intent.md, co-written by the originator and Claude, reviewed by the product owner and committed to a shared version-controlled repository.[^ai-native-sdlc-playbook]
- 构建阶段将代码和测试交由 AI 生成，并以 CLAUDE.md 文件和技能（skills）维护可机器读取的制度性知识。[^ai-native-sdlc-playbook]
- The build stage leaves code and test generation to AI, maintaining machine-readable institutional knowledge through CLAUDE.md files and skills.[^ai-native-sdlc-playbook]
- 部署阶段采用分层智能体评审，仅对受监管和关键代码保留人工评审，治理以 AI 动作时的钩子作为审批门禁。[^ai-native-sdlc-playbook]
- The deploy stage uses layered agentic review, reserving human review for regulated and critical code, with governance enforced as hooks when the AI acts.[^ai-native-sdlc-playbook]
- 该文章由 Louis Claxton 撰写，发布于 2026 年 8 月 21 日，预计阅读时长 40 分钟。[^ai-native-sdlc-playbook]
- The article was written by Louis Claxton, published on August 21, 2026, with an estimated reading time of 40 minutes.[^ai-native-sdlc-playbook]

## 相关 / Related

- 原文：[链接](https://claude.com/resources/articles/the-ai-native-sdlc-playbook)。 / Original: [link](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)

[^ai-native-sdlc-playbook]: The AI-native SDLC Playbook
