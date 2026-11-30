---
type: Source
title: "铁锤人：Antigravity 扣费与 Google 主号连坐封号风险"
title_en: "Tiehammer: Antigravity Billing and Google Account Ban Risk"
description: "帖文称 Antigravity 出现 4 倍扣费争议后，第三方接入登录态可能触发 Google 主号连坐封号，官方回应将排查修复。"
description_en: "The post claims that after Antigravity's 4x billing controversy, third-party use of login state may trigger linked Google account bans, with an official response promising investigation and fixes."
resource: https://x.com/lxfater/status/2127035909086360042
tags: [google, antigravity, account-ban, third-party-tools, api-key, risk-control]
sources:
  - id: tiehammer-antigravity-google-account-ban-risk
    resource: https://x.com/lxfater/status/2127035909086360042
    title: "Tiehammer: Antigravity Billing and Google Account Ban Risk"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T08:30:06+08:00
---

# 铁锤人：Antigravity 扣费与 Google 主号连坐封号风险

*Tiehammer: Antigravity Billing and Google Account Ban Risk*

帖文称，在 Antigravity 出现 4 倍扣费争议后，Google 主号也开始因风控连坐被封；开发者 @itsnoahd 晒出封号截图，称 Gmail 与网盘资料被停用。帖文进一步称，Antigravity 官方 FAQ 禁止将登录态接入第三方软件，也禁止 agy -p 被套壳进第三方 Agent 或自动轮换账号；建议改用官方客户端、agy 命令行、走官方 ACP 协议的 T3 Code，或 AI Studio API Key。AI Studio 负责人 Logan Kilpatrick 回复称会查清根因并修复。[^tiehammer-antigravity-google-account-ban-risk]

The post claims that after Antigravity's 4x billing controversy, Google main accounts are being banned through risk-control linkage, with developer @itsnoahd sharing screenshots of Gmail and cloud storage being disabled. It says Antigravity's FAQ prohibits using login state with third-party software and prohibits wrapping agy -p into third-party agents or rotating accounts, recommending official clients, the agy CLI, ACP-based T3 Code, or AI Studio API keys instead. AI Studio lead Logan Kilpatrick replied that he will root-cause and fix the issue.[^tiehammer-antigravity-google-account-ban-risk]

## 摘要 / Summary

- 帖文称开发者 @itsnoahd 晒出封号截图，浏览已破 192 万，系统判其多账号或机器人违规，Gmail 连带网盘资料全被停用。[^tiehammer-antigravity-google-account-ban-risk]
- The post says developer @itsnoahd shared a ban screenshot with over 1.92 million views, claiming the system flagged multi-account or bot violations and disabled Gmail along with cloud storage data.[^tiehammer-antigravity-google-account-ban-risk]
- 帖文称 tldraw 创始人看完直呼不敢用 Gemini 订阅，因为 Claude 封号顶多换个工具，Google 主号没了会让邮箱和云盘全断。[^tiehammer-antigravity-google-account-ban-risk]
- The post says tldraw's founder said he would avoid Gemini subscriptions because a Claude ban can at most force a tool switch, while losing a Google main account would cut off email and cloud storage.[^tiehammer-antigravity-google-account-ban-risk]
- 帖文称 Antigravity 官方 FAQ 写死两条硬规矩：拿登录态接第三方软件直接违规，点名 OpenCode 和 OpenClaw；agy -p 只给脚本和 CI，禁止套壳进第三方 Agent 或自动轮换账号。[^tiehammer-antigravity-google-account-ban-risk]
- According to the post, Antigravity's official FAQ states two hard rules: using login state with third-party software is a direct violation, naming OpenCode and OpenClaw; agy -p is only for scripts and CI, and wrapping it into third-party agents or automatically rotating accounts is prohibited.[^tiehammer-antigravity-google-account-ban-risk]
- 帖文称官方客户端、agy 命令行以及走官方 ACP 协议的 T3 Code 还能正常用；第三方工具想调 Gemini，直接走 AI Studio 的 API Key 最稳。[^tiehammer-antigravity-google-account-ban-risk]
- The post says official clients, the agy CLI, and T3 Code using the official ACP protocol remain usable; third-party tools that want to call Gemini should use an AI Studio API key as the safest route.[^tiehammer-antigravity-google-account-ban-risk]
- 帖文称 AI Studio 负责人 Logan Kilpatrick 已亲自回复，承诺查清根因并修复，还公开留了邮箱；这条回复刚发就被收藏 3200 多次。[^tiehammer-antigravity-google-account-ban-risk]
- The post says AI Studio lead Logan Kilpatrick personally replied, promising to root-cause and fix the issue and publicly leaving an email address; the reply was bookmarked more than 3,200 times shortly after being posted.[^tiehammer-antigravity-google-account-ban-risk]
- 帖文称昨天的 4 倍扣费还没松口，#1890 依然关着，#1886 也还没修；风控彻底修好之前，别拿绑满家当的 Google 主号去试第三方工具。[^tiehammer-antigravity-google-account-ban-risk]
- The post says the 4x billing issue has not been resolved, issue #1890 remains closed, and #1886 is still unfixed; until risk controls are fully fixed, users should not test third-party tools with a Google main account full of personal assets.[^tiehammer-antigravity-google-account-ban-risk]

## 相关 / Related

- 原文：[链接](https://x.com/lxfater/status/2127035909086360042)。 / Original: [link](https://x.com/lxfater/status/2127035909086360042).
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)
- Topic: [Agent 身份与平台握钥 / Agent identity and platform-held keys](../../topics/agent-identity-platform-keys.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)

[^tiehammer-antigravity-google-account-ban-risk]: Tiehammer: Antigravity Billing and Google Account Ban Risk
