---
type: evidence
title: "K3 关键器件经认证厂商列表 (AVL) 规格"
status: needs_review
verification_status: unverified
external_use: false
source_file: "Sources/docs-chip/zh/key_stone/k3/k3_hw/k3_hw_avl.md"
source_origin: "https://github.com/spacemit-com/docs-chip"
source_commit: "ac1d1b2c32f9aa82131684c261f76d834a5ca408"
source_section: "版本记录；合格供应商清单；使用说明与免责声明"
source_locator: "k3_hw_avl.md:1–44"
source_resolution: resolved
source_checked_at: 2026-12-23
source_note: "2026-12-23 对照 docs-chip@ac1d1b2 的 AVL V1.1 表格逐项录入；V1.1（2026.12.11）删除因原厂 EOL 且新批次不适配的 RS4G32LO5D8FDB-31BT，并新增合并电源等应用限制备注。"
created: 2026-10-04
updated: 2026-12-23
aliases: [K3关键器件AVL, K3物料清单, k3_material_avl_specs]
domain: chip_product_specs
target_audience: [硬件采购, 硬件电路工程师, 系统架构师]
---

# K3 关键器件经认证厂商列表 (AVL) 规格

> [!TIP]
> **💡 工程师导读与排坑焦点**：存放经进迭时空官方压测验证通过的 K3 芯片 LPDDR5、UFS 闪存及 eMMC 存储元器件选型表。
> **目标读者**：`硬件采购 / 硬件电路工程师 / 系统架构师` | **技术领域**：`chip_product_specs`

**AVL (Approved Vendor List)** 列出已通过 K3 平台兼容性验证的物料型号及供应商信息，供研发、采购与生产部门选型使用。

## 1. 版本与变更

| 版本 | 日期 | 修订说明 |
| --- | --- | --- |
| V1.1 | 2026.12.11 | 删除原厂 EOL 且新批次不适配的 `RS4G32LO5D8FDB-31BT`；支持物料常规更新，并添加应用限制备注 |
| V1.0 | 2026.07.16 | 初稿 |

## 2. 合格供应商清单（V1.1）

| 分类 | 型号 | 容量 | 芯片表面温度（℃） | 厂家 | 备注 |
| :--- | :--- | ---: | :---: | :--- | :--- |
| **LPDDR5** | RS1G32LO5D2FDB-31BT | 4 GB | -25~85 | 晶存 Rayson | |
| **LPDDR5** | RS2G32LO5D4FDB-31BT | 8 GB | -25~85 | 晶存 Rayson | |
| **LPDDR5** | CXDD5DCBM-MC-M | 4 GB | -25~85 | 长鑫 CXMT | 合并电源，ripple@Vpp≤60mV |
| **LPDDR5** | CXDD6DCBM-MC-M | 8 GB | -25~85 | 长鑫 CXMT | 合并电源，ripple@Vpp≤60mV |
| **LPDDR4X** | — | — | — | — | 本版无列入型号 |
| **UFS** | YMUS8B5TH1A1C1 | 128 GB | -25~85 | 长江存储 YMTC | |
| **UFS** | KLUCG2U1DC-B0F1 | 128 GB | -25~85 | 三星 Samsung | |
| **UFS** | BWU2AZ116F128G | 128 GB | -25~85 | 佰维 Biwin | |
| **eMMC** | EMMC16G-MW28-GA01 | 16 GB | -25~85 | 金士顿 Kingston | |

> **注：** 温度范围为芯片表面工作温度，整机散热设计须结合具体产品方案评估；选用带备注的型号（如“合并电源”）时须同时满足备注中的应用限制。

## 3. 使用边界

*   表中所列型号通过 K3 平台兼容性验证，可直接选用；清单之外型号须先联系硬件团队进行兼容性评估。
*   本清单随验证进展持续更新，以官方最新版本为准。

官方发布资源：[K3 关键器件 AVL 表格下载](https://cdn-resource.spacemit.com/file/chip/K3/K3_Key_Parts_AVL.xlsm)
