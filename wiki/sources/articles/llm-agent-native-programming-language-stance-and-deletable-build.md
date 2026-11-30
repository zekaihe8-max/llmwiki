---
type: Source
title: "面向 LLM Agent 的编程语言立场与可删除构建体系"
title_en: "LLM-Agent-Native Programming Language Stance and Deletable Build Systems"
description: "帖文提出面向 LLM Agent 的编程语言立场：不纠结语言美丑，用规格与强约束提高代码库下限，并需要能精准删除缓存与依赖的构建框架。"
description_en: "The post proposes an LLM-agent-native programming language stance: ignore language aesthetics, use specs and strong constraints to raise the codebase floor, and adopt a build framework that can precisely delete caches and dependencies."
resource: https://x.com/lidangzzz/status/2127289955172954223
tags: [agents, llm, programming-languages, build-systems, cleanup]
sources:
  - id: c47111e68ac52a95
    resource: https://x.com/lidangzzz/status/2127289955172954223
    title: "LLM-Agent-Native Programming Language Stance and Deletable Build Systems"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-11-30T20:08:59+08:00
---

# 面向 LLM Agent 的编程语言立场与可删除构建体系

*LLM-Agent-Native Programming Language Stance and Deletable Build Systems*

帖文称，立党提出一套新时代 LLM Agent 原生特色编程语言主义：所有编程语言都可视为 LLVM 的前端，因此不必纠结语言丑美，把规格喂给 Agent 即可；同时应在前端拉满类型检查、effect、contract、constraint 等限制，以提高整个 codebase 的下限。帖文还称，编译型语言在 Agent 场景下会无休止地增量生成缓存、artifacts、package 或 module 编译产物，因此需要主动、增量且能随时自我删除的 building framework，精准计数、管理并删除无用模块、包、依赖乃至整个仓库及其缓存。[^c47111e68ac52a95]

The post says that lidang proposes a new-era LLM-agent-native programming language doctrine: all programming languages are LLVM frontends, so language aesthetics do not matter and specs can be fed to agents; constraints such as type checking, effects, contracts, and constraints should be maximized in the frontend to raise the codebase floor. It also says compiled languages under agent use endlessly generate incremental caches, artifacts, and package/module build outputs, so a proactive, incremental, self-deleting building framework is needed to precisely count, manage, and delete unused modules, packages, dependencies, repositories, and their caches.[^c47111e68ac52a95]

## 摘要 / Summary

- 帖文称所有 programming language 都是 LLVM 的 frontend，所以不要在意丑和美，一篇 specs 喂进去，agent 会帮你写。[^c47111e68ac52a95]
- The post says all programming languages are LLVM frontends, so ugliness or beauty does not matter; feed in a spec and the agent will write it.[^c47111e68ac52a95]
- 帖文称既然所有编程语言都是前端，就应在前端里加上所有限制，例如把 type checking、effect、contract、constraint 拉满，让 agent 决定什么场景需要用。[^c47111e68ac52a95]
- The post says that since all programming languages are frontends, all possible restrictions should be added there, such as maxing out type checking, effects, contracts, and constraints, letting the agent decide when they are needed.[^c47111e68ac52a95]
- 帖文称编译型语言在 agent 场景下最大的问题是会无休止地增量生成编译中间 cache、artifacts、package 或 module 编译产物，哪怕 sccache 也无法解决。[^c47111e68ac52a95]
- The post says the biggest problem with compiled languages under agents is endless incremental generation of intermediate caches, artifacts, and package or module build outputs, which even sccache cannot solve.[^c47111e68ac52a95]
- 帖文称需要 proactive + incremental + 随时给自己删的 building framework，其最大作用不是像 sccache 或 bazel 一样增量编译，而是告诉你什么时候可以删掉什么东西。[^c47111e68ac52a95]
- The post says a proactive, incremental, self-deleting building framework is important; its main role is not incremental compilation like sccache or bazel, but telling you when something can be deleted.[^c47111e68ac52a95]
- 帖文称一旦不用的 module、package、dependency 或整个 repo 不存在或被删除，整个 cache 应自动删除；在 100 个 agent 不断拉屎的今天，精准计数、精准管理、精准删除 artifacts 和 dependency 的 building system 远比只会增量的 building system 更有用。[^c47111e68ac52a95]
- The post says that once unused modules, packages, dependencies, or entire repos are removed, their caches should be automatically deleted; with 100 agents constantly generating files, a building system that precisely counts, manages, and deletes artifacts and dependencies is far more useful than one that only does incremental builds.[^c47111e68ac52a95]

## 相关 / Related

- 原文：[链接](https://x.com/lidangzzz/status/2127289955172954223)。 / Original: [link](https://x.com/lidangzzz/status/2127289955172954223).
- Topic: [面向 Agent 的编程语言 / Languages for agents](../../topics/languages-for-agents.md)
- Topic: [智能体规模化工程 / Agent-scaled engineering](../../topics/agent-scaled-engineering.md)
- Topic: [AGENTS.md 要求 worktree 完成即删 / AGENTS.md rules for no leftover worktrees](../../topics/agent-worktree-cleanup.md)

[^c47111e68ac52a95]: LLM-Agent-Native Programming Language Stance and Deletable Build Systems
