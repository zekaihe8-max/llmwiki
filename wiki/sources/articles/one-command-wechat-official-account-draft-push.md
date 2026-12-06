---
type: Source
title: "公众号草稿一键推送"
title_en: "One-command WeChat Official Account Draft Push"
description: "一个通过 CDP 驱动浏览器，把 Markdown 文章推入微信公众号草稿箱并可作为 Agent skill 使用的仓库。"
description_en: "A repository that uses CDP-driven browser automation to push Markdown articles into a WeChat official-account draft box and can be used as an agent skill."
resource: https://github.com/YeJe-cpu/wechat-draft-push
tags: [wechat, agent-skill, cdp, draft, automation]
sources:
  - id: wechat-draft-push
    resource: https://github.com/YeJe-cpu/wechat-draft-push
    title: "One-command WeChat Official Account Draft Push"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:16:01+08:00
---

# 公众号草稿一键推送

*One-command WeChat Official Account Draft Push*

帖文称，这个仓库把写好的 Markdown 文章用一条命令送入微信公众号草稿箱，个人主体公众号也能用，不需要认证、申请 AppID 或等待接口权限。项目不走官方 draft/add 接口，而是用 Chrome DevTools Protocol 驱动已登录的公众号后台编辑器，像人一样完成传图、粘贴正文、填标题摘要、选封面和存草稿，并把自己说明为可交给 Agent 的 SKILL.md。[^wechat-draft-push]

The post says the repository pushes a finished Markdown article into a WeChat official-account draft box with one command, including for personal accounts, without certification, an AppID, or waiting for API permissions. Instead of using the official draft/add API, it drives an already logged-in WeChat backend editor through the Chrome DevTools Protocol to upload images, paste the body, fill title/digest, choose a cover, and save a draft, while presenting itself as a SKILL.md for agents.[^wechat-draft-push]

## 摘要 / Summary

- 文章称，项目可通过 `python3 scripts/push.py my-article` 把本地文章目录推入草稿箱，并用 `--dry-run` 只校验本地材料。[^wechat-draft-push]
- The article says the project can push a local article directory into the draft box with `python3 scripts/push.py my-article`, while `--dry-run` only validates local materials.[^wechat-draft-push]
- 为绕开官方 draft/add 接口对正文字符数和标题长度的限制，它用 CDP 操作已登录浏览器，完成上传正文图、粘贴正文、填标题摘要、设置封面和存草稿。[^wechat-draft-push]
- To bypass the official draft/add API limits on body characters and title length, it uses CDP to operate a logged-in browser for uploading body images, pasting the body, filling title/digest, setting the cover, and saving the draft.[^wechat-draft-push]
- 帖文称实测一个 6 张图、3700 字的文章从启动到存完草稿耗时 48.3 秒，并强调项目只存草稿，不点发表、不群发、不发预览。[^wechat-draft-push]
- The post says a 6-image, 3,700-character article took 48.3 seconds from launch to saved draft, and emphasizes that the project only saves drafts, without publishing, mass sending, or previews.[^wechat-draft-push]
- 运行需要已登录公众号后台并开启远程调试的 Chrome、Node.js 22+ 的 CDP 代理和本地图片服务；已知限制是只测过 macOS + Chrome。[^wechat-draft-push]
- Running it requires Chrome logged into the official-account backend with remote debugging enabled, a Node.js 22+ CDP proxy, and a local image service; the known limitation is that only macOS + Chrome has been tested.[^wechat-draft-push]
- 仓库说明自己是一份 skill，可把 SKILL.md 交给 Claude Code、Codex、Cursor、DeepSeek Harness 等 Agent，以了解运行方式、边界和错误排查位置。[^wechat-draft-push]
- The repository says it is a skill: SKILL.md can be handed to agents such as Claude Code, Codex, Cursor, and DeepSeek Harness to learn how to run it, its boundaries, and where to check errors.[^wechat-draft-push]

## 相关 / Related

- 原文：[链接](https://github.com/YeJe-cpu/wechat-draft-push)。 / Original: [link](https://github.com/YeJe-cpu/wechat-draft-push).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Computer Use / Computer Use](../../topics/computer-use.md)
- Topic: [宽松网页管控下的 Agent Harness 插件 / Agent harness plugins under loose web controls](../../topics/loose-web-agent-harness-plugins.md)

[^wechat-draft-push]: One-command WeChat Official Account Draft Push
