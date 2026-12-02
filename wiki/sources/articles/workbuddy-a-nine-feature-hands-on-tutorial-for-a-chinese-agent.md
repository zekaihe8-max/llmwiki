---
type: Source
title: "WorkBuddy 国产 Agent 九功能实测教程"
title_en: "WorkBuddy: A Nine-Feature Hands-On Tutorial for a Chinese Agent"
description: "作者按国内版 WorkBuddy 5.11.3 版逐项测试浏览器操控、电脑操控、Buddy One、录音纪要、微信派活、定时任务、记忆、模型选择与命令行九项功能。"
description_en: "The author hands-on tests nine WorkBuddy features on the China version 5.11.3, including browser control, computer control, Buddy One, audio minutes, WeChat dispatch, scheduled tasks, memory, model selection, and CLI."
resource: https://x.com/leaf_sanren/status/2127711989682295062
tags: [workbuddy, agent, computer-use, browser-control, tencent, tutorial]
sources:
  - id: workbuddy-agent-tutorial
    resource: https://x.com/leaf_sanren/status/2127711989682295062
    title: "WorkBuddy: A Nine-Feature Hands-On Tutorial for a Chinese Agent"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T20:08:42+08:00
---

# WorkBuddy 国产 Agent 九功能实测教程

*WorkBuddy: A Nine-Feature Hands-On Tutorial for a Chinese Agent*

帖文称，WorkBuddy 在近三个月更新了 29 个版本，新增浏览器操控、电脑操控和 Buddy One 等能力。作者按国内版 5.11.3 版逐项实测九个功能，指出不少新能力藏在设置里，并整理可直接复用的指令、积分消耗和两条串联工作流。[^workbuddy-agent-tutorial]

According to the post, WorkBuddy shipped 29 updates in three months and added browser control, computer control, and Buddy One. The author tests nine features on the China version 5.11.3, noting that many capabilities are hidden in settings, and shares reusable prompts, credit costs, and two chained workflows.[^workbuddy-agent-tutorial]

## 摘要 / Summary

- 浏览器操控会在用户已登录的 Chrome、Edge 或 QQ 浏览器中创建独立的 WorkBuddy 标签页组，不抢用户鼠标；需要安装扩展并打开“让 WorkBuddy 控制浏览器”开关。[^workbuddy-agent-tutorial]
- Browser control creates a separate WorkBuddy tab group inside the user’s logged-in Chrome, Edge, or QQ browser and does not take over the mouse; it requires installing the extension and enabling the browser-control switch.[^workbuddy-agent-tutorial]
- 电脑操控通过识别屏幕截图里的按钮和输入框来操作没有网页版的桌面软件，需要屏幕录制和辅助功能权限；其视觉模型会单独计费，只显示在消耗明细中。[^workbuddy-agent-tutorial]
- Computer control recognizes buttons and input fields in screen captures to operate desktop apps without web versions; it requires screen recording and accessibility permissions, and its visual model is billed separately in the usage details.[^workbuddy-agent-tutorial]
- Buddy One 将 WorkBuddy、腾讯文档、腾讯会议、腾讯网盘和 ima 关联到同一身份，可跨产品检索资料并标注来源；其中 WorkBuddy、腾讯文档、ima 和腾讯网盘积分通用。[^workbuddy-agent-tutorial]
- Buddy One links WorkBuddy, Tencent Docs, Tencent Meeting, Tencent Netdisk, and ima under one identity, enabling cross-product search with source labels; credits are shared across WorkBuddy, Tencent Docs, ima, and Tencent Netdisk.[^workbuddy-agent-tutorial]
- 录音转纪要会输出逐字稿、一页纪要、待办事项 Excel 和跟进事项；作者测试一段 59.77 秒录音，共消耗 0.71 积分。[^workbuddy-agent-tutorial]
- Audio-to-minutes produces a transcript, one-page summary, Excel to-do list, and follow-up items; the author’s 59.77-second test consumed 0.71 credits.[^workbuddy-agent-tutorial]
- 微信助理和移动 App 可以在用户离开电脑时远程派活，但前提是电脑开机、联网并运行 WorkBuddy；定时任务则会保留每次运行的成功或失败记录。[^workbuddy-agent-tutorial]
- The WeChat assistant and mobile app allow remote task dispatch while the user is away, provided the computer is on, online, and running WorkBuddy; scheduled tasks keep success or failure records for each run.[^workbuddy-agent-tutorial]

## 相关 / Related

- 原文：[链接](https://x.com/leaf_sanren/status/2127711989682295062)。 / Original: [link](https://x.com/leaf_sanren/status/2127711989682295062).
- Topic: [Computer Use / Computer Use](../../topics/computer-use.md)
- Topic: [宽松网页管控下的 Agent Harness 插件 / Agent harness plugins under loose web controls](../../topics/loose-web-agent-harness-plugins.md)
- Topic: [跨 Agent 统一资源库 / Unified cross-agent resource library](../../topics/unified-agent-resource-library.md)
- Topic: [个人 Agent 云环境的备份、隔离与定时检查 / Personal-agent cloud env: backup, isolation, and schedule checks](../../topics/personal-agent-cloud-env-pitfalls.md)

[^workbuddy-agent-tutorial]: WorkBuddy: A Nine-Feature Hands-On Tutorial for a Chinese Agent
