---
type: Source
title: "腾讯混元 3D 上线 Hy3D PolyGen 3.0 智能拓扑建模"
title_en: "Tencent Hunyuan 3D Launches Hy3D PolyGen 3.0 Intelligent Topology Modeling"
description: "腾讯混元 3D 发布 Hy3D PolyGen 3.0 及 flash 版，支持从概念图或高模快速生成游戏引擎可用的四边面低模。"
description_en: "Tencent Hunyuan 3D launches Hy3D PolyGen 3.0 and flash version, supporting rapid generation of engine-ready quad low-poly models from concept art or high-poly models."
resource: https://x.com/0xLogicrw/status/2130569877593465001
tags: [tencent, hunyuan-3d, 3d-generation, game-assets, polygen]
sources:
  - id: tencent-hunyuan-3d-hy3d-polygen-3-0
    resource: https://x.com/0xLogicrw/status/2130569877593465001
    title: "Tencent Hunyuan 3D Launches Hy3D PolyGen 3.0 Intelligent Topology Modeling"
generated:
  by: openrouter/nvidia/nemotron-3.5-super-vl:free
  at: 2026-12-10T09:55:07+08:00
---

# 腾讯混元 3D 上线 Hy3D PolyGen 3.0 智能拓扑建模

*Tencent Hunyuan 3D Launches Hy3D PolyGen 3.0 Intelligent Topology Modeling*

「帖文称」腾讯混元 3D 正式上线智能拓扑模型 Hy3D PolyGen 3.0，并同步推出快速版 Hy3D PolyGen 3.0 flash，用户上传概念图或导入雕刻、扫描高模，最快 15 秒即可生成可直接放入游戏引擎的原生四边面中低模。该系列并非 Hy3D 3.6 的减面版，而是采用离散空间量化自回归网格生成架构的另一条模型线，专攻游戏级拓扑重构。官方自测显示新版四边面占比平均达 88.6%，面数上限提升至 6 万面，空间量化精度升至 4K，目前已在腾讯混元 3D Studio 开放网页体验并通过腾讯云 TokenHub 提供 API。[^tencent-hunyuan-3d-hy3d-polygen-3-0]

The post states that Tencent Hunyuan 3D has officially launched the intelligent topology model Hy3D PolyGen 3.0, alongside a fast version called Hy3D PolyGen 3.0 flash. Users can upload concept art or import sculpted/scanned high-poly models to generate native quad mid/low-poly models ready for game engines in as fast as 15 seconds. The series is not a decimated version of Hy3D 3.6, but a separate model line using discrete spatial quantization autoregressive mesh generation architecture focused on game-level topology reconstruction. Official self-tests show the new version averages 88.6% quad ratio, with face limit raised to 60k and spatial quantization precision upgraded to 4K. It is now available via Tencent Hunyuan 3D Studio web experience and Tencent Cloud TokenHub API.[^tencent-hunyuan-3d-hy3d-polygen-3-0]

## 摘要 / Summary

- PolyGen 3.0 与 flash 版：flash 最快 15 秒出模，旗舰版 30 秒交付，支持自定义目标面数并一次导出多档版本供引擎按观看距离切换细节。[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- PolyGen 3.0 and flash version: flash outputs models in as fast as 15 seconds, flagship version delivers in 30 seconds, supports custom target face count and exports multiple LOD versions at once for engine detail switching by viewing distance.[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- 四边面占比：官方 5 组案例全部超过 80%，平均 88.6%，高于旧版 58.7%，其中生物类案例从 19.8% 升至 88.8%。[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- Quad ratio: all five official cases exceed 80%, averaging 88.6%, higher than the old version's 58.7%; creature cases rose from 19.8% to 88.8%.[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- 规格升级：空间量化精度从 1024 级升至 4K（4096 级），可用顶点落位扩大 64 倍，面数上限从 2 万面提至 6 万面。[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- Spec upgrades: spatial quantization precision upgraded from 1024 levels to 4K (4096 levels), available vertex positions expanded 64x, face count upper limit raised from 20k to 60k.[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- 架构定位：PolyGen 系列采用离散空间量化的自回归网格生成架构，直接逐面吐出结构化网格，区别于 Hy3D 3.6 的 3D 扩散（VAE + DiT）高模路线。[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- Architecture positioning: PolyGen series uses discrete spatial quantization autoregressive mesh generation architecture to output structured meshes face by face, differing from Hy3D 3.6's 3D diffusion (VAE + DiT) high-poly route.[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- 自动拆件与工作流：可自动拆成独立网格（如车身、炮塔、炮管），既能接 Hy3D 3.6 高模洗低模，也能直接从单张概念图出低模。[^tencent-hunyuan-3d-hy3d-polygen-3-0]
- Auto part splitting and workflow: can automatically split into independent meshes (e.g., body, turret, gun barrel); can either convert Hy3D 3.6 high-poly to low-poly or directly generate low-poly from a single concept art.[^tencent-hunyuan-3d-hy3d-polygen-3-0]

## 相关 / Related

- 原文：[链接](https://x.com/0xLogicrw/status/2130569877593465001)。 / Original: [link](https://x.com/0xLogicrw/status/2130569877593465001).
- Topic: [仿真就绪开放三维资产 / Simulation-ready open 3D assets](../../topics/simulation-ready-open-3d-assets.md)
- Topic: [Pro 与 Flash 模型策略 / Pro vs Flash model strategy](../../topics/pro-vs-flash-model-strategy.md)
- Topic: [Vibe Gaming 模型拐点 / Vibe-gaming model inflection points](../../topics/vibe-gaming-model-inflection.md)
- Topic: [生图姿势参考库与质量边界 / Pose reference libraries and quality boundaries](../../topics/image-generation-pose-reference-libraries.md)

[^tencent-hunyuan-3d-hy3d-polygen-3-0]: Tencent Hunyuan 3D Launches Hy3D PolyGen 3.0 Intelligent Topology Modeling
