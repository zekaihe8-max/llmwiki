---
type: Source
title: "用 GitHub MCP 同步 Gemini 与 Antigravity"
title_en: "Syncing Gemini and Antigravity via GitHub MCP"
description: "帖文称通过 GitHub 官方 MCP Server 绑定 Gemini 与 AGY，实现同一仓库实时读写同步，并提示长期未用需主动重连。"
description_en: "The post claims Gemini and AGY can be synced via the official GitHub MCP Server using one repository, with a reminder to reconnect after long inactivity."
resource: https://x.com/xiaomovps/status/2128118234775769425
tags: [agents, sync, github-mcp, gemini, antigravity]
sources:
  - id: gemini-antigravity-github-mcp-sync
    resource: https://x.com/xiaomovps/status/2128118234775769425
    title: "Syncing Gemini and Antigravity via GitHub MCP"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T08:31:32+08:00
---

# 用 GitHub MCP 同步 Gemini 与 Antigravity

*Syncing Gemini and Antigravity via GitHub MCP*

小墨同学帖文称，发现一个更简单的 Gemini 与 Antigravity 同步方案：通过 GitHub 官方 MCP Server 绑定两边，并用同一 GitHub 仓库进行实时读写同步。帖文同时提到 Gemini 自带 GitHub 绑定授权有 bug，以及长期不用时需主动重连 MCP。[^gemini-antigravity-github-mcp-sync]

The post says a simpler way to sync Gemini and Antigravity is to connect both through the official GitHub MCP Server and use the same GitHub repository for real-time read-write syncing. It also mentions a bug in Gemini's built-in GitHub integration and the need to reconnect the MCP after long inactivity.[^gemini-antigravity-github-mcp-sync]

## 摘要 / Summary

- 帖文称可在 Gemini 设置的 MCP/连接器中添加自定义 MCP Server，并填入 GitHub 官方远程 MCP 地址。[^gemini-antigravity-github-mcp-sync]
- The post says you can add a custom MCP Server in Gemini's MCP/connectors settings and enter the official GitHub remote MCP address.[^gemini-antigravity-github-mcp-sync]
- 帖文称完成 GitHub OAuth 授权后，在 AGY 关联同一个 GitHub 仓库，两边即可实时读写同步。[^gemini-antigravity-github-mcp-sync]
- The post says after completing GitHub OAuth authorization, linking AGY to the same GitHub repository enables real-time read-write syncing between both sides.[^gemini-antigravity-github-mcp-sync]
- 帖文称 Gemini 自带 GitHub 存在绑定后无法授权使用的 bug，因此改用 GitHub 官方 MCP。[^gemini-antigravity-github-mcp-sync]
- The post says Gemini's built-in GitHub has a bug that prevents authorized use after binding, so it suggests using the official GitHub MCP instead.[^gemini-antigravity-github-mcp-sync]
- 帖文提示，如果长时间不使用该 MCP，需要主动调取它，让它重新在上下文连接。[^gemini-antigravity-github-mcp-sync]
- The post notes that if the MCP is unused for a long time, you need to actively invoke it so it reconnects in context.[^gemini-antigravity-github-mcp-sync]
- 帖文还回顾了此前用 Google Drive 同步 Gemini App 与 Antigravity，并利用两边独立额度的方案。[^gemini-antigravity-github-mcp-sync]
- The post also recalls an earlier approach using Google Drive to sync Gemini App and Antigravity and take advantage of their separate quotas.[^gemini-antigravity-github-mcp-sync]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2128118234775769425)。 / Original: [link](https://x.com/xiaomovps/status/2128118234775769425).
- Topic: [跨 Agent 统一资源库 / Unified cross-agent resource library](../../topics/unified-agent-resource-library.md)
- Topic: [个人 Agent 云环境的备份、隔离与定时检查 / Personal-agent cloud env: backup, isolation, and schedule checks](../../topics/personal-agent-cloud-env-pitfalls.md)
- Topic: [编程 Agent 体验与额度 / Coding agent UX vs quota](../../topics/coding-agent-ux-vs-quota.md)

[^gemini-antigravity-github-mcp-sync]: Syncing Gemini and Antigravity via GitHub MCP
