---
type: Source
title: "Mira 只读导入旧会话与多模型按量调用试测"
title_en: "Testing Mira for read-only session imports and pay-as-you-go multi-model calls"
description: "帖文称作者测试 Mira 只读导入 Cursor、T3 Code、Orca 的旧项目与历史会话，并用按量余额切换多家模型以节省月卡和调用成本。"
description_en: "The post says the author tested Mira’s read-only import of old projects and sessions from Cursor, T3 Code, and Orca, using pay-as-you-go credit to switch models and cut subscription/API costs."
resource: https://x.com/cgnot996/status/2129121464653930697
tags: [mira, coding-agent, model-routing, token-cost, byo-account]
sources:
  - id: mira-readonly-import-payg-multi-model
    resource: https://x.com/cgnot996/status/2129121464653930697
    title: "Testing Mira for read-only session imports and pay-as-you-go multi-model calls"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T20:01:39+08:00
---

# Mira 只读导入旧会话与多模型按量调用试测

*Testing Mira for read-only session imports and pay-as-you-go multi-model calls*

帖文称，面对大模型发布频繁、月卡额度有限，作者在 Mira 中测试只读导入 Cursor、T3 Code、Orca 的老项目和历史会话，并用按量余额切换各家原厂模型；其称本地配置未改、聊天与生成文件留在本地，并给出折扣与实测扣费。[^mira-readonly-import-payg-multi-model]

The post says that amid frequent model launches and limited monthly-plan quotas, the author tested Mira’s read-only import of old projects and chat history from Cursor, T3 Code, and Orca, then switched among first-party models via pay-as-you-go credit; it claims local configs remained untouched, chats and generated files stayed local, and provides discounts and usage-cost estimates.[^mira-readonly-import-payg-multi-model]

## 摘要 / Summary

- 帖文称大厂几乎按天发新模型，各家月卡开不过来；第三方模型仍可用，但每月 30 美元的月卡不含 Claude Code 和 Codex 额度，调用需另按 API 原价付费。[^mira-readonly-import-payg-multi-model]
- The post says vendors seem to release models almost daily, making monthly plans hard to keep up with; third-party models still work, but a $30/month plan excludes Claude Code and Codex quotas, so those calls are billed at original API prices.[^mira-readonly-import-payg-multi-model]
- 帖文称 Mira 能把 Cursor、T3 Code 和 Orca 等工具的老项目和历史会话只读导入，并顺着原会话继续编写。[^mira-readonly-import-payg-multi-model]
- The post says Mira can read-only import old projects and chat histories from tools such as Cursor, T3 Code, and Orca, then continue from the original session.[^mira-readonly-import-payg-multi-model]
- 帖文称作者确认 ~/.claude 和 ~/.codex 的原配置未被动，聊天记录和生成文件直接保存在本地硬盘；体验改进开关可关闭，仅保留在线心跳，接入自己原来的账号即可使用。[^mira-readonly-import-payg-multi-model]
- The post says the author confirmed ~/.claude and ~/.codex original configs were untouched, with chats and generated files kept on the local disk; the experience-improvement toggle can be turned off, leaving only an online heartbeat, and connecting one’s existing account allows use.[^mira-readonly-import-payg-multi-model]
- 帖文称充值 10 美元起按量余额后，可在同一项目里换用各家原厂模型；Claude 5.5、Grok、Kimi 等常规五折，Claude Fable 5.2 七折，GPT-6.2 全系限时一折，Gemini 走原厂接口。[^mira-readonly-import-payg-multi-model]
- The post says a pay-as-you-go balance starting at $10 lets one switch among first-party models in the same project; Claude 5.5, Grok, and Kimi are regularly half price, Claude Fable 5.2 is 70%, GPT-6.2 is limited-time 10%, and Gemini uses the original vendor interface.[^mira-readonly-import-payg-multi-model]
- 帖文称实测 18 次调用共 759K Token，按官方 API 价估算约 1.19 美元，Mira 实扣 0.75 美元，其中 GPT-6.2 Sol 仅扣 0.01 美元。[^mira-readonly-import-payg-multi-model]
- The post reports 18 calls totaling 759K tokens: the official-API estimate was about $1.19, Mira charged $0.75, and GPT-6.2 Sol was only $0.01.[^mira-readonly-import-payg-multi-model]
- 帖文称 Claude Fable 5.2 先出设计方案，隔壁窗口 GPT-6.2 Sol 接手改完 3 个文件并检查对比度与边界，右侧 Git 面板显示红绿 Diff，内置浏览器刷新验收。[^mira-readonly-import-payg-multi-model]
- The post says Claude Fable 5.2 produced the design plan first, GPT-6.2 Sol in a neighboring window modified three files and checked contrast and boundaries, while the Git panel showed red/green diffs and the built-in browser was used to refresh and validate the result.[^mira-readonly-import-payg-multi-model]

## 相关 / Related

- 原文：[链接](https://x.com/cgnot996/status/2129121464653930697)。 / Original: [link](https://x.com/cgnot996/status/2129121464653930697).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [编程 Agent 体验与额度 / Coding agent UX vs quota](../../topics/coding-agent-ux-vs-quota.md)

[^mira-readonly-import-payg-multi-model]: Testing Mira for read-only session imports and pay-as-you-go multi-model calls
