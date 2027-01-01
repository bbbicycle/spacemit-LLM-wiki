---
type: developer_journey
title: "SpaceAI 模型量化与端侧推理快速上手向导"
domain: edge_ai_robotics
target_audience: [AI算法工程师, 应用开发工程师]
status: needs_review
created: 2026-08-10
updated: 2027-01-01
aliases: [SpaceAI_模型量化与端侧推理快速上手向导, SpaceAI Quick Start Guide]
source_file: "Sources/docs-ai/zh/compute_stack/ai_compute_stack/quick_start.md"
source_commit: "5c7ba8e6d2b9ab47d036c69e7d26f14c582e654f"
source_section: "快速入门指南：1. 模型转换与量化 / 2. 准备运行环境 / 3. 模型性能测试（Default Eager） / 4. 推理应用集成 / 5. EPC AOT 离线编译与独立部署；XSlim QuickStart/量化参数配置；SpacemiT-EP 架构与迁移"
source_resolution: partial
verification_status: unverified
source_checked_at: 2027-01-01
source_note: "2027-01-01 按 docs-ai@5c7ba8e6（含上游 f9216f9 SpacemiT-EP 2.1.0-a4 改版）复核同步。本页为 YOLOv8n ONNX 视觉演示，非所有 LLM 通用编译路径；未运行量化、精度评测、EPC 编译和板端性能测试，关联节点保留各自核验状态。"
source_related_file: ["Sources/docs-ai/zh/compute_stack/ai_compute_stack/xslim.md", "Sources/docs-ai/zh/compute_stack/ai_compute_stack/onnxruntime.md"]
source_related_commit: ["5c7ba8e6d2b9ab47d036c69e7d26f14c582e654f", "5c7ba8e6d2b9ab47d036c69e7d26f14c582e654f"]
---
# SpaceAI 模型量化与端侧推理快速上手向导

本页以官方 [快速入门指南](../Sources/docs-ai/zh/compute_stack/ai_compute_stack/quick_start.md) 的 **YOLOv8n ONNX 视觉模型**与 **SpacemiT-EP `2.1.0-a4`** 为例，覆盖模型导出、XSlim 量化、Default Eager 性能测试与集成，以及 EPC AOT 独立部署入口。确认芯片（K1 / K3）、运行库版本、支持算子与输入后再复现；K1 与 K3 的智算核/精度能力分别核对，不把 K1 A60/2 TOPS 标成两代共用指标。

## 1. 导出 ONNX 模型

在已配置 `ultralytics` 的主机环境按原文导出静态输入尺寸（`640×640`）的 YOLOv8n ONNX 模型：

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
model.export(format="onnx", imgsz=(640, 640), opset=17)
```

已有兼容 ONNX 可跳过。模型来源、opset、输入布局与预处理必须和实际任务一致。

## 2. XSlim 量化 / 转换精度

按 [XSlim 量化工具说明](../Sources/docs-ai/zh/compute_stack/ai_compute_stack/xslim.md) 安装 `xslim`，准备实际的校准数据和 `yolov8n.json`，再按目标精度执行：

```bash
# 静态 INT8 量化（推荐用于视觉检测模型）
python3 -m xslim -c ./yolov8n.json -i yolov8n.onnx -o yolov8n.q.onnx

# FP16 模型
python3 -m xslim -i yolov8n.onnx -o yolov8n.fp16.onnx --fp16

# 动态量化（适用于 Transformer / 语音等动态模型）
python3 -m xslim -i yolov8n.onnx -o yolov8n.dynq.onnx --dynq
```

配置文件和校准集不是工具自动提供的通用占位文件；先完成配置再执行。当前官方 CLI 为 `python3 -m xslim`（`xslim.md` 中写作 `python -m xslim`），旧稿 `xslim convert --quant-config --dataset` 未在此版本确认。软件栈组件与 2.0.x 迁移差异见 [[Evidence/space_ai_software_stack_specs]]。

## 3. 准备运行环境与板端性能测试（Default Eager）

从 SpacemiT-EP `2.1.0` 起，SDK、ccpkg 与 Python wheel **不再内置 SpeRT 运行时**，且改为标准 ONNX Runtime（`>= 1.31.1`）Plugin EP 接口，EP 名称由旧版 `SpaceMITExecutionProvider` 更新为 **`SpacemiTExecutionProvider`**：

1. **安装 SpeRT 运行时**：在主机和目标设备（K1 / K3）安装匹配平台与系统的 `spine-runtime 0.7.6`，确保动态加载器可找到 `libspert.so.1`。
2. **部署发布包与环境变量**：获取对应平台的 `2.1.0-a4` 发布包（Linux RISC-V 为 `spacemit-ort.riscv64.2.1.0-a4.tar.gz`，OpenHarmony 为 `spacemit-ort.riscv64.ohos.2.1.0-a4.tar.gz`），解压后配置：

```bash
tar -xzf spacemit-ort.riscv64.2.1.0-a4.tar.gz
cd spacemit-ort.riscv64.2.1.0-a4

export LD_LIBRARY_PATH="$PWD/lib${SPERT_LIB_DIR:+:$SPERT_LIB_DIR}${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export SPACEMIT_EP_LIB="$PWD/lib/libonnxruntime_ep_spacemit.so"
```

3. **验证插件并执行 `onnxruntime_perf_test`**：

```bash
# 先确认输出包含 SpacemiTExecutionProvider
./bin/onnxruntime_perf_test \
    --plugin_ep_libs "spacemit_ep|$SPACEMIT_EP_LIB" \
    --list_ep_devices

# 4 线程单帧性能测试示例
./bin/onnxruntime_perf_test \
    --plugin_ep_libs "spacemit_ep|$SPACEMIT_EP_LIB" \
    --plugin_eps SpacemiTExecutionProvider \
    --plugin_ep_options "SPACEMIT_EP_IMPL_BACKEND|default SPACEMIT_EP_INTRA_THREAD_NUM|4 SPACEMIT_EP_INTER_THREAD_NUM|1" \
    -C "session.qdqisint8allowed|1 session.inter_op.allow_spinning|0 session.intra_op.allow_spinning|0 optimization.disable_specified_optimizers|WeightBiasQuantization" \
    -x 1 -y 1 -m times -r 50 -I yolov8n.q.onnx
```

也可使用包内 `./bin/onnxruntime_ep_demo` 快速试跑。旧版 `spacemit-ort.riscv64.2.0.1` 的 `-e spacemit` 定制参数不适用于 2.1.x Plugin EP 版本。原文引用的 YOLOv8n（`640×640`）K1/K3 P50 延迟表（来源 ModelZoo）仅作特定版本与配置参考，不是所有模型/板型的保证；本次未执行这些硬件操作。

## 4. 应用集成、EPC AOT 进阶与 LLM 分流

* **Default Eager 集成**：C++ 使用 `include/spacemit_ep/onnxruntime_ep_spacemit_env.h` 中的 `spacemit::RegisterSpacemiTEpLibrary` 与 `spacemit::AppendSpacemiTEpToSessionOptions`；Python 通过 SpacemiT PyPI 安装匹配版本的 `onnxruntime`（`1.31.1+spacemit.a0`）与 `onnxruntime-ep-spacemit`（`2.1.0a4`）并注册 Plugin EP。接入前须验证量化前后精度。
* **EPC AOT 独立部署（进阶）**：针对输入输出静态且整图可编译的模型，可在 x86_64 主机用 `spacemit-ort.x86_64.2.1.0-a4` 中的 `tools/epc_aot/epc_cli` 交叉编译为 EPC bundle，设备端仅需 `spacemit-epc==2.1.0a4`（或 C++ EPC 运行时）与 SpeRT，无需安装 ONNX Runtime，详见 [SpacemiT-ONNXRuntime 文档](../Sources/docs-ai/zh/compute_stack/ai_compute_stack/onnxruntime.md)。
* **LLM 分流与边界**：架构与后续路径见 [[Evidence/space_ai_architecture_specs]]、[[Knowledge_Atoms/SpaceAI_端侧大模型量化与部署专题档案]]。GGUF LLM 应按对应 `llama.cpp` 文档处理，不能由此视觉 ONNX 演示推断所有框架、精度或模型均可直接运行。
