---
type: Source
title: "huashu-chrome 仓库：给 Agent 的 Chrome 浏览器操作层"
title_en: "huashu-chrome repo: A browser operation layer for agents"
description: "huashu-chrome 通过 MCP server 与 Chrome 扩展，让 AI agent 在用户已登录的浏览器中执行网页操作，并以效果校验和经验回流降低试错。"
description_en: "huashu-chrome uses an MCP server and a Chrome extension to let AI agents operate a user's logged-in browser, reducing trial and error through effect verification and learned experience."
resource: https://github.com/alchaincyf/huashu-chrome
tags: [browser-agent, mcp, chrome-extension, ai-agents, automation]
sources:
  - id: 3e0aa25de5da501c
    resource: https://github.com/alchaincyf/huashu-chrome
    title: "huashu-chrome repo: A browser operation layer for agents"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:04:54+08:00
---

# huashu-chrome 仓库：给 Agent 的 Chrome 浏览器操作层

*huashu-chrome repo: A browser operation layer for agents*

帖文称，huashu-chrome 是一个让 AI agent 操控用户自己 Chrome 的工具：它用本地 MCP server 加 Chrome 扩展暴露 22 个浏览器工具，让 Claude Code、Codex CLI、Cursor 等 agent 带着现有登录态执行网页任务，并通过操作后校验、批处理与经验回流减少静默失败和试错。[^3e0aa25de5da501c]

The article presents huashu-chrome as a browser-control layer for AI agents, combining a local MCP server with a Chrome extension to expose 22 browser tools that operate the user's logged-in Chrome session and report whether the page actually changed.[^3e0aa25de5da501c]

## 摘要 / Summary

- huashu-chrome 由 npm 包分发，包含 MCP server、CLI、本地桥和 Chrome 扩展，声称兼容 20 多家支持 MCP 的 agent。[^3e0aa25de5da501c]
- huashu-chrome is distributed as an npm package and includes an MCP server, CLI, local bridge, and Chrome extension, with support claimed for more than 20 MCP-compatible agents.[^3e0aa25de5da501c]
- 写操作后工具不只看“已点击”，而是返回目标状态、页面提示或静默失败警告，判断页面是否真的发生变化。[^3e0aa25de5da501c]
- After write operations, tools do not merely report that a click occurred; they return target state, page prompts, or silent-failure warnings to determine whether the page actually changed.[^3e0aa25de5da501c]
- act 工具可一次执行多步流程并逐步验证效果，但提交、支付、删除、发布等动作不会由批处理代做。[^3e0aa25de5da501c]
- The act tool can run multi-step flows in one call and verify effects step by step, but submissions, payments, deletions, and publications are not performed automatically by batch execution.[^3e0aa25de5da501c]
- learnings 分出厂经验和本机经验：前者随 npm 分发，后者保存在 ~/.huashu-chrome/learnings/，不会被升级覆盖。[^3e0aa25de5da501c]
- learnings are divided into factory-shipped experience and local experience: the former ships with npm, while the latter is stored under ~/.huashu-chrome/learnings/ and is not overwritten by upgrades.[^3e0aa25de5da501c]
- 文章给出安装方式：运行 npx huashu-chrome install 检测并配置已安装 agent，扩展部分需要用户手动加载。[^3e0aa25de5da501c]
- The article describes installation by running npx huashu-chrome install to detect and configure installed agents, while the extension portion requires manual loading by the user.[^3e0aa25de5da501c]
- 抖音、小红书、B 站、12306、京东、飞书等站点均有实测经验条目，并说明某些操作无法完成。[^3e0aa25de5da501c]
- The article includes tested experience entries for sites such as Douyin, Xiaohongshu, Bilibili, 12306, JD, and Feishu, and also explains some operations that cannot be completed.[^3e0aa25de5da501c]

## 相关 / Related

- 原文：[链接](https://github.com/alchaincyf/huashu-chrome)。 / Original: [link](https://github.com/alchaincyf/huashu-chrome).
- Topic: [Computer Use / Computer Use](../../topics/computer-use.md)
- Topic: [宽松网页管控下的 Agent Harness 插件 / Agent harness plugins under loose web controls](../../topics/loose-web-agent-harness-plugins.md)
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)

[^3e0aa25de5da501c]: huashu-chrome repo: A browser operation layer for agents
