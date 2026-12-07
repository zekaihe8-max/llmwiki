---
type: Source
title: "评测：MiniMax M4 指数 47 追平 Kimi K3.1 Pro，每任务成本不足其半"
title_en: "Review: MiniMax M4 Matches Kimi K3.1 Pro at 47 on the Index, at Less Than Half the Cost per Task"
description: "帖文称，MiniMax M4 以不到 Kimi K3.1 Pro 一半的每任务成本取得并列最高的智能指数 47 分，但回答的问题比例明显降低。"
description_en: "According to the post, MiniMax M4 matches the top Intelligence Index score of 47 at under half of Kimi K3.1 Pro's cost per task, yet answers a notably smaller share of questions."
resource: https://x.com/ArtificialAnlys/status/2128949346867843393
tags: [evaluation, benchmark, minimax, pricing]
sources:
  - id: minimax-m4-aa-evaluation
    resource: https://x.com/ArtificialAnlys/status/2128949346867843393
    title: "Review: MiniMax M4 Matches Kimi K3.1 Pro at 47 on the Index, at Less Than Half the Cost per Task"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T08:22:03+08:00
---

# 评测：MiniMax M4 指数 47 追平 Kimi K3.1 Pro，每任务成本不足其半

*Review: MiniMax M4 Matches Kimi K3.1 Pro at 47 on the Index, at Less Than Half the Cost per Task*

帖文称，Artificial Analysis 对新旗舰 MiniMax M4 的评测显示：该模型在最高推理强度下于其智能指数得 47 分，较 M3 的 19 分提升 28 分，与 Kimi K3.1 Pro（max）并列已评测中国实验室模型的最高分，而每任务成本不到后者一半。帖文称 M4 发布时为闭权重，MiniMax 计划在内部与第三方安全评估完成后释出权重，尚未公布许可。[^minimax-m4-aa-evaluation]

Artificial Analysis reports that, at maximum reasoning effort, its new flagship MiniMax M4 scores 47 on its Intelligence Index, a 28-point gain over M3 that ties it with Kimi K3.1 Pro (max) for the top score among the Chinese-lab models evaluated, while costing less than half as much per task. The post says M4 launched with closed weights and that MiniMax plans to release them after internal and third-party safety evaluations, with no license announced yet.[^minimax-m4-aa-evaluation]

## 摘要 / Summary

- 智能指数在最高推理强度下从 M3 的 19 分升至 47 分；终端任务提升最大：Terminal-Bench 4.1 从 2% 升至 56%，Terminal-Bench-Science 从不足 1% 升至 43%，但 Terminal-Bench 4.1 仍不及 Kimi K3.1 Pro（max）的 68%。[^minimax-m4-aa-evaluation]
- At maximum reasoning effort, the Intelligence Index rose from 19 for M3 to 47. The largest gains were on terminal tasks: Terminal-Bench 4.1 climbed from 2% to 56% and Terminal-Bench-Science from under 1% to 43%. Terminal-Bench 4.1 still trailed Kimi K3.1 Pro (max) at 68% versus 56%.[^minimax-m4-aa-evaluation]
- 帖文称 MiniMax M4 的仓库级编码较强：FrontierCode-AA 2.0 得 33%，高于 GLM-5.4（max，28%）、Qwen4 Max（xhigh，26%）和 Kimi K3.1 Pro（max，25%）。[^minimax-m4-aa-evaluation]
- The post says MiniMax M4 has strong repository coding: it scores 33% on FrontierCode-AA 2.0, ahead of GLM-5.4 (max, 28%), Qwen4 Max (xhigh, 26%) and Kimi K3.1 Pro (max, 25%).[^minimax-m4-aa-evaluation]
- 帖文称 MiniMax M4 每任务成本 1.74 美元，低于 Kimi K3.1 Pro 的 3.68 美元（M3 为 1.29 美元），尽管其输出 token 约为 Kimi 的两倍（149k 对 72k）。[^minimax-m4-aa-evaluation]
- MiniMax M4 costs $1.74 per task versus $3.68 for Kimi K3.1 Pro ($1.29 for M3), even though it generates about twice as many output tokens (149k vs. 72k).[^minimax-m4-aa-evaluation]
- 定价为每百万输入 token 0.80 美元、每百万缓存输入 token 0.05 美元、每百万输出 token 3.10 美元；Kimi 对应价格分别为 10 美元和 0.20 美元（缓存输入）。[^minimax-m4-aa-evaluation]
- Pricing is $0.80 per million input tokens, $0.05 per million cached input tokens and $3.10 per million output tokens. Kimi charges $10 and $0.20 for output and cached input tokens, respectively.[^minimax-m4-aa-evaluation]
- AA-Omniscience 得分从 −6 升至 16，但代价是回答比例从 98% 降至 67%、准确率从 45% 微降至 41%；帖文称幻觉率从 91% 降至 42%。[^minimax-m4-aa-evaluation]
- MiniMax M4's AA-Omniscience score rises from −6 to 16, but it answers 67% of questions, down from 98% for M3, and accuracy slips from 45% to 41%. The post says the hallucination rate falls from 91% to 42%.[^minimax-m4-aa-evaluation]
- M4 为 MoE 模型，总参数 2.74T、每 token 激活 66B（M3 为 428B / 23B），68 层注意力全部采用 MiniMax 新稀疏注意力机制，上下文窗口 1M token，支持文本与图像输入、文本输出；可通过 MiniMax API、M Plan 和 MiniMax Code 使用。[^minimax-m4-aa-evaluation]
- M4 is a mixture-of-experts model with 2.74T total parameters and 66B active per token (M3: 428B / 23B). It uses MiniMax's new sparse attention across all 68 attention layers, has a 1M-token context window, and accepts text and image input with text output. It is available via the MiniMax API, M Plan and MiniMax Code.[^minimax-m4-aa-evaluation]

## 相关 / Related

- 原文：[链接](https://x.com/ArtificialAnlys/status/2128949346867843393)。 / Original: [link](https://x.com/ArtificialAnlys/status/2128949346867843393).
- Topic: [信任公开榜前先审质量 / Scrutinize public-benchmark quality before trusting](../../topics/public-benchmark-quality-scrutiny.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)
- Topic: [开放权重前沿模型 / Open-weight frontier models](../../topics/open-weight-frontier-models.md)

[^minimax-m4-aa-evaluation]: Review: MiniMax M4 Matches Kimi K3.1 Pro at 47 on the Index, at Less Than Half the Cost per Task
