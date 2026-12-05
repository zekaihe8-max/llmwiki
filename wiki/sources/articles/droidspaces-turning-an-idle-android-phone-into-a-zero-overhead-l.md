---
type: Source
title: "Droidspaces：把闲置安卓手机改成零损耗 Linux 容器服务器"
title_en: "Droidspaces: Turning an Idle Android Phone into a Zero-Overhead Linux Container Server"
description: "帖文称开源项目 Droidspaces 可复用手机 Linux 内核以 LXC 式容器运行 Linux 发行版，但需要 Root 和适配内核。"
description_en: "The post says Droidspaces reuses the phone's Linux kernel to run LXC-like containers, requiring root and a compatible kernel."
resource: https://x.com/lxfater/status/2129093436988907797
tags: [android, linux, containers, agents, open-source]
sources:
  - id: droidspaces
    resource: https://x.com/lxfater/status/2129093436988907797
    title: "Droidspaces: Turning an Idle Android Phone into a Zero-Overhead Linux Container Server"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T20:06:40+08:00
---

# Droidspaces：把闲置安卓手机改成零损耗 Linux 容器服务器

*Droidspaces: Turning an Idle Android Phone into a Zero-Overhead Linux Container Server*

帖文称，Droidspaces 是一个开源的轻量容器运行时，可让闲置安卓手机直接运行 Ubuntu、Debian、Arch、Alpine 等 Linux 环境，并支持 systemd、SSH、Tailscale、开机自启与后台容器；但项目需要 Root，且多数原厂内核未启用容器支持，需要换社区适配内核。[^droidspaces]

The post says Droidspaces is an open-source lightweight container runtime that lets an idle Android phone run Linux distributions such as Ubuntu, Debian, Arch, and Alpine with systemd, SSH, Tailscale, auto-start, and background containers; however, it requires root and a community-adapted kernel because most stock kernels lack container support.[^droidspaces]

## 摘要 / Summary

- 帖文称 Droidspaces 复用手机的 Linux 内核，像 LXC 一样零损耗运行容器，而不是 Termux PRoot 或完整虚拟机。[^droidspaces]
- The post says Droidspaces reuses the phone's Linux kernel to run containers with LXC-like low overhead, instead of Termux PRoot or a full virtual machine.[^droidspaces]
- 容器内可运行 Ubuntu、Debian、Arch、Alpine，并能正常拉起 systemd；还可以在容器里再跑 Docker 和 Podman。[^droidspaces]
- Containers can run Ubuntu, Debian, Arch, and Alpine, start systemd normally, and even run Docker and Podman inside the container.[^droidspaces]
- 用户可配合 SSH 和 Tailscale，把安卓手机当作开发机或挂载 CLI Agent，并配置开机自启；关闭 App 后容器仍可后台运行。[^droidspaces]
- With SSH and Tailscale, the phone can be used as a development machine or host a CLI agent, with auto-start configured; containers can keep running in the background after closing the app.[^droidspaces]
- 日常操作被包装进安卓 App，安装 APK 后可选择镜像并打开终端。[^droidspaces]
- Day-to-day operations are packaged into an Android app; after installing the APK, users can select an image and open a terminal.[^droidspaces]
- 该项目需要 Root，多数原厂内核没有开启容器支持，因此通常需要换用社区适配内核。[^droidspaces]
- The project requires root, and because most stock kernels do not enable container support, a community-adapted kernel is usually needed.[^droidspaces]
- 帖文称项目采用 GPL-3.0 开源许可证，并给出 GitHub 项目入口。[^droidspaces]
- The post says the project is open source under GPL-3.0 and provides a GitHub project link.[^droidspaces]

## 相关 / Related

- 原文：[链接](https://x.com/lxfater/status/2129093436988907797)。 / Original: [link](https://x.com/lxfater/status/2129093436988907797).
- Topic: [手机连自有服务器操控 Agent 工作台 / Phone + own server as a mobile agent workbench](../../topics/phone-own-server-agent-workbench.md)
- Topic: [手机端 Agent 全链路开发 / Mobile-first agent full-chain development](../../topics/mobile-agent-dev-full-chain.md)

[^droidspaces]: Droidspaces: Turning an Idle Android Phone into a Zero-Overhead Linux Container Server
