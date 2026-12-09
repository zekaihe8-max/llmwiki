---
type: Source
title: "Anthropic FDE 企业 Agent 落地手册：五阶段十三步"
title_en: "Anthropic FDE Enterprise Agent Deployment Manual: Five Stages, Thirteen Steps"
description: "Anthropic FDE 团队公开企业 Agent 从用例筛选、评测到上线签字的五阶段十三步落地方法。"
description_en: "Anthropic FDE team shares a five-stage, thirteen-step method for taking enterprise agents from use case screening and evaluation to production sign-off."
resource: https://x.com/shao__meng/status/2130278112940429620
tags: [agents, enterprise, deployment, anthropic]
sources:
  - id: ef2a389933c14fae
    resource: https://x.com/shao__meng/status/2130278112940429620
    title: "Anthropic FDE Enterprise Agent Deployment Manual: Five Stages, Thirteen Steps"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-09T08:30:07+08:00
---

# Anthropic FDE 企业 Agent 落地手册：五阶段十三步

*Anthropic FDE Enterprise Agent Deployment Manual: Five Stages, Thirteen Steps*

帖文称，Anthropic FDE 团队在「Notes from the Field」系列中公开企业 Agent 落地手册，由 Abby Sticha 与 FDE 团队撰写，讲述如何把 Agent 从想法推到生产。手册包含五个阶段、13 个步骤，并指出生产上线缓慢通常源于系统权限、业务专家审输出、风险与合规签字等周围工作，而非 Agent 本身。[^ef2a389933c14fae]

The post says Anthropic's FDE team published an enterprise agent deployment manual in its "Notes from the Field" series, written by Abby Sticha and the FDE team, describing how to push an agent from idea to production. It covers five stages and 13 steps, and notes that slow production rollout usually stems from surrounding work such as system permissions, expert output review, and risk/compliance sign-off rather than the agent itself.[^ef2a389933c14fae]

## 摘要 / Summary

- 手册包含五个阶段、13 个步骤：优先排序、发现与设计、构建/评估/生产验证、上线、持续运行。[^ef2a389933c14fae]
- The manual covers five stages and 13 steps: prioritization, discovery and design, build/evaluate/production validation, go-live, and continuous operation.[^ef2a389933c14fae]
- 阶段一要求每个用例过两道检查：先判断是否「适合 Agent」，再确认系统环境、流程知识、生产数据权限、人员和安全评审等开工条件。[^ef2a389933c14fae]
- Stage 1 requires each use case to pass two checks: first whether it is suitable for an agent, then whether readiness conditions such as systems, process knowledge, production data access, staffing, and security review are met.[^ef2a389933c14fae]
- 阶段三包括搭建原型、用生产快照构建黄金数据集评测、对着评测迭代修复、部署生产环境，并进入影子模式让 SME 打分但结果不生效。[^ef2a389933c14fae]
- Stage 3 includes prototyping, building evals from production snapshots with golden datasets, iterating against evals, deploying production, and running shadow mode where SMEs score outputs without them taking effect.[^ef2a389933c14fae]
- 上线签字理想上应照章执行：验收标准在阶段二已书面约定，证据在阶段三已收集；常见卡点是缺乏唯一决策负责人，或运营未准备好回滚触发条件。[^ef2a389933c14fae]
- Go-live sign-off should ideally follow pre-agreed standards: acceptance criteria are agreed in writing in stage 2 and evidence collected in stage 3; common blockers are no single decision owner or operations not ready with rollback triggers.[^ef2a389933c14fae]
- 上线后需指定负责人，做抽样质检、模型升级等变更的回归评测，并让 Agent 指令与 SOP 同步更新。[^ef2a389933c14fae]
- After launch, an owner must be assigned to perform sampling quality checks, regression evals for changes such as model upgrades, and keep agent instructions in sync with SOPs.[^ef2a389933c14fae]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2130278112940429620)。 / Original: [link](https://x.com/shao__meng/status/2130278112940429620).
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)

[^ef2a389933c14fae]: Anthropic FDE Enterprise Agent Deployment Manual: Five Stages, Thirteen Steps
