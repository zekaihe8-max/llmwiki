---
type: Source
title: "抖音CLI权限回收与Huashu-Chrome浏览器平替"
title_en: "Douyin CLI Permission Revocation and the Huashu-Chrome Browser Alternative"
description: "文章讲述抖音CLI权限被回收后，作者用Huashu-Chrome让AI操控已登录的Chrome浏览器完成抖音任务。"
description_en: "The article describes using Huashu-Chrome to let AI control a logged-in Chrome browser for Douyin tasks after Douyin CLI permissions were revoked."
resource: https://x.com/AlchainHust/status/2129516034642125245
tags: [douyin, huashu-chrome, computer-use, browser-automation, agent-harness, chrome-extension, cli]
sources:
  - id: douyin-cli-revoked-permissions-huashu-chrome
    resource: https://x.com/AlchainHust/status/2129516034642125245
    title: "Douyin CLI Permission Revocation and the Huashu-Chrome Browser Alternative"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:04:39+08:00
---

# 抖音CLI权限回收与Huashu-Chrome浏览器平替

*Douyin CLI Permission Revocation and the Huashu-Chrome Browser Alternative*

帖文称，抖音CLI在三天内连续回收多项能力后，花叔用开源工具huashu-chrome让AI操控自己已登录的Chrome浏览器，作为下载、读评论、看主页、读取后台播放量和准备发布等抖音操作的平替，并强调要遵守平台风控与人工确认边界。[^douyin-cli-revoked-permissions-huashu-chrome]

According to the post, after Douyin CLI revoked multiple capabilities over three days, the author used the open-source tool huashu-chrome to let AI control their logged-in Chrome browser as an alternative for downloading, reading comments, viewing profiles, reading backend play counts, and preparing Douyin posts, while stressing platform risk controls and human confirmation.[^douyin-cli-revoked-permissions-huashu-chrome]

## 摘要 / Summary

- 帖文称，抖音CLI在12月4日至6日间多次回收权限：回评论、发评论、上传或发布视频、搜索、观看历史等能力被下线，首次扫码授权从23项降到3项。[^douyin-cli-revoked-permissions-huashu-chrome]
- According to the post, Douyin CLI revoked permissions between December 4 and December 6, removing capabilities such as replying to or posting comments, uploading or publishing videos, search, and watch history, with requested authorizations dropping from 23 to 3.[^douyin-cli-revoked-permissions-huashu-chrome]
- 替代方案是开源工具huashu-chrome：由本地服务和Chrome扩展组成，让Claude Code、Codex、WorkBuddy、豆包工作等AI操控用户已登录的Chrome，在后台标签页完成网页操作。[^douyin-cli-revoked-permissions-huashu-chrome]
- The alternative is the open-source tool huashu-chrome, consisting of a local service and a Chrome extension, which lets AI tools such as Claude Code, Codex, WorkBuddy, and Doubao Work control the user's logged-in Chrome and perform web operations in background tabs.[^douyin-cli-revoked-permissions-huashu-chrome]
- 实测中，作者让WorkBuddy用huashu-chrome打开一条抖音视频，1分21秒后返回16.4万赞、1148条评论、3.9万收藏、2.9万分享，并读了加载出的104条评论。[^douyin-cli-revoked-permissions-huashu-chrome]
- In a test, the author had WorkBuddy use huashu-chrome to open a Douyin video, and after 1 minute 21 seconds it returned 164,000 likes, 1,148 comments, 39,000 saves, and 29,000 shares, after reading 104 loaded comments.[^douyin-cli-revoked-permissions-huashu-chrome]
- 作者还演示了CLI未提供的视频下载和创作者中心后台数据读取：30MB的720p视频下载用了49秒，AI不到2秒读取最近12条作品的播放量。[^douyin-cli-revoked-permissions-huashu-chrome]
- The author also demonstrated video downloading and creator-center backend data reading not provided by the CLI: a 30MB 720p video downloaded in 49 seconds, and AI read play counts for the latest 12 works in under 2 seconds.[^douyin-cli-revoked-permissions-huashu-chrome]
- 发布流程默认停在发布前，由用户确认后才点击；文章同时给出风控边界：控制请求频率、遇到验证码交给用户处理、不批量搬运。[^douyin-cli-revoked-permissions-huashu-chrome]
- The publishing flow stops before the final publish action and requires user confirmation; the article also gives risk-control boundaries: limit request frequency, hand CAPTCHAs to the user, and do not bulk-copy others' content.[^douyin-cli-revoked-permissions-huashu-chrome]

## 相关 / Related

- 原文：[链接](https://x.com/AlchainHust/status/2129516034642125245)。 / Original: [link](https://x.com/AlchainHust/status/2129516034642125245).
- Topic: [Computer Use / Computer Use](../../topics/computer-use.md)
- Topic: [宽松网页管控下的 Agent Harness 插件 / Agent harness plugins under loose web controls](../../topics/loose-web-agent-harness-plugins.md)
- Topic: [哪些活已放心交给 AI / Tasks confidently handed over to AI](../../topics/tasks-confidently-handed-to-ai.md)

[^douyin-cli-revoked-permissions-huashu-chrome]: Douyin CLI Permission Revocation and the Huashu-Chrome Browser Alternative
