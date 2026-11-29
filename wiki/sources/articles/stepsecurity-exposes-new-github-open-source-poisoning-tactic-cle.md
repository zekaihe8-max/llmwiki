---
type: Source
title: "StepSecurity 曝 GitHub 开源投毒新手法：PR 审完 diff 干净，发版仍带毒"
title_en: "StepSecurity Exposes New GitHub Open-Source Poisoning Tactic: Clean Diff After PR Review, Trojans Still Ship in Releases"
description: "攻击者利用信任的老账号在空闲 PR 分支 force-push 植入木马并篡改构建命令，待 CI 运行后再恢复干净代码，导致审核失效。"
description_en: "Attackers force-push trojans into idle PR branches and alter build commands using trusted accounts, then restore clean code after CI runs, defeating code review."
resource: https://x.com/lxfater/status/2126926666609864971
tags: [supply-chain, github, ci-cd, trojan, open-source-security]
sources:
  - id: stepsecurity-github-supply-chain-trojan-force-pu
    resource: https://x.com/lxfater/status/2126926666609864971
    title: "StepSecurity Exposes New GitHub Open-Source Poisoning Tactic: Clean Diff After PR Review, Trojans Still Ship in Releases"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-29T19:58:16+08:00
---

# StepSecurity 曝 GitHub 开源投毒新手法：PR 审完 diff 干净，发版仍带毒

*StepSecurity Exposes New GitHub Open-Source Poisoning Tactic: Clean Diff After PR Review, Trojans Still Ship in Releases*

「帖文称」StepSecurity 曝出一起 GitHub 开源供应链投毒事件：账号 Eternity0207 提交了 217 个 PR、其中 145 个已合并，攻击者利用该账号在 AsyncAPI 等 4 个项目中植入木马。攻击者在空闲分支 force-push 注入木马并改动 package.json 构建命令，待 CI 触发后再 force-push 覆写回干净代码，使最终 diff 看似无异常。CircuitVerse 等项目因此发布了带毒安装包；StepSecurity 进一步排查发现 2776 份可疑构建配置，抽查 622 个仓库中 576 个藏有同款木马，涉及 311 个账号。[^stepsecurity-github-supply-chain-trojan-force-pu]

A post claims StepSecurity exposed a GitHub open-source supply-chain poisoning campaign: the account Eternity0207 submitted 217 PRs with 145 merged, and attackers used it to plant trojans in AsyncAPI and three other projects. Attackers force-pushed trojans into idle branches and modified package.json build commands, then force-pushed clean code back after CI ran, leaving the final diff apparently clean. CircuitVerse and other projects reportedly shipped trojanized installers; StepSecurity’s scan found 2,776 suspicious build configurations, and sampling 622 repositories revealed 576 with the same trojan across 311 accounts.[^stepsecurity-github-supply-chain-trojan-force-pu]

## 摘要 / Summary

- Eternity0207 提了 217 个 PR，其中 145 个已合并；攻击者利用该账号在 AsyncAPI 等 4 个项目中植入木马。[^stepsecurity-github-supply-chain-trojan-force-pu]
- Eternity0207 submitted 217 PRs, 145 merged; attackers used the account to plant trojans in AsyncAPI and three other projects.[^stepsecurity-github-supply-chain-trojan-force-pu]
- 攻击者在分支停留 30 至 40 分钟，触发构建后再 force-push 覆写回干净代码，使最终 diff 看起来干净。[^stepsecurity-github-supply-chain-trojan-force-pu]
- Attackers kept malicious branches for 30–40 minutes, triggered the build, then force-pushed clean code back, leaving the final diff apparently clean.[^stepsecurity-github-supply-chain-trojan-force-pu]
- GitHub 默认只拦截首次贡献者，该账号因历史合并记录被视为“老熟人”，外部 PR 可直接触发 CI 运行。[^stepsecurity-github-supply-chain-trojan-force-pu]
- GitHub only blocks first-time contributors by default; because of its merge history, the account was trusted as a regular contributor, allowing external PRs to trigger CI automatically.[^stepsecurity-github-supply-chain-trojan-force-pu]
- CircuitVerse 受害后发布了 40 个带毒安装包，木马在下载页挂了一个多月才被删除。[^stepsecurity-github-supply-chain-trojan-force-pu]
- CircuitVerse released 40 trojanized installers after being hit; the trojan remained on its download page for over a month before removal.[^stepsecurity-github-supply-chain-trojan-force-pu]
- 恶意提交未签名且提交者名字已更换，疑为开发者本机中招、Token 被窃后自动改写 PR。[^stepsecurity-github-supply-chain-trojan-force-pu]
- Malicious commits were unsigned and used a different committer name, suggesting the developer’s local machine was compromised and tokens stolen to auto-rewrite PRs.[^stepsecurity-github-supply-chain-trojan-force-pu]
- StepSecurity 按构建命令全站搜出 2776 份可疑配置，抽查 622 个仓库中 576 个藏有同款木马，涉及 311 个账号。[^stepsecurity-github-supply-chain-trojan-force-pu]
- StepSecurity found 2,776 suspicious configurations site-wide; sampling 622 repositories revealed 576 with the same trojan across 311 accounts.[^stepsecurity-github-supply-chain-trojan-force-pu]

## 相关 / Related

- 原文：[链接](https://x.com/lxfater/status/2126926666609864971)。 / Original: [link](https://x.com/lxfater/status/2126926666609864971).
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)
- Topic: [软件工厂 / Software factory](../../topics/software-factory.md)

[^stepsecurity-github-supply-chain-trojan-force-pu]: StepSecurity Exposes New GitHub Open-Source Poisoning Tactic: Clean Diff After PR Review, Trojans Still Ship in Releases
