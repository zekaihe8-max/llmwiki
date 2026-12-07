---
type: Source
title: "顶级 Agent 团队都在给智能体删工具：微软 Freehand 只留一个 Bash"
title_en: "Top Agent Teams Are Removing Tools from Agents: Microsoft Freehand Keeps Only One Bash"
description: "帖文称微软 Freehand 等顶级团队通过给 Agent 砍掉大量专用工具、只保留 Bash 等基础命令，反而提升成功率并大幅降低 Token 消耗。"
description_en: "The post claims that top teams such as Microsoft Freehand improved success rates and sharply reduced token consumption by removing most specialized tools from Agents and keeping only basic commands like Bash."
resource: https://x.com/xiaomovps/status/2129848610422685709
tags: [agents, tool-reduction, microsoft-freehand, bash, token-efficiency]
sources:
  - id: xiaomovps-freehand-delete-tools-industry-review
    resource: https://x.com/xiaomovps/status/2129848610422685709
    title: "Top Agent Teams Are Removing Tools from Agents: Microsoft Freehand Keeps Only One Bash"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T19:55:15+08:00
---

# 顶级 Agent 团队都在给智能体删工具：微软 Freehand 只留一个 Bash

*Top Agent Teams Are Removing Tools from Agents: Microsoft Freehand Keeps Only One Bash*

「帖文称」微软 Freehand 不是孤例，顶级 Agent 团队都在给智能体做减法：微软联合 CMU 论文显示纯 Bash 打赢专用工具目录，Vercel 砍掉 80% 定制工具后 Text-to-SQL 成功率从 80% 升至 100%，Browser Use 1.0 删除约 80% 旧代码和 29 个写死工具只留一个 Python REPL，而微软 12 月 Freehand 论文则指出写死流程对顶模是牢笼，只留一个 Bash 加可编辑历史在 11 组测试中全胜官方 Codex、Claude Code 和 Gemini CLI。[^xiaomovps-freehand-delete-tools-industry-review]

The post claims Microsoft Freehand is not an isolated case—top Agent teams are subtracting tools from agents. A Microsoft-CMU paper shows pure Bash beats specialized tool directories; Vercel cut 80% of custom tools and raised Text-to-SQL success from 80% to 100%; Browser Use 1.0 deleted about 80% of legacy code and 29 hardcoded tools, keeping only one Python REPL; and Microsoft's December Freehand paper argues hardcoded workflows are cages for frontier models, with one Bash plus editable history winning all 11 test groups against official Codex, Claude Code, and Gemini CLI.[^xiaomovps-freehand-delete-tools-industry-review]

## 摘要 / Summary

- 微软联合 CMU 论文《Is Bash All You Need?》称纯 Bash 在 TheAgentCompany 上涨 21.8 到 24.5 个百分点，APEX-Agents 涨 4.8 到 7.4 个百分点，Token 消耗砍掉 19% 到 72%。[^xiaomovps-freehand-delete-tools-industry-review]
- Microsoft-CMU paper "Is Bash All You Need?" claims pure Bash improved TheAgentCompany by 21.8 to 24.5 percentage points and APEX-Agents by 4.8 to 7.4 percentage points, while cutting token consumption by 19% to 72%.[^xiaomovps-freehand-delete-tools-industry-review]
- Vercel 官方博客复盘显示，Text-to-SQL 工具 d0 砍掉 80% 专用工具后，成功率从 80% 提升到 100%，平均耗时从 274.8 秒降到 77.4 秒，Token 省 37%，步骤少 42%。[^xiaomovps-freehand-delete-tools-industry-review]
- Vercel's official blog review shows that after cutting 80% of specialized tools, Text-to-SQL tool d0's success rate rose from 80% to 100%, average time dropped from 274.8s to 77.4s, tokens saved 37%, and steps reduced 42%.[^xiaomovps-freehand-delete-tools-industry-review]
- Browser Use 1.0 删除旧代码库约 80%（约 13.7 万行），清空 29 个写死浏览器点击和表格工具，只留 1 个持久化 Python REPL。[^xiaomovps-freehand-delete-tools-industry-review]
- Browser Use 1.0 deleted about 80% of the legacy codebase (around 137,000 lines), cleared 29 hardcoded browser click and table tools, and kept only one persistent Python REPL.[^xiaomovps-freehand-delete-tools-industry-review]
- 微软 12 月 Freehand 论文（arXiv:2612.02442）称，只留 1 个 Bash 加可自编辑历史，在 11 组测试里全胜官方 Codex、Claude Code 和 Gemini CLI，均分高 5.1 分、成本降 49%。[^xiaomovps-freehand-delete-tools-industry-review]
- Microsoft's December Freehand paper (arXiv:2612.02442) claims keeping only one Bash plus editable history won all 11 test groups against official Codex, Claude Code, and Gemini CLI, with average score 5.1 points higher and cost 49% lower.[^xiaomovps-freehand-delete-tools-industry-review]
- 帖文建议，手头跑顶模时少往 Agent 里堆几十个花哨 MCP 和重复插件，把上下文腾干净、给足基础命令行能力，省钱还更稳；只有跑弱模型或公司强合规不让开 Shell 时，才需要重型工具目录兜底。[^xiaomovps-freehand-delete-tools-industry-review]
- The post suggests that when running top models, avoid stacking dozens of fancy MCPs and duplicate plugins in Agents; clear context and provide basic command-line capability to save money and improve stability—only weak models or strict corporate compliance blocking shell access require heavy tool directories as fallback.[^xiaomovps-freehand-delete-tools-industry-review]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2129848610422685709)。 / Original: [link](https://x.com/xiaomovps/status/2129848610422685709).
- Topic: [编程 Agent 省 Token 工具与开销 / Coding-agent token-saving tooling and overhead](../../topics/coding-agent-token-saving-tooling.md)
- Topic: [超越 token 数的 Harness 对比 / Harness comparison beyond tokens](../../topics/harness-comparison-beyond-tokens.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [公司级 Agent Harness 五原语 / Company agent harness — five primitives](../../topics/company-agent-harness.md)

[^xiaomovps-freehand-delete-tools-industry-review]: Top Agent Teams Are Removing Tools from Agents: Microsoft Freehand Keeps Only One Bash
