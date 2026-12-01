---
type: Source
title: "Claude 发现量子算法，理论上削弱后量子格加密根基"
title_en: "Claude Discovers a Quantum Algorithm That Theoretically Weakens Lattice-Based Post-Quantum Cryptography"
description: "帖文称 Anthropic 的 Claude 发现一个量子算法，理论上削弱 ML-KEM 与 ML-DSA 的格密码根基，但现实破解成本过高，现有加密依然安全。"
description_en: "The post says Claude discovered a quantum algorithm that theoretically weakens lattice-based ML-KEM and ML-DSA, but real-world attack costs remain impractical, so existing encryption is still secure."
resource: https://x.com/dotey/status/2127549067517370653
tags: [claude, quantum, lattice-cryptography, post-quantum, ai-security]
sources:
  - id: claude-quantum-lattice-crypto-attack
    resource: https://x.com/dotey/status/2127549067517370653
    title: "Claude Discovers a Quantum Algorithm That Theoretically Weakens Lattice-Based Post-Quantum Cryptography"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-01T08:27:46+08:00
---

# Claude 发现量子算法，理论上削弱后量子格加密根基

*Claude Discovers a Quantum Algorithm That Theoretically Weakens Lattice-Based Post-Quantum Cryptography*

宝玉整理称，Anthropic 公开四篇格密码论文，其中一篇由未公开的内部 Claude 模型给出量子算法，理论上比以往方法更快地攻击两项后量子标准 ML-KEM 和 ML-DSA。帖文同时强调，放到今天实际使用的密钥上，该算法比老办法慢得多，普通人无需因此改变现有安全措施。[^claude-quantum-lattice-crypto-attack]

The digest says Anthropic published four lattice-cryptography papers, one of which presents a quantum algorithm found by an unreleased internal Claude model that is theoretically faster at attacking the post-quantum standards ML-KEM and ML-DSA. It adds that against real-world keys today the algorithm is much slower than older methods, so ordinary users do not need to change their current security practices.[^claude-quantum-lattice-crypto-attack]

## 摘要 / Summary

- Anthropic 公开四篇格密码论文，其中一篇的量子算法理论上比以往更快攻击 ML-KEM 和 ML-DSA，但在当前实际密钥规模上更慢。[^claude-quantum-lattice-crypto-attack]
- Anthropic published four lattice-cryptography papers, including one quantum algorithm that is theoretically faster at attacking ML-KEM and ML-DSA but slower at today's real-world key sizes.[^claude-quantum-lattice-crypto-attack]
- 帖文称该算法由 Anthropic 未发布的内部 Claude 模型发现，主要定理已写成 Lean 代码，可由计算机逐步核对。[^claude-quantum-lattice-crypto-attack]
- The post says the algorithm was found by an unreleased internal Claude model at Anthropic, and the main theorem was written in Lean code that can be checked step by step by a computer.[^claude-quantum-lattice-crypto-attack]
- CIRG 估算，攻击最小档 ML-KEM-512 即使做 2 的 1000 次方步量子运算也远远不够；论文称这类算法为 galactic，理论上快但现实中跑不动。[^claude-quantum-lattice-crypto-attack]
- CIRG estimated that even 2^1000 quantum steps would be far from enough to attack the smallest ML-KEM-512 setting; the paper calls such algorithms galactic, theoretically fast but impractical to run in reality.[^claude-quantum-lattice-crypto-attack]
- 另外三篇论文研究非结构化格，把这类加密的安全性与公认的格难题难度联系得更紧，为非结构化格在量子时代的安全性补强证据。[^claude-quantum-lattice-crypto-attack]
- The other three papers study unstructured lattices and tighten the link between the security of such encryption and the hardness of well-known lattice problems, adding evidence that unstructured lattice schemes remain secure in the quantum era.[^claude-quantum-lattice-crypto-attack]
- Anthropic 与 CIRG 建议继续迁移后量子加密：使用混合方案，性能允许时选择更高安全档，并设计可快速替换算法的系统。[^claude-quantum-lattice-crypto-attack]
- Anthropic and CIRG recommend continuing migration to post-quantum cryptography: use hybrid schemes, choose higher security levels when performance allows, and design systems that can quickly replace algorithms.[^claude-quantum-lattice-crypto-attack]

## 相关 / Related

- 原文：[链接](https://x.com/dotey/status/2127549067517370653)。 / Original: [link](https://x.com/dotey/status/2127549067517370653).
- Topic: [LLM 形式化验证 / LLM formal verification](../../topics/llm-formal-verification.md)
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)
- Topic: [AI 审稿与科研实践适配 / AI peer review and adapting science practice](../../topics/ai-peer-review-science-adaptation.md)

[^claude-quantum-lattice-crypto-attack]: Claude Discovers a Quantum Algorithm That Theoretically Weakens Lattice-Based Post-Quantum Cryptography
