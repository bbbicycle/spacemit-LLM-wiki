---
type: evidence
title: "SpacemiT SpaceAI 软件栈与模型量化组件规格"
domain: edge_ai_robotics
target_audience: [AI算法工程师, 软件开发工程师]
status: "needs_review"
verification_status: unverified
external_use: false
source_file: "Sources/docs-ai/zh/compute_stack/ai_compute_stack.md"
source_origin: "https://github.com/spacemit-com/docs-ai"
source_commit: "5c7ba8e6d2b9ab47d036c69e7d26f14c582e654f"
source_section: "多层级交付；端到端模型推理；SpacemiT-EP 架构与 2.0.x 迁移；XSlim QuickStart"
source_resolution: partial
source_checked_at: 2027-01-01
source_note: "2027-01-01 按 docs-ai@5c7ba8e6（含上游 f9216f9 SpacemiT-EP 2.1.0-a4 改版）同步 SpacemiT-EP 架构、Plugin EP / EPC AOT、SpeRT 0.7.6 依赖与 XSlim CLI；未在实物运行验证，总览中的 AI 算子加速库细节仍待核验。"
source_related_file: ["Sources/docs-ai/zh/compute_stack/ai_compute_stack/onnxruntime.md", "Sources/docs-ai/zh/compute_stack/ai_compute_stack/xslim.md"]
source_related_commit: ["5c7ba8e6d2b9ab47d036c69e7d26f14c582e654f", "5c7ba8e6d2b9ab47d036c69e7d26f14c582e654f"]
created: 2026-08-10
updated: "2027-01-01"
aliases: [space_ai_software_stack_specs, SpaceAI Stack Specs, XSlim Specs]
---

# SpacemiT SpaceAI 软件栈与模型量化组件规格

> [!TIP]
> **💡 工程师导读与排坑焦点**：记录 SpacemiT 官方 AI 计算软件栈组件、SpacemiT-EP（ONNX Runtime Plugin EP / EPC AOT）`2.1.0-a4` 规格与 2.0.x 迁移差异、XSlim 量化工具链 CLI 及配套组件。
> **目标读者**：`AI算法工程师 / 软件开发工程师` | **技术领域**：`edge_ai_robotics`

本文档汇总 SpacemiT 提供的 SpaceAI 软件栈（SpaceAI Compute Stack）多层级交付组件规格与关键接口参数。

---

## 1. 软件栈多层级交付组件矩阵

| 交付层级 | 核心组件名称 | 交付形式 / API 接口 | 功能与技术特性 |
| :--- | :--- | :--- | :--- |
| **端到端推理** | **SpacemiT-EP（ONNX Runtime / EPC）** | `SpacemiTExecutionProvider`（Plugin EP） / `spacemit-epc`（EPC AOT） | 面向 K1 / K3 的推理加速引擎，支持 Linux 与 OpenHarmony；支持 Default Eager 与零 ORT 依赖的 EPC bundle 独立部署 |
| **模型量化精简** | **XSlim** | Python SDK（`xslim.quantize_onnx_model`）& 命令行（`python3 -m xslim`） | PTQ 模型量化与精简工具链，支持静态 INT8、动态量化（`--dynq`）与 FP16（`--fp16`） |
| **大模型推理** | **llama.cpp** | C++/Python 接口 | 面向 K1 / K3 平台的 GGUF 大模型推理引擎 |
| **高性能服务** | **vLLM** | OpenAI API 兼容服务 | 高吞吐大模型推理与 Web 服务框架 |
| **算子加速库** | **SpaceCV / SpaceMath** | C/C++ 库（总览细节仍标注待补） | 视觉与基础数学算子加速组件 |
| **AI 编程语言** | **Triton** | Python 交互模式 | 针对 RISC-V Vector/IME 的 AI 算子 DSL |

---

## 2. XSlim 量化工具链规格

* **安装方式**：`pip install xslim`（开源仓库 `spacemit-com/xslim`）。
* **校准策略**：`xslim.md` 记录支持 `default`、`kl`、`minmax`、`percentile`、`mse` 校准方式，通过 JSON 配置文件与校准数据集控制量化参数。
* **命令行用法**（`quick_start.md` 写作 `python3 -m xslim`，`xslim.md` 写作 `python -m xslim`）：
  ```bash
  # 静态 INT8 量化（需准备 JSON 配置与校准集）
  python3 -m xslim -c ./demo_json.json -i demo.onnx -o demo.q.onnx

  # 动态量化（无需 JSON 配置）
  python3 -m xslim -i demo.onnx -o demo.dynq.onnx --dynq

  # 转为 FP16（无需 JSON 配置）
  python3 -m xslim -i demo.onnx -o demo.fp16.onnx --fp16
  ```
* 注：历史稿中的 `xslim convert --model ... --quant-config ...` 命令未在当前官方 `xslim.md` / `quick_start.md` 中确认。

---

## 3. SpacemiT-EP（`2.1.0-a4`）部署模式与 2.0.x 迁移规格

* **适用平台与系统**：K1 / K3（Buildroot 需 glibc 2.38+、GLIBCXX_3.4.30+；Bianbu LXQT/GNOME；OpenHarmony musl），以及 x86_64 Linux 主机（用于 EPC 离线交叉编译、精度对齐与调试）。
* **前置运行时依赖**：自 `2.1.0` 起，SDK、ccpkg 与 Python wheel **不再内置 SpeRT**（`libspert.so.1`），需单独安装匹配平台的 `spine-runtime 0.7.6`。
* **两条部署路径**：
  * **Default Eager**：基于标准 ONNX Runtime（`>= 1.31.1`）Plugin EP 接口加载 `SpacemiTExecutionProvider`，未接管算子由 ORT 自动回退 CPU；支持静态模型及符合算子约束的动态形状。
  * **EPC AOT**：在 x86_64 主机通过 `tools/epc_aot/epc_cli` 离线编译为 EPC bundle（`model.json`、`model.so`、`weights.safetensors`），设备端仅依赖独立 EPC 运行时（`libspacemit_epc_runtime.so`、`libspacemit_core.so` 或 `spacemit-epc==2.1.0a4`）与 SpeRT，**无需安装 ONNX Runtime**；要求输入输出形状在编译期静态确定。
* **支持精度**：FP32、FP16、符合算子约束的静态 INT8 QDQ 及动态量化（`DynamicQuantizeLinear` / `DynamicQuantizeMatMul` / `DynamicQuantizeLSTM`）；具体算子矩阵见 `Sources/docs-ai/zh/compute_stack/ai_compute_stack/onnxruntime_ep_ops.md`。

| 变更项 | 2.0.x 旧用法 | 2.1.x 新用法（`2.1.0-a4`） |
| :--- | :--- | :--- |
| ONNX Runtime 集成 | 定制编译版 ORT（`-e spacemit`） | 标准 Plugin EP API（要求 ONNX Runtime `>= 1.31.1`） |
| EP 名称 | `SpaceMITExecutionProvider` | `SpacemiTExecutionProvider` |
| SpeRT 运行时 | 随包附带 | 需单独安装 `spine-runtime 0.7.6`（`libspert.so.1`） |
| C++ 接入 | `spacemit_ort_env.h` / `SessionOptionsSpaceMITEnvInit` | `include/spacemit_ep/onnxruntime_ep_spacemit_env.h` / `spacemit::RegisterSpacemiTEpLibrary` + `spacemit::AppendSpacemiTEpToSessionOptions` |
| Python 接入 | `import spacemit_ort` + `providers=["SpaceMITExecutionProvider"]` | `import onnxruntime_ep_spacemit` + `ort.register_execution_provider_library` + `options.add_provider_for_devices` |
| 旧后端与插件 | `default_legacy` / `default_v2`、`SPACEMIT_EP_PLUGIN_LIB` | 已移除，使用 `default`（或省略）；自定义算子改用 ORT Custom Op API |

### Python Default Eager 接入参考（未实机运行）

```python
import onnxruntime as ort
import onnxruntime_ep_spacemit

ort.register_execution_provider_library("spacemit_ep", onnxruntime_ep_spacemit.get_library_path())
device = next(d for d in ort.get_ep_devices() if d.ep_name == onnxruntime_ep_spacemit.get_ep_name())

options = ort.SessionOptions()
options.intra_op_num_threads = 1
options.inter_op_num_threads = 1
options.add_provider_for_devices(
    [device],
    {"SPACEMIT_EP_IMPL_BACKEND": "default", "SPACEMIT_EP_INTRA_THREAD_NUM": "4"},
)
session = ort.InferenceSession("yolov8n.q.onnx", sess_options=options)
```
