---
type: Source
title: "Elephant-Goldfish Model：大象带上下文写规格，金鱼无记忆做评审"
title_en: "Elephant-Goldfish Model: Elephant Writes Specs with Context, Goldfish Reviews Without Memory"
description: "Google 开源的编程 Agent 插件，通过“大象”起草带项目上下文的设计规格、“金鱼”以全新上下文多阶段评审，并坚持 artifact-first。"
description_en: "Google open-source coding Agent plugin where an Elephant drafts project-context design specs and a Goldfish reviews them in multiple stages with fresh context, enforcing artifact-first."
resource: https://x.com/shao__meng/status/2130110455905648913
tags: [agents, design, coding-agent]
sources:
  - id: elephant-goldfish-model
    resource: https://x.com/shao__meng/status/2130110455905648913
    title: "Elephant-Goldfish Model: Elephant Writes Specs with Context, Goldfish Reviews Without Memory"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-09T08:35:47+08:00
---

# Elephant-Goldfish Model：大象带上下文写规格，金鱼无记忆做评审

*Elephant-Goldfish Model: Elephant Writes Specs with Context, Goldfish Reviews Without Memory*

帖文称，Google 开源的 Elephant-Goldfish Model（EGM）是一套给 coding Agent 用的插件，把 SDD 做成可安装的 Skills 与评审人格，口号是「Design with an elephant. Review with a goldfish.」，理念来自 Dave Rensin 的文章，架构文档作者包括 Jim Quinn、Elise Ewing 与 Dave Rensin。[^elephant-goldfish-model]

The post says Google's open-source Elephant-Goldfish Model (EGM) is a plugin for coding Agents that turns SDD into installable Skills and reviewer personas, with the slogan "Design with an elephant. Review with a goldfish.", based on Dave Rensin's article, with architecture doc authors including Jim Quinn, Elise Ewing, and Dave Rensin.[^elephant-goldfish-model]

## 摘要 / Summary

- EGM 是 Google 开源的 coding Agent 插件，口号为「Design with an elephant. Review with a goldfish.」。[^elephant-goldfish-model]
- EGM is a Google open-source coding Agent plugin with the slogan "Design with an elephant. Review with a goldfish.".[^elephant-goldfish-model]
- Elephant 承载项目上下文、需求和先前决策来起草规格；Goldfish 只读文档和引用源码，不带更早对话，专门找假设、含糊需求和实现风险。[^elephant-goldfish-model]
- Elephant carries project context, requirements, and prior decisions to draft specs; Goldfish reads only docs and referenced source code with no earlier conversation, specializing in unstated assumptions, ambiguous requirements, and implementation risks.[^elephant-goldfish-model]
- 人类拍板架构取舍、批准规格并决定做什么；EGM 评审不替代代码审查和测试。[^elephant-goldfish-model]
- Humans approve architecture tradeoffs, approve specs, and decide what to do; EGM review does not replace code review and testing.[^elephant-goldfish-model]
- 主流程包含 /egm-brainstorm、/egm-draft、/egm-review、人审与实现；完整五阶段评审约起 10 个评审子 Agent，脑暴阶段约起 7 个视角 Goldfish。[^elephant-goldfish-model]
- Main flow includes /egm-brainstorm, /egm-draft, /egm-review, human review and implementation; full five-stage review spawns about 10 review sub-agents, brainstorm spawns about 7 Goldfish perspectives.[^elephant-goldfish-model]
- EGM 坚持 artifact-first：长产出落成文件，规格进 docs/designs/，评审必须能开出 fresh subagent，宿主做不到就停。[^elephant-goldfish-model]
- EGM insists on artifact-first: long outputs become files, specs go into docs/designs/, review must be able to open a fresh sub-agent, and stops if the host cannot.[^elephant-goldfish-model]
- 官方建议 /egm-drift-report 大约每周跑一次，对照 docs/designs/ 与当前源码写差异报告。[^elephant-goldfish-model]
- Official recommendation: run /egm-drift-report about once a week to write a diff report comparing docs/designs/ with current source code.[^elephant-goldfish-model]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2130110455905648913)。 / Original: [link](https://x.com/shao__meng/status/2130110455905648913).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [发散任务先人审设计 / Human design gate for divergent tasks](../../topics/divergent-tasks-human-design-gate.md)
- Topic: [代码重于规格 / Code over the spec](../../topics/code-over-spec.md)

[^elephant-goldfish-model]: Elephant-Goldfish Model: Elephant Writes Specs with Context, Goldfish Reviews Without Memory
