---
type: Source
title: "Antigravity Orchestrator 与 Swarm（蜂巢模式）使用对比"
title_en: "Antigravity Orchestrator vs Swarm (Hive Mode) Usage Comparison"
description: "帖文称 Antigravity 的 Orchestrator 支持串行多模型编排以节省额度，Swarm 则拉起并行子 Agent 适合大活，但 Token 消耗极高。"
description_en: "The post says Antigravity's Orchestrator supports serial multi-model orchestration to save quota, while Swarm launches parallel sub-agents for big tasks but consumes extremely high Tokens."
resource: https://x.com/xiaomovps/status/2129738913648677324
tags: [antigravity, orchestrator, swarm, multi-agent, ai-coding]
sources:
  - id: antigravity-orchestrator-swarm
    resource: https://x.com/xiaomovps/status/2129738913648677324
    title: "Antigravity Orchestrator vs Swarm (Hive Mode) Usage Comparison"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T19:56:28+08:00
---

# Antigravity Orchestrator 与 Swarm（蜂巢模式）使用对比

*Antigravity Orchestrator vs Swarm (Hive Mode) Usage Comparison*

「帖文称」小墨同学在 X 上发布关于 Antigravity 的 Orchestrator 与 Swarm（蜂巢模式）使用心得，指出前者是他日常主力，可在同一对话中串行组合不同模型与思考强度；后者通过 /swarm 启动多个上下文隔离的子 Agent 并发工作，适合极端挑战或快速原型，但 Token 消耗很大。[^antigravity-orchestrator-swarm]

"The post says" Xiaomov shares on X his experience with Antigravity's Orchestrator and Swarm (Hive Mode), noting the former is his daily primary mode that serially combines different models and thinking intensities within one conversation; the latter is launched via /swarm to start multiple context-isolated sub-agents working concurrently, suitable for extreme challenges or rapid prototyping, but with very high Token consumption.[^antigravity-orchestrator-swarm]

## 摘要 / Summary

- Orchestrator 模式支持在同一对话中串行组合不同 AI 模型，例如用 Neon 或 Carbon 规划与验收，Hydrogen 执行搜文件、改代码、跑命令，以控制额度消耗。[^antigravity-orchestrator-swarm]
- Orchestrator mode serially combines different AI models within one conversation, such as Neon or Carbon for planning and verification and Hydrogen for file search, code edits, and command execution, to control quota consumption.[^antigravity-orchestrator-swarm]
- 用户可在模型选择器中自由切换模型与思考强度，日常主力模式适合普通人，无需全程使用最高消耗模型。[^antigravity-orchestrator-swarm]
- Users can freely switch models and thinking intensity in the model selector; this daily primary mode suits ordinary users and does not require using the most expensive model throughout.[^antigravity-orchestrator-swarm]
- Swarm（蜂巢模式）通过对话框发送 /swarm 启动，拉起多个上下文隔离的独立子 Agent 并发工作，并可在共享留言板沟通、配独立验收员交叉查错。[^antigravity-orchestrator-swarm]
- Swarm (Hive Mode) is launched by sending /swarm in the chat box, starting multiple context-isolated independent sub-agents to work concurrently, with communication on a shared message board and independent verifiers for cross-checking.[^antigravity-orchestrator-swarm]
- Swarm 可同时跑多个版本并适合极端挑战或快速实现新点子，但 Token 消耗非常大，闲置成员进入 Waiting 休眠后不再耗 Token。[^antigravity-orchestrator-swarm]
- Swarm can run multiple versions simultaneously and suits extreme challenges or rapid prototyping, but consumes a large number of Tokens; idle members in Waiting sleep no longer consume Tokens.[^antigravity-orchestrator-swarm]
- 作者仅在额度充足或即将重置时开启 Swarm，并无绝对最佳模式，需根据实际情况选择。[^antigravity-orchestrator-swarm]
- The author only enables Swarm when quota is abundant or about to reset; there is no absolute best mode, and selection should depend on actual circumstances.[^antigravity-orchestrator-swarm]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129738913648677324)。 / Original: [link](https://x.com/xiaomovps/status/2129738913648677324).
- Topic: [网防 Agent Swarm 品类 / Agent swarms for cyber defense](../../topics/agent-swarms-cyber-defense.md)
- Topic: [把子 Agent 折进主循环 / Fold sub-agents into the main loop](../../topics/fold-subagents-into-main-loop.md)
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)

[^antigravity-orchestrator-swarm]: Antigravity Orchestrator vs Swarm (Hive Mode) Usage Comparison
