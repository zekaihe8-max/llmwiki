---
type: Source
title: "qiaomu-3d：一句话生成可打印、可上网页的 3D 模型，无需 Blender"
title_en: "qiaomu-3d: Generate printable and web-ready 3D models from one sentence, no Blender required"
description: "基于 Forma 引擎的 Agent Skill，让 AI 用参数化脚本快速生成水密 3D 模型并导出多种格式或生成交互网页。"
description_en: "An Agent Skill bundling the Forma engine that lets AI generate watertight 3D models via short parametric scripts and export multiple formats or generate an interactive web page."
resource: https://github.com/joeseesun/qiaomu-3d
tags: [agents, agent-skill, 3d-modeling, forma]
sources:
  - id: qiaomu-3d
    resource: https://github.com/joeseesun/qiaomu-3d
    title: "qiaomu-3d: Generate printable and web-ready 3D models from one sentence, no Blender required"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-06T20:03:27+08:00
---

# qiaomu-3d：一句话生成可打印、可上网页的 3D 模型，无需 Blender

*qiaomu-3d: Generate printable and web-ready 3D models from one sentence, no Blender required*

仓库说明称，「qiaomu-3d」只需一句话，AI 即可编写十几行 Forma 参数化脚本，在 1 到 20 毫秒内建好模型，自动检查水密性，渲染四视图，并导出 STL/3MF、GLB、STEP、OBJ 或带尺寸的 SVG，还能一键生成可拖动旋转的单文件 3D 展示网页，无需安装 Blender。[^qiaomu-3d]

The repository claims that "qiaomu-3d" requires only one sentence for the AI to write a short Forma parametric script, build a model in 1–20 ms with automatic watertight checks, render four views, and export STL/3MF, GLB, STEP, OBJ or dimensioned SVG, plus generate a single-file interactive 3D web page—no Blender installation required.[^qiaomu-3d]

## 摘要 / Summary

- 支持 `npx skills add joeseesun/qiaomu-3d` 一行安装，适用于 Claude Code、Codex、Cursor、OpenCode、Droid 等支持 Agent Skills 的 AI 工具。[^qiaomu-3d]
- Supports one-line installation via `npx skills add joeseesun/qiaomu-3d` for Agent Skills-compatible AI tools such as Claude Code, Codex, Cursor, OpenCode, and Droid.[^qiaomu-3d]
- 内置 Forma 0.4.5，macOS Apple Silicon 与 Linux 使用原生引擎，Windows 和 Intel Mac 需 Node.js 18+ 并走 WASM 路径。[^qiaomu-3d]
- Bundles Forma 0.4.5; macOS Apple Silicon and Linux use the native engine, while Windows and Intel Mac require Node.js 18+ and use the bundled WASM path.[^qiaomu-3d]
- 可导出 STL/3MF（打印）、GLB（网页、游戏引擎）、STEP、OBJ 或带尺寸的 SVG 工程图，并可生成含拖动旋转、线框、截图和下载 GLB 的单文件 index.html。[^qiaomu-3d]
- Exports STL/3MF for printing, GLB for web and game engines, STEP, OBJ, or dimensioned SVG blueprints, and can generate a single-file index.html with drag-to-rotate, wireframe, screenshot, and GLB download.[^qiaomu-3d]
- 可选作为 MCP 服务器，提供 eval、inspect、tx、export 四个工具，支持多轮交互式改模型；多零件导出需加 --scene。[^qiaomu-3d]
- Optionally runs as an MCP server with eval, inspect, tx, and export tools for multi-round interactive modeling; multi-part export requires the --scene flag.[^qiaomu-3d]
- 因内置 Forma 二进制和 WASM，整个仓库以 GPL-3.0-or-later 发布；用户编写的 .forma 脚本和导出模型归用户所有。[^qiaomu-3d]
- Because it ships Forma binaries and WASM, the whole repository is GPL-3.0-or-later; .forma scripts written by users and exported models belong to the users.[^qiaomu-3d]

## 相关 / Related

- 原文：[链接](https://github.com/joeseesun/qiaomu-3d)。 / Original: [link](https://github.com/joeseesun/qiaomu-3d).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Agent Skills 开放标准 / Agent Skills open standard](../../topics/agent-skills-open-standard.md)
- Topic: [先复用再编写 / Reuse before write](../../topics/reuse-before-write.md)

[^qiaomu-3d]: qiaomu-3d: Generate printable and web-ready 3D models from one sentence, no Blender required
