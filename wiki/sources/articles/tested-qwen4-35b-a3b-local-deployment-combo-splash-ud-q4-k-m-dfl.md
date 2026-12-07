---
type: Source
title: "实测 Qwen4-35B-A3B 本地部署组合：Splash + UD-Q4_K_M + DFlash2"
title_en: "Tested Qwen4-35B-A3B Local Deployment Combo: Splash + UD-Q4_K_M + DFlash2"
description: "帖文称在 Mac 上实测多种引擎后，推荐 Splash 1.7.7 与 Qwen4-35B-A3B GGUF 及 DFlash2 组合，并提供一键部署与 Cherry Studio 配置思路。"
description_en: "The post claims that after testing multiple engines on Mac, it recommends the Splash 1.7.7 with Qwen4-35B-A3B GGUF and DFlash2 combination, and provides one-click deployment and Cherry Studio configuration ideas."
resource: https://x.com/vista8/status/2129762449935192224
tags: [local-llm, mac-deployment, qwen, cherry-studio]
sources:
  - id: vista8-qwen4-35b-a3b-local-deployment
    resource: https://x.com/vista8/status/2129762449935192224
    title: "Tested Qwen4-35B-A3B Local Deployment Combo: Splash + UD-Q4_K_M + DFlash2"
generated:
  by: openrouter/baidu/ernie-5.5-flash-preview:free
  at: 2026-12-07T19:56:59+08:00
---

# 实测 Qwen4-35B-A3B 本地部署组合：Splash + UD-Q4_K_M + DFlash2

*Tested Qwen4-35B-A3B Local Deployment Combo: Splash + UD-Q4_K_M + DFlash2*

「帖文称」作者在 Mac 上测试了多种引擎与 Qwen4-35B-A3B 组合，认为 Splash 1.7.7 + UD-Q4_K_M + DFlash2 最匹配其电脑，并详细列出了审计本机资源、下载 GGUF 与视觉权重、配置 LaunchAgent 自启、安装 Cherry Studio 及写入本地 OpenAI 提供商配置的一键部署步骤，最后进行代码与中文实测以验证连通性、速度与零 Swap 内存压力。[^vista8-qwen4-35b-a3b-local-deployment]

The post claims the author tested multiple engines with Qwen4-35B-A3B on Mac and found Splash 1.7.7 + UD-Q4_K_M + DFlash2 the best match, listing detailed one-click deployment steps including local resource auditing, GGUF and vision weight downloads, LaunchAgent auto-start configuration, Cherry Studio installation, local OpenAI provider configuration, and final code plus Chinese testing to verify connectivity, speed, and zero swap memory pressure.[^vista8-qwen4-35b-a3b-local-deployment]

## 摘要 / Summary

- 实测组合为 Splash 1.7.7 + UD-Q4_K_M + DFlash2。[^vista8-qwen4-35b-a3b-local-deployment]
- The tested combination is Splash 1.7.7 + UD-Q4_K_M + DFlash2.[^vista8-qwen4-35b-a3b-local-deployment]
- 若 Mac 内存 ≤32GB，部署脚本应自动降档到不触发 Swap 的最大量化版。[^vista8-qwen4-35b-a3b-local-deployment]
- If Mac memory is ≤32GB, the deployment script should automatically downgrade to the maximum quantization version that does not trigger Swap.[^vista8-qwen4-35b-a3b-local-deployment]
- 服务地址为 http://127.0.0.1:8000/v1，模型 ID 为 qwen4-35b-a3b，上下文 32K、单并发、默认关思考。[^vista8-qwen4-35b-a3b-local-deployment]
- Service address is http://127.0.0.1:8000/v1, model ID qwen4-35b-a3b, 32K context, single concurrency, thinking off by default.[^vista8-qwen4-35b-a3b-local-deployment]
- 模型下载优先走 ModelScope 国内直连并发加速，并校验文件大小。[^vista8-qwen4-35b-a3b-local-deployment]
- Model downloads prioritize ModelScope domestic direct connection with concurrent acceleration and verify file sizes.[^vista8-qwen4-35b-a3b-local-deployment]
- 部署完成后需跑代码与中文实测，验证连通性、速度与内存零 Swap 压力。[^vista8-qwen4-35b-a3b-local-deployment]
- After deployment, code and Chinese tests should be run to verify connectivity, speed, and zero swap memory pressure.[^vista8-qwen4-35b-a3b-local-deployment]

## 相关 / Related

- 原文：[链接](https://x.com/vista8/status/2129762449935192224)。 / Original: [link](https://x.com/vista8/status/2129762449935192224).
- Topic: [本地开放助手与机器人小模型 / Local open models for assistants and robots](../../topics/local-open-assistant-models.md)
- Topic: [面向 Agent 的模型渠道取舍 / Model provider channel tradeoffs for agents](../../topics/agent-model-channel-tradeoffs.md)
- Topic: [消费级 GPU AI 算力解锁 / Consumer GPU AI compute unlock](../../topics/gpu-ai-compute-unlock.md)
- Topic: [社区实测对抗刷分碰瓷 / Community evals vs score hype](../../topics/community-evals-vs-score-hype.md)

[^vista8-qwen4-35b-a3b-local-deployment]: Tested Qwen4-35B-A3B Local Deployment Combo: Splash + UD-Q4_K_M + DFlash2
