---
type: evidence
title: "K1/K3 显示系统与多媒体输出物理规格"
claim_type: "parameter"
status: "needs_review"
verification_status: unverified
external_use: false
source_file: "Sources/docs-chip/zh/key_stone/k1/k1_docs/root_overview.md"
source_origin: "https://github.com/spacemit-com/docs-chip"
source_commit: "1ea15a766287024a5bb7b548850826e3525a80dc"
source_section: "特性；K3 数据手册 V1.11 §2.5.1/§2.5.3"
source_resolution: partial
source_checked_at: 2026-12-05
source_note: "已定位两代产品简介并同步 K3 数据手册 V1.11（06f141f）§2.5.1/§2.5.3 的 DPU0/DPU1 组合及单路 DP/eDP 分辨率限制；接口细节、引脚互斥和编解码能力仍需核对设计指南。"
source_related_file: ["Sources/docs-chip/zh/key_stone/k3/k3_docs/root_overview.md", "Sources/docs-chip/zh/key_stone/k3/k3_docs/k3_ds.md"]
source_related_commit: ["1ea15a766287024a5bb7b548850826e3525a80dc", "06f141f49e02003f18c607056233822a7b1665fc"]
created: 2026-06-29
updated: "2026-12-05"
aliases: ["K1/K3显示规格参数", "K1 K3 Display Resolution and Codec Specs", "k1_k3_display_specs"]
domain: chip_product_specs
target_audience: [显示驱动工程师, 硬件工程师]
---
# K1/K3 显示系统与多媒体输出物理规格

> [!TIP]
> **💡 工程师导读与排坑焦点**：存放 K1/K3 HDMI/DSI 显示分辨率极限、硬解码能力与接口规格。
> **目标读者**：`显示驱动工程师 / 硬件工程师` | **技术领域**：`chip_product_specs`

本文件汇集了 K1 和 K3 芯片在显示接口与多媒体输出方面的芯片级物理规格与极限参数。

## 1. 进迭时空 K1 芯片显示规格
*   **双屏异显能力**：硬件支持双屏异显，最高分辨率可达 **1920 × 1440 @ 60fps**。
*   **物理接口**：
    *   **MIPI DSI**：内置 1 个 MIPI TX PHY，用于对接 LCD 屏。
    *   **HDMI**：内置 1 个 HDMI PHY（支持 HDMI 输出）。
    *   **SPI LCD**：支持 1 线串行外设 SPI 显示接口（使用 `SPILCD_DOUT0` 或 `SPILCD_DIN` 传输数据）。
*   **引脚复用排他性**：液晶屏撕裂效应控制信号 `LCD_TE` **不能**同时用于 SPI_LCD 显示与 MIPI DSI LCD 显示。

## 2. 进迭时空 K3 芯片显示规格
*   **DPU0 / DPU1 多屏输出与分辨率上限（Datasheet V1.11）**：
    *   **DPU0**：同一时刻仅支持 MIPI DSI 或 DP/eDP 其中一种输出模式；8 Lane MIPI DSI 支持两路 **1080P**（4+4 Lane）或一路 **≥ 2.5K**（8 Lane）。
    *   **DPU1**：仅支持 DP/eDP 输出。
    *   **多显上限**：最多支持 **3 路**同时输出（DPU0 两路 1080P MIPI DSI + DPU1 一路 DP/eDP），或最多支持 **2 路 4K @ 60fps** 同时显示（DPU0 + DPU1 均输出 DP/eDP）。
    *   **DP/eDP 单路最高分辨率**：**3840 × 2160 @ 60 fps** 或 **2560 × 1440 @ 144 fps**（符合 DP v1.2 / eDP v1.4）。
*   **物理接口支持**：
    *   内置高性能 **HDMI 2.0 / DP 1.4 / MIPI DSI** 接口（注：产品简介提及 HDMI 2.0/DP 1.4/MIPI DSI，具体到 DPU0/DPU1 控制器与板级引出端口须以《K3 数据手册》及对应板卡设计为准）。
*   **编解码硬加速**：支持 4K H.265/H.264 等主流高清格式硬件编解码。
