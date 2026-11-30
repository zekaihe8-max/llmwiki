---
type: Source
title: "Gemini Notebook API 文档"
title_en: "Gemini Notebook API docs"
description: "Gemini Notebook API 提供 REST 接口，可编程创建笔记本并摄入网页、视频、文本与文件。"
description_en: "The Gemini Notebook API provides a REST interface for programmatically creating notebooks and ingesting web pages, videos, text, and files."
resource: https://developers.google.com/notebook/docs
tags: [gemini, notebook-api, rest-api, google, knowledge-base]
sources:
  - id: gemini-notebook-api
    resource: https://developers.google.com/notebook/docs
    title: "Gemini Notebook API docs"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:12:33+08:00
---

# Gemini Notebook API 文档

*Gemini Notebook API docs*

文档称，Gemini Notebook API 是 Gemini Notebook 的 REST 接口，处于公开预览阶段，可用于以编程方式创建和管理笔记本与来源，并将网页、YouTube 视频、纯文本、Markdown 及上传文件摄入持久笔记本。[^gemini-notebook-api]

The docs state that the Gemini Notebook API is a public-preview REST interface for programmatically creating and managing notebooks and sources in Gemini Notebook, ingesting web pages, YouTube videos, plain text, Markdown, and uploaded files into persistent notebooks.[^gemini-notebook-api]

## 摘要 / Summary

- 文档写明，Gemini Notebook API 是 REST 接口，用于程序化创建和管理 Gemini Notebook 中的 notebook 与 source。[^gemini-notebook-api]
- The Gemini Notebook API is a REST interface for programmatically creating and managing notebooks and sources in Gemini Notebook.[^gemini-notebook-api]
- 可摄入的内容包括网页、YouTube 视频、纯文本、Markdown，以及 PDF、文档、音频和图像等上传文件。[^gemini-notebook-api]
- Supported ingestion includes web pages, YouTube videos, plain text, Markdown, and uploaded files such as PDFs, documents, audio, and images.[^gemini-notebook-api]
- 文档给出 Python、JavaScript 和 REST 示例，API 基础地址为 https://notebook.googleapis.com/v1。[^gemini-notebook-api]
- The docs provide Python, JavaScript, and REST examples using the base API endpoint https://notebook.googleapis.com/v1.[^gemini-notebook-api]
- 示例请求头包含 Bearer 访问令牌、x-goog-user-project 项目标识和 application/json 内容类型。[^gemini-notebook-api]
- Example requests include a Bearer access token, an x-goog-user-project project identifier, and an application/json content type.[^gemini-notebook-api]
- 创建笔记本调用 POST /notebooks 并传入 display_name；添加来源调用 POST /{notebook.name}/sources，可传入 display_name 和 web_content.url。[^gemini-notebook-api]
- Creating a notebook uses POST /notebooks with display_name; adding a source uses POST /{notebook.name}/sources with display_name and web_content.url.[^gemini-notebook-api]
- 该 API 处于 Public Preview（pre-GA），文档提示支持可能有限，且预 GA 版本之间可能不兼容。[^gemini-notebook-api]
- The API is in Public Preview (pre-GA), with the docs warning of limited support and possible incompatibility between pre-GA versions.[^gemini-notebook-api]

## 相关 / Related

- 原文：[链接](https://developers.google.com/notebook/docs)。 / Original: [link](https://developers.google.com/notebook/docs).
- Topic: [LLM 维护的 wiki / LLM-maintained wiki](../../topics/llm-maintained-wiki.md)
- Topic: [跨 Agent 统一资源库 / Unified cross-agent resource library](../../topics/unified-agent-resource-library.md)
- Topic: [AI 辅助剪藏与媒体笔记 / AI-assisted clipping and media notes](../../topics/ai-assisted-clipping-and-notes.md)

[^gemini-notebook-api]: Gemini Notebook API docs
