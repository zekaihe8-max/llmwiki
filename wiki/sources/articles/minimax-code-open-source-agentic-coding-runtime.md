---
type: Source
title: "MiniMax Code 开源代理编程 harness"
title_en: "MiniMax Code Open-Source Agentic Coding Harness"
description: "MiniMax Code 是 MiniMax 开源的代理编程 harness 和本地运行时，提供终端 TUI、无头 CLI、TypeScript 与 Python SDK 以及 ACP 服务器，并附带 Bunny 多工作线协调器。"
description_en: "MiniMax Code is MiniMax's open-source agentic coding harness and local runtime, providing a terminal TUI, headless CLI, TypeScript and Python SDKs, and an ACP server, with the Bunny multi-workline coordinator."
resource: https://github.com/MiniMax-AI/minimax-code
tags: [minimax, coding-agent, agentic-harness, open-source, sdk, mcp]
sources:
  - id: minimax-code
    resource: https://github.com/MiniMax-AI/minimax-code
    title: "MiniMax Code Open-Source Agentic Coding Harness"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-10T10:01:07+08:00
---

# MiniMax Code 开源代理编程 harness

*MiniMax Code Open-Source Agentic Coding Harness*

「MiniMax Code」是 MiniMax 开源的代理编程 harness 和本地运行时，包含终端 TUI、无头 CLI、TypeScript 与 Python SDK 以及 ACP 服务器，并附带 Bunny 多工作线协调器（预览版）。[^minimax-code]

"MiniMax Code" is MiniMax's open-source agentic coding harness and local runtime, including a terminal TUI, headless CLI, TypeScript and Python SDKs, and an ACP server, with the Bunny multi-workline coordinator in preview.[^minimax-code]

## 摘要 / Summary

- 版本 v0.8.5，支持 MiniMax 账号/Token Plan 或自带 OpenAI、Anthropic、Google Gemini 密钥，覆盖 anthropic-messages、OpenAI Completions/Responses 和原生 Gemini 四种协议。[^minimax-code]
- Version v0.8.5 supports MiniMax account/Token Plan or BYOK with OpenAI, Anthropic, and Google Gemini keys across anthropic-messages, OpenAI Completions/Responses, and native Gemini protocols.[^minimax-code]
- 默认开启 QuickJS WebAssembly 工具编排（run_code），可批量并行执行读取、grep、glob 和 web_fetch，并支持会话本地存储与可复用脚本。[^minimax-code]
- QuickJS WebAssembly tool orchestration (run_code) is on by default, batching parallel read, grep, glob, and web_fetch calls, with optional session-local store/load and reusable scripts.[^minimax-code]
- 提供交互式终端 TUI（mcode）、无头 CLI（mcode exec / exec review）及 ACP 编辑器服务器，适用于 Zed、JetBrains、Neovim 等客户端。[^minimax-code]
- Provides interactive terminal TUI (mcode), headless CLI (mcode exec / exec review), and ACP editor server for clients such as Zed, JetBrains, and Neovim.[^minimax-code]
- Bunny 协调器（预览）基于 SQLite 工作状态账本，支持 Spaces 工作线、委派 Assignment 和 /library 交付物浏览器。[^minimax-code]
- Bunny coordinator (preview) is built on a SQLite working-state ledger, supporting Spaces worklines, delegated Assignments, and a /library deliverable browser.[^minimax-code]
- 支持图像、PDF、音频、视频多模态输入，并具备远程 MCP OAuth、工具搜索、插件 V1、Hooks 与受控的 headless Chrome 自动化。[^minimax-code]
- Supports multimodal inputs including images, PDFs, audio, and video, plus remote MCP OAuth, tool search, Plugin V1, Hooks, and controlled headless Chrome automation.[^minimax-code]

## 相关 / Related

- 原文：[链接](https://github.com/MiniMax-AI/minimax-code)。 / Original: [link](https://github.com/MiniMax-AI/minimax-code).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)

[^minimax-code]: MiniMax Code Open-Source Agentic Coding Harness
