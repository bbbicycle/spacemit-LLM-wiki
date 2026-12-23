---
type: knowledge_atom
title: "SpaceAI 端侧大模型量化与部署专题档案"
domain: edge_ai_robotics
target_audience: [AI算法工程师, 软件开发工程师]
status: "needs_review"
created: 2026-08-10
updated: "2026-12-23"
aliases: [SpaceAI_端侧大模型量化与部署专题档案, SpaceAI Deployment Dossier, SpaceAI SDK Guide]
source_file: "Sources/docs-ai/zh/architecture/concept.md"
source_commit: "2b3894e983a295ed0278bc625867e0c132e0e259"
source_locator: "4.1 设计理念；4.1.1 概述；4.1.2 架构实践"
source_resolution: "partial"
verification_status: "unverified"
source_checked_at: "2026-12-23"
source_note: "2026-12-23 同步 docs-ai@04c85790 的 AI Computer 解决方案目录重构与 AI Infra 入口（新增 ai-infra/index.md，llmsdk/speechsdk 已并入 AI SDK）；保留底层量化与芯片算力章节既有基线及核验状态。"
source_origin: "https://github.com/spacemit-com/docs-ai"
source_related_file: ["Sources/docs-ai/zh/compute_stack/ai_compute_stack.md", "Sources/docs-ai/zh/compute_stack/ai_compute_stack/onnxruntime.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/index.md", "Sources/docs-ai/zh/application_tools/ai-infra/index.md"]
source_related_commit: ["2b3894e983a295ed0278bc625867e0c132e0e259", "2b3894e983a295ed0278bc625867e0c132e0e259", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce"]
---

# SpaceAI 端侧大模型量化与部署专题档案

> [!TIP]
> **💡 工程师导读与排坑焦点**：详解 SpacemiT AI CPU（A60 智算核）同构融合原理、XSlim 量化工具链、ONNX Runtime `SpaceMITExecutionProvider` 接入、vLLM / llama.cpp 端侧部署及官方 AI Computer 解决方案矩阵。
> **目标读者**：`AI算法工程师 / 软件开发工程师` | **技术领域**：`edge_ai_robotics`

本专题档案系统性解构基于 SpacemiT K1 与 K3 RISC-V 平台的 SpaceAI 软件栈全景。涵盖同构智算核架构原理、XSlim 工具链量化转码、ONNX Runtime 专属硬件执行提供者接入、端侧 LLM 推理引擎部署，以及官方发布的 AI Computer 桌面级解决方案矩阵。

---

## 1. 同构智算核 (AI CPU) 与 IME 矩阵扩展原理

传统的 AI 加速依赖异构 NPU/GPGPU，带来繁重的驱动层与上下文切换开销。SpacemiT 提出了 **AI CPU 同构融合技术**：

下图以 **K1 A60** 为例，256-bit RVV、512 KB TCM 与 LPDDR4/4X 均不能泛化到 K3。官方 AI 文档将 K1 的四个增强核称为 A60，K1 产品简介采用八核 X60 的产品口径；具体使用时保留来源差异。

```mermaid
graph TD
    UserApp[用户软件 / 应用线程] --> LinuxKernel[Linux 标准线程调度]
    LinuxKernel --> AICPU[SpacemiT A60 智算核 (AI CPU)]

    subgraph HardwareCore [智算核同构内部]
        AICPU --> Scalar[Scalar 标量指令]
        AICPU --> Vector[RVV 1.0 256-bit 向量指令]
        AICPU --> IME[IME 矩阵指令 vmadot (4x8x4 TensorCore)]
    end

    subgraph MemoryAccess [零 DMA 延时访问]
        IME --> TCM[512KB 紧耦合加速存储器 (TCM)]
        TCM --> LPDDR4[32-bit LPDDR4/4X 物理内存]
    end
```

详细的 `cpufp` 算力实测数据（2.046 TOPS Int8 / 533.65 GFLOPS FP16）请参考 [[Evidence/space_ai_architecture_specs|A60 AI CPU 智算核规格]]。

---

## 2. XSlim 模型量化与裁剪工具链

针对 K1 平台有限的物理内存带宽（此处 10.6 GB/s 为 K1 条件），可按所用 SDK 与模型要求通过 XSlim 进行量化：

1. **PTQ 静态后量化**：准备少量校准数据集，执行张量级与通道级量化。
2. **算子融合**：自动将 Conv+BN+ReLU、MatMul+Add 融合成 IME 硬件直接支持的超节点算子。
3. **输出导出**：生成集成 `SpaceMITExecutionProvider` 描述节点的 `.onnx` 模型。

工具链参数与命令请参阅 [[Evidence/space_ai_software_stack_specs|SpaceAI 软件栈与 XSlim 规格]]。

---

## 3. ONNX Runtime 硬件执行提供者 (EP) 接入

以下为待核验的 K1 A60 接入示例，API 名称与 GEMM 执行路径须按实际 ONNX Runtime 版本确认，不能直接套用于 K3：

```cpp
// C++ API 接入示例
Ort::Env env(ORT_LOGGING_LEVEL_WARNING, "SpacemiT_AI");
Ort::SessionOptions session_options;

// 追加 SpacemiT 专属 Execution Provider
Ort::ThrowOnError(OrtSessionOptionsAppendExecutionProvider_SpaceMIT(session_options, 0));

Ort::Session session(env, "quantized_model.onnx", session_options);
```

---

## 4. 端侧大模型 (LLM) 推理引擎部署

1. **llama.cpp 部署**：
   通过编译标志 `-DGGML_CPU_RISCV64_SPACEMIT=ON` 开启 IME 矩阵加速，部署 Q4_K_M 4-bit 量化 GGUF 模型。
2. **vLLM 服务部署**：
   利用 SpacemiT vLLM 分支启动 Open-AI 兼容的 Web API 服务，支持并发 Context 缓存优化。

更详细的大模型实测与调频干货请查阅 [[Knowledge_Atoms/K1大模型本地推理与AI算力专题档案|K1 大模型本地推理专题]] 与 [[Knowledge_Atoms/K3大模型本地推理与AI算力专题档案|K3 大模型本地推理专题]]。

---

## 5. 官方 AI Computer 落地应用与评估方案全景

SpacemiT 基于 K 系列计算平台，在官方 `docs-ai` 中推出了从 Agent OS 底座到桌面应用的完整 AI Computer 方案矩阵（完整细节与架构见 [[Knowledge_Atoms/Bianbu_Agentic与BiBit桌面助理专题档案|Bianbu Agentic 与 BiBit 桌面助理专题档案]]）：

*   **Bianbu Agentic & BiBit 桌面助理**：面向 K 系列设备的 Agent OS 智能体系统底座，以及内建于 Bianbu 桌面的原生系统级 AI 助理（支持端侧意图识别、本地语义文件检索、能力中心、MCP 与 `securityd` 沙箱隔离）。
*   **AI NAS & 智能办公工具（File2MD / 知了 Zenow / 与会 Yumeet）**：覆盖带本地推理能力的 AI NAS、PDF/Office 转 Markdown（File2MD）、离线知识助手（知了）与离线会议语音处理（与会，1～8 路实时 ASR）。
*   **见智 (Seewise) & 多路视觉分析 (YOLO Demo)**：支持本地视频与 RTSP 摄像头接入的自然语言视频检索，以及 4/9/12 路实时 YOLO 视频分析。
*   **点将 (Agentforce) 与智能体框架适配**：基于 Hermes Agent 和 OpenClaw 的可视化数字员工管理平台，并支持 Claude Code、OpenClaw、Hermes 与 DeepSeek Harness 在 K 系列平台运行。
*   **SpacemiT AI Lab 在线评估云平台**：官方搭建的网页化 K3 算力沙箱体验平台，开发者无需实体开发板即可一键申请云端 K3 实例进行模型评测。
