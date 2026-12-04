---
type: Source
title: "八家公司罕见联手呼吁迁移抗量子加密"
title_en: "Eight Companies Rarely Unite Behind Post-Quantum Crypto Migration"
description: "Vox 称亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文八家公司罕见地联合声明，支持美国政府敦促各组织迁移至抗量子算法的指导，并建议用一段提示词让 Claude Code 梳理代码库中的 RSA、ECC 与 Diffie-Hellman 依赖并规划替换。"
description_en: "Vox says eight major companies rarely united in a joint statement backing U.S. guidance to migrate to post-quantum algorithms, and suggests a prompt to have Claude Code map RSA, ECC and Diffie-Hellman use and plan replacements."
resource: https://x.com/Voxyz_ai/status/2128375843487408461
tags: [security, cryptography, claude-code, code-audit]
sources:
  - id: f88b106dba70d2af
    resource: https://x.com/Voxyz_ai/status/2128375843487408461
    title: "Eight Companies Rarely Unite Behind Post-Quantum Crypto Migration"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T08:28:59+08:00
---

# 八家公司罕见联手呼吁迁移抗量子加密

*Eight Companies Rarely Unite Behind Post-Quantum Crypto Migration*

Vox（@Voxyz_ai）在 X 发帖称，八家「从不就任何事情达成一致」的公司罕见地联合发声，要求整个互联网更换加密方式。帖文嵌入并引用了 Anthropic 账号发布的联合声明，声明开篇写道：「我们强烈支持美国政府发布的指导，该指导敦促各组织迁移到 National Institute of」（原文在此处截断）。Vox 随后给出建议：把一段只读提示词粘贴进 Claude Code，让编程智能体盘点代码库中 RSA、ECC 与 Diffie-Hellman 的依赖，并规划抗量子替换。[^f88b106dba70d2af]

Vox (@Voxyz_ai) posted on X that eight companies that "never agree on anything" have jointly told the whole internet to change its encryption. The post embeds and quotes a joint statement published by Anthropic's account, which opens: "We strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of" (the quote cuts off there). Vox then suggests pasting a read-only prompt into Claude Code to have the coding agent map a codebase's RSA, ECC and Diffie-Hellman dependencies and plan post-quantum replacements.[^f88b106dba70d2af]

## 摘要 / Summary

- 帖文称，八家公司是亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文。[^f88b106dba70d2af]
- The post names the eight companies as Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle.[^f88b106dba70d2af]
- 帖文引用的联合声明开篇称，八家公司强烈支持美国政府敦促各组织迁移到「National Institute of」相关算法的指导，原文在此处截断。[^f88b106dba70d2af]
- The quoted statement opens by saying the companies strongly support U.S. government guidance urging organizations to move to the algorithms of the "National Institute of," where the quote cuts off.[^f88b106dba70d2af]
- 帖文称「你的代码库就是互联网的一部分」，并建议在 Claude Code 中粘贴一段提示词，以只读方式梳理项目中所有依赖 RSA、ECC 或 Diffie-Hellman 之处，范围包括代码、配置、依赖、密钥文件和证书文件。[^f88b106dba70d2af]
- The post says "Your codebase is part of the internet" and suggests a Claude Code prompt that read-only maps every place a project relies on RSA, ECC or Diffie-Hellman across code, config, dependencies, key and cert files.[^f88b106dba70d2af]
- 提示词要求逐项给出一行：file:line、它保护什么、抗量子替代方案（ML-KEM 或 ML-DSA），以及「立即替换」还是「等库支持」。[^f88b106dba70d2af]
- The prompt asks for one row per item: file:line, what it protects, a post-quantum replacement (ML-KEM or ML-DSA), and "swap now" or "wait for library."[^f88b106dba70d2af]
- 提示词要求把长期密钥排在最前，理由是今天被记录下来的内容日后可能被解密；SHA-1 和 MD5 被单独标为遗留清理项，AES-128 则作为迁向 AES-256 的一项。[^f88b106dba70d2af]
- The prompt puts long-lived secrets first because anything recorded today can be decrypted later, flags SHA-1 and MD5 separately as old cleanup, and treats AES-128 as a move to AES-256.[^f88b106dba70d2af]
- 提示词最后要求列出仓库之外的部分：CDN 的 TLS、KMS（密钥管理服务）和身份认证提供商。[^f88b106dba70d2af]
- The prompt ends by asking for a list of what lives outside the repo: CDN TLS, KMS and the auth provider.[^f88b106dba70d2af]

## 相关 / Related

- 原文：[链接](https://x.com/Voxyz_ai/status/2128375843487408461)。 / Original: [link](https://x.com/Voxyz_ai/status/2128375843487408461).
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)
- Topic: [给 AI 的全栈仓图 / AI-facing full-stack repo map](../../topics/ai-facing-fullstack-repo-map.md)
- Topic: [先复用再编写 / Reuse before write](../../topics/reuse-before-write.md)
- Topic: [机密计算与云端 AI / Confidential computing for cloud AI](../../topics/confidential-computing-cloud-ai.md)

[^f88b106dba70d2af]: Eight Companies Rarely Unite Behind Post-Quantum Crypto Migration
