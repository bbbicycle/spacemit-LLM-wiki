---
type: knowledge_atom
title: "SpacemiT 生态板卡与 PMIC 电源配合专题档案"
status: "needs_review"
created: 2026-06-29
updated: 2026-12-05
aliases: ["SpacemiT生态板卡与PMIC电源配合专题", "SpacemiT Board and PMIC Power Matching Topic", "spacemit_pmic_matching", "P1 P3 PMIC"]
domain: hardware_schematic_design
target_audience: [电源电路工程师, PCB Layout]
source_file: Sources/docs-chip/zh/key_stone/k3/k3_hw/k3_hw_design_guide.md
source_commit: 4879ed5dfb5415212099dd898906cd893b3fa286
source_section: "1.2.5 CPU 电源设计；1.2.6 DDR 电源设计；数据手册 V1.10 §5.1 / §5.2.1"
source_resolution: partial
verification_status: unverified
source_checked_at: 2026-12-05
source_note: "2026-10-21 定向复核K1 FAQ链接迁移、K3指南1.2.5/1.2.6与Buglist1.2.2/2.2，补合并供电及共平面勘误；2026-12-05 定向复核K3指南V1.3 §1.2.5（合并供电推荐0.95V、FB推荐接入N17/M16 ball）与数据手册V1.10 §5.1/§5.2.1（0.95V Typ、Note 1 V_RIPPLE/V_NOISE及绝对最大额定值），并与Buglist V1.0纹波口径并列保留；同时移除已被官方在 3ea42a6 撤回的 p1s_ds.md 直接依赖；其余PMIC/布局历史断言未全文核验。"
conflicts: "旧同步稿称 X100/A100 独立供电，与官方 V1.1+ 合并供电修订冲突；Buglist V1.0 写 Vripple-pp ≤ 70 mV，而 Datasheet V1.10 Note 1 写 V_RIPPLE ±30 mV（60 mV p-p，20 MHz 带宽），均保留并待人工审核。"
source_origin: "https://github.com/spacemit-com/docs-chip"
source_related_file: ["Sources/docs-chip/zh/key_stone/k1/k1_hw/k1_hw_faq.md", "Sources/docs-chip/zh/power_stone/p1/p1_docs/root_overview.md", "Sources/docs-chip/zh/power_stone/p1/p1_hw/p1_pcb_guide.md", "Sources/docs-chip/zh/power_stone/p3/p3_docs/root_overview.md", "Sources/docs-product/zh/k1_series/k1_muse_pi/root_overview.md", "Sources/docs-product/zh/k1_series/k1_muse_pi_pro/root_overview.md", "Sources/docs-chip/zh/power_stone/p1/p1_docs/p1_ds.md", "Sources/docs-chip/zh/key_stone/k3/k3_hw/k3_hw_design_buglist.md", "Sources/docs-chip/zh/key_stone/k3/k3_docs/k3_ds.md"]
source_related_commit: ["2525ee3b68e0f4864f1bf12c8a59df040bf27e84", "15254b1cfe339c1863d8edf8137a337681fb2780", "15254b1cfe339c1863d8edf8137a337681fb2780", "15254b1cfe339c1863d8edf8137a337681fb2780", "8c851807f2c54e8ba54d568b268100ca727d0777", "8c851807f2c54e8ba54d568b268100ca727d0777", "1ea15a766287024a5bb7b548850826e3525a80dc", "2525ee3b68e0f4864f1bf12c8a59df040bf27e84", "4879ed5dfb5415212099dd898906cd893b3fa286"]
---
# SpacemiT 生态板卡与 PMIC 电源配合专题档案

> [!TIP]
> **💡 工程师导读与排坑焦点**：详解 K1/P1 与 K3/P1S 动态反馈 DVFS 调压、K3 16核多相供电拓扑、DDR 电源 Buglist 勘误、P3 高性能 32A Buck 拓扑、SW/FB 布线与闹钟开机避坑。
> **目标读者**：`电源电路工程师 / PCB Layout` | **技术领域**：`hardware_schematic_design`

本专题档案打破芯片与单板的边界，梳理了 K1 芯片与 PMIC P1、K3 芯片与 PMIC P1S/P3 的供电与上下电配合设计，并对比了生态开发板 Muse Pi 与 Muse Pi Pro 的硬件设计差异。

---

## 1. 伴随电源管理 (PMIC P1/P1S/P3) 配合设计

### 1.1 远端反馈动态调压 (DVFS)
为了实现极佳的能效比，K1 的 `VDD09_CORE` 电源必须配合 PMIC P1 进行动态调压：
*   **物理环路设计**：
    *   反馈信号 `VDD09_CORE_B_FB` 必须直接从 K1 芯片主控球脚（Ball）引出，连接到 PMIC P1 的反馈端。
    *   反馈地 `VDD09_CORE_B_FBGND` 必须从主控的 `VSS_FB` 引出，并在 PCB 走线时**严格远离高频干扰源**，以确保电压采样的精确性。
*   **上下电时序控制**：Core 电源、DDR 电源与 GPIO IO 电源的上下电时序必须严格遵循 PMIC P1 的内部固化时序，外部无需分立延时电路。

### 1.2 高性能大电流供电扩展（P3 PMIC）
针对高算力芯片 Core 或大电流计算场景，SpacemiT 推出全新的四相降压 PMIC **P3**：
*   **32 A 大电流支持**：支持 4+0、3+1、2+2 等 5 种相位组合，详情参阅知识档案 [[Knowledge_Atoms/SpacemiT_P3_PMIC电源芯片专题档案|SpacemiT P3 PMIC 电源芯片专题档案]]。

### 1.3 K3 十六核 CPU 与 DDR 电源设计与避坑
根据最新官方硬件设计指南与数据手册（`Sources/docs-chip`）：
*   **16 核 CPU 供电与电压修订（V1.1 → V1.3，2026-10-16 ~ 2026-11-11）**：
    *   K3 包含 8 个 X100 核与 8 个 A100 核。V1.1（2026-10-16）起，指南第 1.2.5 节要求 **X100 / A100 / VCC_SYS / VDD0V8_DDR 合并供电**；滤波电容数量、容值和 Layout 按对应版本参考电路设计。
    *   **指南 V1.3（2026-11-11，§1.2.5）补充要求**：
        *   合并供电推荐电压值为 **0.95V**；
        *   电源 slew rate 须大于 **70 A/us**；
        *   CPU 供电电流较大，选择电源器件需支持 **remote sense**，FB 须从芯片 ball 端进行反馈，**推荐接入 N17、M16 ball**；
        *   综合考虑器件发热与供电效率问题。
    *   **冲突保留，待审核**：2026-10-16 的旧知识稿将双簇描述为独立供电、仅 A100 与 SYS 共电，与上述官方修订不一致。该旧描述不作当前设计依据；电路实施前须结合官方 Buglist 核对适用版本。
*   **《K3 数据手册》V1.10（2026-11-11，§5.1 / §5.2.1）与英文用户手册 V1.14 电气规格同步**：
    *   **推荐工作条件（§5.1）**：`VDD08_X100`、`VDD08_M1A100`、`VDD0V8_DDR` 的典型值（Typ）由早期 0.8V 更新为 **0.95V**（Min/Max 标为 N/A，见 Note 1）。
    *   **纹波与噪声要求（§5.1 Note 1）**：`V_RIPPLE` 为 ±30 mV 单边幅值（等效 **60 mV p-p**，20 MHz 带宽限制）；`V_NOISE` 为 ±70 mV 单边幅值（等效 **140 mV p-p**，全带宽）。
    *   **绝对最大直流额定值（§5.2.1，Min 均为 -0.3V）**：`VDD08_X100` Max 由 1.05V 调整为 **1.0V**；`VDD08_M1A100` Max 由 0.88V 调整为 **1.0V**；`VDD0V8_DDR` Max 由 0.88V 调整为 **0.975V**。
*   **DDR 供电与 Buglist 勘误红线**：
    *   K3 支持双通道 LPDDR5 / LPDDR4x，不同类型颗粒的电压轨（如 VDD1/VDD2/VDDQ）不一致，务必核对电路设计图纸。
    *   > [!WARNING]
        > **设计避坑**：官方在 2026 年 10 月更新中明确指出：**DDR 供电部分的参考设计存在 Buglist 勘误修改**。工程师在进行单板原理图与 PCB 设计时，必须严格对照官方发布的《K3 硬件设计 Buglist》核对供电拓扑、压降、纹波、滤波电容与布线要求，严禁直接复制早期未经勘误的参考原理图。

> [!WARNING]
> **K3 专项勘误与纹波口径差异（不能套用 K1 通则）**：当前 Buglist §1.2.2 要求 VCC_SYS 与 VDD0V8_DDR **直接共用电源平面，不使用磁珠隔离**；短接旧板磁珠只是文档描述的短期缓解，长期需按合并供电与 PI 设计整改。§2.2 要求 X100/A100 合并供电。关于纹波上限，Buglist V1.0（2026-10-15）标注 Vripple-pp ≤70 mV（建议 -35 mV ~ +35 mV）与 Vnoise-pp ≤140 mV（建议 -70 mV ~ +70 mV），而 2026-11-11 发布的 Datasheet V1.10 / User Manual V1.14 Note 1 收紧标注为 V_RIPPLE ±30 mV（60 mV p-p，20 MHz 带宽限制）与 V_NOISE ±70 mV（140 mV p-p，全带宽）；实际结果仍取决于 Layout、电源响应与电容，建议按更严口径核对并做 PI 仿真。下文 K1 模拟 PHY 的磁珠隔离通则不能用于否定此 K3 特定勘误。

### 1.4 PMIC P1 调压避坑
*   **RTC 定时开机**：P1 PMIC 具备 RTC 闹钟自动开机功能（精度参见 [[Evidence/k1_hardware_debug_parameters]]）。当系统处于关机且电池有电的状态时，若定时时间到达，P1 会自动拉高启动，无需外部中断信号。
*   **开关管未开启导通问题**：P1 集成的 SW 开关在未开启时，会通过内置 MOS管的体二极管微弱导通。这属于设计已知特性，通流极弱。为确保外设稳定工作，**在软件中必须显式写入寄存器开启该 SW**。

### 1.5 PMIC P1/P1S PCB 布局布线规范
为了保障高电流 BUCK 轨的输出电压稳定、降低高频电磁干扰，在 PCB 设计中必须严格遵守以下 Layout 规范：
*   **输入滤波电容 (Cin) 摆放**：
    *   **单面贴片**：Cin 必须与相应的 Vin 引脚**垂直放置**并尽量就近摆放，以使输入电流回路尽可能短。
    *   **双面贴片**：若 Cin 放在底层，必须与相应的 Vin 引脚**平行放置**，且 Cin 的 GND 端必须**指向芯片的中心裸露焊盘 (EPAD)**。
*   **BUCK VIN 轨隔离**：Buck1/Buck2、Buck3/Buck4、Buck5/Buck6 的 Vin 走线（铜箔）在顶层/底层必须完全分开，且其 Cin 电容必须各自独立，防止相间串扰。
*   **SW 开关节点走线**：SW 走线**必须且只能在表层（顶层）进行**，严禁打过孔走内层。SW 电感下面表层铺铜应挖空，而内层（L2 地层）应保留。
*   **电感与输出电容 (Cout)**：
    *   电感应尽量**垂直摆放**（若平行摆放，间距需大于 2 mm），以减小相互磁场干扰。
    *   Cout 应紧贴电感摆放，就近打孔（推荐每路各打 6 个及以上 0.25/0.5mm 过孔）至内层 GND。
*   **远端反馈网络 (FB)**：反馈走线必须从**最外侧（靠近负载、远离芯片）**的 Cout 焊盘拉回至芯片引脚，严禁在电感下方或 SW 走线附近走反馈线，避免引入高频纹波干扰。
*   **电源层设计**：PCB 第二层必须作为**完整地平面 (GND)**，不走任何信号线。第三层作为 VIN 输入层，Vin 铜箔应绕过芯片 EPAD 呈**环形铺铜**，为 Cin 提供完整的回流路径。EPAD 需打 7x7 的散热过孔。

### 1.6 模拟供电磁珠隔离与测流电阻合并规则
在设计芯片外围供电电路时，必须严格区分“功能滤波器（磁珠）”与“调试测流电阻”：
*   **模拟与数字电源隔离**：原理图中为模拟 PHY（如 AVDD、PLL、Audio、CSI/DSI 等）与数字 IO 供电之间设计的**隔离磁珠（如 120Ω@100MHz）绝对不能省略或直接合并走线**。磁珠能阻断数字高频噪声耦合到敏感的模拟电路上。若省略，将直接导致外设性能下降甚至无法正常初始化。
*   **测试测流电阻短接**：参考设计中为测量各路电源功耗而星形连接的多级测流电阻，在实际量产或无需测流的板卡设计中，**可以直接删除并进行短接合并**，直接连接到主电源层。
*   **DSI / CSI 闲置供电要求**：即使单板设计中**完全不使用 DSI 显示或 CSI 摄像头**，SoC 上的 DSI/CSI 模块引脚电源域**仍然必须接通 1.8V 供电**，绝对不能悬空，否则会导致芯片内部产生漏电，影响整机功耗与可靠性。

---

## 2. 生态开发板对比与固件适配 (Muse Pi vs Muse Pi Pro)

基于 K1 芯片开发的 Muse Pi 与 Muse Pi Pro 在接口设计上存在明确的硬件差异（参见 [[Evidence/muse_pi_vs_pi_pro_specs]]）：
*   **双网口与 4G 扩展**：
    *   `Muse Pi (标准版)`：仅引出了 1 个千兆网口，未板载任何通信插槽。
    *   `Muse Pi Pro (高级版)`：引出了 **双千兆网口**，且板载了 **Mini PCIe 4G/5G 模组插槽与 Micro SIM 卡槽**，适合做软路由或边缘物联网关。
*   **固件适配注意事项**：
    *   由于两款开发板的外设配置不同，在编译 Linux/Bianbu OS 镜像时，必须在编译脚本或 U-Boot 阶段配置不同的 **DTB (设备树)** 文件（如 `k1-x_muse_pi.dtb` 或 `k1-x_muse_pi_pro.dtb`），否则双网口或 4G 模组将无法正常工作。

---

## 3. 关联事实证据与参考源

> [!NOTE]
> **2026-08 官方更新**：P1 Datasheet 已更新至 **V2.1**（2026.05.21），主要变更为“更新寄存器描述”。其中 5.3 节 `Digital I/O Electrical Characteristics` 详细列出了 I/O 输入/输出电气特性参数（包括 V(IH)/V(IL)/V(OH)/V(OL) 及弱上拉/下拉电阻值）。
> **2026-08 官方新增**：Power Stone 系列新增高性能四相降压 PMIC P3 芯片，详见 [[Knowledge_Atoms/SpacemiT_P3_PMIC电源芯片专题档案]]。

*   PMIC 芯片规格：[[Evidence/p1_pmic_specs|P1 PMIC 核心规格]]，[[Evidence/p3_pmic_specs|P3 PMIC 核心规格]]，~~[[Evidence/p1s_pmic_specs|P1S PMIC 核心规格]]~~（⚠️ 官方已于 2026-10-30 撤回 P1S 文档，仅保留历史快照）
*   物理参数对比表：[[Evidence/muse_pi_vs_pi_pro_specs|Muse Pi 与 Muse Pi Pro 对比表]]
*   [K3 硬件设计指南 - 原始文档](../Sources/docs-chip/zh/key_stone/k3/k3_hw/k3_hw_design_guide.md)
*   [K3 硬件设计 Buglist - 原始文档](../Sources/docs-chip/zh/key_stone/k3/k3_hw/k3_hw_design_buglist.md)
*   [K3 数据手册 - 原始文档](../Sources/docs-chip/zh/key_stone/k3/k3_docs/k3_ds.md)
*   [K1 硬件常见问题 FAQ - 原始文档](../Sources/docs-chip/zh/key_stone/k1/k1_hw/k1_hw_faq.md)
*   [P1 产品简介 - 原始文档](../Sources/docs-chip/zh/power_stone/p1/p1_docs/root_overview.md)
*   [P1 硬件设计指南 - 原始文档](../Sources/docs-chip/zh/power_stone/p1/p1_hw/p1_pcb_guide.md)
*   [P3 产品简介 - 原始文档](../Sources/docs-chip/zh/power_stone/p3/p3_docs/root_overview.md)

