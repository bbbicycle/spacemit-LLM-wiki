---
type: evidence
title: "SpacemiT Power Stone P1S PMIC 核心规格 (官方已撤回文档)"
status: deprecated
superseded_by: "[[Evidence/p3_pmic_specs]]"
update_note: "官方已于 2026-10-30（docs-chip commit 3ea42a6）撤回 P1S 全套产品文档；本节点保留历史参数快照供追溯，K3 新设计配套大电流 PMIC 请参考 P3 或 P1。"
verification_status: unverified
external_use: false
source_file: "Sources/docs-chip/zh/power_stone/p1s/p1s_docs/p1s_ds.md"
source_origin: "https://github.com/spacemit-com/docs-chip"
source_commit: "1ea15a766287024a5bb7b548850826e3525a80dc"
source_section: "4. 绝对最大额定值；5. 电气特性参数"
source_resolution: resolved
source_checked_at: 2026-12-05
source_note: "2026-10-30 官方在 docs-chip commit 3ea42a6 中已移除 P1S 全部产品文档（p1s_ds.md、root_overview.md 等）；本条目仅保留历史快照，不作为当前官方支持选型依据。"
created: 2026-06-29
updated: 2026-12-05
aliases: [P1S规格参数, P1S数据手册]
domain: hardware_schematic_design
target_audience: [电源工程师, 硬件电路工程师]
---

# SpacemiT Power Stone P1S PMIC 核心规格

> [!CAUTION]
> **⚠️ 官方文档撤回/下线通知（2026-10-30）**：SpacemiT 官方已于 `docs-chip` 仓库 commit `3ea42a6` 中**彻底移除 Power Stone P1S 的全部产品文档与数据手册**（`p1s_ds.md`、`root_overview.md`）。本文件仅保留历史参数快照用于追溯，**不得作为当前在研或量产项目的选型依据**；实际电源选型与配合请查阅 [[Evidence/p3_pmic_specs|Power Stone P3 PMIC 规格]]、[[Evidence/p1_pmic_specs|Power Stone P1 PMIC 规格]] 并以官方最新 FAE 口径为准。

> [!TIP]
> **💡 工程师导读与排坑焦点**：存放 P1S PMIC 精简引脚定义、各电源轨参数及远端反馈走线。
> **目标读者**：`电源工程师 / 硬件电路工程师` | **技术领域**：`hardware_schematic_design`

SpacemiT® Power Stone™ P1S 是一款多通道电源管理芯片（PMIC），是 P1 芯片的精简版本。它旨在为客户提供更紧凑和高性价比的完整电源管理方案。

## 1. 输入与环境参数
*   **输入供电电压 (VIN/VSYS)**: 2.6 V ～ 5.5 V (推荐工作范围: 2.7 V ～ 5.5 V)
*   **芯片最大功耗 (P_DIS)**: 2 W
*   **芯片结温范围 (T_J)**: -40 °C 至 125 °C (环境工作温度 Ta: -40 °C 至 85 °C)
*   **芯片封装**: QFN-60 (7 mm × 7 mm, 0.4 mm 间距)

## 2. 6 路高效降压转换器 (Buck 1～6)
所有 Buck 均采用恒定导通时间 (COT) 控制模式，支持快速负载瞬态响应。默认切换频率为 1.5 MHz。

*   **输出电压范围**:
    *   低压档：0.5 V ～ 1.35 V (5 mV / step)
    *   高压档：1.375 V ～ 3.4 V (25 mV / step)
*   **各路输出电流能力**:
    *   **Buck 1 / 2**: 单路最大 4 A。**支持双相多相操作**。
    *   **Buck 3 / 4**: 单路最大 2.5 A。支持双相操作。
    *   **Buck 5 / 6**: 单路最大 2.5 A。可通过专用 `VSET5` / `VSET6` 引脚的硬件状态（GND / VSYS / 悬空）选择默认输出电压。

## 3. 5 路可编程线性稳压器 (LDO)
相较于 P1，P1S 精简了部分 LDO 资源，共有 5 路 LDO（其余 LDO 管脚为 NC 状态）：

*   **常开 LDO (AONLDO)**: 1 路（引脚 59）。输出电流最大 0.2 A，用于 PMIC 内部及 GPIO 唤醒控制。
*   **低噪声模拟 LDO (ALDO 1～4)**: 4 路（引脚 3, 4, 1, 60）。输出电压 0.5 V ～ 3.4 V，最大输出电流 0.3 A。
*   *注：P1S 无 DLDO 1～7 资源（对应管脚均设计为 NC）。*

## 4. 辅助功能参数
*   **负载开关 (Load Switch)**: 无 (对应管脚为 NC)。
*   **实时时钟 (RTC)**: 无 (对应管脚为 NC，不支持纽扣电池和外部 32.768kHz 晶振)。
*   **系统监视器与看门狗**: 看门狗超时时间可配置为 1 s ～ 16 s。
*   **模拟转换器 (ADC)**: 12 位分辨率，8 通道输入，支持配置报警阈值。
*   **控制接口**: I²C 接口 + MTP（支持预设各电轨默认电压和开关机时序）。
*   **GPIO**: 6 个多功能复用 GPIO，支持配置为中断、使能信号及 ADC 输入通道。
