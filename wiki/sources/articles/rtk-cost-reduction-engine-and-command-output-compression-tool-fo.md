---
type: Source
title: "RTK：AI 编程 Agent 的成本降低引擎与命令输出压缩工具"
title_en: "RTK: Cost Reduction Engine and Command Output Compression Tool for AI Coding Agents"
description: "RTK 通过压缩 AI 编程 Agent 的命令输出并提供可扩展流水线，降低 Token 消耗与 API 成本。"
description_en: "RTK reduces token consumption and API costs for AI coding agents by compressing command output and offering extensible pipelines."
resource: https://github.com/rtk-ai/rtk
tags: [rtk, ai-coding-agent, token-saving, compression, pipeline]
sources:
  - id: rtk-ai-agent-cost-reduction
    resource: https://github.com/rtk-ai/rtk
    title: "RTK: Cost Reduction Engine and Command Output Compression Tool for AI Coding Agents"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T20:08:40+08:00
---

# RTK：AI 编程 Agent 的成本降低引擎与命令输出压缩工具

*RTK: Cost Reduction Engine and Command Output Compression Tool for AI Coding Agents*

「帖文称」RTK 是面向 AI 编程 Agent 的成本降低引擎，安装后即可在无需配置的情况下压缩 Agent 读取的命令输出，号称最高削减 90% 的命令输出量，且每条命令处理耗时低于 25 毫秒。除了内置的 Bash 压缩器，RTK 还支持通过单一文件安装社区共享或自行编写的流水线，并可选用 rtk-proxy 对提供商 API 流量进行相同处理。该工具支持 18 种 AI 编程工具，通过钩子、插件或规则文件集成，本地 CLI 保持免费开源，而面向团队与企业的 RTK Pro 则提供网关、成本控制、敏感数据脱敏、策略与审计等控制层功能。[^rtk-ai-agent-cost-reduction]

The post describes RTK as a cost reduction engine for AI coding agents that installs and forgets, compressing command output agents read with no configuration, claiming up to 90% less command output and under 25 ms per command. Beyond the built-in bash compressor, RTK supports pipelines installed via a single file, including community-shared or user-written ones, and an optional rtk-proxy daemon for provider API traffic. It supports 18 AI coding tools through hooks, plugins, or rules files; the local CLI remains free and open source, while RTK Pro offers teams and enterprises a control layer with gateways, cost control, data masking, policies, and audit logs.[^rtk-ai-agent-cost-reduction]

## 摘要 / Summary

- RTK 号称可将 AI Agent 读取的命令输出压缩多达 90%，支持 100 多条命令，每条命令耗时低于 25 毫秒，无需配置。[^rtk-ai-agent-cost-reduction]
- RTK claims to compress command output read by AI agents by up to 90%, supporting over 100 commands with under 25 ms per command and no configuration.[^rtk-ai-agent-cost-reduction]
- RTK 支持 18 种 AI 编程工具，包括 Claude Code、GitHub Copilot、Cursor、Gemini CLI、Codex 等，通过钩子、插件或规则文件集成。[^rtk-ai-agent-cost-reduction]
- RTK supports 18 AI coding tools including Claude Code, GitHub Copilot, Cursor, Gemini CLI, and Codex, integrated via hooks, plugins, or rules files.[^rtk-ai-agent-cost-reduction]
- 用户可通过 `rtk pipeline add github:user/repo` 安装社区共享的流水线，或编写并分享自己的流水线文件。[^rtk-ai-agent-cost-reduction]
- Users can install community-shared pipelines via `rtk pipeline add github:user/repo`, or write and share their own pipeline files.[^rtk-ai-agent-cost-reduction]
- RTK 提供可选的 rtk-proxy 守护进程，用于对提供商 API 流量运行相同流水线，按需将调用路由至更便宜模型，并采用 BUSL-1.1 独立许可。[^rtk-ai-agent-cost-reduction]
- RTK provides an optional rtk-proxy daemon to run the same pipeline on provider API traffic, route calls to cheaper models on demand, and is separately licensed under BUSL-1.1.[^rtk-ai-agent-cost-reduction]
- RTK 承诺不过滤阻塞命令、输出不会比原始命令更多、被截断的输出会标注完整版本位置，并提供 `rtk bypass` 运行未过滤命令。[^rtk-ai-agent-cost-reduction]
- RTK promises not to block commands, never print more than the original command, mark where truncated output's full version is located, and provide `rtk bypass` to run unfiltered commands.[^rtk-ai-agent-cost-reduction]
- RTK Pro 面向团队与企业提供一层控制面，涵盖 AI 调用网关、按团队与人员成本控制、敏感数据脱敏、策略与审计日志，本地 CLI 保持免费开源。[^rtk-ai-agent-cost-reduction]
- RTK Pro offers teams and enterprises a control layer covering AI call gateways, cost control by team and person, sensitive data masking, policies, and audit logs, while the local CLI remains free and open source.[^rtk-ai-agent-cost-reduction]

## 相关 / Related

- 原文：[链接](https://github.com/rtk-ai/rtk)。 / Original: [link](https://github.com/rtk-ai/rtk).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [长对话默认压缩低于模型窗口 / Long-conversation default compression below model window](../../topics/long-conversation-default-compression.md)

[^rtk-ai-agent-cost-reduction]: RTK: Cost Reduction Engine and Command Output Compression Tool for AI Coding Agents
