---
type: Source
title: "Uber 如何每月评测超百万次 Agent Skill 调用"
title_en: "How Uber Evals Over 1 Million Agent Skill Invocations a Month"
description: "解读 Uber 工程博客：用分层市场、消融评测与成本杠杆把 Skills 做成可治理系统。"
description_en: "A reading of Uber's engineering blog on turning Skills into a governable system via a tiered marketplace, ablation evals, and cost levers."
resource: https://x.com/shao__meng/status/2126669577551741344
tags: [agents, skills, evals, uber, governance, cost-efficiency]
sources:
  - id: uber-agent-skill-evals-million-monthly
    resource: https://x.com/shao__meng/status/2126669577551741344
    title: "How Uber Evals Over 1 Million Agent Skill Invocations a Month"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T20:03:29+08:00
---

# Uber 如何每月评测超百万次 Agent Skill 调用

*How Uber Evals Over 1 Million Agent Skill Invocations a Month*

帖文称，Uber 工程博客《How Uber Evals 1 Million Agent Skill Invocations a Month》由 Frontier Tech Labs 的 Andrew Mager、Mobility Applied AI 的 Jason Varbedain 与工程生产力 VP、Distinguished Engineer Uday Kiran Medisetty 共同撰写，把 Skills 视为 Uber「软件工厂」的一块积木。据文中数据，共享 Skills 市场从 2025 年 10 月的 1 个增长到一年后的 5000 个以上，Agents 单月调用在 2026 年 10 月跨过 100 万次。文章面向正在全公司铺开 Agent 的团队，讲如何用分层市场、消融评测和成本杠杆把 Skills 做成可治理系统。[^uber-agent-skill-evals-million-monthly]

According to the post, Uber's engineering blog 'How Uber Evals 1 Million Agent Skill Invocations a Month'—written by Andrew Mager (Frontier Tech Labs), Jason Varbedain (Mobility Applied AI), and VP/Distinguished Engineer Uday Kiran Medisetty—treats Skills as a building block of Uber's 'software factory.' The post states the shared Skills marketplace grew from 1 skill in October 2025 to over 5,000 a year later, with agent invocations crossing 1 million in a single month in October 2026. Aimed at teams rolling out agents company-wide, it explains how to turn Skills into a governable system via a tiered marketplace, ablation evals, and cost levers.[^uber-agent-skill-evals-million-monthly]

## 摘要 / Summary

- Skills 被当作工作流，磁盘上是一个含 SKILL.md 的目录；智能体分三阶段加载：始终加载的名称与描述约 100 token，运行时加载的正文控制在 500 行内（约 5,000 token），脚本与参考文件按需读取。[^uber-agent-skill-evals-million-monthly]
- Skills are treated as workflows stored as a directory with a SKILL.md; agents load them in three stages—always-loaded name and description (~100 tokens), a runtime body kept under 500 lines (~5,000 tokens), and scripts/reference files read on demand.[^uber-agent-skill-evals-million-monthly]
- 市场分三层：Domain 由任何团队开分区、一次同伴批准加 CI 即可发布（4,600+ 技能、120+ 分区）；Core 由平台团队审每处改动（近 700 技能）；Always-on 约 100 个技能对所有人默认开启。[^uber-agent-skill-evals-million-monthly]
- The marketplace has three tiers: Domain, where any team opens a partition and publishes with one peer approval plus CI (4,600+ skills, 120+ partitions); Core, where the platform team reviews every change (~700 skills); and Always-on, ~100 skills enabled by default for everyone.[^uber-agent-skill-evals-million-monthly]
- 命令行工具 aifx 负责启动 Agent、保存配置并统一管理 Skills、MCP 与可观测性，按六层合并配置，让同一套 Skill 可在 Claude Code、Codex 和 OpenCode 间切换使用。[^uber-agent-skill-evals-million-monthly]
- The aifx CLI launches agents, saves config, and unifies Skills, MCP, and observability; it merges config across six layers so the same Skills carry across Claude Code, Codex, and OpenCode.[^uber-agent-skill-evals-million-monthly]
- 用量来自 hook 里的 OpenTelemetry，每 3 小时计算一次，为每份 Skill 生成 12 项指标（含 Usage、Retention、Cost、Context、Latency、Errors 等），事件不携带提示文本和文件内容。[^uber-agent-skill-evals-million-monthly]
- Usage comes from OpenTelemetry in hooks, computed every 3 hours into 12 metrics per skill (including Usage, Retention, Cost, Context, Latency, Errors); events carry no prompt text or file contents.[^uber-agent-skill-evals-million-monthly]
- 消融评测用盲评选出带/不带 Skill 的胜出率：Document download 91%、Internal site reader 89% 被标为 Helps，而 Code search 49%、Tool discovery 48% 落在噪声带内被标为 Absorbed。[^uber-agent-skill-evals-million-monthly]
- Ablation evals use blind judging to rate win rates with vs. without a skill: Document download (91%) and Internal site reader (89%) are marked Helps, while Code search (49%) and Tool discovery (48%) fall in the noise band as Absorbed.[^uber-agent-skill-evals-million-monthly]
- 受 Cloudflare Code Mode 启发，他们把工具调用改成经网关的脚本；据文中估计，对宽表做 50 行查询，安装工具服务器约耗 140 万 token，Code Mode 下约 900 token。[^uber-agent-skill-evals-million-monthly]
- Inspired by Cloudflare Code Mode, they route tool calls through gateway scripts; per the post's estimate, a 50-row query on a wide table costs ~1.4M tokens with a tool server versus ~900 tokens under Code Mode.[^uber-agent-skill-evals-million-monthly]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2126669577551741344)。 / Original: [link](https://x.com/shao__meng/status/2126669577551741344).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Agent Skills 开放标准 / Agent Skills open standard](../../topics/agent-skills-open-standard.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)

[^uber-agent-skill-evals-million-monthly]: How Uber Evals Over 1 Million Agent Skill Invocations a Month
