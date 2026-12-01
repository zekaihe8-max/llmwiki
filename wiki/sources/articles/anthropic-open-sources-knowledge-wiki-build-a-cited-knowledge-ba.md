---
type: Source
title: "Anthropic 开源 knowledge-wiki：文档读一次做成带来源知识库"
title_en: "Anthropic open-sources knowledge-wiki: build a cited knowledge base once and query it cheaply"
description: "帖文称 Anthropic 开源 knowledge-wiki，将文档一次蒸馏为带来源的 Markdown 知识库，使 Haiku 查询接近 Sonnet 搜原文且成本约为其 1/15。"
description_en: "The post says Anthropic open-sourced knowledge-wiki, distilling documents once into a cited Markdown knowledge base so Haiku queries approach Sonnet original-document search at about 1/15 the cost."
resource: https://x.com/shao__meng/status/2127209253597519903
tags: [agents, knowledge-base, anthropic, claude, evaluation]
sources:
  - id: anthropic-knowledge-wiki
    resource: https://x.com/shao__meng/status/2127209253597519903
    title: "Anthropic open-sources knowledge-wiki: build a cited knowledge base once and query it cheaply"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-01T08:36:25+08:00
---

# Anthropic 开源 knowledge-wiki：文档读一次做成带来源知识库

*Anthropic open-sources knowledge-wiki: build a cited knowledge base once and query it cheaply*

帖文称，Anthropic 开源 knowledge-wiki，用于 Agent 反复回答同一批文档时避免每次从原文重新搜索。系统把语料一次读入，蒸馏成 Claude Managed Agents 记忆库里的 Markdown 知识库，之后提问只挂载知识库，并要求每条事实带来源。评测中，Haiku 查知识库得分接近 Sonnet 搜原文，但单次成本约为后者的 1/15。[^anthropic-knowledge-wiki]

The post says Anthropic open-sourced knowledge-wiki for agents repeatedly answering questions over the same documents without searching the originals each time. The system reads the corpus once, distills it into a Markdown knowledge base in Claude Managed Agents memory, and later questions query only that knowledge base with citations. In evaluation, Haiku querying the knowledge base scored close to Sonnet searching original documents while costing about 1/15 as much.[^anthropic-knowledge-wiki]

## 摘要 / Summary

- 构建流程：文档按批次并行抽取实体、关系、指标和未决问题，协调者、分析者和整理者依次补缺口、核对并合并；查询阶段只读知识库，不能写入。[^anthropic-knowledge-wiki]
- Build flow: documents are extracted in parallel batches into entities, relations, metrics, and open questions; coordinator, analyst, and organizer agents fill gaps, verify, and merge; query mode is read-only and cannot write.[^anthropic-knowledge-wiki]
- 来源格式：页面是带 YAML 头的 Markdown，用维基链接连接；每条事实保留 [source | as-of] 出处，冲突会标出来，被取代数字记录有效期而不删除。[^anthropic-knowledge-wiki]
- Citation format: pages are Markdown with YAML front matter and wiki links; each fact keeps a [source | as-of] citation, conflicts are marked, and superseded numbers retain validity periods instead of being deleted.[^anthropic-knowledge-wiki]
- 示例语料：使用 2024 年 Squarespace 被 Permira 私有化的公开 SEC 文件和两份合成内部材料；不同口径的 FY2023 EBITDA 不被合并。[^anthropic-knowledge-wiki]
- Example corpus: it uses public SEC filings from the 2024 Squarespace take-private by Permira plus two synthetic internal memos; FY2023 EBITDA figures under different definitions are not merged.[^anthropic-knowledge-wiki]
- 评测结果：Haiku 查知识库得 91.9 分、单次约 0.0056 美元；Sonnet 搜原文得 92.8 分、单次约 0.086 美元，成本约 1/15。[^anthropic-knowledge-wiki]
- Evaluation: Haiku querying the knowledge base scored 91.9 at about $0.0056 per query; Sonnet searching original documents scored 92.8 at about $0.086, making the former roughly 1/15 the cost.[^anthropic-knowledge-wiki]
- 适用边界：更适合文档不常变、问题反复出现的场景；共享页面并行写入时最忙实体页约 5% 行可能丢内容，且仍可能漏掉库内已有事实。[^anthropic-knowledge-wiki]
- Boundaries: it fits stable documents with recurring questions; concurrent writes to shared pages may lose about 5% of lines on the busiest entity page, and answers may still miss facts already in the library.[^anthropic-knowledge-wiki]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2127209253597519903)。 / Original: [link](https://x.com/shao__meng/status/2127209253597519903).
- Topic: [LLM 维护的 wiki / LLM-maintained wiki](../../topics/llm-maintained-wiki.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [跨 Agent 统一资源库 / Unified cross-agent resource library](../../topics/unified-agent-resource-library.md)

[^anthropic-knowledge-wiki]: Anthropic open-sources knowledge-wiki: build a cited knowledge base once and query it cheaply
