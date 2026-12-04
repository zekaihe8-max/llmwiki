---
type: Source
title: "抖音开放 CLI 安装指南"
title_en: "Douyin Open CLI Installation Guide"
description: "介绍在 macOS、Linux 和 Windows 上安装、配置渠道、扫码登录及更新抖音开放 CLI 的方法。"
description_en: "Describes how to install, configure channels, scan-code log in, and update Douyin Open CLI on macOS, Linux, and Windows."
resource: https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md
tags: [douyin, cli, installation, agent-skills]
sources:
  - id: douyin-open-cli-installation-guide
    resource: https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md
    title: "Douyin Open CLI Installation Guide"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-04T19:59:22+08:00
---

# 抖音开放 CLI 安装指南

*Douyin Open CLI Installation Guide*

本文为「抖音开放 CLI 安装指南」，说明在 macOS、Linux 和 Windows 上通过官方安装脚本或 ZIP 手动安装抖音开放 CLI，支持自定义二进制与 Skill 目录、投放渠道标记，并介绍扫码登录与自动更新机制。[^douyin-open-cli-installation-guide]

This installation guide explains how to install Douyin Open CLI on macOS, Linux, and Windows using official scripts or manual ZIP verification, customize binary and Skill directories, set distribution channels, complete QR-code login, and use automatic updates.[^douyin-open-cli-installation-guide]

## 摘要 / Summary

- macOS/Linux 默认将 CLI 安装到 ~/.local/bin/douyin-open-cli，Skill 安装到 ~/.agents/skills/douyin-open-cli/。[^douyin-open-cli-installation-guide]
- On macOS/Linux, the CLI defaults to ~/.local/bin/douyin-open-cli and Skills to ~/.agents/skills/douyin-open-cli/.[^douyin-open-cli-installation-guide]
- Windows 默认安装路径为 %LOCALAPPDATA%\douyin-open-cli\bin\douyin-open-cli.exe，Skill 位于 %USERPROFILE%\.agents\skills\douyin-open-cli/。[^douyin-open-cli-installation-guide]
- On Windows, the CLI defaults to %LOCALAPPDATA%\douyin-open-cli\bin\douyin-open-cli.exe and Skills to %USERPROFILE%\.agents\skills\douyin-open-cli/.[^douyin-open-cli-installation-guide]
- 支持通过 install.sh 或 install.ps1 传入渠道参数，渠道值包括 aihsx、kaka、zhendi、kpznx 和 syhcb。[^douyin-open-cli-installation-guide]
- Channel parameters aihsx, kaka, zhendi, kpznx, and syhcb are supported via install.sh or install.ps1.[^douyin-open-cli-installation-guide]
- 登录使用 douyin-open-cli auth login，支持非阻塞的 --begin 与 --complete 流程，并展示 qr_image_path 二维码。[^douyin-open-cli-installation-guide]
- Login uses douyin-open-cli auth login, supports non-blocking --begin and --complete flows, and displays the qr_image_path QR code.[^douyin-open-cli-installation-guide]
- macOS/Linux 可使用 douyin-open-cli self update 自动升级，Windows 暂不支持自升级，需重新运行安装脚本。[^douyin-open-cli-installation-guide]
- macOS/Linux supports automatic updates via douyin-open-cli self update, while Windows does not yet support self-update and requires rerunning the installer.[^douyin-open-cli-installation-guide]

## 相关 / Related

- 原文：[链接](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md)。 / Original: [link](https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/douyin-open-cli-installation-guide.md).
- Topic: [Agent Skill 编写 / Agent skill authoring](../../topics/agent-skill-authoring.md)
- Topic: [Agent Skills 开放标准 / Agent Skills open standard](../../topics/agent-skills-open-standard.md)
- Topic: [Computer Use / Computer Use](../../topics/computer-use.md)

[^douyin-open-cli-installation-guide]: Douyin Open CLI Installation Guide
