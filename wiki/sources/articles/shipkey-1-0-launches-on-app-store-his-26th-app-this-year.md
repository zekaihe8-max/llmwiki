---
type: Source
title: "Shipkey 1.0 上架 App Store，是他今年第 26 款 App"
title_en: "Shipkey 1.0 Launches on App Store, His 26th App This Year"
description: "郭宇发布云端 Agent 密钥管理工具 Shipkey 1.0，通过 Cloudflare 网关和 passkey 签名统一管理云环境密钥，已开源并上架 App Store。"
description_en: "Guoyu launches Shipkey 1.0, a cloud Agent key management tool on the App Store, unifying cloud environment key management via Cloudflare gateway and passkey signatures; open sourced and available on the App Store."
resource: https://x.com/turingou/status/2130216217697042522
tags: [shipkey, app-store, cloud-agents, key-management, passkey, open-source]
sources:
  - id: shipkey-1-0-app-store
    resource: https://x.com/turingou/status/2130216217697042522
    title: "Shipkey 1.0 Launches on App Store, His 26th App This Year"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-08T19:51:13+08:00
---

# Shipkey 1.0 上架 App Store，是他今年第 26 款 App

*Shipkey 1.0 Launches on App Store, His 26th App This Year*

「帖文称」今天正式发布今年第 26 款 App，Shipkey 1.0 在 App Store 上架；作者表示全面切换到云环境开发后，密钥管理成为痛点，Shipkey 将云环境启动脚本和密钥管理统一，真密钥仅保存在用户自己的 Cloudflare 账户网关中，新环境通过 passkey 或 Face ID 授权获取几小时后过期的令牌，支持 Claude Code、Codex、Cursor、Gemini CLI 等插件，并仍按 MIT 协议开源。[^shipkey-1-0-app-store]

The post states that Shipkey 1.0, his 26th app this year, has officially launched on the App Store; the author says that after fully switching to cloud development, key management became a pain point, and Shipkey unifies cloud environment startup scripts and key management, with real keys kept only in the user's own Cloudflare account gateway, and new environments obtaining short-lived tokens valid for a few hours via passkey or Face ID authorization; it supports plugins for Claude Code, Codex, Cursor, and Gemini CLI, and remains MIT-licensed open source.[^shipkey-1-0-app-store]

## 摘要 / Summary

- Shipkey 1.0 是作者今年第 26 款 App，于 2026 年 12 月 8 日在 App Store 上架。[^shipkey-1-0-app-store]
- Shipkey 1.0 is the author's 26th app this year, launched on the App Store on December 8, 2026.[^shipkey-1-0-app-store]
- 工具年初最初为命令行工具，用于扫描 .env 中的密钥并存入 1Password，现重做为统一云环境启动脚本和密钥管理。[^shipkey-1-0-app-store]
- Originally a command-line tool early this year to scan .env keys into 1Password, it has been rebuilt to unify cloud environment startup scripts and key management.[^shipkey-1-0-app-store]
- 云环境不存放任何密钥，真密钥仅在用户自己的 Cloudflare 账户网关中，新环境获取几小时后过期的令牌，每次授权需用 passkey 签名。[^shipkey-1-0-app-store]
- No keys are stored in cloud environments; real keys reside only in the user's own Cloudflare account gateway, and new environments obtain tokens expiring in a few hours, with each authorization signed by passkey.[^shipkey-1-0-app-store]
- 支持同一账户下同种角色的签名列表共享，同一账户下的会话无需反复授权；App 内按风险标绿黄红，Face ID 签名后生效。[^shipkey-1-0-app-store]
- Supports sharing signature lists for the same role under one account, with sessions under the same account not requiring repeated authorization; in-app items are marked green/yellow/red by risk and take effect after Face ID signing.[^shipkey-1-0-app-store]
- 仍按 MIT 协议开源，无需 Shipkey 账号，issuer 和网关部署在用户自己的 Cloudflare 中，App 扫码配对，并提供 Claude Code、Codex、Cursor、Gemini CLI 插件。[^shipkey-1-0-app-store]
- Still MIT-licensed open source, no Shipkey account required, issuer and gateway deployed in the user's own Cloudflare, App pairs via QR code, and provides plugins for Claude Code, Codex, Cursor, and Gemini CLI.[^shipkey-1-0-app-store]

## 相关 / Related

- 原文：[链接](https://x.com/turingou/status/2130216217697042522)。 / Original: [link](https://x.com/turingou/status/2130216217697042522).
- Topic: [智能体算力与治理 / Agent compute and governance](../../topics/agent-compute-and-governance.md)
- Topic: [个人 Agent 云环境的备份、隔离与定时检查 / Personal-agent cloud env: backup, isolation, and schedule checks](../../topics/personal-agent-cloud-env-pitfalls.md)
- Topic: [Agent 身份与平台握钥 / Agent identity and platform-held keys](../../topics/agent-identity-platform-keys.md)
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)

[^shipkey-1-0-app-store]: Shipkey 1.0 Launches on App Store, His 26th App This Year
