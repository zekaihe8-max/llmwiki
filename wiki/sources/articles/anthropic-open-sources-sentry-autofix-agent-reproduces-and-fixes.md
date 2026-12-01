---
type: Source
title: "Anthropic 开源 sentry-autofix：Agent 复现修复 Sentry 新问题，宿主统一开 PR 并即时收回推送权限"
title_en: "Anthropic Open-Sources sentry-autofix: Agent Reproduces and Fixes New Sentry Issues While the Host Opens the PR and Revokes Push Access"
description: "帖文称 Anthropic 在 claude-quickstarts 开源 sentry-autofix，由 Agent 复现并最小修复 Sentry 新问题，宿主统一开 PR、写入 Fixes 行并在打开后立即收回推送权限。"
description_en: "Per the post, Anthropic open-sources sentry-autofix in claude-quickstarts, where an agent reproduces and minimally fixes new Sentry issues while the host opens the PR, writes the Fixes line, and immediately revokes push access."
resource: https://x.com/shao__meng/status/2127252019870367805
tags: [agents, coding-agents, sentry, software-factory, pull-request, prompt-injection]
sources:
  - id: anthropic-sentry-autofix
    resource: https://x.com/shao__meng/status/2127252019870367805
    title: "Anthropic Open-Sources sentry-autofix: Agent Reproduces and Fixes New Sentry Issues While the Host Opens the PR and Revokes Push Access"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-01T08:36:45+08:00
---

# Anthropic 开源 sentry-autofix：Agent 复现修复 Sentry 新问题，宿主统一开 PR 并即时收回推送权限

*Anthropic Open-Sources sentry-autofix: Agent Reproduces and Fixes New Sentry Issues While the Host Opens the PR and Revokes Push Access*

帖文称 Anthropic 在开源项目 claude-quickstarts 里放出 sentry-autofix：Sentry 每出现一个新错误，就开一次 Managed Agents 会话，由 Agent 通过 Sentry MCP 读取堆栈、参考 Seer 的根因分析、在挂载仓库里用失败测试复现并做最小修复，再推上分支。真正打开 PR 的是宿主——仓库、基线与把请求和问题连起来的 Fixes 行都来自配置和这次投递，而非会话自选；打开后宿主立即替换会话令牌、收回推送权限。人审查合并后，Sentry 会在包含该合并提交的下一次发布里把问题标为已解决。[^anthropic-sentry-autofix]

Per the post, Anthropic released sentry-autofix in the open-source claude-quickstarts repo: each new Sentry error triggers a Managed Agents session in which an agent reads the stack via Sentry MCP, consults Seer's root-cause analysis, reproduces the failure with a failing test in a mounted repo, applies a minimal fix, and pushes a branch. The host, not the session, opens the PR, with the repo, baseline and Fixes line coming from config and the delivery; once open, the host immediately swaps the session token to revoke push access. After a human merges, Sentry marks the issue resolved in the next release containing the merge commit.[^anthropic-sentry-autofix]

## 摘要 / Summary

- 帖文称 Sentry 内部集成把签名后的 issue 事件发到 /webhooks/sentry；宿主按原始字节校验 HMAC、只接受新建 issue、按短 ID 去重并返回 202，AUTOFIX_MAX_ACTIVE 默认 3、AUTOFIX_MAX_USD 默认 10 美元，触顶后会话暂停。[^anthropic-sentry-autofix]
- Per the post, Sentry's internal integration POSTs signed issue events to /webhooks/sentry; the host verifies the HMAC over raw bytes, accepts only newly created issues, dedups by short ID and returns 202, with AUTOFIX_MAX_ACTIVE defaulting to 3 and AUTOFIX_MAX_USD to $10, pausing sessions once the cap is hit.[^anthropic-sentry-autofix]
- Agent 按七步自办：读问题、向 Seer 问一次（付费附加，报错不重试、不让其改代码或状态）、先写失败测试复现、做最小修复、跑通全部测试与检查器、推上 `autofix/<短 ID>` 分支、最后调用一次 open_pull_request。[^anthropic-sentry-autofix]
- The agent handles seven steps itself: read the issue, query Seer once (a paid add-on not to retry on error and not allowed to write code or change issue state), reproduce with a failing test, apply a minimal fix, pass the full suite and linters, push an `autofix/<short-id>` branch, and finally call open_pull_request once.[^anthropic-sentry-autofix]
- 真正开 PR 的是宿主，仓库、基线和 Fixes 行都来自配置与 webhook；带关闭其他问题措辞的提交、或改动 .github/ 的分支会被拒绝，一条修复分支最多 20 个提交，PR 一开宿主立即替换会话令牌收回推送权，结束时再检查一次。[^anthropic-sentry-autofix]
- The host, not the session, opens the PR; the repo, baseline and Fixes line come from config and the webhook. Commits with phrasing that would close other issues, or branches touching .github/, are rejected, a fix branch is capped at 20 commits, and once the PR opens the host immediately swaps the session token to revoke push access, re-checking once at the end.[^anthropic-sentry-autofix]
- 示范用四道边界防注入：基线须有生效规则集（经典分支保护豁免管理员故不算数，无合格规则集服务启动即退出）、由宿主开 PR、凭据不进沙箱（GitHub 令牌经 git 代理、Sentry 令牌经 MCP 代理注入）、出口默认拒绝（仅放行 GitHub、软件包仓库与 Sentry MCP，关掉网页搜索抓取）。[^anthropic-sentry-autofix]
- The demo contains injection with four boundaries: the baseline must have an active ruleset (classic branch protection exempts admins so it doesn't count, and the service exits at startup without one), the host opens the PR, credentials stay out of the sandbox (GitHub token via a git proxy, Sentry token via an MCP proxy), and egress is deny-by-default (only GitHub, package repos and Sentry MCP; web search and fetch disabled).[^anthropic-sentry-autofix]
- 宿主不另建数据库：会话元数据记下对应哪个问题、事件日志记下修到哪一步；webhook 重试不会再开一次修复，宿主重启后下一次投递或 npm run fix 都能从原会话接上。[^anthropic-sentry-autofix]
- The host keeps no separate database: session metadata records which issue is involved and an event log records progress; webhook retries won't reopen a fix, and after a host restart the next delivery or npm run fix can resume the original session.[^anthropic-sentry-autofix]
- 若复现不了、原因在仓库之外、属于产品决策或改动会过宽，Agent 应停下说明而不勉强开请求；人合并后 Sentry 在含该合并提交的下一次发布里把问题标为已解决。[^anthropic-sentry-autofix]
- If it can't reproduce, the cause lies outside the repo, it's a product decision, or the change would be too broad, the agent should stop and explain rather than force a PR; after a human merges, Sentry marks the issue resolved in the next release containing the merge commit.[^anthropic-sentry-autofix]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2127252019870367805)。 / Original: [link](https://x.com/shao__meng/status/2127252019870367805).
- Topic: [约束重构 PR 的确定性自动合入 / Deterministic automerge for constrained refactor PRs](../../topics/deterministic-refactor-automerge.md)
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)

[^anthropic-sentry-autofix]: Anthropic Open-Sources sentry-autofix: Agent Reproduces and Fixes New Sentry Issues While the Host Opens the PR and Revokes Push Access
