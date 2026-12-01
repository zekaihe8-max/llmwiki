---
type: Source
title: "/review-ui-code：Claude Code 中的 UI 问题审查技能"
title_en: "/review-ui-code: UI-bug review skill inside Claude Code"
description: "帖文称一个名为 /review-ui-code 的 Claude Code 技能可在不同屏宽下检查改动页面，找出有代码或截图证据的 UI 问题并给出最小修复建议。"
description_en: "The post says a Claude Code skill named /review-ui-code checks changed pages at multiple viewport widths and reports evidence-backed UI bugs with minimal-fix suggestions."
resource: https://x.com/Voxyz_ai/status/2127485964985499741
tags: [claude-code, ui-review, skills, bug-hunting, ux]
sources:
  - id: voxyz-review-ui-code
    resource: https://x.com/Voxyz_ai/status/2127485964985499741
    title: "/review-ui-code: UI-bug review skill inside Claude Code"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-01T08:36:06+08:00
---

# /review-ui-code：Claude Code 中的 UI 问题审查技能

*/review-ui-code: UI-bug review skill inside Claude Code*

帖文称，Voxyz 将一套 UI 问题审查流程封装为 /review-ui-code 技能，可在 Claude Code 中免费运行。它会以 1280px 和 390px 打开页面，检查用户改动的 UI 文件，并尝试指出需要修复的具体代码行；默认不改代码，只在用户说 fix 后逐项修复并重跑检查。[^voxyz-review-ui-code]

The post says Voxyz packaged a UI-bug review workflow into the /review-ui-code skill, which runs free inside Claude Code. It opens pages at 1280px and 390px, checks changed UI files, points to exact lines to fix, and only edits code when asked, fixing one issue at a time and rerunning checks.[^voxyz-review-ui-code]

## 摘要 / Summary

- 帖文称该技能名为 /review-ui-code，并可在 Claude Code 内免费运行。[^voxyz-review-ui-code]
- The post says the skill is called /review-ui-code and runs free inside Claude Code.[^voxyz-review-ui-code]
- 它会以 1280px 和 390px 两种宽度打开页面，并检查用户更改过的 UI 文件。[^voxyz-review-ui-code]
- It opens pages at 1280px and 390px widths and checks the UI files the user changed.[^voxyz-review-ui-code]
- 帖文称它面向代码中不易发现的 UI 问题，例如横向滚动、文字截断、吸顶头部遮挡输入框，以及按 Tab 时没有可见焦点。[^voxyz-review-ui-code]
- The post says it targets UI issues that are hard to catch from code, such as sideways scrolling, cut-off text, a sticky header covering the field being typed in, and no visible focus when pressing Tab.[^voxyz-review-ui-code]
- 它只报告有代码行或截图证据的真实问题，并按 blocker、fix、nit 分级。[^voxyz-review-ui-code]
- It only reports real problems backed by a line of code or a screenshot, ranked as blocker, fix, or nit.[^voxyz-review-ui-code]
- 默认情况下它不修改代码；用户说 fix 后，它会一次修复一个问题，并在每次修复后重跑该检查。[^voxyz-review-ui-code]
- By default it does not touch code; when the user says fix, it fixes one issue at a time and reruns that check after each fix.[^voxyz-review-ui-code]
- 帖文称在一个工具租赁网站的一次构建中，它发现了 5 个 blocker、13 个 fix 和 3 个 nit。[^voxyz-review-ui-code]
- The post says that on a tool rental site built in one pass, it found 5 blockers, 13 fixes, and 3 nits.[^voxyz-review-ui-code]

## 相关 / Related

- 原文：[链接](https://x.com/Voxyz_ai/status/2127485964985499741)。 / Original: [link](https://x.com/Voxyz_ai/status/2127485964985499741).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [用 Skills 组合复刻原生感 App / Compose Skills to recreate native-feel apps](../../topics/skills-stack-native-app-recreation.md)
- Topic: [UX、DX 与 AX / UX, DX, and AX](../../topics/ux-dx-and-ax.md)

[^voxyz-review-ui-code]: /review-ui-code: UI-bug review skill inside Claude Code
