---
type: Source
title: "Vibe 编码应用可能因缺少归属检查而泄露他人数据"
title_en: "Vibe-coded apps may leak others' data without ownership checks"
description: "帖文称 vibe 编码应用只需改一个 ID 就能看他人数据，并给出 Claude Code/Codex 审计提示词。"
description_en: "The post claims vibe-coded apps expose other users' data by changing one ID, and provides a Claude Code/Codex audit prompt."
resource: https://x.com/Voxyz_ai/status/2130014481673584983
tags: [vibe-coding, authorization-bypass, security-audit, x-post]
sources:
  - id: b85025383d250ee5
    resource: https://x.com/Voxyz_ai/status/2130014481673584983
    title: "Vibe-coded apps may leak others' data without ownership checks"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-08T08:40:48+08:00
---

# Vibe 编码应用可能因缺少归属检查而泄露他人数据

*Vibe-coded apps may leak others' data without ownership checks*

「帖文称」，由 @Voxyz_ai 于 2026 年 12 月 7 日发布的 X 帖文指出，某些 vibe 编码应用存在越权问题：只需修改一个 ID，任何人都能查看其他用户的数据，且自行测试可能发现不了。帖文建议在上线前，将一段审计提示词贴入 Claude Code 或 Codex，列出所有按 ID 或键读写数据却未校验记录是否属于登录用户或其团队的路由、处理器或查询，并按严重程度标注文件、行号、泄露内容及缺失原因；不确定的项标记为嫌疑而非认定。帖文还附带一个号称能逐个验证并修复漏洞的“完整技能”链接。[^b85025383d250ee5]

A post by @Voxyz_ai on X dated December 7, 2026 claims that certain vibe-coded apps have an authorization flaw: changing one ID lets anyone view other users' data, and self-testing may not catch it. The post recommends pasting an audit prompt into Claude Code or Codex before launch to list every route, handler, or query that reads or writes data by ID or key without verifying that the record belongs to the signed-in user or their team, ordered worst first, with file, line, leaked data, and missing-check reason; uncertain items should be marked as suspects, not findings. It also links to a 'full skill' that claims to prove and fix each hole.[^b85025383d250ee5]

## 摘要 / Summary

- 帖文作者为 @Voxyz_ai，发布于 2026 年 12 月 7 日 7:00 PM，获得 1,771 次浏览。[^b85025383d250ee5]
- The post was authored by @Voxyz_ai at 7:00 PM on December 7, 2026, and received 1,771 views.[^b85025383d250ee5]
- 帖文称 vibe 编码应用可通过“改一个 ID”让任何人看到其他用户数据。[^b85025383d250ee5]
- The post claims vibe-coded apps can expose other users' data by changing one ID.[^b85025383d250ee5]
- 建议在上线前，把指定审计提示词贴入 Claude Code 或 Codex，仅读取项目，不运行应用、不发送请求、不编辑文件、不安装任何内容。[^b85025383d250ee5]
- It advises pasting the specified audit prompt into Claude Code or Codex before launch, reading the project only without running, requesting, editing, or installing anything.[^b85025383d250ee5]
- 审计需列出按 ID 或键读写数据但未校验归属的路由、处理器或查询，并给出文件、行号、泄露内容、缺失原因和最坏影响。[^b85025383d250ee5]
- The audit should list routes, handlers, or queries that read/write by ID or key without ownership checks, including file, line, leaked content, missing reason, and worst-case impact.[^b85025383d250ee5]
- 帖文附带一个 copybook.page 的“完整技能”链接，号称能证明每个漏洞并进行修复。[^b85025383d250ee5]
- The post includes a copybook.page 'full skill' link claiming to prove each hole and fix it.[^b85025383d250ee5]

## 相关 / Related

- 原文：[链接](https://x.com/Voxyz_ai/status/2130014481673584983)。 / Original: [link](https://x.com/Voxyz_ai/status/2130014481673584983).
- Topic: [账号与资产安全卫生 / Account and asset security hygiene](../../topics/account-and-asset-security-hygiene.md)
- Topic: [Vibe Coding 的记忆悖论 / Vibe-coding memory paradox](../../topics/vibe-coding-memory-paradox.md)
- Topic: [网络能力测评越权事件的对齐评估 / Alignment assessment after cyber-eval incidents](../../topics/cyber-eval-incident-alignment.md)

[^b85025383d250ee5]: Vibe-coded apps may leak others' data without ownership checks
