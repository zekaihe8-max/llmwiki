---
type: Source
title: "Freehand 仓库：极简智能体 Harness"
title_en: "Freehand Repository: Minimal Agent Harness"
description: "该仓库介绍 Freehand，一个把策略、工具与上下文决策交给前沿模型的极简 Agent Harness。"
description_en: "This repository introduces Freehand, a minimal agent harness that delegates strategy, tools, and context decisions to frontier models."
resource: https://github.com/microsoft/FreeHand
tags: [agents, harness, agentopt, benchmarks, open-source]
sources:
  - id: freehand-agent-harness
    resource: https://github.com/microsoft/FreeHand
    title: "Freehand Repository: Minimal Agent Harness"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:08:15+08:00
---

# Freehand 仓库：极简智能体 Harness

*Freehand Repository: Minimal Agent Harness*

帖文称，Freehand 是 AgentOpt 系列的一部分，向前沿模型提供约 200 词的运行时说明、一个 bash 工具和上下文控制权，强调把任务策略、执行工具与记忆决策留给模型；在多个基准与模型组合中，它报告了更高得分、更低成本与更短平均耗时。[^freehand-agent-harness]

The post describes Freehand as an AgentOpt-series harness that gives frontier models a short runtime description, one bash tool, and control over their own context, claiming higher scores, lower cost, and faster average runs across several benchmarks.[^freehand-agent-harness]

## 摘要 / Summary

- Freehand 的模型侧极简：约 200 词运行时说明、一个 bash 工具，以及由模型自行管理上下文。[^freehand-agent-harness]
- Freehand keeps the model-facing surface minimal: a roughly 200-word runtime description, one bash tool, and model-managed context.[^freehand-agent-harness]
- 帖文称，在 Terminal-Bench 4、Terminal-Bench Science、Agents' Last Exam、OSWorld 2.1 和 AutomationBench 上，Freehand 对比 Codex、Claude Code、Gemini CLI 等报告了最高分和最低成本。[^freehand-agent-harness]
- The post claims Freehand achieved the highest score and lowest cost against Codex, Claude Code, Gemini CLI, and others across Terminal-Bench 4, Terminal-Bench Science, Agents' Last Exam, OSWorld 2.1, and AutomationBench.[^freehand-agent-harness]
- 文章称该工具默认没有沙箱，命令以用户权限运行，因此建议在容器或虚拟机中运行不受信任的代码。[^freehand-agent-harness]
- The article says Freehand has no sandbox by default and runs commands with user permissions, so untrusted code should be used in a container or VM.[^freehand-agent-harness]
- Freehand 支持 OpenAI、Anthropic、GitHub Copilot、Amazon Bedrock、Azure、Vertex AI 以及 OpenAI 兼容接口和网关。[^freehand-agent-harness]
- Freehand supports OpenAI, Anthropic, GitHub Copilot, Amazon Bedrock, Azure, Vertex AI, OpenAI-compatible APIs, and gateways.[^freehand-agent-harness]
- 桌面端、终端和 Web 界面共享会话与设置，提供流式输出、中断、恢复、撤销和成本/上下文显示。[^freehand-agent-harness]
- Its desktop, terminal, and web interfaces share sessions and settings, with streaming output, interruption, resume, undo, and cost/context displays.[^freehand-agent-harness]

## 相关 / Related

- 原文：[链接](https://github.com/microsoft/FreeHand)。 / Original: [link](https://github.com/microsoft/FreeHand).
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)

[^freehand-agent-harness]: Freehand Repository: Minimal Agent Harness
