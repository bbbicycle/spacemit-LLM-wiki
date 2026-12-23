---
type: evidence
title: "K3 CoM260 机器人开发套件物理规格参数"
claim_type: "parameter"
status: needs_review
verification_status: unverified
external_use: false
source_file: "Sources/docs-product/zh/k3_series/k3_com260/root_overview.md"
source_origin: "https://github.com/spacemit-com/docs-product"
source_commit: "92a9fd66e5b81a7ba813c3915497d4d9d7bdee5a"
source_section: "产品规格；硬件设计资源；com260_ds 概述/电气参数"
source_resolution: resolved
source_checked_at: 2026-12-23
source_note: "2026-12-23 同步 docs-product（92a9fd66）com260_ds V1.4/V1.5：工作温度改为消费级 -20~40℃（工业级后续发布）、MIPI_CSI 时钟方向改为 I、新增 5V 供电硬件改装说明；保留 d2508677 的硬件资源与 MCU 烧录信息。"
source_related_file: ["Sources/docs-product/zh/k3_series/k3_com260/com260_hw_resources.md", "Sources/docs-product/zh/k3_series/k3_com260/com260_ds.md"]
source_related_commit: ["92a9fd66e5b81a7ba813c3915497d4d9d7bdee5a", "92a9fd66e5b81a7ba813c3915497d4d9d7bdee5a"]
created: 2026-06-30
updated: 2026-12-23
aliases: ["K3 COM260板级核心参数", "K3 COM260 Board Hardware Specs", "k3_com260_specs"]
domain: chip_product_specs
target_audience: [核心板选型工程师, 硬件工程师]
---
# K3 CoM260 机器人开发套件物理规格参数

> [!TIP]
> **💡 工程师导读与排坑焦点**：存放 K3 CoM260 核心板与参考载板金手指引脚及物理规格。
> **目标读者**：`核心板选型工程师 / 硬件工程师` | **技术领域**：`chip_product_specs`

本文件汇总了 K3 CoM260 核心板及其参考载板的硬件规格数据，主要用于服务机器人、自主智能体开发与核心板集成参考。

## 1. 核心模组 (CoM) 参数

| 规格维度 | 详细参数规格 | 说明 / 调试设计 |
| :--- | :--- | :--- |
| **主控芯片** | SpacemiT K3 RISC-V 芯片 | 机器人专用多核异构处理器 |
| **通用 CPU** | 8 核 X100™ 64 位 RISC-V CPU | 2 Clusters x 4 Cores，每个 Cluster 拥有 4MB 共享 L2 缓存，通用计算 130 KDMIPS |
| **智算 NPU** | 8 核 A100™ 64 位 AI 核心 | 融合 60 TOPS AI 算力，每个 Cluster 拥有 1MB L2 共享缓存及 1.5MB 专用 TCM 紧耦合存储 |
| **图形 GPU** | 集成 3D-GPU | 支持 Vulkan、OpenCL、OpenGL ES，满足机器人图形化界面或视觉渲染 |
| **内存 (DRAM)** | 64-bit LPDDR5，6400 MT/s | 可选 8GB / 16GB / 32GB 容量，统一内存架构，支持 30B MoE 稀疏大模型推理 |
| **视频编码** | 4K @ 60Hz (H.264 / H.265) | 满足机器人多路高清行车记录与推流 |
| **视频解码** | 4K @ 120Hz (单路) 或 1080p @ 60Hz (8路) | 支持多路摄像头并发画面的实时解码与视觉处理 |
| **典型功耗** | 18W ~ 35W | 视算力负载动态调压与变频 |
| **工作温度** | 消费级 **-20°C ~ 40°C**（工业级版本请咨询业务，后续发布） | com260_ds V1.4 调整；`TOP` 绝对最大额定值同为 -20~40°C |
| **安全方案** | 基于 HW-RoT 的可信引导，PMP/IOPMP 隔离 | 支持 OP-TEE 安全可信操作系统，集成硬件加解密引擎（AES/SM4/RSA等） |

> **供电限制（com260_ds）**：核心板当前仅支持 12 V～20 V 输入供电，MODULE_ID（Pin 217）须上拉至 3.3 V 且上拉电源先于 VDD_IN 建立。如需 5 V 供电，须按官方说明对核心板进行硬件改装（R8012 0Ω、Q8004 BSS138DW-7-F、Q8003 AONR21357 等，见 `com260_welding.png`），并明确由具备硬件调试经验的专业人员操作；改装损坏不提供售后。
> **接口方向（com260_ds V1.5）**：`MIPI_CSIx_CLKN/CLKP[3:0]` 方向更正为输入（I）。

## 2. 参考载板 (Carrier Board) 外设接口

| 接口类别 | 详细物理接口规格 | 说明 / 调试设计 |
| :--- | :--- | :--- |
| **摄像头接口** | 2 × MIPI CSI-1.1 连接器 (22-Pin) | 支持多路差分摄像头视频信号接入 |
| **PCIe 扩展槽** | 1 × M.2 M-Key (PCIe Gen3 x4)<br>1 × M.2 M-Key (PCIe Gen3 x1)<br>1 × M.2 E-Key | 用于扩展 NVMe SSD（最高带宽达 4GB/s）及 Wi-Fi/BT 无线网卡 |
| **USB 接口** | 4 × USB 3.0 Type-A Host<br>1 × USB Type-C | 用于连接深度相机、激光雷达等外部机器人传感器 |
| **以太网接口** | 1 × 千兆以太网 (RJ45) | 提供稳定的有线网络连接 |
| **显示接口** | 1 × DP 1.2<br>1 × MIPI DSI-1.2 连接器 (30-Pin) | 仅支持 DP 显示输出（不支持 HDMI），接 HDMI 需主动式转换器 |
| **其他 I/O 排针** | 40-Pin 扩展接口 | 兼容主流开发套件引脚，支持 UART、SPI、I2S、I2C、GPIO 调试 |
| **机械尺寸** | 103 mm x 90.5 mm x 35 mm | 包含底座脚垫、载板、核心模组及散热器整机尺寸 |

## 3. 官方硬件设计文件与资源清单

根据官方硬件资源页面更新（Commit `d250867`）：

*   **核心板硬件原理图**：[K3-CoM260 核心板原理图 (PDF)](https://cdn-resource.spacemit.com/file/product/K3/k3_com260_hw/k3-com260_p1_lp5315b_32x2_v03_20260312.pdf)（最新 V03 版本）
*   **物料清单 (BOM)**：[K3-CoM260 开发套件完整 BOM (.xls)](https://cdn-resource.spacemit.com/file/product/K3/k3_com260_hw/K3-COM260_KIT_V02_20260318_BOM.xls)
*   **底板硬件原理图**：[K3-CoM260 套件底板原理图 (PDF)](https://cdn-resource.spacemit.com/file/product/K3/k3_com260_hw/k3-com260_kit_v02_20260306.pdf)
*   **底板工程文件与 PCB**：[底板工程文件 (.DSN)](https://cdn-resource.spacemit.com/file/product/K3/k3_com260_hw/K3-COM260_KIT_V02_20260306.DSN) 与 [底板 PCB 文件 (.brd)](https://cdn-resource.spacemit.com/file/product/K3/k3_com260_hw/K3-COM260_KIT_V02-20260310_1330_pcb.brd)
*   **电源按键管理 MCU（EFM8SB10F2G）烧录资源**：[固件烧录指南 (PDF)](https://cdn-resource.spacemit.com/file/product/K3/k3_com260_hw/k3-com260_EFM8SB10F2G_zh.pdf) · [Flash Utility (.exe)](https://cdn-resource.spacemit.com/file/product/K3/k3_com260_hw/utildll(Flash).exe) · [电源按键固件 v011 (.zip)](https://cdn-resource.spacemit.com/file/product/K3/k3_com260_hw/P3737_P3768_P2822_P3509_Power_Button_Firmware_v011.zip)
