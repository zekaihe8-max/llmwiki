---
type: Source
title: "AI与密码学危机始末"
title_en: "The Beginning and End of the AI and Cryptography Crisis"
description: "帖文梳理了AI实验室发现现有密码学体系底层数学弱点、美国政府与科技巨头紧急推动后量子密码迁移以及比特币暴跌等事件始末。"
description_en: "The post traces how AI labs discovered underlying mathematical weaknesses in existing cryptography, how the U.S. government and tech giants rushed post-quantum migration, and why Bitcoin crashed."
resource: https://x.com/Khazix0918/status/2129766608050815467
tags: [ai, cryptography, post-quantum, security, x-community-note]
sources:
  - id: ai-cryptography-crisis
    resource: https://x.com/Khazix0918/status/2129766608050815467
    title: "The Beginning and End of the AI and Cryptography Crisis"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T19:48:57+08:00
---

# AI与密码学危机始末

*The Beginning and End of the AI and Cryptography Crisis*

帖文称，Anthropic与OpenAI分别在测试未发布模型时发现现有互联网密码学的底层数学弱点，促使美国白宫、NSA与CISA于12月2日发布联合警告，并与9家科技巨头共同要求加速向后量子密码学迁移；Cloudflare、Google与Mozilla随即提前密码系统淘汰计划，比特币因secp256k1签名可能受威胁而暴跌，早期闲置比特币地址也出现资金转移。[^ai-cryptography-crisis]

The post says Anthropic and OpenAI separately found underlying mathematical weaknesses in existing internet cryptography while testing unreleased models, prompting the White House, NSA, and CISA to issue a joint warning on December 2 and, together with nine tech giants, call for accelerated migration to post-quantum cryptography; Cloudflare, Google, and Mozilla then moved up their crypto deprecation schedules, while Bitcoin plunged over fears that its secp256k1 signatures could be compromised, with long-dormant Bitcoin addresses also moving funds.[^ai-cryptography-crisis]

## 摘要 / Summary

- Anthropic于11月30日公开4篇格密码学论文及Lean形式化证明，称由内部Claude研究模型发现；CIRG评估认为对NIST现行后量子标准不构成实际威胁。[^ai-cryptography-crisis]
- Anthropic published four lattice-cryptography papers and Lean formal proofs on Nov 30, attributed to an internal Claude research model; CIRG assessed they pose no practical threat to current NIST post-quantum standards.[^ai-cryptography-crisis]
- 12月2日，白宫ONCD、NSA与CISA发布联合声明，称美国前沿AI公司已披露可能影响部分在用密码系统安全性的发现；NSA同日要求加快向后量子密码学迁移。[^ai-cryptography-crisis]
- On Dec 2, the White House ONCD, NSA, and CISA issued a joint statement saying leading U.S. AI companies had disclosed findings that may affect the security of some in-use cryptographic systems; NSA the same day urged faster migration to post-quantum cryptography.[^ai-cryptography-crisis]
- Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI与Oracle等9家科技巨头发布联合声明，支持加速密码系统升级。[^ai-cryptography-crisis]
- Nine tech giants—Amazon, Anthropic, Apple, Cloudflare, Google, Meta, Microsoft, OpenAI, and Oracle—issued a joint statement supporting accelerated cryptographic system upgrades.[^ai-cryptography-crisis]
- Cloudflare将全面迁移到后量子密码学的目标从2029年提前至2027年；Google计划从2027年3月15日起让Chrome停止默认信任使用ECDSA P-256密钥的证书链。[^ai-cryptography-crisis]
- Cloudflare moved its full post-quantum cryptography migration target from 2029 to 2027; Google plans to have Chrome stop defaulting to trust certificate chains using ECDSA P-256 keys starting March 15, 2027.[^ai-cryptography-crisis]
- OpenAI与Anthropic于12月6日发布联合声明，称发现的弱点位于底层数学且一直存在，未影响NIST现行后量子标准，也未对公众构成即时威胁，并将关键系统迁移提前至2027年上半年。[^ai-cryptography-crisis]
- OpenAI and Anthropic issued a joint statement on Dec 6 saying the discovered weaknesses lie in underlying mathematics and have long existed, do not affect current NIST post-quantum standards or pose an immediate public threat, and will move key-system migration to the first half of 2027.[^ai-cryptography-crisis]
- 比特币依赖secp256k1椭圆曲线与ECDSA/Schnorr签名；链上分析人员发现约3400枚早期矿工比特币在近17年后转移，市值约1.83亿美元，引发市场对底层数学安全假设的恐慌。[^ai-cryptography-crisis]
- Bitcoin relies on the secp256k1 elliptic curve and ECDSA/Schnorr signatures; on-chain analysts found about 3,400 early miner bitcoins moved after nearly 17 years, worth about $183 million, triggering market panic over Bitcoin's underlying mathematical security assumptions.[^ai-cryptography-crisis]

## 相关 / Related

- 原文：[链接](https://x.com/Khazix0918/status/2129766608050815467)。 / Original: [link](https://x.com/Khazix0918/status/2129766608050815467).
- Topic: [LLM 形式化验证 / LLM formal verification](../../topics/llm-formal-verification.md)
- Topic: [机密计算与云端 AI / Confidential computing for cloud AI](../../topics/confidential-computing-cloud-ai.md)
- Topic: [网安研究选型：少破甲的模型与 Harness / Cyber-research model picks that need little jailbreaking](../../topics/cyber-research-models-without-jailbreak.md)
- Topic: [技术滥用关切的连续性 / Continuity of technology-misuse concern](../../topics/tech-misuse-concern-continuity.md)

[^ai-cryptography-crisis]: The Beginning and End of the AI and Cryptography Crisis
