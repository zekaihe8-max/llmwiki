---
type: Source
title: "先算单测拦回归数，再删贡献最低的单测"
title_en: "Count regressions caught by each unit test, then delete the lowest-contribution tests"
description: "帖文建议先让 Agent 统计每个单元测试拦截的 Bug 回归次数，再移除贡献率最低的测试，并转发了关于是否应清理全部 AI 生成单元测试的提问。"
description_en: "The post suggests first having an Agent count how many bug regressions each unit test catches, then removing the lowest-contribution tests, and reshares a question about whether all AI-generated unit tests should be cleaned up."
resource: https://x.com/yetone/status/2129860558287757683
tags: [agents, unit-testing, ai-code, regression-testing]
sources:
  - id: yetone-unit-test-regression-contribution
    resource: https://x.com/yetone/status/2129860558287757683
    title: "Count regressions caught by each unit test, then delete the lowest-contribution tests"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T19:49:29+08:00
---

# 先算单测拦回归数，再删贡献最低的单测

*Count regressions caught by each unit test, then delete the lowest-contribution tests*

「帖文称」应先让 Agent 统计每个单元测试的贡献率，即它帮你拦住了多少次 Bug 回归，随后清理掉贡献率最低的单元测试；帖文还转发了 supezen 关于是否应清理项目中全部 AI 编写的单元测试、不再让 AI 写单元测试的提问。[^yetone-unit-test-regression-contribution]

The post says one should first have an Agent calculate each unit test's contribution rate—how many bug regressions it has caught—then delete the tests with the lowest contribution; it also reshares supezen's question about whether to remove all AI-written unit tests from a project and stop letting AI write unit tests.[^yetone-unit-test-regression-contribution]

## 摘要 / Summary

- yetone 主张先让 Agent 统计每个单元测试拦住的 Bug 回归次数，再删掉贡献率最低的单元测试。[^yetone-unit-test-regression-contribution]
- yetone argues that an Agent should first count how many bug regressions each unit test has caught, then delete the unit tests with the lowest contribution rate.[^yetone-unit-test-regression-contribution]
- 帖文引用 supezen 的提问：是否有人正在清理项目中全部 AI 写的单元测试，并不再让 AI 写单元测试。[^yetone-unit-test-regression-contribution]
- The post quotes supezen asking whether anyone is removing all AI-written unit tests from their project and stopping AI from writing unit tests.[^yetone-unit-test-regression-contribution]
- 消息标注该帖获得 182 个赞、139 个收藏。[^yetone-unit-test-regression-contribution]
- The post is noted to have received 182 likes and 139 bookmarks.[^yetone-unit-test-regression-contribution]
- 讨论聚焦单元测试的边际贡献与 AI 生成测试代码的保留或删除决策。[^yetone-unit-test-regression-contribution]
- The discussion focuses on the marginal contribution of unit tests and whether to retain or delete AI-generated test code.[^yetone-unit-test-regression-contribution]

## 相关 / Related

- 原文：[链接](https://x.com/yetone/status/2129860558287757683)。 / Original: [link](https://x.com/yetone/status/2129860558287757683).
- Topic: [AI 代码与屎山上线双标 / AI code vs messy-code shipping double standard](../../topics/ai-code-vs-messy-code-double-standard.md)
- Topic: [哪些活已放心交给 AI / Tasks confidently handed over to AI](../../topics/tasks-confidently-handed-to-ai.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [先复用再编写 / Reuse before write](../../topics/reuse-before-write.md)

[^yetone-unit-test-regression-contribution]: Count regressions caught by each unit test, then delete the lowest-contribution tests
