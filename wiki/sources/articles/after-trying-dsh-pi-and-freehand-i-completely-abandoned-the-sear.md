---
type: Source
title: "看完 DSH、Pi 与 Freehand 后，彻底放弃全能 Harness"
title_en: "After Trying DSH, Pi, and Freehand, I Completely Abandoned the Search for an All-in-One Harness"
description: "帖文称作者按场景拆分工具：DSH 做长流程工作台，Pi 做高频编码与省额度主力，Freehand 放入隔离容器做顶模实验。"
description_en: "The post claims the author splits tools by scenario: DSH for long-form workflows, Pi for frequent coding and token savings, and Freehand as an isolated frontier-model experiment."
resource: https://x.com/xiaomovps/status/2129513931110822351
tags: [agent-harness, ai-agents, coding-agents, token-budget]
sources:
  - id: 536475875dfdd53a
    resource: https://x.com/xiaomovps/status/2129513931110822351
    title: "After Trying DSH, Pi, and Freehand, I Completely Abandoned the Search for an All-in-One Harness"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:08:41+08:00
---

# 看完 DSH、Pi 与 Freehand 后，彻底放弃全能 Harness

*After Trying DSH, Pi, and Freehand, I Completely Abandoned the Search for an All-in-One Harness*

帖文称，作者在分别使用 DSH、Pi 和微软 Freehand 后，不再追求用一个开源 Harness 包揽所有任务，而是按场景分工：DSH 负责长流程办公和内容工作台，Pi 负责高频编码与省额度，Freehand 只放进隔离环境里作为顶模实验工具。[^536475875dfdd53a]

The post says that after trying DSH, Pi, and Microsoft's Freehand, the author no longer looks for one open-source harness to do everything, instead assigning roles by scenario: DSH for long-form office and content workbenches, Pi for frequent coding and budget control, and Freehand as an isolated frontier-model experiment.[^536475875dfdd53a]

## 摘要 / Summary

- 帖文称，DSH 被作者搭成自媒体工作台，依赖 Cordis 插件体系，并结合 ModSearch、dsh-media-desk、dsh-guizang-design 等能力；文中还提到 v0.2.3-alpha.4 把飞书、QQ、Telegram 机器人与会话续跑做成官方实验性插件。[^536475875dfdd53a]
- The post says the author turned DSH into a self-media workbench based on the Cordis plugin system, combining tools such as ModSearch, dsh-media-desk, and dsh-guizang-design; it also mentions v0.2.3-alpha.4 adding experimental official plugins for Feishu, QQ, Telegram bots, and session resumption.[^536475875dfdd53a]
- 帖文称，微软基准中 DSH 挂着 34 个内置工具，喂顶级海外模型时单题均价为 12.76 美元；但作者认为它配国产高性价比模型做内容整理、定时任务或仓库自动化仍有优势。[^536475875dfdd53a]
- The post says Microsoft's benchmark showed DSH with 34 built-in tools costing $12.76 per question on average with top overseas models; nevertheless, the author thinks it still works well with cost-effective Chinese models for content organization, scheduled tasks, or repository automation.[^536475875dfdd53a]
- 帖文称，Pi 约 1.2K tokens 提示词加 4 个基础工具（read、write、edit、bash），在微软 10 组顶模测试中单题均价 4.49 美元、跑分比 DSH 更高，因此适合高频写代码、测本地量化模型和盯 Token 账单。[^536475875dfdd53a]
- The post says Pi uses about 1.2K tokens of prompt plus four basic tools—read, write, edit, and bash—and in Microsoft's 10-model test had an average cost of $4.49 per question and a higher score than DSH, making it suitable for frequent coding, testing local quantized models, and watching token bills.[^536475875dfdd53a]
- 帖文称，Freehand 只保留 1 个 bash，把超时和 transcript.json 剪裁交给模型，10 组测试均分 63.2%、成本降到 3.23 美元；但它是 Alpha 版、零沙盒、不弹确认，作者建议只在 Docker 容器中跑难啃的工程任务。[^536475875dfdd53a]
- The post says Freehand keeps only one bash tool and delegates timeout handling and transcript.json trimming to the model, achieving a 63.2% average over 10 tests and reducing cost to $3.23; however, it is Alpha, has zero sandbox and no confirmation prompts, so the author suggests running hard engineering tasks only inside Docker containers.[^536475875dfdd53a]
- 帖文总结称，不要拿同一个 Harness 硬扛所有场景：低门槛生态活交给 DSH，高频写代码和省额度交给 Pi，极端极简的 Freehand 作为专项实验工具。[^536475875dfdd53a]
- The post concludes that one harness should not be forced to handle every scenario: low-barrier ecosystem work goes to DSH, high-frequency coding and cost saving go to Pi, and the extremely minimal Freehand is treated as a specialized experimental tool.[^536475875dfdd53a]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129513931110822351)。 / Original: [link](https://x.com/xiaomovps/status/2129513931110822351).
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)
- Topic: [多 Harness 路由基建 ≠ 个人助手派活 / Multi-harness routing infra ≠ personal-assistant dispatch](../../topics/multi-harness-router-vs-personal-dispatch.md)
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [精简核心与社区扩展 / Minimal core and community extensions](../../topics/minimal-core-community-extensions.md)

[^536475875dfdd53a]: After Trying DSH, Pi, and Freehand, I Completely Abandoned the Search for an All-in-One Harness
