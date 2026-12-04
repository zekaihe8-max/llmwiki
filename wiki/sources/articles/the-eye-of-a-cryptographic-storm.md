---
type: Source
title: "后量子密码风暴之眼"
title_en: "The Eye of a Cryptographic Storm"
description: "文章梳理后量子密码风险对 Web、数据、认证与加密资产的实际影响，并给出迁移优先级。"
description_en: "The article outlines the practical post-quantum cryptography risks for the web, data, authentication, and crypto assets, and suggests migration priorities."
resource: https://x.com/rauchg/status/2128588951602811012
tags: [post-quantum-cryptography, tls, encryption, authentication, blockchain, vercel]
sources:
  - id: d4047dab3f76c0fa
    resource: https://x.com/rauchg/status/2128588951602811012
    title: "The Eye of a Cryptographic Storm"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T08:26:22+08:00
---

# 后量子密码风暴之眼

*The Eye of a Cryptographic Storm*

帖文称，Guillermo Rauch 将当前后量子密码风险比作“风暴之眼”：现实尚未出现灾难性断裂，但公钥密码、身份认证、长期信任锚点和加密资产迁移已进入紧迫阶段。文章还提到其开源了 ismywebsitepostquantum.vercel.app，供网站运营者检查后量子 Web 就绪情况。[^d4047dab3f76c0fa]

The post describes the current post-quantum cryptography risk as the “eye of the storm”: no catastrophic breakage yet, but urgent migration is needed for public-key cryptography, authentication, long-lived trust anchors, and crypto assets. It also mentions an open-sourced ismywebsitepostquantum.vercel.app tool for checking post-quantum web readiness.[^d4047dab3f76c0fa]

## 摘要 / Summary

- 帖文称，ONCD/NSA/CISA 表示前沿 AI 相关密码学发现影响某些在用密码，但不构成即时且广泛的威胁。[^d4047dab3f76c0fa]
- The post says ONCD/NSA/CISA stated that frontier-AI-related cryptographic findings affect some cryptography in use but do not present an immediate and widespread threat.[^d4047dab3f76c0fa]
- HTTPS/TLS 中，现代浏览器和 Vercel 等 CDN 已默认使用 X25519MLKEM768 混合后量子密钥交换；证书仍多依赖传统密码，需要准备轮换。[^d4047dab3f76c0fa]
- For HTTPS/TLS, modern browsers and CDNs such as Vercel already use X25519MLKEM768 hybrid post-quantum key exchange by default; certificates still often rely on classical crypto and need rotation readiness.[^d4047dab3f76c0fa]
- 静态数据加密主要依赖 AES-256 等对称加密，基本不受影响；需要检查是否有传统公钥算法用于包裹或交换对称密钥。[^d4047dab3f76c0fa]
- Data-at-rest encryption mainly relies on symmetric encryption such as AES-256 and is largely unaffected; teams should check whether legacy public-key algorithms wrap or exchange symmetric keys.[^d4047dab3f76c0fa]
- 认证是当下重点：长期静态凭据应被短生命周期令牌和自动化证书替代；私钥 PKI、固件签名、硬件根和 KMS 签名密钥需要盘点迁移，可用 ML-DSA，P-384 或 RSA-3072+ 仅作过渡。[^d4047dab3f76c0fa]
- Authentication is the current priority: long-lived static credentials should give way to short-lived tokens and automated certificates; private PKI, firmware signing, hardware roots, and KMS signing keys need inventory and migration, moving to ML-DSA where available with P-384 or RSA-3072+ only as interim bridges.[^d4047dab3f76c0fa]
- 加密资产的主要中短期风险是链上已暴露公钥的钱包，尤其是复用地址、Taproot 或活跃 Ethereum 账户；比特币工作量证明依赖 SHA-256，真正的元风险是去中心化网络的变更管理。[^d4047dab3f76c0fa]
- For crypto assets, the main medium-term risk is wallets with public keys already exposed on-chain, such as reused addresses, Taproot, or active Ethereum accounts; Bitcoin proof-of-work relies on SHA-256, while the meta-risk is change management in decentralized networks.[^d4047dab3f76c0fa]

## 相关 / Related

- 原文：[链接](https://x.com/rauchg/status/2128588951602811012)。 / Original: [link](https://x.com/rauchg/status/2128588951602811012).
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)

[^d4047dab3f76c0fa]: The Eye of a Cryptographic Storm
