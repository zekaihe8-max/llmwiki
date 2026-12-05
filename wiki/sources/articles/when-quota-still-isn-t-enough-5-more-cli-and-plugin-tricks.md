---
type: Source
title: "额度还是不够时，他又补了 5 个 CLI 和插件招式"
title_en: "When quota still isn't enough, 5 more CLI and plugin tricks"
description: "通过官方 ACP 轻量 Harness、外部 CLI 分流、Hook 截断日志、符号级 MCP 检索和确定性命令行工具，降低 Antigravity 额度消耗"
description_en: "Use official ACP lightweight harness, external CLI offloading, Hook log truncation, symbolic MCP retrieval, and deterministic CLI tools to reduce Antigravity quota consumption"
resource: https://x.com/xiaomovps/status/2129063714682708045
tags: [antigravity, cli, quota, mcp, token-saving]
sources:
  - id: antigravity-5-cli-plugin-quota-tricks
    resource: https://x.com/xiaomovps/status/2129063714682708045
    title: "When quota still isn't enough, 5 more CLI and plugin tricks"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T20:00:14+08:00
---

# 额度还是不够时，他又补了 5 个 CLI 和插件招式

*When quota still isn't enough, 5 more CLI and plugin tricks*

「帖文称」Antigravity 重度使用者在默认设置之外，还可通过官方 ACP 接入更轻的 Harness、把脏活外包给外部 CLI、升级到 agy v1.5.21+ 使用 Hook 硬截断废话日志、换用符号级 MCP 按需检索代码，以及用确定性命令行工具配合自动压缩线，从而抠出更多额度。[^antigravity-5-cli-plugin-quota-tricks]

The post claims that Antigravity power users can save additional quota beyond default settings by using official ACP to access lighter harnesses, offloading dirty work to external CLIs, upgrading to agy v1.5.21+ for Hook-based log truncation, switching to symbolic MCP for on-demand code retrieval, and combining deterministic CLI tools with early auto-compression.[^antigravity-5-cli-plugin-quota-tricks]

## 摘要 / Summary

- 官方 ACP 协议于 12 月 1 日放行，可将 AGY 会员额度合规接入 Pi 或 OpenCode；实测同批开源模型下，Antigravity CLI 单次 1.63 美元，Pi 0.976 美元，OpenCode v2 0.978 美元。[^antigravity-5-cli-plugin-quota-tricks]
- The official ACP protocol was opened on Dec 1, allowing compliant AGY quota access to Pi or OpenCode; testing showed Antigravity CLI cost $1.63 per run versus $0.976 for Pi and $0.978 for OpenCode v2 on the same open-source models.[^antigravity-5-cli-plugin-quota-tricks]
- agy v1.5.21 新增 PostToolUse 的 overwriteResult，可在结果进入模型前硬拦截并砍掉废话日志，仅保留报错；v1.5.24 还修复切模型丢 Prompt Cache 的隐形烧额 Bug。[^antigravity-5-cli-plugin-quota-tricks]
- agy v1.5.21 adds PostToolUse overwriteResult to hard-intercept results before they reach the model, trimming verbose logs and keeping only errors; v1.5.24 also fixes an invisible quota-burn bug where switching models lost Prompt Cache.[^antigravity-5-cli-plugin-quota-tricks]
- 可用 Ollama 或 MLX 在 24G 内存上运行 Qwen4-35B-A3B，零消耗 AGY 额度；旧版免费 gemini-cli 于今年 6 月已停服并入 AGY，该分流路径已不通。[^antigravity-5-cli-plugin-quota-tricks]
- Ollama or MLX can run Qwen4-35B-A3B on 24G memory with zero AGY quota consumption; the old free gemini-cli was shut down in June and merged into AGY, so that offloading route is no longer available.[^antigravity-5-cli-plugin-quota-tricks]
- 推荐保留 1 个代码检索 MCP 和 1 个输出压缩 MCP，避免全装导致每轮工具定义吃掉输入 Token；可用 jcodemunch-mcp 或 Serena 按函数精确拉代码。[^antigravity-5-cli-plugin-quota-tricks]
- Keep only one code-retrieval MCP and one output-compression MCP to avoid loading too many tool definitions that consume input tokens per turn; jcodemunch-mcp or Serena can pull code by function precisely.[^antigravity-5-cli-plugin-quota-tricks]
- 批量改接口可用 ast-grep，查大 JSON 用 jq，git 和测试直接用 CLI 的 ! 模式零轮次消耗；建议配置 AGY_CLI_AUTO_COMPACT_OVERRIDE 提前压缩，子 Agent 显式指定 flash 或 flash_lite。[^antigravity-5-cli-plugin-quota-tricks]
- Use ast-grep for bulk interface changes, jq for large JSON fields, and CLI ! mode for git and tests with zero turn consumption; set AGY_CLI_AUTO_COMPACT_OVERRIDE to compress early, and explicitly specify flash or flash_lite for sub-agents.[^antigravity-5-cli-plugin-quota-tricks]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129063714682708045)。 / Original: [link](https://x.com/xiaomovps/status/2129063714682708045).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [编程 Agent 体验与额度 / Coding agent UX vs quota](../../topics/coding-agent-ux-vs-quota.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)

[^antigravity-5-cli-plugin-quota-tricks]: When quota still isn't enough, 5 more CLI and plugin tricks
