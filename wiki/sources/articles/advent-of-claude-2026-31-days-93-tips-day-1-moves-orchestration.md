---
type: Source
title: "Advent of Claude 2026：31 天 93 则技巧，首日三则把编排搬出模型上下文"
title_en: "Advent of Claude 2026: 31 Days, 93 Tips, Day 1 Moves Orchestration Out of the Model's Context"
description: "帖文称 Ado Kukic 的 Advent of Claude 2026 今年扩展到 Claude 生态、Claude Code 与 Claude 平台三条线、31 天共 93 则；首日三则分别是 Claude Code 动态工作流、Artifacts 安装为桌面应用，以及平台侧的 Python 程序化工具调用。"
description_en: "According to the post, Ado Kukic's Advent of Claude 2026 spans three tracks—Claude ecosystem, Claude Code and the Claude Platform—for 93 tips over 31 days; Day 1 covers Claude Code dynamic workflows, Artifacts installed as desktop apps, and programmatic Python tool calls on the platform."
resource: https://x.com/shao__meng/status/2128117872950157731
tags: [claude-code, anthropic, context-engineering, workflows, programmatic-tool-calling, subagents]
sources:
  - id: advent-of-claude-2026-93-tips
    resource: https://x.com/shao__meng/status/2128117872950157731
    title: "Advent of Claude 2026: 31 Days, 93 Tips, Day 1 Moves Orchestration Out of the Model's Context"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-03T08:32:02+08:00
---

# Advent of Claude 2026：31 天 93 则技巧，首日三则把编排搬出模型上下文

*Advent of Claude 2026: 31 Days, 93 Tips, Day 1 Moves Orchestration Out of the Model's Context*

帖文称，Anthropic 的 Ado Kukic（@adocomplete）的「Advent of Claude」2026 版回归。去年 12 月，他连续 31 天每天分享一则 Claude Code 技巧，并整理成「Advent of Claude: 31 Days of Claude Code」；今年他按 Claude 生态、Claude Code、Claude 平台三条线每天各发一则，31 天合计 93 则，范围比去年明显放大。首日三则指向同一个核心思路：把循环和编排从模型上下文里搬出去，让对话里只留下最终答案。[^advent-of-claude-2026-93-tips]

According to the post, "Advent of Claude" is back for 2026 from Ado Kukic (@adocomplete) of Anthropic. Last December he shared one Claude Code tip a day for 31 days, collected as "Advent of Claude: 31 Days of Claude Code." This year he posts one tip each per day across three tracks—Claude ecosystem, Claude Code and the Claude Platform—for 93 in total. Day 1's three posts share a core idea: move loops and orchestration out of the model's context so only the final answer returns to the conversation.[^advent-of-claude-2026-93-tips]

## 摘要 / Summary

- 覆盖范围分三条线：Claude 生态（桌面应用、Duet、Artifacts 等）、Claude Code（终端、App、Remote 等）、Claude 平台（API、Managed Agents 等）；相比去年只聚焦 Claude Code，今年把桌面端、编码工具和底层 API 串成一套。[^advent-of-claude-2026-93-tips]
- Coverage spans three tracks: the Claude ecosystem (desktop app, Duet, Artifacts, etc.), Claude Code (Terminal, App, Remote, etc.), and the Claude Platform (API, Managed Agents, etc.). The post says this year links desktop, coding tools and the underlying API together, whereas last year focused only on Claude Code.[^advent-of-claude-2026-93-tips]
- Day 1 的 Claude Code 一则介绍动态工作流：对 Claude 说 use a workflow（或在提示词里写 ultracode），它会写出运行时执行的 JavaScript 脚本来调度整组 subagent，默认最多同时跑 16 个 Agent；后台执行完后只有最终答案回到主上下文，脚本原语为 agent()、pipeline() 和 parallel()。[^advent-of-claude-2026-93-tips]
- Day 1's Claude Code tip covers dynamic workflows: saying "use a workflow" (or writing "ultracode" in the prompt) makes Claude write a JavaScript script that a runtime executes to orchestrate a set of subagents, up to 16 running concurrently by default. Only the final answer returns to the main context after background execution, using the primitives agent(), pipeline() and parallel().[^advent-of-claude-2026-93-tips]
- 帖文称，他举的动态工作流用法包括逐条审计 src/routes/ 下是否缺少认证与权限、排查不稳定测试并在连续两轮稳定后停止，以及需要交叉核对时调用内置的 /deep-research；官方说明 Pro 计划需先在 /config 中开启。[^advent-of-claude-2026-93-tips]
- The post cites example uses: auditing every file under src/routes/ for missing authentication and authorization, chasing flaky tests and stopping after two consecutive stable runs, and calling the built-in /deep-research when cross-checking is needed. The official notes say Pro plan users must first enable it in /config.[^advent-of-claude-2026-93-tips]
- Artifacts 可安装为桌面应用（测试版）：向 Claude 描述应用后点击 Install as app，它就会变成 Mac 或 Windows 上的独立窗口和图标；经用户授权后可加菜单栏项、全局快捷键、通知或运行本地程序，安装后仍与原 Artifact 联动。[^advent-of-claude-2026-93-tips]
- Artifacts can be installed as desktop apps (beta): describe an app to Claude and click Install as app to get a standalone window and icon on Mac or Windows. With the user's authorization it can add a menu bar item, global shortcuts, notifications or run local programs, and it stays linked to the original Artifact after installation.[^advent-of-claude-2026-93-tips]
- 该功能要求 Claude Desktop 6.28899.0 及以上版本，企业版需管理员开启，Docs/Slides 类模板 Artifact 暂不支持；官方文档提醒，开启完整电脑访问权限前要确认信任来源，Anthropic 不会在安装前审查这些应用。[^advent-of-claude-2026-93-tips]
- The feature requires Claude Desktop 6.28899.0 or later, enterprise deployments need an admin to enable it, and Docs/Slides template Artifacts are not supported yet. The official docs warn users to verify they trust the source before granting full computer access, noting that Anthropic does not review these apps before installation.[^advent-of-claude-2026-93-tips]
- Claude 平台的程序化工具调用：在工具定义里加上 allowed_callers: ["code_execution_20260120"]，Claude 就会写出 Python 脚本在代码执行容器里用循环、分支或 asyncio.gather 并行调用工具、过滤中间结果，只把最终打印内容送回模型上下文；每次工具调用会暂停脚本并交出常规的 tool_use 块，结果再返回运行中的脚本。帖文提醒续跑时务必带回容器 ID，并在工具描述里写清返回结构。[^advent-of-claude-2026-93-tips]
- Programmatic tool calls on the Claude Platform: adding allowed_callers: ["code_execution_20260120"] to a tool definition lets Claude write Python that runs in a code execution container, calling tools in loops, branches or via parallel asyncio.gather, filtering out intermediate results and sending only the final printed output back to the model's context. Each tool call pauses the script and yields a regular tool_use block, with results returned to the running script. The post warns to always pass back the container ID when resuming and to spell out the return structure in the tool description.[^advent-of-claude-2026-93-tips]

## 相关 / Related

- 原文：[链接](https://x.com/shao__meng/status/2128117872950157731)。 / Original: [link](https://x.com/shao__meng/status/2128117872950157731).
- Topic: [工作流优先于智能体 / Workflows before agents](../../topics/workflows-before-agents.md)
- Topic: [Agent 上下文工程 / Context engineering for agents](../../topics/context-engineering-for-agents.md)
- Topic: [多智能体四道基建题 / Four infra gaps for large multiagent systems](../../topics/multiagent-infra-four-problems.md)

[^advent-of-claude-2026-93-tips]: Advent of Claude 2026: 31 Days, 93 Tips, Day 1 Moves Orchestration Out of the Model's Context
