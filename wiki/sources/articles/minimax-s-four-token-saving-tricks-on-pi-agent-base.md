---
type: Source
title: "MiniMax 在 Pi Agent 底座上省 Token 的四招"
title_en: "MiniMax's Four Token-Saving Tricks on Pi Agent Base"
description: "MiniMax 官方基于开源 Pi Agent 底座，通过前缀冻结、按需检索工具、PTC 沙盒批处理与 Bunny 多线总控四项工程，将同一款 M4 模型的 Token 账单降低近三倍。"
description_en: "MiniMax built on the open-source Pi Agent base and used four engineering tricks—prefix freezing, on-demand tool retrieval, PTC sandbox batch processing, and Bunny multi-thread control—to cut the same M4 model's token bill by nearly threefold."
resource: https://x.com/xiaomovps/status/2130613426099495306
tags: [agents, token-efficiency, pi-agent, minimax]
sources:
  - id: minimax-pi-agent-token-saving
    resource: https://x.com/xiaomovps/status/2130613426099495306
    title: "MiniMax's Four Token-Saving Tricks on Pi Agent Base"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-10T09:44:45+08:00
---

# MiniMax 在 Pi Agent 底座上省 Token 的四招

*MiniMax's Four Token-Saving Tricks on Pi Agent Base*

帖文称，MiniMax 官方在开源 Pi Agent（pi-mono）与 Anthropic sandbox-runtime 之上构建 MiniMax Code 终端界面与对话主循环，并叠加四项硬工程，使同一款 M4 跑出近 3 倍 Token 账单差；同一套优化迁移到 DeepSeek-V4.1-Flash 后，Token 效率仍提升 1.85 倍，浏览器任务达 2.37 倍。[^minimax-pi-agent-token-saving]

The post claims that MiniMax officially built the MiniMax Code terminal UI and conversation main loop on open-source Pi Agent (pi-mono) and Anthropic's sandbox-runtime, stacking four hard engineering tricks to make the same M4 model produce nearly 3x token bill difference; the same optimizations ported to DeepSeek-V4.1-Flash still improved token efficiency by 1.85x and browser tasks by 2.37x.[^minimax-pi-agent-token-saving]

## 摘要 / Summary

- 报告正文注明，MiniMax Code 的终端界面和对话主循环建在开源 Pi Agent（pi-mono）和 Anthropic sandbox-runtime 之上，第一方代码按 MIT 开源。[^minimax-pi-agent-token-saving]
- The report states that MiniMax Code's terminal UI and conversation main loop are built on open-source Pi Agent (pi-mono) and Anthropic's sandbox-runtime, with first-party code open-sourced under MIT.[^minimax-pi-agent-token-saving]
- 前缀冻结把系统提示词、工具列表和 Skill 目录按字节锁死，工具变动后前缀一致率从 0% 提升到 100%，非缓存输入直接下降 95.9%。[^minimax-pi-agent-token-saving]
- Prefix freezing locks the system prompt, tool list, and Skill directory by bytes; after tool changes, prefix consistency rose from 0% to 100%, and non-cached input dropped 95.9%.[^minimax-pi-agent-token-saving]
- 连接 162 个 MCP 时，工具定义每轮约 4.6 万 Token，超过 64 个工具或 2.75 万 Token 自动切延后检索，总输入降 46.4%，通过率从 88.5% 涨到 93.0%。[^minimax-pi-agent-token-saving]
- When connecting 162 MCP tools, tool definitions cost about 46k tokens per round; exceeding 64 tools or 27.5k tokens triggers delayed retrieval, cutting total input by 46.4% and raising pass rate from 88.5% to 93.0%.[^minimax-pi-agent-token-saving]
- PTC 沙盒批处理与感知压缩让模型在无文件、无网络权限的沙盒里运行异步 JS，大段中间输出不灌回上下文，该层又砍掉 40% 到 51% 的 Token。[^minimax-pi-agent-token-saving]
- PTC sandbox batch processing and perception compression let the model run async JS in a sandbox without file or network permissions, with large intermediate outputs not fed back to context, cutting another 40% to 51% of tokens at this layer.[^minimax-pi-agent-token-saving]
- Bunny 总控把活拆给隔离任务线，原始日志不污染主对话，跑顺的流程可压成 Skills、Plugins 或 Mini Apps 反复复用。[^minimax-pi-agent-token-saving]
- Bunny controller splits work into isolated task lines, raw logs do not pollute the main conversation, and smooth processes can be compressed into Skills, Plugins, or Mini Apps for repeated reuse.[^minimax-pi-agent-token-saving]
- 同一套优化搬到 DeepSeek-V4.1-Flash 上复测，Token 效率拉出 1.85 倍，浏览器任务到 2.37 倍；230 题为 MiniMax 自家 M4 单轮快照，省 57% 是对照最烧 Token 的 Claude Code。[^minimax-pi-agent-token-saving]
- The same optimizations re-tested on DeepSeek-V4.1-Flash yielded 1.85x token efficiency and 2.37x on browser tasks; the 230 questions are MiniMax's own M4 single-round snapshot, and 57% savings are compared to the most token-burning Claude Code.[^minimax-pi-agent-token-saving]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2130613426099495306)。 / Original: [link](https://x.com/xiaomovps/status/2130613426099495306).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [把子 Agent 折进主循环 / Fold sub-agents into the main loop](../../topics/fold-subagents-into-main-loop.md)

[^minimax-pi-agent-token-saving]: MiniMax's Four Token-Saving Tricks on Pi Agent Base
