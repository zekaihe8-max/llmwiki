---
type: Source
title: "Anthropic 开源 Knowledge Wiki：先编后查的纯 Markdown 知识库"
title_en: "Anthropic Open-Sources Knowledge Wiki: Compile-Then-Query Markdown KB"
description: "帖文称 Anthropic 在 claude-quickstarts 开源 Knowledge Wiki，把反复翻找原始文档改为先编译成纯 Markdown 知识库再只读查询，用便宜模型查库逼近贵模型直搜原文，成本约降到 1/15。"
description_en: "Per the post, Anthropic open-sources Knowledge Wiki in claude-quickstarts, replacing repeated raw-doc searches with a compiled read-only Markdown KB where a cheaper model's lookups approach a pricier model's direct search at roughly 1/15 the cost."
resource: https://x.com/0xLogicrw/status/2128733443836260443
tags: [agents, knowledge-base, context-engineering, anthropic, cost-efficiency]
sources:
  - id: anthropic-open-source-knowledge-wiki
    resource: https://x.com/0xLogicrw/status/2128733443836260443
    title: "Anthropic Open-Sources Knowledge Wiki: Compile-Then-Query Markdown KB"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:10:29+08:00
---

# Anthropic 开源 Knowledge Wiki：先编后查的纯 Markdown 知识库

*Anthropic Open-Sources Knowledge Wiki: Compile-Then-Query Markdown KB*

帖文称，Anthropic 在其官方示例库 claude-quickstarts 开源了 Knowledge Wiki 方案：不再让智能体每次提问都重新翻找原始文档，而是先编译成纯 Markdown 知识库，再反复只读查询。文中给出的基准与成本数字均属帖文主张，尚待独立核实。[^anthropic-open-source-knowledge-wiki]

Per the post, Anthropic has open-sourced a Knowledge Wiki approach in its official claude-quickstarts repo: instead of re-searching raw documents on every question, it first compiles them into a pure Markdown knowledge base for repeated read-only queries. The benchmark and cost figures cited are the post's claims and remain independently unverified.[^anthropic-open-source-knowledge-wiki]

## 摘要 / Summary

- 帖文称基准测试以建站平台 Squarespace 退市私有化的公开文件为对象（21 题跑 27 轮、满分 100），轻量的 Claude Haiku 5.5 查库得 91.9 分，逼近 Claude Sonnet 5.5 直搜原文的 92.8 分，且比 Haiku 5.5 自己翻原文高出 3 分。[^anthropic-open-source-knowledge-wiki]
- Per the post, the benchmark uses public filings on Squarespace's delisting/privatization (21 questions over 27 rounds, out of 100): lightweight Claude Haiku 5.5 querying the KB scored 91.9, approaching Claude Sonnet 5.5's 92.8 via direct raw-doc search, and 3 points above Haiku 5.5 reading the originals itself.[^anthropic-open-source-knowledge-wiki]
- 帖文称单次问答成本约降到 1/15：按 API 标价，Haiku 5.5 查库单次约 0.0056 美元，Sonnet 5.5 翻原文约 0.086 美元；前期建库平均约 19 美元，按基准约问满 240 个问题即可回本。[^anthropic-open-source-knowledge-wiki]
- Per the post, single-query cost drops to about 1/15: at list API prices, a Haiku 5.5 lookup runs ~$0.0056 versus ~$0.086 for Sonnet 5.5 reading originals; the library costs ~$19 on average to build, breaking even after roughly 240 questions per the benchmark.[^anthropic-open-source-knowledge-wiki]
- 帖文称方案跑在云端托管的 Claude Managed Agents 上，整次建库在单个会话内完成：由 Claude Sonnet 5.5 当主智能体现场编排动态工作流，实际读文档与写库交给 Claude Haiku 5.5，依次跑分批并行抽取、定向补缺、回原文核对风险与整理索引。[^anthropic-open-source-knowledge-wiki]
- Per the post, the approach runs on cloud-hosted Claude Managed Agents with the whole build done in a single session: Claude Sonnet 5.5 acts as the main agent orchestrating a dynamic workflow on the fly, while Claude Haiku 5.5 does the actual reading and writing across batched parallel extraction, targeted gap-filling, risk-checking against originals, and index building.[^anthropic-open-source-knowledge-wiki]
- 帖文称知识库以双向链接串联实体、每条事实带出处与截至日期；旧数字被后续文件推翻时旧值标注失效时间留痕，两份文件口径冲突时同时记下两边出处，不做平均也不擅自选边。[^anthropic-open-source-knowledge-wiki]
- Per the post, the KB links entities with bidirectional links and tags each fact with a source and as-of date; when later files overturn old figures the old values are marked invalidated but retained, and when two files conflict both sources are recorded without averaging or taking sides.[^anthropic-open-source-knowledge-wiki]
- 帖文称日常问答采用一问一新会话并只读挂载，以防推理误判污染底库，库里没有就直接拒答；这种先编后查适合并购尽调、法务取证和产品文档等变动慢、反复查的资料。[^anthropic-open-source-knowledge-wiki]
- Per the post, day-to-day Q&A uses one fresh read-only-mounted session per question to prevent inference errors from polluting the base and refuses to answer when the KB lacks the fact; this compile-then-query approach suits slow-changing, repeatedly queried material like M&A due diligence, legal forensics, and product docs.[^anthropic-open-source-knowledge-wiki]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2128733443836260443)。 / Original: [link](https://x.com/0xLogicrw/status/2128733443836260443).
- Topic: [LLM 维护的 wiki / LLM-maintained wiki](../../topics/llm-maintained-wiki.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)

[^anthropic-open-source-knowledge-wiki]: Anthropic Open-Sources Knowledge Wiki: Compile-Then-Query Markdown KB
