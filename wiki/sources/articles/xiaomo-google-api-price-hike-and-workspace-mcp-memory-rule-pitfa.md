---
type: Source
title: "小墨：谷歌 API 涨价与 Workspace MCP 记忆新规避雷"
title_en: "Xiaomo: Google API Price Hike and Workspace MCP/Memory Rule Pitfalls"
description: "帖文提醒谷歌生态用户注意 Gemini API 涨价、2.5 模型强切、Workspace MCP 收编与记忆存储新规。"
description_en: "The post warns Google ecosystem users about Gemini API price hikes, forced 2.5 model cutover, Workspace MCP consolidation, and new memory-storage rules."
resource: https://x.com/xiaomovps/status/2127029057632227685
tags: [google, gemini, api-pricing, workspace, mcp, agent-memory, account-risk]
sources:
  - id: xiaomo-google-api-hike-workspace-mcp-memory
    resource: https://x.com/xiaomovps/status/2127029057632227685
    title: "Xiaomo: Google API Price Hike and Workspace MCP/Memory Rule Pitfalls"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T08:29:46+08:00
---

# 小墨：谷歌 API 涨价与 Workspace MCP 记忆新规避雷

*Xiaomo: Google API Price Hike and Workspace MCP/Memory Rule Pitfalls*

帖文称，谷歌近期在会员、API 与 Workspace 条款上连续收紧：黑五后部分 Pro 账号在 AGY 终端卡在初始额度，Neon 灰掉，第三方壳子还可能导致封号；同时 Gemini 4 将涨价，2.5 老模型会被强切，Workspace 的 MCP、邮箱/网盘/日历接口和衍生记忆也新增限制。[^xiaomo-google-api-hike-workspace-mcp-memory]

According to the post, Google has recently tightened rules across memberships, APIs, and Workspace: some Pro accounts are stuck at initial quota in the AGY terminal after Black Friday, Neon is greyed out, and third-party shells may trigger bans; meanwhile Gemini 4 will become more expensive, legacy 2.5 models will be forcibly rerouted, and Workspace MCP, mailbox/drive/calendar access, and derived memory face new restrictions.[^xiaomo-google-api-hike-workspace-mcp-memory]

## 摘要 / Summary

- 帖文称，12 月 1 日起 Gemini 4 标准档输入从 2 美元涨到 4 美元每百万 Token，含思考输出从 10 美元涨到 20 美元，缓存和 Batch 也同步翻倍。[^xiaomo-google-api-hike-workspace-mcp-memory]
- The post says that from December 1, Gemini 4 standard-tier input will rise from $2 to $4 per million tokens, output including thinking will double from $10 to $20, and caching and Batch will also double.[^xiaomo-google-api-hike-workspace-mcp-memory]
- 帖文称，同日 gemini-2.5-pro 和 2.5-flash 请求会自动转到 3.8-flash 和 3.5-flash-lite，旧代码里的 thinking_budget、temperature、top_p 若未改可能直接报错。[^xiaomo-google-api-hike-workspace-mcp-memory]
- The post says that on the same day, gemini-2.5-pro and 2.5-flash requests will be automatically rerouted to 3.8-flash and 3.5-flash-lite, and legacy code using thinking_budget, temperature, or top_p may fail unless updated.[^xiaomo-google-api-hike-workspace-mcp-memory]
- 帖文称，明年 2 月 1 日起 Workspace 禁止 AI Agent 直连邮箱、网盘和日历的传统 REST 接口，必须改走官方 MCP 或 gwscli，免费档搜邮件一天 500 次就会见底。[^xiaomo-google-api-hike-workspace-mcp-memory]
- The post says that from February 1 next year, Workspace will prohibit AI agents from directly using traditional REST interfaces for email, drive, and calendar, requiring official MCP or gwscli; the free tier's 5,000 daily credits can be exhausted after 500 email searches.[^xiaomo-google-api-hike-workspace-mcp-memory]
- 帖文称，从谷歌邮箱和网盘提炼的向量索引、记忆库和用户画像存储不得超过 30 天，v1self 端点还砍掉了发邮件权限。[^xiaomo-google-api-hike-workspace-mcp-memory]
- The post says that vector indexes, memory stores, and user profiles derived from Google email and drive must not be stored for more than 30 days, and the v1self endpoint has removed email-sending permission.[^xiaomo-google-api-hike-workspace-mcp-memory]
- 帖文建议先排查项目里写死的 2.5 老模型和旧参数，日常开发优先使用官方 AGY 的 20 美元会员额度，不要把个人会员绑进非官方工具。[^xiaomo-google-api-hike-workspace-mcp-memory]
- The post advises checking projects for hard-coded 2.5 models and old parameters, preferring the official AGY $20 membership quota for daily coding, and avoiding linking personal memberships to unofficial tools.[^xiaomo-google-api-hike-workspace-mcp-memory]
- 帖文建议个人 Agent 的核心知识库和长期记忆保留在本地 Markdown 与 Obsidian 中，以防接口和价格变化。[^xiaomo-google-api-hike-workspace-mcp-memory]
- The post suggests keeping a personal agent's core knowledge base and long-term memory in local Markdown and Obsidian to guard against changing APIs and prices.[^xiaomo-google-api-hike-workspace-mcp-memory]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2127029057632227685)。 / Original: [link](https://x.com/xiaomovps/status/2127029057632227685).
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [个人 Agent 云环境的备份、隔离与定时检查 / Personal-agent cloud env: backup, isolation, and schedule checks](../../topics/personal-agent-cloud-env-pitfalls.md)
- Topic: [Agent 进收件箱 / Agents in the inbox](../../topics/agent-in-inbox.md)

[^xiaomo-google-api-hike-workspace-mcp-memory]: Xiaomo: Google API Price Hike and Workspace MCP/Memory Rule Pitfalls
