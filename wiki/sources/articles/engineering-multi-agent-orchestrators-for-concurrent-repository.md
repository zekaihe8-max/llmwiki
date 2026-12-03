---
type: Source
title: "多 Agent 同改一个仓库的工程化编排"
title_en: "Engineering Multi-Agent Orchestrators for Concurrent Repository Work"
description: "帖文称 Claude Code 与 Codex 同改一仓库会引发文件与端口冲突，需通过编排、隔离、流程关卡与权限设计走向生产。"
description_en: "The post argues that concurrent Claude Code and Codex work requires orchestration, isolation, process gates, and permissions to become production-ready."
resource: https://x.com/dotey/status/2128218433359606181
tags: [agents, multi-agent, orchestration, engineering]
sources:
  - id: 479a46cfdd28a031
    resource: https://x.com/dotey/status/2128218433359606181
    title: "Engineering Multi-Agent Orchestrators for Concurrent Repository Work"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T08:31:18+08:00
---

# 多 Agent 同改一个仓库的工程化编排

*Engineering Multi-Agent Orchestrators for Concurrent Repository Work*

帖文称，Claude Code 写后端、Codex 写前端时，两个 Agent 同时修改同一仓库可能出现争抢文件、争抢端口的问题，即使各自改动都正确，合并后也可能无法运行。文章引述 Erwin 的第二篇文章，将多 Agent 编排从样板间推进到真实生产，重点讨论编排器如何指挥 Agent、隔离到什么程度、流程应多固定，以及权限如何收紧。[^479a46cfdd28a031]

The post says that when Claude Code handles the backend and Codex handles the frontend, two agents editing the same repository may collide over files or ports, and even individually correct changes may fail after merging. Citing Erwin's second article, it frames production multi-agent orchestration around how orchestrators command agents, how much isolation is enough, how rigid processes should be, and how permissions should be tightened.[^479a46cfdd28a031]

## 摘要 / Summary

- 帖文称，两个 Agent 同时改一个仓库时，可能抢同一个文件或同一个端口。[^479a46cfdd28a031]
- The post says two agents editing one repository may compete for the same file or port.[^479a46cfdd28a031]
- 帖文称，即使每个 Agent 的改动各自正确，合并后也可能跑不起来。[^479a46cfdd28a031]
- The post says individually correct changes from each agent may still fail when merged.[^479a46cfdd28a031]
- Erwin 的第二篇文章被概括为四关：编排器指挥 Agent、隔离程度、流程固定程度、权限收紧。[^479a46cfdd28a031]
- Erwin's second article is summarized as covering four gates: orchestrator command, isolation depth, process rigidity, and permission tightening.[^479a46cfdd28a031]
- 帖文给出的结论是：代码交给程序，怎么干交给模型。[^479a46cfdd28a031]
- The post concludes that code should be handled by programs, while how to do the work should be left to models.[^479a46cfdd28a031]
- 帖文称起步应优先做 ACP 驱动、worktree 隔离和流程关卡，团队变大后再加沙箱。[^479a46cfdd28a031]
- The post says to start with ACP-driven orchestration, worktree isolation, and process gates, adding sandboxes only after the team grows.[^479a46cfdd28a031]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2128218433359606181)。 / Original: [link](https://x.com/dotey/status/2128218433359606181).
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [个人 Agent 当包工头调度编程 Agent / Personal agent as foreman over coding agents](../../topics/personal-agent-foreman-over-coding-agents.md)

[^479a46cfdd28a031]: Engineering Multi-Agent Orchestrators for Concurrent Repository Work
