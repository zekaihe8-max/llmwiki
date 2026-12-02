---
type: Source
title: "他把 Google 改写的 Antigravity 条款逐条拆清楚了，这条到了 282 个赞、220 个收藏"
title_en: "Google Rewrites Antigravity Terms to Allow Claude Code Subagent Calls"
description: "他把 Google 改写的 Antigravity 条款逐条拆清楚了，这条到了 282 个赞、220 个收藏"
description_en: "Google has rewritten Antigravity's Terms of Service to let other AI coding tools like Claude Code call unmodified Antigravity as a subagent while still banning OAuth credential sharing, modifications, and subscription resale, with violations pausing only Antigravity access."
resource: https://x.com/dotey/status/2127614521762074895
tags: [antigravity, claude-code, terms-of-service, subagents, agent-harness, google]
sources:
  - id: google-antigravity-terms-v6-clears-subagent-call
    resource: https://x.com/dotey/status/2127614521762074895
    title: "Google Rewrites Antigravity Terms to Allow Claude Code Subagent Calls"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:01:57+08:00
---

# 他把 Google 改写的 Antigravity 条款逐条拆清楚了，这条到了 282 个赞、220 个收藏

*Google Rewrites Antigravity Terms to Allow Claude Code Subagent Calls*

帖文称，谷歌修改了 AI 编程工具 Antigravity 的服务条款：新的第 6 条允许让原版 Antigravity 被其他 AI 编程工具当作工具或子智能体调用，用第三方界面套壳、用命令行无界面模式跑脚本也在允许范围内；只有把 Antigravity 的登录凭据拿到第三方软件里用仍属禁止。条款把两类行为分开——让 Claude Code 把任务交给 Antigravity、由它自己用自己的工具做完算允许，外面程序只借 Antigravity 额度调模型才算违规。违规后果是暂停 Antigravity 使用权（而非 Gemini CLI 账号或整个 Google 账号），可申诉，帖文还称谷歌长帖提到违规前会先警告。[^google-antigravity-terms-v6-clears-subagent-call]

Google has rewritten Antigravity's Terms of Service to let other AI coding tools like Claude Code call unmodified Antigravity as a subagent while still banning OAuth credential sharing, modifications, and subscription resale, with violations pausing only Antigravity access.[^google-antigravity-terms-v6-clears-subagent-call]

## 摘要 / Summary

- 允许的用法都有明确前提：跑的是未改动的原版 Antigravity，并走官方支持的接口——例如在 T3 Code、Zed 这类编辑器里通过 ACP 使用、让 Claude Code 把任务派给 Antigravity 完成、用命令行无界面模式写脚本，以及通过 MCP、Skills、Hooks、插件或自定义智能体来扩展。[^google-antigravity-terms-v6-clears-subagent-call]
- Allowed uses all require unmodified, first-party Antigravity via official supported interfaces — e.g., ACP through editors like T3 Code or Zed, handing tasks to Antigravity from Claude Code, headless CLI scripts, and extending it via MCP, Skills, Hooks, plugins, or custom agents.[^google-antigravity-terms-v6-clears-subagent-call]
- 仍然禁止三类行为：把 Antigravity 的 OAuth 凭据放进第三方软件（如 OpenClaw、OpenCode 这类借登录调模型的桥接工具）；改动或绕过 Antigravity，或把它当作裸模型接口供外部智能体循环、推理服务使用；以及多人共用、拼车或转卖个人订阅。[^google-antigravity-terms-v6-clears-subagent-call]
- Three things stay banned: putting Antigravity OAuth credentials into third-party software (bridge tools like OpenClaw and OpenCode that borrow the login to call the model), modifying or bypassing Antigravity or using it as a bare model API for external agent loops and inference services, and sharing, carpooling, or reselling one subscription.[^google-antigravity-terms-v6-clears-subagent-call]
- 条款的区分标准是谁在干活：别的工具把任务交给 Antigravity、由它自己用工具把活干完算允许；只在外部程序里借 Antigravity 的额度调模型、喂给外部智能体循环或推理服务才算违规。[^google-antigravity-terms-v6-clears-subagent-call]
- The line is who does the work: it is fine for another tool to hand a task to Antigravity and let it finish using its own tools; it is a violation only to borrow Antigravity's quota to call the model from an external program for external agent loops or inference services.[^google-antigravity-terms-v6-clears-subagent-call]
- 违规后果只暂停 Antigravity 的使用权，而不是 Gemini CLI 账号或整个 Google 账号，并且可以申诉；帖文还称谷歌 11 月 30 日的官方长帖说过违规前会先警告。[^google-antigravity-terms-v6-clears-subagent-call]
- A violation only suspends Antigravity access — not the Gemini CLI account or the whole Google account — and can be appealed; the post also says Google's Nov 30 official long post mentioned a warning would come first.[^google-antigravity-terms-v6-clears-subagent-call]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2127614521762074895)。 / Original: [link](https://x.com/dotey/status/2127614521762074895).
- Topic: [多 Harness 路由基建 ≠ 个人助手派活 / Multi-harness routing infra ≠ personal-assistant dispatch](../../topics/multi-harness-router-vs-personal-dispatch.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [Claude 订阅风控权重 / Claude subscription risk-control weights](../../topics/claude-subscription-risk-control-weights.md)

[^google-antigravity-terms-v6-clears-subagent-call]: Google Rewrites Antigravity Terms to Allow Claude Code Subagent Calls
