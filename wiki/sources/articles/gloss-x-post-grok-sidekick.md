---
type: Source
title: "注疏 · Gloss"
title_en: "Gloss: X Post Grok Sidekick"
description: "一个 Chrome MV3 扩展，在 X 帖子旁侧开 Grok 分屏阅读，预填帖子链接并保持会话。"
description_en: "A Chrome MV3 extension that opens Grok beside X posts for split-screen reading, pre-filling post links and reusing sessions."
resource: https://github.com/wquguru/gloss
tags: [chrome-extension, grok, x-twitter, productivity, privacy]
sources:
  - id: wquguru-gloss
    resource: https://github.com/wquguru/gloss
    title: "Gloss: X Post Grok Sidekick"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T20:00:56+08:00
---

# 注疏 · Gloss

*Gloss: X Post Grok Sidekick*

开篇介绍“注疏 · Gloss”是一款面向 X（原 Twitter）的 Chrome MV3 扩展，通过在帖子旁放置偷看小人并一键打开 Grok 分屏，帮助用户在不切换标签页的情况下阅读帖子时让 Grok 同步解读；文章强调该扩展仅递交帖子链接、回车由用户自行按下，且不嵌入 iframe、不抓取内容、无服务器与埋点，所有数据仅本地保存。[^wquguru-gloss]

The article introduces “注疏 · Gloss,” a Chrome MV3 extension for X (formerly Twitter) that places a small character beside posts and opens Grok in a side panel so users can read posts while Grok interprets them without switching tabs; it stresses that the extension only passes the post link and leaves the send action to the user, with no iframe, no content scraping, no server, and no tracking—all data stored locally.[^wquguru-gloss]

## 摘要 / Summary

- 它是 Chrome MV3 扩展，v0.9.0，MIT 许可，尚未在 Chrome Web Store 上架，需从源码构建后以未打包扩展形式加载。[^wquguru-gloss]
- It is a Chrome MV3 extension, v0.9.0, MIT licensed, not yet on Chrome Web Store; build from source and load as an unpacked extension.[^wquguru-gloss]
- 在 X 帖子右上角或底部操作栏添加“小人”按钮，点击后在旁边打开 x.com/i/grok，输入框预填“理解`<帖子链接>`”。[^wquguru-gloss]
- Adds a small-character button beside each X post; clicking opens x.com/i/grok alongside with the input pre-filled as “理解`<post link>`”.[^wquguru-gloss]
- 默认 12 小时内复用同一 Grok 会话，过期后自动开新会话；工具栏角标显示今日提问数。[^wquguru-gloss]
- Reuses the same Grok session for 12 hours by default, then starts a new one; toolbar badge shows today’s question count.[^wquguru-gloss]
- 不嵌 iframe、不抓内容、无服务器与埋点，数据仅存在本机 chrome.storage.local，统计保留 90 天并可一键清空。[^wquguru-gloss]
- No iframe, no content scraping, no server or tracking; data stays in local chrome.storage.local, stats kept 90 days and clearable with one click.[^wquguru-gloss]
- 设置页支持自定义提问模板、按钮提示、分屏或独立窗口显示、会话轮换时长，以及本机 HTTPS 快捷链接。[^wquguru-gloss]
- Settings support custom question templates, button tooltips, split-screen or standalone window display, session rotation duration, and local HTTPS shortcut links.[^wquguru-gloss]

## 相关 / Related

- 原文：[链接](https://github.com/wquguru/gloss)。 / Original: [link](https://github.com/wquguru/gloss).
- Topic: [用 Grok Bot 内置额度桥接 Agent 查 X / Bridge agents to X via Grok Bot built-in quota](../../topics/grok-bot-x-api-substitute.md)
- Topic: [Grok Bot 管 X：情报防护不代发帖 / Grok Bot for X — intel and defense, never auto-post](../../topics/grok-bot-x-intel-defense-not-post.md)
- Topic: [DSH 与 Grok Bot 社区互派 / Community bridges for DSH↔Grok Bot cross-dispatch](../../topics/dsh-grok-cross-dispatch.md)
- Topic: [桌面换装角色伴侣 / Desktop outfit-changing character companions](../../topics/desktop-outfit-character-companions.md)

[^wquguru-gloss]: Gloss: X Post Grok Sidekick
