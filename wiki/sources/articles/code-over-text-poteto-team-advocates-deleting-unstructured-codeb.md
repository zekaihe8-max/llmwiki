---
type: Source
title: "代码重于文字：poteto 团队主张删掉代码库非结构化指令并用盲评消融验证"
title_en: "Code over text: poteto team advocates deleting unstructured codebase instructions and validating with blinded ablation evals"
description: "lauren 给出 4 步删减与盲评消融评测法，主张 AGENTS.md、注释等非结构化文字往往是技术债，应改为代码结构与机器约束"
description_en: "lauren offers a 4-step pruning and blinded ablation eval method, arguing AGENTS.md, comments and other unstructured text are often technical debt and should be replaced by code structure and machine-enforced constraints"
resource: https://x.com/shao__meng/status/2128661666682614256
tags: [agents, code-over-spec, context-engineering, eval]
sources:
  - id: poteto-unstructured-text-liability
    resource: https://x.com/shao__meng/status/2128661666682614256
    title: "Code over text: poteto team advocates deleting unstructured codebase instructions and validating with blinded ablation evals"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:09:21+08:00
---

# 代码重于文字：poteto 团队主张删掉代码库非结构化指令并用盲评消融验证

*Code over text: poteto team advocates deleting unstructured codebase instructions and validating with blinded ablation evals*

帖文称，SpaceXSI Grok Bot 团队成员 lauren（@poteto）提出代码库里大多数面向 Agent 的非结构化文字，包括 AGENTS.md、Skills、Cursor rules、架构说明、代码注释和 docstring，正越来越像技术债，堆叠说明文字不仅无助反而可能拉低模型表现；更稳妥做法是把约束写进代码结构，让代码本身足够清晰，不依赖文字反复叮嘱。她还给出可直接执行的 4 步清理与验证提示词：盘点与分类、裁剪并落成硬约束、跑盲评消融评测、出成绩单并执行淘汰。[^poteto-unstructured-text-liability]

The post says SpaceXSI Grok Bot team member lauren (@poteto) argues that most unstructured text aimed at Agents in a codebase—AGENTS.md, Skills, Cursor rules, architecture docs, code comments and docstrings—is increasingly a liability, and piling up explanatory text may hurt rather than help model performance. The safer approach is to encode constraints directly into code structure so the code itself is clear without repeated textual reminders. She also provides an executable 4-step cleanup and validation prompt: inventory and classify, prune and enforce hard constraints, run blinded ablation evals, and report and prune.[^poteto-unstructured-text-liability]

## 摘要 / Summary

- 帖文列出 4 步：盘点与分类（Inventory）、裁剪并落成硬约束（Prune and enforce）、跑盲评消融评测（Blinded ablation eval）、出成绩单并执行淘汰（Report and prune）。[^poteto-unstructured-text-liability]
- The post lists four steps: inventory and classify, prune and enforce hard constraints, run blinded ablation evals, and report and prune.[^poteto-unstructured-text-liability]
- 盲评消融评测要求在只改动待测文本的干净 commit 上，对 A 组完整指令、B 组仅领域指令、C 组最精简根目录指令（0 Skills、0 额外文档）各跑 3 次独立隔离实验。[^poteto-unstructured-text-liability]
- Blinded ablation evals require running 3 independent isolated experiments per condition on clean commits that change only the tested text: A group full instructions, B group domain instructions only, C group minimal root instructions with 0 Skills and 0 extra docs.[^poteto-unstructured-text-liability]
- 淘汰线示例为文本更多的那组中位数必须比精简组至少高出 2 分，否则砍掉；未过预设淘汰线的一律删除。[^poteto-unstructured-text-liability]
- The example elimination bar requires the text-heavier group's median to exceed the minimal group by at least 2 points, otherwise cut; anything failing the preset bar is deleted.[^poteto-unstructured-text-liability]
- lauren 在自己的 pstack 工具里专门做了 /no-comments Skill 来清注释，并称 Agent 不需要注释和 docstring。[^poteto-unstructured-text-liability]
- lauren built a /no-comments Skill in her pstack tool to strip comments and said Agents do not need comments or docstrings.[^poteto-unstructured-text-liability]
- 能靠机器强制执行的规则应先转成 linter、编译器检查、类型化 API 或测试，再删掉对应文字；只有自动化无法替代的判断准则才作为保留候选。[^poteto-unstructured-text-liability]
- Rules enforceable by machines should first be converted into linters, compiler checks, typed APIs or tests before deleting the corresponding text; only judgment criteria automation cannot replace are kept as candidates.[^poteto-unstructured-text-liability]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2128661666682614256)。 / Original: [link](https://x.com/shao__meng/status/2128661666682614256).
- Topic: [项目指令与 Token 效率 / Project instructions and token efficiency](../../topics/agents-md-token-efficiency.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [代码重于规格 / Code over the spec](../../topics/code-over-spec.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)

[^poteto-unstructured-text-liability]: Code over text: poteto team advocates deleting unstructured codebase instructions and validating with blinded ablation evals
