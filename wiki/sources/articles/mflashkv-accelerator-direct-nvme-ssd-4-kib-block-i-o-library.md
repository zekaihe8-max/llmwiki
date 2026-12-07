---
type: Source
title: "MFlashKV：加速器直连 NVMe SSD 的 4 KiB 块 I/O 库"
title_en: "MFlashKV: Accelerator Direct NVMe SSD 4 KiB Block I/O Library"
description: "MFlashKV 让 CUDA 或 Ascend 加速器内核通过 RoCEv2/URMA 直接读写 NVMe SSD 上的 4 KiB 数据块。"
description_en: "MFlashKV lets CUDA or Ascend accelerator kernels directly read and write 4 KiB data blocks on NVMe SSD via RoCEv2/URMA."
resource: https://github.com/MiniMax-AI/MFlashKV
tags: [mflashkv, nvme, gpu, ascend, rdma, block-io]
sources:
  - id: mflashkv
    resource: https://github.com/MiniMax-AI/MFlashKV
    title: "MFlashKV: Accelerator Direct NVMe SSD 4 KiB Block I/O Library"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T19:51:37+08:00
---

# MFlashKV：加速器直连 NVMe SSD 的 4 KiB 块 I/O 库

*MFlashKV: Accelerator Direct NVMe SSD 4 KiB Block I/O Library*

「帖文称」MFlashKV 是 MiniMax-AI 开源的加速器块 I/O 库，让 CUDA warp 或 Ascend AIV 内核直接读写 NVMe SSD 上的 4 KiB 块。CUDA 后端通过 DOCA GPUNetIO 驱动 RoCEv2 RC 队列对，Ascend 后端通过 AIV 驱动专用 UDMA 队列连接本地 CPU URMA 端点。应用自行持有载荷内存，按链路分组请求，在原生流上提交并批量排水。SSD 主机上的 mflashkv_target.ko 内核模块独占选定 NVMe 控制器，向发起方暴露队列、数据槽和门铃；读写会直接覆盖 4 KiB 块，覆写元数据可能导致文件系统不可挂载，因此建议仅在可擦除的离线 SSD 上运行写入示例。[^mflashkv]

MFlashKV is MiniMax-AI's open-source accelerator block I/O library that lets CUDA warps or Ascend AIV kernels directly read and write 4 KiB blocks on NVMe SSD. The CUDA backend drives a RoCEv2 RC queue pair via DOCA GPUNetIO, while the Ascend backend drives a dedicated UDMA queue to a local CPU URMA endpoint. Applications own payload memory, group requests by link, and submit and drain batches on native streams. The mflashkv_target.ko kernel module on the SSD host exclusively owns the selected NVMe controller and exposes queues, data slots, and doorbells to the initiator. Reads and writes overwrite 4 KiB blocks directly; overwriting metadata can make filesystems unmountable, so write examples should run only on a dedicated offline SSD whose contents can be overwritten.[^mflashkv]

## 摘要 / Summary

- CUDA 发起端需要 Linux x86-64、Hopper 或更新 GPU、DOCA GPUNetIO 支持的 RoCEv2 NIC、CUDA Toolkit、DOCA 3.4、libibverbs/libmlx5 开发文件以及 GPUDirect RDMA 对等内存支持。[^mflashkv]
- The CUDA initiator requires Linux x86-64, Hopper or newer GPU, RoCEv2 NIC supported by DOCA GPUNetIO, CUDA Toolkit, DOCA 3.4, libibverbs/libmlx5 development files, and GPUDirect RDMA peer-memory support.[^mflashkv]
- Ascend 发起端需要 Linux AArch64、Ascend 950 AIV、UDMA、CANN 与 Bisheng、匹配的 ACLSHMEM 源和库、HCCP 头文件、libRA 和 liburma。[^mflashkv]
- The Ascend initiator requires Linux AArch64, Ascend 950 AIV, UDMA, CANN with Bisheng, matching ACLSHMEM source and library, HCCP headers, libRA and liburma.[^mflashkv]
- mflashkv_target.ko 内核模块独占 NVMe 控制器；接管前需卸载文件系统、禁用交换并停止 I/O，原生驱动解绑后 Linux 将失去块设备访问，重新绑定后才能重新发现分区。[^mflashkv]
- The mflashkv_target.ko kernel module takes exclusive control of the NVMe controller; before takeover, filesystems must be unmounted, swap disabled, and I/O stopped, and after the native driver is unbound Linux loses block-device access until the driver is rebound.[^mflashkv]
- CUDA 与 Ascend 后端共享同一描述符数组、设备端请求计数和每请求状态布局，分别由 mflashkv::cuda 和 mflashkv::ascend API 在原生流上提供连接设置与内核启动。[^mflashkv]
- Both CUDA and Ascend backends share the same descriptor array, device-side request counts, and per-request status layout, with mflashkv::cuda and mflashkv::ascend APIs supplying connection setup and kernel launch on native streams.[^mflashkv]
- CUDA 队列深度可选 256、512、1024 或 2048（默认 2048），构建目标包括 cuda、ascend、target（verbs/urma）和 target-hbm。[^mflashkv]
- CUDA queue depth can be 256, 512, 1024, or 2048 (default 2048), with build targets cuda, ascend, target (verbs/urma), and target-hbm.[^mflashkv]
- 写入操作绕过文件系统并从命名空间 1 起按 4 KiB 块计数，覆写元数据可能使整个文件系统无法挂载，且重新绑定驱动无法撤销写入。[^mflashkv]
- Write operations bypass the filesystem and count 4 KiB blocks from the start of namespace 1; overwriting metadata can make the entire filesystem unmountable and cannot be undone by rebinding the driver.[^mflashkv]

## 相关 / Related

- 原文：[链接](https://github.com/MiniMax-AI/MFlashKV)。 / Original: [link](https://github.com/MiniMax-AI/MFlashKV).
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [深后端与 JIT 前端 / Deep backends and JIT frontends](../../topics/deep-backends-and-jit-frontends.md)
- Topic: [可编程边缘计算 / Programmable edge compute](../../topics/programmable-edge-compute.md)

[^mflashkv]: MFlashKV: Accelerator Direct NVMe SSD 4 KiB Block I/O Library
