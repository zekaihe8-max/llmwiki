---
type: Source
title: "CIRG 对 Anthropic 格密码发现的初步评估"
title_en: "Initial Assessment of Anthropic's Findings on Lattice Cryptography"
description: "CIRG 帖文称，Anthropic 的新格密码量子算法目前远不足以攻破 NIST 标准，但后量子迁移、多样化标准化与开放共享仍应继续。"
description_en: "CIRG says Anthropic's new lattice-cryptography quantum algorithm is far from breaking current NIST standards, but the post-quantum transition, diverse standardization, and open sharing should continue."
resource: https://cirg.org/statements/1
tags: [post-quantum-cryptography, lattice-cryptography, anthropic, cirg, cryptanalysis]
sources:
  - id: cirg-anthropic-lattice-cryptography
    resource: https://cirg.org/statements/1
    title: "Initial Assessment of Anthropic's Findings on Lattice Cryptography"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-01T08:27:19+08:00
---

# CIRG 对 Anthropic 格密码发现的初步评估

*Initial Assessment of Anthropic's Findings on Lattice Cryptography*

CIRG 帖文称，其对 Anthropic 于 11 月 16 日分享的格密码数学结果作了初步评估。文章将后量子密码分为结构化格与非结构化格，并指出 Anthropic 的主要主张是针对某些模格问题（包括部分 Ring- 与 Module-LWE）的量子拟多项式时间算法。[^cirg-anthropic-lattice-cryptography]

CIRG says it has made an initial assessment of the lattice-cryptography mathematical results that Anthropic shared on November 16. The post distinguishes structured and unstructured lattices and notes Anthropic's main claim is a quantum quasi-polynomial-time algorithm for certain module-lattice problems, including some versions of Ring- and Module-LWE.[^cirg-anthropic-lattice-cryptography]

## 摘要 / Summary

- Anthropic 于 11 月 16 日向 CIRG 等分享了一项关于格密码的数学结果集合，CIRG 欢迎前沿 AI 实验室以负责任披露方式开展此类研究。[^cirg-anthropic-lattice-cryptography]
- Anthropic shared a collection of mathematical results about lattice cryptography with CIRG and others on November 16, and CIRG welcomes such research from frontier AI labs with responsible disclosure.[^cirg-anthropic-lattice-cryptography]
- Anthropic 的主要主张是存在一种针对某些模格问题的量子拟多项式时间算法，涉及部分 Ring-LWE 与 Module-LWE 版本。[^cirg-anthropic-lattice-cryptography]
- Anthropic's most prominent claim is a quantum quasi-polynomial-time algorithm for certain module-lattice problems, including some versions of Ring- and Module-LWE.[^cirg-anthropic-lattice-cryptography]
- 对当前的 NIST 结构化格标准 ML-KEM 与 ML-DSA，帖文称该攻击所需计算量远超已知最佳攻击，且需要大规模量子计算，实际成本极高。[^cirg-anthropic-lattice-cryptography]
- For current NIST structured-lattice standards ML-KEM and ML-DSA, the post says the attack requires vastly more computation than the best previously known attacks and large-scale quantum computation, making it highly impractical.[^cirg-anthropic-lattice-cryptography]
- 该攻击的意义主要是渐近的，并且来自利用这些标准中的代数结构；帖文认为未来改进可能降低其实际威胁，但需继续评估。[^cirg-anthropic-lattice-cryptography]
- The attack's significance is mainly asymptotic and exploits the algebraic structure used in these standards; the post says future improvements may be possible but their practical impact requires continued assessment.[^cirg-anthropic-lattice-cryptography]
- Anthropic 报告未发现对主流格密码系统的经典攻击改进，也未发现对非结构化格的量子攻击改进，反而强化了非结构化格密码的理论基础。[^cirg-anthropic-lattice-cryptography]
- Anthropic's report found no improvement in classical attacks on mainstream lattice cryptosystems and no quantum attack improvement on unstructured lattices, while other findings strengthen the theoretical foundation for unstructured-lattice cryptography.[^cirg-anthropic-lattice-cryptography]
- CIRG 建议继续后量子密码迁移，选择最高可行安全级别，采用混合与敏捷方案，并推动更多多样化公钥密码标准及前沿 AI 实验室与密码学社区共享结果。[^cirg-anthropic-lattice-cryptography]
- CIRG recommends continuing the post-quantum transition, choosing the highest feasible security level, adopting hybrids and agility, prioritizing diverse public-key standards, and having frontier AI labs share findings with the cryptographic community.[^cirg-anthropic-lattice-cryptography]

## 相关 / Related

- 原文：[链接](https://cirg.org/statements/1)。 / Original: [link](https://cirg.org/statements/1).
- Topic: [对抗评审与外部证据 / Adversarial review and external evidence](../../topics/adversarial-review-external-evidence.md)
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)

[^cirg-anthropic-lattice-cryptography]: Initial Assessment of Anthropic's Findings on Lattice Cryptography
