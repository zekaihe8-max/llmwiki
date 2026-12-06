---
type: Source
title: "Anthropic 的 AI 原生软件开发生命周期安全实践"
title_en: "How Anthropic secures its AI-native software development lifecycle"
description: "Anthropic 分享其在 AI 大量编写与合入代码的背景下，如何通过安全左移、访问边界、自动化评审和人工问责保护 AI 原生软件开发生命周期。"
description_en: "Anthropic describes how it secures an AI-native SDLC where AI authors most merged code by shifting security left, containing access, automating reviews, and keeping humans accountable."
resource: https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle
tags: [agents, security, sdlc, code-review, anthropic]
sources:
  - id: f1c8a24bf896d288
    resource: https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle
    title: "How Anthropic secures its AI-native software development lifecycle"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T19:58:49+08:00
---

# Anthropic 的 AI 原生软件开发生命周期安全实践

*How Anthropic secures its AI-native software development lifecycle*

帖文称，Anthropic 的 Deputy CISO Jason Clinton 介绍了 Security Engineering 团队如何在 Claude 编写约 80% 合入代码、部署速度大幅提升的情况下，保护 AI 原生软件开发生命周期。其做法包括安全左移、硬身份与访问边界、自动化与智能体评审结合，以及在关键节点保留人工问责。[^f1c8a24bf896d288]

According to the post, Anthropic Deputy CISO Jason Clinton explains how the Security Engineering team secures an AI-native SDLC when Claude authors about 80% of merged code, using shift-left controls, hard boundaries, automated and agentic reviews, and human accountability at key points.[^f1c8a24bf896d288]

## 摘要 / Summary

- 帖文称，Claude 已参与约 80% 合入代码的编写，且超过一半代码由 Anthropic 内部的 Claude Tag 合入，人类工程师转向设定意图与最终批准。[^f1c8a24bf896d288]
- The post says Claude authors about 80% of merged code and more than half is merged by Anthropic's internal Claude Tag, while humans focus on setting intent and owning final approval.[^f1c8a24bf896d288]
- Anthropic 通过安全左移、硬身份与访问边界、生产前后结合确定性评审与智能体评审，并在高杠杆点插入人工，以在不显著拖慢开发速度的情况下扩大防护。[^f1c8a24bf896d288]
- Anthropic shifts security left, uses hard identity and access boundaries, combines deterministic and agentic reviews before and after production, and inserts humans at high-leverage points to scale protection without significantly throttling velocity.[^f1c8a24bf896d288]
- 在 Plan 阶段，Anthropic 使用 Claude 驱动的项目安全评审并接入内部知识索引；当 Claude 判断风险足够低时，团队可自行批准项目。[^f1c8a24bf896d288]
- In the Plan stage, Anthropic uses a Claude-powered project security review connected to an internal knowledge index, and teams may approve projects themselves when Claude judges the risk low enough.[^f1c8a24bf896d288]
- 在 Code 阶段，Anthropic 将安全编码指南写入 CLAUDE.md 和组织级 Skills，并使用 /security-review 与 security guidance plugin 在生成或提交代码时检查漏洞；远程 VM 和出口白名单用于限制 Agent 访问与潜在注入外传。[^f1c8a24bf896d288]
- In the Code stage, Anthropic encodes secure coding guidelines in CLAUDE.md and org-wide skills, uses /security-review and a security guidance plugin to catch vulnerabilities during code generation or PR preparation, and uses remote VMs with egress allowlists to constrain agent access and potential injected exfiltration.[^f1c8a24bf896d288]
- 在 Test/CI 阶段，多个窄范围评审 Agent 结合 RAG、过往事件记忆、发现有效性证明与 SAST 扫描，同时保留人工问责、审批日志和风险加权抽样复核。[^f1c8a24bf896d288]
- In Test/CI, multiple narrowly scoped review agents combine RAG, memory of past incidents, proofs of finding validity, and SAST scanning, while human accountability, approval logs, and risk-weighted human sampling remain in place.[^f1c8a24bf896d288]
- 在 Deploy 阶段，Anthropic 保留 staging、外部渗透测试和 DAST 等实践，并认为 AI 模型更擅长多步骤、跨组件推理，可发现更隐蔽的复杂漏洞。[^f1c8a24bf896d288]
- In Deploy, Anthropic retains staging, external pentesting, and DAST, and argues AI models are better at multi-step, cross-component reasoning that can catch subtler and more complex vulnerabilities.[^f1c8a24bf896d288]

## 相关 / Related

- 原文：[链接](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle)。 / Original: [link](https://claude.com/resources/articles/how-anthropic-secures-its-ai-native-software-development-lifecycle).
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)
- Topic: [发散任务先人审设计 / Human design gate for divergent tasks](../../topics/divergent-tasks-human-design-gate.md)

[^f1c8a24bf896d288]: How Anthropic secures its AI-native software development lifecycle
