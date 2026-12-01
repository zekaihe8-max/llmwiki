---
type: Source
title: "我们必须为前沿踩下节奏（第二篇）"
title_en: "We Must Pace the Frontier, Part 2"
description: "Dario Amodei 提出前沿 AI 立法的五项原则，并说明 Anthropic 已单方面率先落地其中的驻场评估员一步。"
description_en: "Dario Amodei proposes five principles for frontier AI legislation, and notes that Anthropic has voluntarily committed to and started the embedded-evaluator step."
resource: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
tags: [ai-policy, ai-safety, frontier-governance, dario-amodei]
sources:
  - id: dario-pace-the-frontier-part-2
    resource: https://darioamodei.com/post/we-must-pace-the-frontier-part-2
    title: "We Must Pace the Frontier, Part 2"
generated:
  by: box-agent/ingest-lint-promotion
  at: 2026-12-01T08:38:34+08:00
---

# 我们必须为前沿踩下节奏（第二篇）

*We Must Pace the Frontier, Part 2*

Dario Amodei 在《We Must Pace the Frontier, Part 2》中提出一份前沿 AI 立法的初步提纲，聚焦五项原则：风险评估要求、测试与审计、驻场评估员（拥有近似员工的访问权限）、防止完全递归自我改进（full RSI）的速度上限，以及为前沿踩下节奏（pacing the frontier）。他主张，AI 的风险并非掷骰子般固定的概率，而是取决于建设者与治理者如何选择，因此问题不只是要不要建 AI，更是如何建。帖文称，Anthropic 所走的「向上竞速」（Race to the Top）理论至今未变，但一切都在加速，AI 正在一个又一个领域超越人类能力；在旅程中最凶险的一段，不仅要方向正确，还要放慢到足以安全通过。他认为不应停止或暂停 AI 开发，但 Anthropic 已自愿且单方面承诺落实其中的驻场评估员一步。[^dario-pace-the-frontier-part-2]

In "We Must Pace the Frontier, Part 2," Dario Amodei offers an early outline of possible frontier AI legislation centered on five principles: risk assessment requirements, testing and auditing, embedded evaluators with roughly employee-like access, a speed limit to prevent full recursive self-improvement (full RSI), and pacing the frontier. He argues that AI's risks are not a fixed probability like rolling cosmic dice but depend on the choices of those who build AI and the societies that govern it, so the question is not only whether to build AI but how. The post says Anthropic's "Race to the Top" theory of change remains the same, but that everything is now happening faster as AI surpasses human capabilities domain after domain, so through the most treacherous stretch of the journey the field must not only steer in the right direction but also slow down enough to navigate safely. While maintaining that stopping or pausing AI development would be both infeasible and undesirable, he notes that Anthropic has voluntarily and unilaterally committed to the embedded-evaluator step.[^dario-pace-the-frontier-part-2]

## 摘要 / Summary

- 帖文把立法五项原则中的第一项定为风险评估要求：这些要求应同时覆盖 AI 公司内部模型的训练与部署，而不只针对对外发布的模型，因为内部模型同样可能引发对齐事故，或被盗用滥用；公司每次开始训练或内部部署新的前沿模型时，都应完成涵盖对齐、监控与安全风险的风险评估，并公开归因于该模型的严重事故，敏感信息则交给独立评估员或监管方。[^dario-pace-the-frontier-part-2]
- The first of the five legislative principles is risk assessment requirements, which should extend to the training and internal deployment of models inside AI companies, not just public releases, since internal models can cause alignment incidents or be stolen and misused just as easily; companies should complete assessments covering alignment, monitoring, and security risks each time they begin training or internally deploying a new frontier model, publicly disclose serious incidents attributed to it, and share sensitive information with independent evaluators and/or regulators.[^dario-pace-the-frontier-part-2]
- 第二项是测试与审计：前沿模型须接受政府机构或其授权第三方的严格强制测试，聚焦生物、网络、失控等国家安全风险；政府应有权阻止带来不可接受风险的商业发布，以及内部的模型训练或部署，但决定须经过明确界定的行政程序，避免任意、秘密的裁量；针对模型权重与算法秘密保护的对抗性红队测试也应包含在内，因为这两者被盗会带来国家安全风险。[^dario-pace-the-frontier-part-2]
- The second principle, testing and auditing, would subject frontier models to rigorous mandatory testing by government agencies and/or third parties they license, targeting risks such as biology, cybersecurity, and loss of control; the government should be able to block commercial releases and internal training or deployments that pose unacceptable risk, subject to a well-defined administrative process to avoid arbitrary, secretive judgment calls, and the testing should include red teaming of companies' protection of model weights and algorithmic secrets, whose theft poses national security risks.[^dario-pace-the-frontier-part-2]
- 第三项要求所有前沿 AI 公司给予驻场评估员近似员工的访问权限，由其独立评估公司的安全实践与风险控制是否充分、是否如其所述运行；帖文称，没有这一措施，公众就难以信任 AI 公司的安全说法，并建议借鉴具有类似法定职能的银行监管。Anthropic 已自愿且单方面承诺落实这一步，并称已开始与驻场评估员合作；帖文还提到，白宫《超级智能协定》（White House Accord on Super Intelligence）在行业内倡导了类似做法。[^dario-pace-the-frontier-part-2]
- The third principle requires all frontier AI companies to give embedded evaluators roughly employee-like access so they can independently assess whether safety practices and risk controls are adequate and operate as described; the post says that without this it is hard for the public to trust what AI companies say about safety, and suggests policymakers take inspiration from bank supervision, which has similar legally mandated functions. Anthropic has voluntarily and unilaterally committed to this step, saying it has already begun working with embedded evaluators, and the post notes that the White House Accord on Super Intelligence has advocated a similar practice within the industry.[^dario-pace-the-frontier-part-2]
- 第四项防止完全递归自我改进（full RSI）的速度上限，把 RSI 看成光谱而非非此即彼：一端是已在用模型改进芯片运算或过滤数据等日常工作，另一端是模型在无人理解与干预下自主建造下一代。帖文认为后者（full RSI）目前尚未做到，但可能不久就会出现，任何公司都不该这样做；一条可行的划线办法是设置等待期，立法建议先从 60 到 90 天起，合格监管机构可再显著加长，期间能力显著更强的前沿模型不得用于提升未来前沿模型的能力，对齐、安保与安全测试例外须严格收窄以防被钻空子。Anthropic 自愿试验是训完每个推进前沿的模型后头 14 天，不用它去做提升下一代能力的研究，安全和对齐工作除外；这比上文 60 天以上的建议短得多，但仍能打断最紧的自我改进闭环。[^dario-pace-the-frontier-part-2]
- The fourth principle, a speed limit to prevent full recursive self-improvement (full RSI), treats RSI as a spectrum rather than a binary: at one end, companies already use models for mundane work such as improving chip math or filtering data; at the other, a model would autonomously build its successor with no human intervention or understanding. The post says AI cannot yet do that latter feat (full RSI) but may soon be able to, and that no company should; a promising way to draw the line is a waiting period, suggested in legislation at perhaps 60 to 90 days at first, with a qualified agency able to lengthen it substantially, during which a significantly more capable frontier model may not be used to enhance future frontier models, with narrowly scoped exceptions for alignment, security, and safety testing so they cannot be gamed. Anthropic's voluntary experiment is that for the first 14 days after training each model that advances the frontier, it will not apply that model to research aimed at improving future model capabilities, safety and alignment work excepted; this is much shorter than the 60-plus-day proposal but still breaks the tightest self-improvement loop.[^dario-pace-the-frontier-part-2]
- 第五项为前沿踩下节奏：Anthropic 把下一代模型预训练从 11 月推迟到 1 月，至少六周，主要用来加强权重安保和对齐，若到 1 月仍不满意还会再延；官方写这不是因为已经出事。近期已从强化学习、预训练和推理等能力团队调走数十人，眼下还要再调超过 100 人去做对齐、安保、监测和防护，其中有几位资深主管。Amodei 不主张停止或暂停 AI 开发，但认为这些步骤长期要靠立法约束每一家前沿公司才有效。[^dario-pace-the-frontier-part-2]
- The fifth principle is pacing the frontier: Anthropic delayed pretraining of its next model by at least six weeks, from November to January, primarily to improve weight security and alignment, and will extend the delay if it is not satisfied by January; the post says this was not due to an incident. In recent months it moved dozens of staff, mainly from reinforcement learning, pretraining, and inference, to alignment, security, monitoring, and safeguards, and is now moving over 100 more, including several senior capability leads. Amodei does not call for stopping or pausing AI development, but holds that these steps will work in the long run only if legislation binds every frontier company.[^dario-pace-the-frontier-part-2]

## 相关 / Related

- 原文：[We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)。 / Original: [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2).
- Topic: [为前沿踩下节奏的立法原则 / Legislative principles for pacing the frontier](../../topics/pacing-the-frontier-legislation.md)
- Topic: [驻场第三方评估 / Embedded third-party evals](../../topics/embedded-third-party-evals.md)

[^dario-pace-the-frontier-part-2]: We Must Pace the Frontier, Part 2
