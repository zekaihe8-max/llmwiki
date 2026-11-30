---
type: Source
title: "谷歌 Gemini 4 Neon 课程拆出的 5 条生产级 Agent 铁律"
title_en: "Five Production Rules for Agents from Google's Gemini 4 Neon Course"
description: "帖文称叶师傅将谷歌官方 Gemini 4 Neon 课程拆成五条生产级 Agent 规则，涵盖系统组成、克制编排、分层记忆、独立评审与轨迹评估。"
description_en: "The post says the author distilled Google's official Gemini 4 Neon course into five production rules for agents, covering system composition, restrained orchestration, layered memory, independent review, and trajectory evaluation."
resource: https://x.com/leaf_sanren/status/2127310093397966880
tags: [agents, gemini, production, evals, memory]
sources:
  - id: ed48bff2fe52a872
    resource: https://x.com/leaf_sanren/status/2127310093397966880
    title: "Five Production Rules for Agents from Google's Gemini 4 Neon Course"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:08:35+08:00
---

# 谷歌 Gemini 4 Neon 课程拆出的 5 条生产级 Agent 铁律

*Five Production Rules for Agents from Google's Gemini 4 Neon Course*

帖文称，Google 官方的 Gemini 4 Neon 课程用 1 小时视频和 20 章英文 GEMINI.md 教人搭建 AI Agent；叶师傅让 Gemini 4 Neon 拆解材料后，总结出五条最值钱且反直觉的生产级铁律。[^ed48bff2fe52a872]

The post says Google's official Gemini 4 Neon course uses a one-hour video and a 20-chapter English GEMINI.md to teach building AI agents; after having Gemini 4 Neon break down the material, the author summarizes five valuable and counterintuitive production rules.[^ed48bff2fe52a872]

## 摘要 / Summary

- 靠谱的 Agent 被描述为软件系统，公式为 Model + Tools + State + Control flow + Guardrails + Evals；精确计算、权限校验、强制顺序和不可逆操作应写进代码。[^ed48bff2fe52a872]
- A reliable agent is described as a software system: Model + Tools + State + Control flow + Guardrails + Evals; exact calculations, permission checks, mandatory ordering, and irreversible operations should be implemented in code.[^ed48bff2fe52a872]
- 帖文建议不要仅因听起来高级就硬上 Graph 或多 Agent；2 到 5 个工具、单 Agent 能稳住的活不应拆团队，只有强制步骤、并行扇出或人类审批暂停时才用 Graph。[^ed48bff2fe52a872]
- The post advises against adopting Graph or multi-agent setups just because they sound advanced; work that a single agent can handle with 2 to 5 tools should not be split into teams, and Graph is only for mandatory steps, parallel fan-out, or human approval pauses.[^ed48bff2fe52a872]
- 记忆被拆成四层：会话状态运行时精确读，结构化事实用 SQL 键值查，语义偏好用向量库异步提取并带来源和置信度，原始音视频文件用对象存储显式引用。[^ed48bff2fe52a872]
- Memory is split into four layers: session state read precisely at runtime, structured facts queried via SQL key-value, semantic preferences asynchronously extracted from a vector store with provenance and confidence, and raw audio/video files explicitly referenced in object storage.[^ed48bff2fe52a872]
- 生成和评审必须拆开，Reviewer 要在干净的独立上下文里按验收标准审查，避免模型在污染上下文中替自己辩护。[^ed48bff2fe52a872]
- Generation and review must be separated; the Reviewer must inspect against acceptance criteria in a clean, independent context to avoid the model defending itself in a polluted context.[^ed48bff2fe52a872]
- 评估不能只看结果，还要查轨迹，同时测 Outcome 是否正确以及 Trajectory 中工具选择、参数、顺序和是否重复触发副作用。[^ed48bff2fe52a872]
- Evaluation must look beyond outcomes and inspect trajectories, testing both whether the Outcome is correct and whether the Trajectory chose the right tools, parameters, order, and avoided duplicate side effects.[^ed48bff2fe52a872]

## 相关 / Related

- 原文：[链接](https://x.com/leaf_sanren/status/2127310093397966880)。 / Original: [link](https://x.com/leaf_sanren/status/2127310093397966880).
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)

[^ed48bff2fe52a872]: Five Production Rules for Agents from Google's Gemini 4 Neon Course
