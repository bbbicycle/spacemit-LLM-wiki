---
type: evidence
title: "K3 Pico-ITX 迷你 AI 计算机物理规格参数"
claim_type: "parameter"
status: needs_review
verification_status: unverified
external_use: false
source_file: "Sources/docs-product/zh/k3_series/k3_pico/root_overview.md"
source_origin: "https://github.com/spacemit-com/docs-product"
source_commit: "92a9fd66e5b81a7ba813c3915497d4d9d7bdee5a"
source_section: "产品规格；电源与系统支持（含可靠性/工作温度）"
source_resolution: resolved
source_checked_at: 2026-12-23
source_note: "2026-12-23 同步 docs-product（92a9fd66）K3 Pico 简介：工作温度改为消费级 -20~40℃（工业级后续发布）；保留 d2508677 移除 Bianbu 3.0 绑定及 20V PD USB Hub 烧录要求。"
source_related_file: ["Sources/docs-product/zh/k3_series/k3_pico/pico_hw_resources.md", "Sources/docs-chip/zh/key_stone/k3/k3_hw/k3_hw_faq.md"]
source_related_commit: ["92a9fd66e5b81a7ba813c3915497d4d9d7bdee5a", "4879ed5dfb5415212099dd898906cd893b3fa286"]
created: 2026-06-30
updated: 2026-12-23
aliases: ["K3 Pico板级核心参数", "K3 Pico Board Hardware Specs", "k3_pico_specs"]
domain: chip_product_specs
target_audience: [硬件工程师, 产品架构师]
---
# K3 Pico-ITX 迷你 AI 计算机物理规格参数

> [!TIP]
> **💡 工程师导读与排坑焦点**：存放 K3 Pico-ITX 迷你主板处理器、存储、光口与外设物理规格。
> **目标读者**：`硬件工程师 / 产品架构师` | **技术领域**：`chip_product_specs`

本文件汇总了 K3 Pico-ITX 迷你计算机的硬件规格数据，可用于系统集成与硬件开发设计参考。

| 规格维度 | 详细参数规格 | 说明 / 调试设计 |
| :--- | :--- | :--- |
| **主控处理器** | SpacemiT K3 16核（8计算核 + 8智算核） | 融合 60 TOPS AI 算力，符合 RVA23 标准，支持 IME 向量扩展与完整虚拟化 |
| **内存 (DRAM)** | 双通道 2 × 32-bit LPDDR5，6400 MT/s | 可选 16GB / 32GB 容量，计算核与智算核统一内存架构，支持 30B MoE 稀疏大模型推理 |
| **本地存储** | 板载 UFS 2.2 闪存 | 可选 128GB / 256GB 容量，读取速率比普通 eMMC 提升 3.4 倍 |
| **存储扩展** | M.2 M-Key (2280) 连接器 | 支持 PCIe Gen3 x4 链路，可挂载 NVMe SSD（注：B-Key 插入设备时降为 Gen3 x2） |
| **高速扩展** | M.2 B-Key (2242/3042) 连接器 | 提供 PCIe Gen3 x2 及 USB 信号，可扩展 SSD 或 4G 模组 |
| **实时运动控制** | FPC 柔性连接器 | 由实时核 **RT24** 直出，支持 EtherCAT、5路 CAN-FD、SPI、I2C、UART，满足微秒级控制 |
| **有线网络** | 1 × 千兆网口 (RJ45) | 支持 1000M / 100M 自适应 |
| **光纤网络** | 1 × 万兆光口 (SFP+) | 支持 10G BASE-R / 10G BASE-X，支持 QinQ、MSI-X 及 WOL |
| **无线网络** | 板载 PCIe Wi-Fi 6 + 蓝牙 5.2 模组 | 支持 802.11a/b/g/n/ac/ax 标准，双天线设计 |
| **显示接口** | 1 × DP (Type-C)<br>1 × eDP (40-Pin FPC) | DP 最高支持 4K @ 60Hz 刷新率<br>eDP 最高支持 2.5K 2560×1600 @ 90Hz 刷新率 |
| **USB 接口** | 2 × USB 3.2 Gen1 Type-C<br>4 × USB 2.0 Type-A Host | Type-C 一路为全功能（支持 DP/供电），一路为 OTG 烧录口 |
| **电源输入** | USB-PD 3.0 (Type-C) 或 2-Pin ATX | Type-C 口额定输入 65W（建议 **20V**，经 USB Hub 供电烧录须选支持 **PD 20V** 型号）；ATX 端子支持 12V @ 7A |
| **操作系统支持** | 预装 Bianbu | 支持 Ubuntu 26.04、OpenHarmony 6.0、OpenKylin、Deepin、Fedora 等 |
| **管理系统** | 板载 EC (Embedded Controller) | 负责电源管理、智能风扇散热策略、RTC 时钟管理及状态监控 |
| **机械尺寸** | 100 mm × 86 mm | 2.5寸 Pico-ITX Plus 紧凑规格 |
| **可靠性 / 温度** | 接触防护 ±4kV，空气防护 ±8kV（单板）；工作温度 **-20℃～40℃（消费级）** | 整机形态下接触防护提升至 ±6kV，空气 ±12kV；工业级版本请咨询业务，后续发布 |
