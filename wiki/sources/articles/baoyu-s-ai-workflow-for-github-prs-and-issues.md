---
type: Source
title: "宝玉的 GitHub PR/Issue AI 处理流程"
title_en: "Baoyu's AI Workflow for GitHub PRs and Issues"
description: "帖文称宝玉分享了一套用 AI 评估并处理 GitHub PR/Issue 的流程，包括价值判断、方案对照、合并策略与本地验证。"
description_en: "The post describes Baoyu's AI-assisted workflow for evaluating and handling GitHub PRs/issues, including value judgment, approach comparison, merge strategies, and local verification."
resource: https://x.com/dotey/status/2127192584267395428
tags: [github, ai, code-review, workflow]
sources:
  - id: 89b18c4dd6416abe
    resource: https://x.com/dotey/status/2127192584267395428
    title: "Baoyu's AI Workflow for GitHub PRs and Issues"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T08:35:18+08:00
---

# 宝玉的 GitHub PR/Issue AI 处理流程

*Baoyu's AI Workflow for GitHub PRs and Issues*

帖文称，宝玉最近要处理很多 GitHub PR 或 Issue，摸索出一套 AI 处理流程：先分析问题要解决什么，再判断是否值得解决；若值得或部分值得，让 AI 给出自己的方案，并对照 PR 修改进行评估，最后按情况选择直接合并、先合并再 followup，或关闭 PR 自己实现并加 co-author。[^89b18c4dd6416abe]

The post says Baoyu has been handling many GitHub PRs or issues and developed an AI workflow: first analyze what problem the PR or issue addresses, then decide whether it is worth solving; if it is worth solving or partly worth solving, have AI propose its own approach and evaluate the PR against it, then choose direct merge, merge with follow-up, or close the PR and implement it with co-author credit.[^89b18c4dd6416abe]

## 摘要 / Summary

- 帖文称处理 GitHub PR 或 Issue 时，先分析这个 PR 或 Issue 要解决什么问题。[^89b18c4dd6416abe]
- The post says that when handling a GitHub PR or issue, the first step is to analyze what problem it is meant to solve.[^89b18c4dd6416abe]
- 帖文称如果问题不值得解决，就直接拒绝。[^89b18c4dd6416abe]
- The post says that if the problem is not worth solving, it should be rejected directly.[^89b18c4dd6416abe]
- 帖文称如果问题值得解决或部分值得解决，就让 AI 给出自己会怎么做，再对照 PR 的修改进行评估。[^89b18c4dd6416abe]
- The post says that if the problem is worth solving or partly worth solving, AI should propose how it would do it, and then the PR changes should be evaluated against that approach.[^89b18c4dd6416abe]
- 帖文称评估结果分为三类：可以直接合并；先合并再 Followup；不采用 PR，自己实现但加 co-author。[^89b18c4dd6416abe]
- The post says the evaluation results fall into three categories: merge directly; merge first and then follow up; or do not use the PR, implement it independently, and add the author as co-author.[^89b18c4dd6416abe]
- 帖文称合并前要本地验证，并给出 PR 合并前和合并后的对比截图或报告。[^89b18c4dd6416abe]
- The post says local verification is required before merging, with comparison screenshots or reports showing the state before and after the PR merge.[^89b18c4dd6416abe]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2127192584267395428)。 / Original: [link](https://x.com/dotey/status/2127192584267395428).
- Topic: [约束重构 PR 的确定性自动合入 / Deterministic automerge for constrained refactor PRs](../../topics/deterministic-refactor-automerge.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)

[^89b18c4dd6416abe]: Baoyu's AI Workflow for GitHub PRs and Issues
