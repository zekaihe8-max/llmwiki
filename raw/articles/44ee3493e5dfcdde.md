[/lxfater](/lxfater)
[铁锤人](/lxfater)
[@lxfater](/lxfater)

Show translation
16GB 显存消费卡，连 167GB 的 DeepSeek-V4-Flash 都能直接跑了！！

SGLang 刚把 Paged Experts 合进主干，启动加个 --enable-paged-experts 就能开。官方用 16GB RTX 5070 Ti 配 62GB 内存实测，单请求生成速度：
- Qwen3-30B（17GB）：241.5 tok/s
- Qwen3-Next-80B（48GB）：116.2 tok/s
- DeepSeek-V4-Flash（167GB，加 NVMe）：13.0 tok/s

PCIe 比显存慢 16 倍，权重放内存里，速度为啥没减少呢？

传统卸载每吐一个 token 都要把卸出的权重全搬一遍，稠密模型卸 6% 耗时就翻倍。但 MoE 每层上百个专家，每个 token 只用几个，连续 token 还会反复命中同一批热专家

SGLang 干脆把显存当专家缓存用，只留热专家，全量放内存，装不下再垫 NVMe。推理时没命中的再按需搬进来，顶掉最久没用的

像 Qwen3-30B 每层 128 个专家，留 91 个在显存，没命中要临时搬的只有 0.8%

跟丢给 CPU 算的方案不同。查哪几个没命中、搬进显存，全在 GPU 里搞定，不用等 CPU，计算也留在显卡上

所以原算子不用改，结果跟整模放显存完全一样，不掉精度，架构见图 1

就算显卡本来装得下，也能少留几个专家，把省出的显存给 KV cache，换更长上下文或更高并发

以前 16GB 卡跑大 MoE，只能压极限量化或靠 CPU 硬扛。现在 SGLang 直接合进主干，有大内存的加个参数就能试了！

实测和启动命令放下面👇
[lmsys.org/blog/2026-12-0…](https://t.co/KYcA00A1Bq)

[View media](/lxfater/status/2128391126742683860/photo/1)
read image descriptionALT

[/lmsysorg/status/2128232226332745953](/lmsysorg/status/2128232226332745953)[/lmsysorg](/lmsysorg)[LMSYS Org](/lmsysorg)
[@lmsysorg](/lmsysorg)

[14h](/lmsysorg/status/2128232226332745953)

🚀 We ran DeepSeek-V4-Flash (167 GB) on a 16 GB GPU. And it actually works!!

Introducing Paged Experts.

MoE models only use a few experts at a time. Why not put just the active ones on the GPU, and leave the rest in RAM and SSD?

With that, large MoE models can now run on

00:00
