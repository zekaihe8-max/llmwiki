---
type: Source
title: "ESP32 跑起图形桌面：Claude 写代码的 Bevel OS、ESP32-OS 与 BMDS"
title_en: "ESP32 Runs Desktop Systems: Bevel OS, ESP32-OS, and BMDS, with Claude Writing the Code"
description: "帖文称玩家借 Claude Code 给 ESP32 搓出完整桌面系统，作者挑了分别适配 S3 与 P4 的三款开源项目，并提醒留意芯片门槛。"
description_en: "The post says makers used Claude Code to build full desktop systems for ESP32 chips, highlighting three open-source projects for S3 and P4 boards and warning about chip requirements."
resource: https://x.com/xiaomovps/status/2127957874844541009
tags: [esp32, desktop-os, claude-code, ai-assisted, vibe-coding, vga]
sources:
  - id: esp32-desktop-systems-7fab65d7984021de
    resource: https://x.com/xiaomovps/status/2127957874844541009
    title: "ESP32 Runs Desktop Systems: Bevel OS, ESP32-OS, and BMDS, with Claude Writing the Code"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-02T21:07:32+08:00
---

# ESP32 跑起图形桌面：Claude 写代码的 Bevel OS、ESP32-OS 与 BMDS

*ESP32 Runs Desktop Systems: Bevel OS, ESP32-OS, and BMDS, with Claude Writing the Code*

帖文称，外网好几个玩家脑洞大开，带着 Claude Code 给单片机搓出了完整的图形桌面系统，连多窗口切换、看网页和打 3D 游戏全塞进去了。作者挑出三款刚火起来的开源项目，分别适配常见的 ESP32-S3 和新款 P4 板子：Bevel OS、ESP32-OS 和 BMDS。帖文同时提醒，后两套系统很吃内存，老款 ESP32 和 S3 跑不动，BMDS 目前只适配 v3.0 之前的 P4 芯片批次。[^esp32-desktop-systems-7fab65d7984021de]

The post says makers online have used Claude Code to build full graphical desktop systems for microcontrollers, complete with window switching, web browsing, and 3D gaming. The author highlights three open-source projects for common ESP32-S3 and new P4 boards: Bevel OS, ESP32-OS, and BMDS. It also warns that the latter two are memory-hungry and won't run on older ESP32 or S3 chips, and that BMDS currently supports only P4 batches from before v3.0.[^esp32-desktop-systems-7fab65d7984021de]

## 摘要 / Summary

- 帖文称 Bevel OS 在常规 ESP32-S3（N16R8）上焊上 6 颗电阻，就能输出 640×480 的 VGA 画面；接 USB 键鼠后开机只要 0.7 秒，自带窗口缩放、Alt+Tab、Wi-Fi 文本浏览器和 Doom。作者称整套约 1.1 万行 C 代码由 Claude Fable 5.2 在 Claude Code 里写成，仓库里还列了清单，记下人类全程只做焊线、插拔和打印外壳。[^esp32-desktop-systems-7fab65d7984021de]
- According to the post, Bevel OS runs on a standard ESP32-S3 (N16R8) with six resistors soldered on to output 640×480 VGA video. It boots in 0.7 seconds with USB keyboard and mouse, and includes window resizing, Alt+Tab, a Wi-Fi text browser, and Doom. The post says the roughly 11,000 lines of C were written by Claude Fable 5.2 in Claude Code, with a repository list noting that humans only soldered wires, plugged things in, and printed the case.[^esp32-desktop-systems-7fab65d7984021de]
- 帖文称 ESP32-OS 跑在微雪 ESP32-P4 的 5 寸触控板上，作者让 Claude Code 啃了六七十个小时，没套模拟器，直接用 Rust 重写了 KolibriOS 的系统调用。[^esp32-desktop-systems-7fab65d7984021de]
- According to the post, ESP32-OS runs on a Waveshare ESP32-P4 with a 5-inch touchscreen. The author spent sixty to seventy hours with Claude Code on it, used no emulator, and rewrote KolibriOS's system calls directly in Rust.[^esp32-desktop-systems-7fab65d7984021de]
- 帖文称 ESP32-OS 镜像只有 5.4MB，3.5 秒进桌面，能用支持 JS 的 NetSurf 浏览器看网页、读 PDF 和听歌，原生 Doom 稳定 55 帧、雷神之锤 27.5 帧；BMDS 则把 Olimex 的 ESP32-P4-PC 开发板变成 1280×720、60 帧的小电脑，跑着类 Unix Shell、BusyBox 和 SSH 服务，能用 pkg 命令联网装签名软件包，并开启了 RISC-V 硬件内存保护。[^esp32-desktop-systems-7fab65d7984021de]
- According to the post, ESP32-OS's image is only 5.4MB and reaches the desktop in 3.5 seconds. It can browse the web with a JavaScript-capable NetSurf browser, read PDFs, and play music, and runs Doom natively at a steady 55 fps and Quake at 27.5 fps. BMDS turns Olimex's ESP32-P4-PC board into a 1280×720, 60 fps mini-computer with a Unix-like shell, BusyBox, and an SSH service, installs signed packages over the network with the pkg command, and enables RISC-V hardware memory protection.[^esp32-desktop-systems-7fab65d7984021de]
- 帖文称后两套系统很吃内存，老款 ESP32 和 S3 跑不动，而且 BMDS 目前只适配 v3.0 之前的 P4 芯片批次，买板子前记得先对一眼文档。作者建议手里有 S3 板子的人先看第一个 Bevel OS 的开发记录和源码，手里有新款 P4 开发板的人，后两个都带 Chrome 网页刷机入口，插上数据线几分钟就能刷进去。[^esp32-desktop-systems-7fab65d7984021de]
- According to the post, the latter two systems are memory-hungry and won't run on older ESP32 or S3 chips, and BMDS currently supports only P4 batches from before v3.0, so buyers should check the documentation. The author suggests S3 owners start with Bevel OS's development notes and source, while P4 users can try the other two, which have Chrome-based web flashing portals and can be flashed in minutes with a data cable.[^esp32-desktop-systems-7fab65d7984021de]

## 相关 / Related

- 原文：[链接](https://x.com/xiaomovps/status/2127957874844541009)。 / Original: [link](https://x.com/xiaomovps/status/2127957874844541009).
- Topic: [AI 协助的系统破解移植风潮 / AI-assisted OS crack-and-port wave](../../topics/ai-assisted-os-port-wave.md)
- Topic: [可编程边缘计算 / Programmable edge compute](../../topics/programmable-edge-compute.md)
- Topic: [Claude Code 作者与社区话筒 / Claude Code authorship and community voice](../../topics/claude-code-authorship-and-voice.md)
- Topic: [芯片上的 Agent Runtime / On-chip Agent runtime](../../topics/on-chip-agent-runtime.md)

[^esp32-desktop-systems-7fab65d7984021de]: ESP32 Runs Desktop Systems: Bevel OS, ESP32-OS, and BMDS, with Claude Writing the Code
