---
type: Source
title: "Anthropic 工程师 Anmol Tukrel 讲 Agent Evals：五条最佳实践"
title_en: "Anthropic engineer Anmol Tukrel on Evals for AI Agents: five best practices"
description: "帖文称 Anthropic 工程师 Anmol Tukrel 向千名创始人分享 Agent 评估五条实践：把评估搭进代码库、按最终结果打分、校准模型评判，并同时衡量质量、成本与延迟。"
description_en: "The post says Anthropic engineer Anmol Tukrel shared five practices for building agent evals: embed evals in the codebase, grade final outcomes, calibrate model judges, and measure quality, cost, and latency together."
resource: https://x.com/shao__meng/status/2127950527266959466
tags: [agents, evals, claude-code, llm-judging, model-cost-latency]
sources:
  - id: b2c1af890443f51b
    resource: https://x.com/shao__meng/status/2127950527266959466
    title: "Anthropic engineer Anmol Tukrel on Evals for AI Agents: five best practices"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:59:16+08:00
---

# Anthropic 工程师 Anmol Tukrel 讲 Agent Evals：五条最佳实践

*Anthropic engineer Anmol Tukrel on Evals for AI Agents: five best practices*

帖文称，Anthropic 工程师 Anmol Tukrel 向千名创始人分享「Evals for AI Agents」五条最佳实践：先把评估搭进代码库，再按结果打分；不能只看 Agent 的文字回复，而要检查它本该改动的数据库或文件；对开放式任务使用模型评判时要写清标准并对照人工标注；同时保留能力评估与回归评估；做模型决策时也要同时衡量质量、成本与延迟。[^b2c1af890443f51b]

The post says Anthropic engineer Anmol Tukrel shared five best practices for building evals for AI agents: embed evals in the codebase first, grade outcomes rather than only text replies, calibrate LLM judges with clear criteria and human checks, maintain both capability and regression evals, and measure quality, cost, and latency when making model decisions.[^b2c1af890443f51b]

## 摘要 / Summary

- 他常用 Claude Code 的 /claude-api build-eval 和 /claude-api hillclimb：先生成一套评估，再一次只改一处改进 Agent，并保留部分测试用例发现过拟合。[^b2c1af890443f51b]
- He often uses the Claude Code skills /claude-api build-eval and /claude-api hillclimb: first generate an eval set, then improve the agent one change at a time while holding out test cases to detect overfitting.[^b2c1af890443f51b]
- 讲座建议从生产环境抽取约 20 个真实失败接入循环，用最新模型跑一遍，起步规模通常在 20 到 100 个任务。[^b2c1af890443f51b]
- The talk suggests pulling about 20 real production failures into the loop, running them with the latest model, and typically starting with 20 to 100 tasks.[^b2c1af890443f51b]
- 评估不能只看文字回复：Agent 可能声称已退款却没有调用退款接口，因此要检查数据库或文件等最终结果并按结果打分。[^b2c1af890443f51b]
- Evals should not rely only on text replies: an agent may claim it processed a refund without calling the refund API, so evaluators should check the database or files and score the final outcome.[^b2c1af890443f51b]
- 能做确定性代码检查的地方就尽量用代码；开放式任务才用模型评判，并把标准写成可判定的是非条目，对照人工标注检查评判者是否可靠。[^b2c1af890443f51b]
- Use deterministic code checks wherever possible; use model judges only for open-ended tasks, write criteria as decidable yes/no items, and compare the judge against human annotations to check reliability.[^b2c1af890443f51b]
- 同时保留能力评估和回归评估：能力评估放多数情况下会失败的难题，回归评估放几乎总能通过、用来守住底线的题目，稳定掌握后把能力题迁入回归集。[^b2c1af890443f51b]
- Maintain both capability evals and regression evals: capability evals contain hard tasks that often fail and show progress, while regression evals contain tasks that should almost always pass; once a capability task is reliably solved, move it into the regression set.[^b2c1af890443f51b]
- 换模型时，同一套提示、工具和打分器只改指向新模型，再依次跑回归集和能力集，同时观察质量、延迟与成本；成本接近时便宜约 20% 可能值得切换。[^b2c1af890443f51b]
- When switching models, keep the same prompts, tools, and scorers but point them at the new model, run regression and capability evals in sequence, and track quality, latency, and cost; if quality is close, a roughly 20% cost reduction may make switching worthwhile.[^b2c1af890443f51b]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2127950527266959466)。 / Original: [link](https://x.com/shao__meng/status/2127950527266959466).
- Topic: [AI 评测入口与干活记录 / AI-eval gateways and work-record streams](../../topics/ai-eval-work-record-gateway.md)
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)

[^b2c1af890443f51b]: Anthropic engineer Anmol Tukrel on Evals for AI Agents: five best practices
