---
type: Source
title: "Vercel CDN 灰度推送 P-384 证书"
title_en: "Vercel Testing P-384 Certificate Rollout on Its CDN"
description: "帖文称 Vercel 正在 CDN 上灰度推送 P-384 证书，与 X25519MLKEM768 加密搭配，rauch.com 在 ismywebsitepostquantum.com 上得 96/100 分。"
description_en: "Per the post, Vercel is testing a P-384 certificate rollout on its CDN, paired with X25519MLKEM768 encryption, scoring rauch.com 96/100 on ismywebsitepostquantum.com."
resource: https://x.com/rauchg/status/2128619417483592118
tags: [tls, post-quantum, p-384, certificates, vercel, nsa]
sources:
  - id: p-384-vercel-cdn-rollout
    resource: https://x.com/rauchg/status/2128619417483592118
    title: "Vercel Testing P-384 Certificate Rollout on Its CDN"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T08:26:38+08:00
---

# Vercel CDN 灰度推送 P-384 证书

*Vercel Testing P-384 Certificate Rollout on Its CDN*

Vercel 的 Guillermo Rauch 在 X 上称，Vercel 正在 CDN 上测试灰度推送 P-384 证书。他称，采用该证书的 rauch.com 在 ismywebsitepostquantum.com 上得到 96/100 分，是目前公开评测下最「抗量子就绪」的网站之一。帖文称，P-384 是比 P-256 和 RSA-2048 更强的 384 位椭圆曲线，符合美国 NSA 的临时指南。帖文还称，它与后量子流量加密 X25519MLKEM768 搭配，是目前公开互联网上能上线的的最强 TLS 配置。[^p-384-vercel-cdn-rollout]

Guillermo Rauch of Vercel said on X that Vercel is testing a phased rollout of P-384 certificates on its CDN. He stated that rauch.com, which uses one, scores 96/100 on ismywebsitepostquantum.com, among the most post-quantum-ready sites achievable today. The post describes P-384 as a stronger 384-bit elliptic curve than P-256 and RSA-2048 that aligns with the US NSA's interim guidance. It also claims that pairing it with post-quantum traffic encryption (X25519MLKEM768) gives the strongest TLS setup shippable on the open web today.[^p-384-vercel-cdn-rollout]

## 摘要 / Summary

- 帖文称，rauch.com 在 ismywebsitepostquantum.com 上得 96/100 分，是目前公开评测下最抗量子的水平之一。[^p-384-vercel-cdn-rollout]
- The post says rauch.com scores 96/100 on ismywebsitepostquantum.com, among the most post-quantum-ready a site can be today.[^p-384-vercel-cdn-rollout]
- 帖文称，P-384 是比 P-256 和 RSA-2048 更强的 384 位椭圆曲线，符合 NSA 的临时指南。[^p-384-vercel-cdn-rollout]
- The post describes P-384 as a stronger 384-bit elliptic curve than P-256 and RSA-2048 that aligns with the NSA's interim guidance.[^p-384-vercel-cdn-rollout]
- 帖文称，P-384 与后量子流量加密 X25519MLKEM768 搭配，是目前公开互联网上能上线的的最强 TLS 配置。[^p-384-vercel-cdn-rollout]
- The post claims that P-384 paired with post-quantum traffic encryption (X25519MLKEM768) is the strongest TLS setup shippable on the open web today.[^p-384-vercel-cdn-rollout]
- 帖文称，剩下的 4 分留给原生后量子证书（如 Merkle Tree Certificates），浏览器和 CA 正瞄准 2027 年推出。[^p-384-vercel-cdn-rollout]
- According to the post, the last 4 points are reserved for native post-quantum certificates (such as Merkle Tree Certificates), which browsers and CAs are targeting for 2027.[^p-384-vercel-cdn-rollout]
- 帖主邀请想参与该实验并提供反馈的人回复此帖，之后会通过 X 私信联系。[^p-384-vercel-cdn-rollout]
- The author invites people who want to join the experiment and give feedback to reply to the post, after which he will reach out via X DMs.[^p-384-vercel-cdn-rollout]

## 相关 / Related

- 原文：[链接](https://x.com/rauchg/status/2128619417483592118)。 / Original: [link](https://x.com/rauchg/status/2128619417483592118).
- Topic: [可编程边缘计算 / Programmable edge compute](../../topics/programmable-edge-compute.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)

[^p-384-vercel-cdn-rollout]: Vercel Testing P-384 Certificate Rollout on Its CDN
