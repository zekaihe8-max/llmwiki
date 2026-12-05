---
type: Source
title: "Droidspaces：在已 root 的安卓与 Linux 上原生运行完整 Linux 容器"
title_en: "Droidspaces: full Linux distro containers on rooted Android and Linux at native speed"
description: "Droidspaces 让已 root 的安卓手机或 Linux PC 通过小型静态二进制和安卓 App 运行完整 Linux 发行版容器。"
description_en: "Droidspaces runs full Linux distribution containers on rooted Android phones or Linux PCs using a small static binary and an Android app."
resource: https://github.com/ravindu644/Droidspaces-OSS
tags: [android, linux, containers, root, systemd, docker]
sources:
  - id: droidspaces-oss
    resource: https://github.com/ravindu644/Droidspaces-OSS
    title: "Droidspaces: full Linux distro containers on rooted Android and Linux at native speed"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-05T20:06:26+08:00
---

# Droidspaces：在已 root 的安卓与 Linux 上原生运行完整 Linux 容器

*Droidspaces: full Linux distro containers on rooted Android and Linux at native speed*

据仓库说明，Droidspaces 可在已 root 的安卓手机或 Linux PC 上以容器方式运行完整 Linux 发行版。每个容器在宿主内核上启动自己的 init 系统，例如 systemd、OpenRC 或其他；仓库称这一过程没有模拟、也没有虚拟机，程序以原生速度运行，并由约 450 KB 的静态二进制配合安卓 App 完成驱动。[^droidspaces-oss]

According to the repository, Droidspaces runs full Linux distributions as containers on rooted Android phones or Linux PCs. Each container boots its own init system on the host kernel, such as systemd, OpenRC, or another; the repository states there is no emulation or virtual machine, programs run at native speed, and a roughly 450 KB static binary is driven by an Android app.[^droidspaces-oss]

## 摘要 / Summary

- 仓库称支持 Ubuntu、Debian、Fedora、Arch、Alpine、NixOS、OpenWrt 等发行版，并让各发行版自己的 init 作为 PID 1 运行。[^droidspaces-oss]
- The repository states support for Ubuntu, Debian, Fedora, Arch, Alpine, NixOS, OpenWrt and more, with each distribution's own init running as PID 1.[^droidspaces-oss]
- 网络方面支持开箱即用的 NAT 模式、经 OpenWrt 等路由容器转发的 Gateway 模式，以及直接接入有线局域网的 macvlan。[^droidspaces-oss]
- Networking supports out-of-the-box NAT mode, gateway mode routing containers through a router container such as OpenWrt, and macvlan for direct wired LAN attachment.[^droidspaces-oss]
- 安卓端需要已 root 的设备以及具备 Droidspaces 所需选项的内核；仓库推荐 KernelSU，并说明 Magisk 和 APatch 也可用。[^droidspaces-oss]
- Android requires a rooted device and a kernel with the options Droidspaces needs; the repository recommends KernelSU and notes Magisk and APatch also work.[^droidspaces-oss]
- 容器内可以运行 Docker 和 Podman；Allow Sandboxing 还允许 rootless Docker、Podman、Flatpak 和 bwrap 构建自己的沙箱。[^droidspaces-oss]
- Docker and Podman can run inside a container, and Allow Sandboxing also lets rootless Docker, Podman, Flatpak, and bwrap build their own sandboxes.[^droidspaces-oss]
- 在安卓上，容器可以开机自启，并在 App 打开、关闭或卸载后继续运行。[^droidspaces-oss]
- On Android, a container can start at boot and keep running whether the app is open, closed, or uninstalled.[^droidspaces-oss]
- 仓库警告 Droidspaces 是特权容器运行时，容器内的恶意 root 进程可能触达宿主，日常应使用带 sudo 的普通用户。[^droidspaces-oss]
- The repository warns that Droidspaces is a privileged container runtime: a hostile root process inside a container can reach the host, so daily work should use a normal user with sudo.[^droidspaces-oss]

## 相关 / Related

- 原文：[链接](https://github.com/ravindu644/Droidspaces-OSS)。 / Original: [link](https://github.com/ravindu644/Droidspaces-OSS).
- Topic: [可编程边缘计算 / Programmable edge compute](../../topics/programmable-edge-compute.md)
- Topic: [手机连自有服务器操控 Agent 工作台 / Phone + own server as a mobile agent workbench](../../topics/phone-own-server-agent-workbench.md)
- Topic: [芯片上的 Agent Runtime / On-chip Agent runtime](../../topics/on-chip-agent-runtime.md)

[^droidspaces-oss]: Droidspaces: full Linux distro containers on rooted Android and Linux at native speed
