---
type: Source
title: "本地 Agent 联网搜索：5 个免费 API 与 MCP 方案"
title_en: "Local Agent Web Search: 5 Free APIs and MCP Solutions"
description: "给本地 Agent 配联网搜索的 5 个免费 API 与 MCP 方案，含 Tavily、Exa、AnySearch、Jina/Firecrawl 与自托管 SearXNG。"
description_en: "Five free APIs and MCP solutions for giving local agents web search, including Tavily, Exa, AnySearch, Jina/Firecrawl, and self-hosted SearXNG."
resource: https://x.com/xiaomovps/status/2129132165900177547
tags: [agents, web-search, mcp, local-agent, free-api]
sources:
  - id: local-agent-search-free-apis-mcp
    resource: https://x.com/xiaomovps/status/2129132165900177547
    title: "Local Agent Web Search: 5 Free APIs and MCP Solutions"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T20:06:11+08:00
---

# 本地 Agent 联网搜索：5 个免费 API 与 MCP 方案

*Local Agent Web Search: 5 Free APIs and MCP Solutions*

「帖文称」给本地 Agent 配联网搜索，可用 Tavily、Exa、AnySearch、Jina Reader/Firecrawl 及自托管 SearXNG 等 5 个免费方案，避免直接抓取 HTML 垃圾占用上下文与额度；文中还提醒 Brave Search 已取消老免费档且需绑卡，Jina 搜索接口现也需 Key，并建议不要一次性装太多搜索 MCP。[^local-agent-search-free-apis-mcp]

The post says local agents can be equipped with web search using five free options—Tavily, Exa, AnySearch, Jina Reader/Firecrawl, and self-hosted SearXNG—avoiding raw HTML that wastes context and quota; it also warns that Brave Search's old free tier is gone and requires a card, Jina search now needs a key, and advises against installing too many search MCPs at once.[^local-agent-search-free-apis-mcp]

## 摘要 / Summary

- Tavily 专门为 Agent 设计，免费层无需绑卡，每月 1,000 积分，官方提供 MCP Server，搜索后自动清洗广告与冗余标签。[^local-agent-search-free-apis-mcp]
- Tavily is built for agents, requires no credit card on the free tier, gives 1,000 credits monthly, offers an official MCP server, and strips ads and redundant tags from search results.[^local-agent-search-free-apis-mcp]
- Exa 主打语义搜索，免费层同样免绑卡，每月送 10 美元额度，轻量搜索约 4 美元一千次，官方也带 MCP。[^local-agent-search-free-apis-mcp]
- Exa focuses on semantic search, requires no credit card on the free tier, provides $10 monthly credit, costs about $4 per 1,000 lightweight searches, and includes an official MCP.[^local-agent-search-free-apis-mcp]
- AnySearch 按天给额度，每天免费 1,000 次，GitHub 或教育邮箱认证后可涨至每天 2,000 次，适合中文技术与金融垂直资料，原生支持 MCP。[^local-agent-search-free-apis-mcp]
- AnySearch grants daily quotas, 1,000 free searches per day, up to 2,000 per day after GitHub or edu email verification, suits Chinese tech and finance verticals, and natively supports MCP.[^local-agent-search-free-apis-mcp]
- Jina Reader 可在任意网址前拼 r.jina.ai 免 Key 转干净 Markdown，免费 Key 送 1,000 万一次性 Token；Firecrawl 免绑卡每月刷新 1,000 免费积分，抓一页扣 1 积分、搜索 10 条扣 2 积分。[^local-agent-search-free-apis-mcp]
- Jina Reader converts any URL to clean Markdown by prefixing r.jina.ai, with a free key granting 10 million one-time tokens; Firecrawl requires no card, refreshes 1,000 free credits monthly, charging 1 credit per page and 2 credits per 10 search results.[^local-agent-search-free-apis-mcp]
- SearXNG 可用 Docker 自托管，聚合 Google、Bing、GitHub、ArXiv 等几十个引擎，开启 JSON 输出并挂社区 MCP 后零成本无限次调用，记录不经过第三方。[^local-agent-search-free-apis-mcp]
- SearXNG can be self-hosted via Docker, aggregates dozens of engines including Google, Bing, GitHub, and ArXiv, and with JSON output plus a community MCP enables zero-cost unlimited calls without third-party logs.[^local-agent-search-free-apis-mcp]
- 文中建议日常只配一个 Tavily 或 Exa 再加 Jina Reader，高频任务再加 AnySearch 或自建 SearXNG，且搜索 MCP 不宜一次性全装，以免占提示词空间并互相打架。[^local-agent-search-free-apis-mcp]
- The post recommends daily use of just Tavily or Exa plus Jina Reader, adding AnySearch or self-hosted SearXNG only for high-frequency tasks, and warns against installing all search MCPs at once to save prompt space and avoid conflicts.[^local-agent-search-free-apis-mcp]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129132165900177547)。 / Original: [link](https://x.com/xiaomovps/status/2129132165900177547).
- Topic: [面向 Agent 的联网搜索重做 / Agent-native web search rebuild](../../topics/agent-native-web-search.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [宽松网页管控下的 Agent Harness 插件 / Agent harness plugins under loose web controls](../../topics/loose-web-agent-harness-plugins.md)

[^local-agent-search-free-apis-mcp]: Local Agent Web Search: 5 Free APIs and MCP Solutions
