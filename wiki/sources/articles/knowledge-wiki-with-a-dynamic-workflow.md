---
type: Source
title: "带动态工作流的知识 wiki"
title_en: "Knowledge wiki with a dynamic workflow"
description: "把一个变化缓慢的语料一次性读入保留出处与冲突的知识 wiki，让小模型以约 1/15 的价格达到接近大模型检索原文的效果。"
description_en: "A knowledge wiki built once from a slow-changing corpus that preserves provenance and conflicts, letting a small model match a larger one at about 1/15 the price."
resource: https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki
tags: [agents, rag, knowledge-base, managed-agents, claude]
sources:
  - id: knowledge-wiki-dynamic-workflow
    resource: https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki
    title: "Knowledge wiki with a dynamic workflow"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T20:10:46+08:00
---

# 带动态工作流的知识 wiki

*Knowledge wiki with a dynamic workflow*

该快速上手项目演示如何把一个变化缓慢的语料一次性读入知识 wiki（存于 Claude Managed Agents 记忆存储的纯 Markdown），之后再从 wiki 作答。每条事实都带出处，文档之间的冲突保持为冲突，被取代的数字也保留为被取代。帖文称，在基准测试中，小模型仅凭 wiki 的回答比直接检索原文的大模型低约 1/15 价格，且比模型自行检索文档高出约 3 分；wiki 平均约 19 美元构建一次（notebook 记录的运行约 16 美元），约 240 个问题后回本。构建过程为一次 Managed Agents 会话运行一个动态工作流。[^knowledge-wiki-dynamic-workflow]

This quickstart shows how to read a slow-changing corpus once into a knowledge wiki (plain markdown in a Claude Managed Agents memory store) and then answer from the wiki, with provenance on every fact, conflicts kept as conflicts, and superseded figures kept as superseded. The article claims that on the benchmark a small model answering from the wiki comes in at about 1/15 the price per answer of a larger model searching raw documents, and about 3 points better than that model searching the documents itself; the wiki costs about $19 to build once (~$16 in the notebook's recorded run) and pays for itself after about 240 questions. The build is a single Managed Agents session running one dynamic workflow.[^knowledge-wiki-dynamic-workflow]

## 摘要 / Summary

- 构建用一个动态工作流：每个文档批次交给抽取器，解析器处理抽取器标记的最大空缺，随后分析器核对归档与文档、组织者整理整份 wiki。[^knowledge-wiki-dynamic-workflow]
- The build uses one dynamic workflow: each batch goes to an extractor, a resolver works the top gaps extractors flag, then analyzers check filings against documents and an organizer tidies the whole wiki.[^knowledge-wiki-dynamic-workflow]
- 你的 agent 以只读方式挂载 wiki，每个问题一个会话，并为每条事实标注引用。[^knowledge-wiki-dynamic-workflow]
- Your agents mount the wiki read-only, one session per question, and cite every fact.[^knowledge-wiki-dynamic-workflow]
- 默认分层 core（8 份归档、2.8 MB 文本）的记录运行耗时 23 分钟、按标价约 16 美元；读取 agent 用 Claude Haiku 5.5，主 agent 与原文基线用 Claude Sonnet 5.5。[^knowledge-wiki-dynamic-workflow]
- The recorded run on the default core tier (8 filings, 2.8 MB of text) took 23 minutes and cost about $16 at list price; reading agents use Claude Haiku 5.5 while the lead agent and raw-documents baseline use Claude Sonnet 5.5.[^knowledge-wiki-dynamic-workflow]
- 存储中单文件上限 100 KB，较大语料上主公司实体页与红旗文件（escalations.md）会更早触及上限而需拆分成链接文件。[^knowledge-wiki-dynamic-workflow]
- A file in the store is capped at 100 KB; on a larger corpus the main company's entity page and the red-flags file (escalations.md) reach that sooner and must be split into linked files.[^knowledge-wiki-dynamic-workflow]
- 由于 agent 直接写入共享页面，最忙的实体页约 5% 的行会互相覆盖而丢失内容；项目为让不同文档的数字汇聚以便标记分歧而接受这一点。[^knowledge-wiki-dynamic-workflow]
- Because agents write straight onto shared pages, about 5% of lines filed to the busiest entity page lose content to overwrites; the project accepts this because a shared page brings figures from different documents together where agents can flag disagreements.[^knowledge-wiki-dynamic-workflow]
- 全部运行在（beta 的）Managed Agents 上，需 Python 3.11+ 与 anthropic Python SDK 2.0+；把 COOKBOOK_DOCS 设为带出处的 .txt 文件夹即可改用你自己的文档。[^knowledge-wiki-dynamic-workflow]
- Everything runs on Managed Agents (beta) and needs Python 3.11+ and the anthropic Python SDK 2.0+; set COOKBOOK_DOCS to a folder of provenance-stamped .txt files to build from your own documents.[^knowledge-wiki-dynamic-workflow]

## 相关 / Related

- 原文：[链接](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki)。 / Original: [link](https://github.com/anthropics/claude-quickstarts/tree/main/managed-agents/knowledge-wiki).
- Topic: [LLM 维护的 wiki / LLM-maintained wiki](../../topics/llm-maintained-wiki.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [跨 Agent 统一资源库 / Unified cross-agent resource library](../../topics/unified-agent-resource-library.md)
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)

[^knowledge-wiki-dynamic-workflow]: Knowledge wiki with a dynamic workflow
