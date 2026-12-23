---
type: evidence
title: "K3 AI Infra 模型基准测试数据 (2026-12-15)"
claim_type: "metric"
status: needs_review
verification_status: unverified
external_use: false
source_tier: tier_1_github_upstream
source_origin: "https://github.com/spacemit-com/docs-ai"
source_file: "Sources/docs-ai/zh/application_tools/ai-infra/index.md"
source_commit: "04c85790b21e0cb0af4799203856f11f64896cce"
source_section: "性能数据；LLAMA（64 个模型）；ONNX Runtime · 4 线程；ONNX Runtime · 8 线程"
source_locator: "ai-infra/index.md:14–33（口径与统计），34–2893（结果表）"
source_resolution: partial
conflicts: "同页 LLAMA 数据与 modelzoo 的 llama.cpp 基准使用不同发布包/测试口径，不可直接混用或互相换算"
source_checked_at: 2026-12-23
source_note: "2026-12-23 按 docs-ai@04c85790 新建：汇总 2026-12-15 AI Infra 报告的模型覆盖、测试口径与部分示例行；逐模型结果以原文与发布包为准。"
created: 2026-12-23
updated: 2026-12-23
aliases: ["K3 AI Infra benchmark", "AI Infra 性能数据", "k3_ai_infra_benchmark_specs", "AI Infra 模型测试结果"]
domain: edge_ai_robotics
target_audience: [AI 算法工程师, 系统架构师]
---

# K3 AI Infra 模型基准测试数据 (2026-12-15)

> [!TIP]
> **💡 工程师导读与排坑焦点**：存放 K3 在 **Bianbu 4.0.9** 环境下，LLAMA 与 ONNX Runtime 两类推理方案的 AI Infra 测试覆盖与结果入口。
> **目标读者**：`AI 算法工程师 / 系统架构师` | **技术领域**：`edge_ai_robotics`

## 1. 测试范围与版本

- **来源**：docs-ai `zh/application_tools/ai-infra/index.md`（`04c85790`），测试报告日期 **2026-12-15**，测试平台 **K3**，软件环境 **Bianbu 4.0.9**。
- **数据量**：**LLAMA 64 个模型**；**ONNX Runtime 4 线程 121 个模型**、**8 线程 121 个模型**，合计 **306 条模型结果**。
- **完整发布包**：[AI Infra 2026-12-15 发布包](https://archive.spacemit.com/spacemit-ai/ai-infra/ai-infra-20261215.tar.gz)（含 LLAMA、ONNX Runtime 详细报告）。

## 2. 指标口径

- **LLAMA**：按模型类型列出线程数、输入规模、预处理及编码耗时、预填充与生成吞吐、服务端 TTFT、token 数、帧率和实时率等；LLM 使用 `pp1k`/`pp10k` 与 `tg512@1k`/`tg512@10k` 口径。
- **ONNX Runtime**：4/8 线程分别列出数据类型、输入规格、加载耗时、推理耗时与吞吐。
- **任务类型**：覆盖 LLM、VLM、ASR、TTS、Embed、Rerank、Intent 及 VL Embed / VL Rerank；表格按任务分组、组内按模型名排序，`—` 表示详细报告无有效数值。
- **耗时定义**：`耗时 (s)` 为从开始处理输入到完整输出生成的墙钟时间，包含该任务实际执行的预处理、编码和推理/生成时间。

## 3. 查阅方式与示例

完整逐模型表见原文（约 2893 行）与发布包。例如 LLAMA 表中 `Qwen3-30B-A3B-Instruct-2507-Q4_0` 记录为：threads=8、pp1k 109.34 t/s、tg512@1k 10.1 t/s、pp10k 38.4 t/s、tg512@10k 5.43 t/s。该数值与 [[Evidence/k3_ai_performance_data|K3 modelzoo llama.cpp 基准]] 属不同发布包/测试口径，不能混用或互相换算。

> [!WARNING]
> 本页是固定版本与固定测试条件下的结果记录，不等于所有设备、内存配置、量化方式或模型版本的性能保证；对外引用须同时给出模型、量化、线程、输入规模和软件版本。
