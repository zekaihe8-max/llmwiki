---
type: Source
title: "Airbnb 真实任务评测：编码模型单任务成本持平，上线后人均花费升至 9 倍"
title_en: "Airbnb real-task eval: coding model per-task cost flat, per-user spend rises to 9x after launch"
description: "帖文转述 Airbnb 高级主任工程师 Alan Yao 的评测经验：14 套 241 项真实工程任务，新模型单任务成本与前任相当，主要使用组上线后人均花费升至 9 倍。"
description_en: "The post relays Airbnb Senior Staff Engineer Alan Yao's evaluation experience: 14 suites and 241 real engineering tasks, the new model's per-task cost matches its predecessor, but per-user spend in the primary group rises to 9x after launch."
resource: https://x.com/shao__meng/status/2128339226815263104
tags: [airbnb, ai-eval, coding-agent, model-cost, benchmark]
sources:
  - id: airbnb-alan-yao-coding-agent-eval-9x
    resource: https://x.com/shao__meng/status/2128339226815263104
    title: "Airbnb real-task eval: coding model per-task cost flat, per-user spend rises to 9x after launch"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T20:09:35+08:00
---

# Airbnb 真实任务评测：编码模型单任务成本持平，上线后人均花费升至 9 倍

*Airbnb real-task eval: coding model per-task cost flat, per-user spend rises to 9x after launch*

帖文称，Airbnb 高级主任工程师 Alan Yao 介绍，团队用 14 套、共 241 项来自工程师真实会话的编码任务评测 Agent 模型；某款新模型在套件内单任务成本与前任相当，但上线后主要使用组人均花费升至 9 倍，合并 PR 成本约为 2.4 倍，公开榜单未能预测这一真实花费。[^airbnb-alan-yao-coding-agent-eval-9x]

The post says Airbnb Senior Staff Engineer Alan Yao described evaluating Agent coding models with 14 suites totaling 241 real tasks from engineer sessions; a new model had per-task cost similar to its predecessor in the suite, but after launch per-user spend in the primary group rose to 9x and merge-PR cost to about 2.4x, which public leaderboards had not predicted.[^airbnb-alan-yao-coding-agent-eval-9x]

## 摘要 / Summary

- Airbnb 维护 14 套、共 241 项真实工程任务，每次模型发布都重跑，再按工作类型决定部署和默认模型。[^airbnb-alan-yao-coding-agent-eval-9x]
- Airbnb maintains 14 suites totaling 241 real engineering tasks, re-running them for every model release and deciding deployment and default models by work type.[^airbnb-alan-yao-coding-agent-eval-9x]
- 新模型在评测套件里的单任务成本与前任相当，但主要使用组上线后人均花费升至 9 倍，合并 PR 的成本约为 2.4 倍。[^airbnb-alan-yao-coding-agent-eval-9x]
- The new model's per-task cost in the eval suite was comparable to its predecessor, but after launch in the primary user group per-user spend rose to 9x and merge-PR cost to about 2.4x.[^airbnb-alan-yao-coding-agent-eval-9x]
- 任务来源于需要人工纠偏的 Agent 会话，入套前须过“已知正确解拿满分、未改动起始代码得零分、另有一位评审批准”三关。[^airbnb-alan-yao-coding-agent-eval-9x]
- Tasks come from Agent sessions needing human correction; before entering a suite they must pass three gates: known correct solution scores full marks, unchanged starting code scores zero, and another reviewer approves.[^airbnb-alan-yao-coding-agent-eval-9x]
- 判断类任务需跨模型家族盲评；同一家族评委未做盲评时，GPT-6.1 Sol 五个努力程度得分跨度达 38 分，换另一家族盲评后五档落在 64.5 到 75.6 之间。[^airbnb-alan-yao-coding-agent-eval-9x]
- Judgment tasks require cross-family blind evaluation; without blind scoring by the same family, GPT-6.1 Sol's five effort levels spanned 38 points, while with another family's blind judging all five fell between 64.5 and 75.6.[^airbnb-alan-yao-coding-agent-eval-9x]
- 帖文列出四条做法：从真实纠偏摩擦做任务、判断类评分跨家族盲评并检查验证、按任务完成成本衡量并按工作形态路由、切换后追踪生产花费并更新套件。[^airbnb-alan-yao-coding-agent-eval-9x]
- The post lists four practices: build tasks from real correction friction, use cross-family blind judging for judgment tasks and check verification beyond test passage, measure by cost per completed task and route by work shape, and track production spend after switching to update suites.[^airbnb-alan-yao-coding-agent-eval-9x]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2128339226815263104)。 / Original: [link](https://x.com/shao__meng/status/2128339226815263104).
- Topic: [AI 评测入口与干活记录 / AI-eval gateways and work-record streams](../../topics/ai-eval-work-record-gateway.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)
- Topic: [AI 任务时界增长 / AI task horizon growth](../../topics/ai-task-horizon-growth.md)

[^airbnb-alan-yao-coding-agent-eval-9x]: Airbnb real-task eval: coding model per-task cost flat, per-user spend rises to 9x after launch
