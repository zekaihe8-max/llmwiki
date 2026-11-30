---
type: Source
title: "乔木 UI 学习 Antigravity 插件"
title_en: "Qiaomu UI Learn Antigravity Plugin"
description: "该插件把设计图库、组件词典、风格图鉴和审美测验接入 Antigravity，并让 Agent 检索设计规范后生成界面代码。"
description_en: "This Antigravity plugin brings a UI design library, component dictionary, style systems, and quiz into the side pane, letting agents retrieve design specs before generating frontend code."
resource: https://github.com/joeseesun/qiaomu-ui-learn-agy
tags: [agents, design, antigravity, ui, mcp, plugin]
sources:
  - id: 01f665a600ee8a90
    resource: https://github.com/joeseesun/qiaomu-ui-learn-agy
    title: "Qiaomu UI Learn Antigravity Plugin"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:00:51+08:00
---

# 乔木 UI 学习 Antigravity 插件

*Qiaomu UI Learn Antigravity Plugin*

帖文称，这是乔木 UI 学习的 Antigravity 原生插件版，基于 qiaomu-ui-learn-dsh 改造，仓库内已提交自包含构建产物，可通过 agy plugin install 安装。它把 13,561+ 设计参考、62 个交互组件词典、44 种视觉风格图鉴和审美测验放进 Antigravity 侧边栏，并通过 MCP 工具与 SKILL.md 让 Agent 在写前端前检索组件解剖、API 速查、视觉信号与复刻 Prompt。文章还称 npm run check 的 21 项测试全部通过，agy plugin validate . --strict 以 0 警告通过。[^01f665a600ee8a90]

The post describes this repository as the Antigravity-native plugin edition of Qiaomu UI Learn, rebuilt from qiaomu-ui-learn-dsh and shipped with self-contained build artifacts for installation via agy plugin install. It brings 13,561+ UI design references, a 62-entry bilingual component dictionary, 44 visual style systems, and an aesthetic quiz into Antigravity, while MCP tools and SKILL.md let coding agents retrieve component anatomy, API references, visual signals, and replication prompts before writing frontend code. The article reports that npm run check passes all 21 tests and agy plugin validate . --strict passes with zero warnings.[^01f665a600ee8a90]

## 摘要 / Summary

- 安装要求 Node.js >= 22 与 Antigravity CLI（agy），可用一行 agy plugin install 命令安装，仓库已提交 dist/mcp-server.mjs 和单文件 dist/app.html。[^01f665a600ee8a90]
- Installation requires Node.js >= 22 and the Antigravity CLI (agy); a one-line agy plugin install command is provided, and the repo commits dist/mcp-server.mjs plus a single-file dist/app.html.[^01f665a600ee8a90]
- 插件同时注册 Antigravity 右侧辅助面板 aux_pane 和左侧全页入口 global，并提供 106 个可交互标本。[^01f665a600ee8a90]
- The plugin registers both Antigravity's side pane (aux_pane) and full-page entry (global), with 106 interactive specimens.[^01f665a600ee8a90]
- 设计灯箱或 Prompt 块中的“发给 Agent”可把风格规范或参考 HTML 源码注入当前会话；在 global 模式下会降级为复制提示词。[^01f665a600ee8a90]
- Send to Agent in the lightbox or prompt blocks injects style specs or reference HTML source into the active conversation; in global mode it falls back to copying the prompt.[^01f665a600ee8a90]
- MCP 工具包括 open_ui_learn、ui_learn_search、ui_learn_notes 和仅 App 内部可见的 host_rpc，并配有 qiaomu-ui-learn Skill。[^01f665a600ee8a90]
- MCP tools include open_ui_learn, ui_learn_search, ui_learn_notes, and app-only host_rpc, alongside the qiaomu-ui-learn Skill.[^01f665a600ee8a90]
- 内容覆盖 13,561+ 设计参考、184 个分类、62 个交互组件词条、44 种视觉风格图鉴、审美测验与 Markdown 学习笔记。[^01f665a600ee8a90]
- The content covers 13,561+ design references across 184 categories, 62 interactive component entries, 44 visual style systems, an aesthetic quiz, and Markdown study notes.[^01f665a600ee8a90]
- 安全边界包括 state.json 原子写入与 revision 乐观锁、笔记目录限制、CSP 与域名白名单，以及参考源码拉取的 15 秒超时和 2 MB 上限。[^01f665a600ee8a90]
- Safety boundaries include atomic state.json writes with revision optimistic locking, note-directory restrictions, CSP and domain allowlists, plus a 15-second timeout and 2 MB cap for reference source fetching.[^01f665a600ee8a90]

## 相关 / Related

- 原文：[链接](https://github.com/joeseesun/qiaomu-ui-learn-agy)。 / Original: [link](https://github.com/joeseesun/qiaomu-ui-learn-agy).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [跨 Agent 统一资源库 / Unified cross-agent resource library](../../topics/unified-agent-resource-library.md)
- Topic: [UX、DX 与 AX / UX, DX, and AX](../../topics/ux-dx-and-ax.md)

[^01f665a600ee8a90]: Qiaomu UI Learn Antigravity Plugin
