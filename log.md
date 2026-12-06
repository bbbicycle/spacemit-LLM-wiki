---
type: vault_log
title: "Spacemit LLM Wiki 知识库重构与演进日志"
status: active
created: 2026-06-29
updated: 2026-12-06
---

# Spacemit LLM Wiki 知识库重构与演进日志 (log.md)

> [!NOTE]
> 本文件用于记录 Spacemit LLM Wiki 知识库的重构、清理、验证与 MCP 服务演进日志。

---

## [2026-12-06] feat | 升级云端 MCP 为 Streamable HTTP + Legacy SSE 双传输并优化 Skill 本地/云端引导

- **解决现代 Agent 客户端 `cloud` 接入协议冲突**：
  - 在 `mcp-worker/src/index.ts` 新增标准 **Streamable HTTP** 端点 `/mcp`（支持 `POST /mcp` 单条与批量 JSON-RPC、`Mcp-Session-Id` / `MCP-Protocol-Version` 协议版本协商、`notifications/initialized -> 202`、`GET /mcp -> 405`、`DELETE /mcp -> 204` 及对应 CORS 暴露头），同时保留原有 `/sse` 与 `/messages` 向后兼容旧版客户端。
  - 更新 `install/manifest.json`（`modes.cloud.transport` 升级为 `streamable-http`，指向 `https://mcp.yao1302.xyz/mcp`，并将 `https://mcp.yao1302.xyz/sse` 收录到 `legacy_transports`）、`INSTALL.md`、`README.md`、`mcp/README.md` 与 `docs/PROJECT_PLAN.md`。
- **优化 `skill/spacemit-wiki` 本地路径引导与描述**：
  - 扩充 `SKILL.md` 触发词（补充 `Bianbu Agentic`），明确当客户端已配置 `local`（stdio，本地 `mcp/server.py`）或在完整仓库内工作时优先走本地索引与本地匹配 `Sources/` 原文、不访问线上 MCP；同步更新 `skill/spacemit-wiki/mcp.md` 与 `README.md` 双传输说明。
- **验证与 CI 覆写**：
  - 扩充 `mcp-worker/test_runtime.cjs`、更新 `scripts/test_minimal_install.py` 与 `scripts/smoke_mcp.py` 覆盖 `/mcp` 与 `/sse` 双传输；在 `.github/workflows/deploy_mcp.yml` 中补充 `install/**` 路径触发器。

---

## [2026-12-05] feat | 完成 P0 硬件勘误与撤文处置、P1 增量同步，新建 Bianbu Agentic 专题并解除 CI 部署阻塞

- **P0 事实纠偏与官方撤文处置**：
  - 修正 V100 服务器规格勘误：同步 `docs-product@d2508677`，在 `Evidence/v100_servers_specs.md` 与 `Knowledge_Atoms/SpacemiT_V100系列机架式服务器专题档案.md` 中将 **S5236** 后置 2 个 2.5 寸系统盘由 SATA 更正为 **NVMe**，将 **G5201** 重量由“约 60 kg”修正为 **70 ~ 90 kg**，同步 C2201 网络控制器表述，并刷新 `verified_at: 2026-12-05`。
  - 处置 **P1S** 官方撤文：官方已于 `docs-chip@3ea42a6`（2026-10-30）移除 P1S 全套文档。按维护规范保留 `Evidence/p1s_pmic_specs.md` 历史快照并标记 `status: deprecated`、`superseded_by: "[[Evidence/p3_pmic_specs]]"` 及 `> [!CAUTION]` 警示；同步更新 `SpacemiT生态板卡与PMIC电源配合专题档案.md`、`Spacemit_产品矩阵与硬件生态全景档案.md` 与 `index.md`（移除失效本地跳转，改为主推 P1/P3）。
- **上游电源与 P1 既有专题增量同步**：
  - K3 V1.3 / V1.10 电源规范：更新 `Knowledge_Atoms/SpacemiT生态板卡与PMIC电源配合专题档案.md`、`Developer_Journeys/K3芯片开发快速上手向导.md` 与 `evals/stage_b_core_20.json`（B07 用例），同步指南 V1.3 §1.2.5（0.95V 合并供电、FB 推荐 N17/M16 ball）与数据手册 V1.10 §5.1/§5.2.1（0.95V Typ、Note 1 `V_RIPPLE`/`V_NOISE` 与绝对最大额定值）。
  - K3 显示与板级硬件：更新 `K1_K3显示系统与多媒体输出专题档案.md` 与 `Evidence/k1_k3_display_specs.md`（同步 Datasheet V1.11 DPU0/DPU1 组合与分辨率限制）；更新 `K3_COM260_板级硬件设计专题.md`、`Evidence/k3_com260_specs.md`（DP 主动式转换器、DCIN 6.3/2.5mm、MCU 烧录资源）、`K3_Pico_板级硬件设计专题.md`、`Evidence/k3_pico_specs.md`、`K3_Pico_开发板快速上手向导.md`（20V PD USB Hub 烧录要求、V11 原理图、移除 Bianbu 3.0 绑定）；将 `rv2768_um.md` V1.0 并入 `K3_RV2768_集群服务器专题档案.md` 与 `index.md`。
  - ROS 2 与 Buildroot 增量：更新 `SpacemiT_ROS2_机器人与具身智能专题档案.md`、`Evidence/ros2_platform_specs.md`、`Evidence/robot_hardware_specs.md` 与 `ROS2_机器人与具身智能快速上手向导.md`（K3 Ubuntu 26.04 `resolute-porting` 白名单源、K1 `bianbu-desktop-lite` Qt5 pinning、Unitree Go2、K3 人形机器人模块化 SDK 与 SpacemiT VSLAM）；更新 `Buildroot_嵌入式系统定制与内核编译专题档案.md`、`Evidence/esos_rcpu_firmware_specs.md` 与 `Buildroot_SDK_快速编译与镜像生成向导.md`（`optee_os`/`secure-firmware` 与 K3 ESOS AMP RPMI 五类电源服务）。
- **新建《Bianbu Agentic 与 BiBit 桌面助理专题档案》**：
  - 将 `Sources/docs-ai` 推进至 `02a76423`（含 PR #179 BiBit 安装与首次模型配置），新建 `Knowledge_Atoms/Bianbu_Agentic与BiBit桌面助理专题档案.md`，覆盖 BiBit（`bi-bit`）安装、Runtime 能力中心（Agent Hub）、本地模型/MCP 边界、`securityd` 安全沙箱与 AI Computer 解决方案矩阵，并注明 `application_tools/` 旧 5 篇文档下线；同步挂载 `SpaceAI_端侧大模型量化与部署专题档案.md` 与 `index.md`。
- **CI 基础设施升级与全量校验**：
  - 升级 `.github/workflows/{deploy_mcp,sync_sources,check_install,configure_stats}.yml` 至支持 Node 24 的 `@v7` Actions。

## [2026-10-27] feat | 沉淀 K3 TEE 安全体系，同步 CoM260 硬件原理图 V03 与 ROS2 视觉推理调优规范

- **点 (Evidence) 全量补全**：
  - 新增 `Evidence/k3_tee_security_specs.md`：收录基于 OP-TEE 4.5.0 的 TEE RAM（16MB，`0x1_7100_0000`）、保留共享内存（16MB，`0x1_7200_0000`）、OpenSBI PMP 硬件域隔离、MPXY 通信 Mailbox 通道（16 per-hart 通道）、安全固件加载地址时序以及 LCS（CM/DM/SE/RMA）密钥派生规格。
  - 更新 `Evidence/k3_com260_specs.md`：补充官方 V03 核心板原理图 PDF、物料清单 BOM (.xls)、底板原理图与 DSN 工程文件直达链接。
  - 更新 `Evidence/ros2_platform_specs.md`：补充 SpaceMIT EP 独占后端配置规范与多线程（`SPACEMIT_EP_INTRA_THREAD_NUM`）调优参数。
- **面 (Knowledge Atoms) 解耦沉淀**：
  - 新建 `Knowledge_Atoms/SpacemiT_K3_TEE安全架构与安全启动专题档案.md`（Domain: `bsp_kernel_drivers`）：系统阐述 RISC-V 三域安全模型、无 SMC 指令下的 MPXY Mailbox 调用链、保留共享内存动态注入设备树（nomap non-reusable）排坑原则、TA/CA 开发规范与 GlobalPlatform API 契约。
  - 更新 `Knowledge_Atoms/K3_COM260_板级硬件设计专题.md`：补充第 5 节官方硬件设计文件与资源清单。
  - 更新 `Knowledge_Atoms/SpacemiT_ROS2_机器人与具身智能专题档案.md`：补充第 4.4 节目标检测算法（YOLOv8/11/12）统一底层复用架构与 SpaceMIT EP 独占执行配置。
- **线 (Journey) 与网 (Index) 闭环**：
  - 在 `Developer_Journeys/K3芯片开发快速上手向导.md` 的系统路径选择章节中挂载 TEE 安全镜像入口；
  - 在 `index.md` 模块 3 中挂载新增安全专题与证据节点，更新 K3 Strap 证据描述。
- **质量自检与双端构建**：
  - `vault_linker_lint.py` 拓扑检查 100% 通过（75 篇物理文档、131 条双向拓扑链、0 死链、0 孤立节点）；
  - `scripts/lint_wiki_integrity.py` 事实完整性自检 100% 通过；
  - `scripts/build_mcp_index.py` 重构双端 72 个语义原子索引，Python 与 Worker 单测全量通过。

---

## [2026-10-27] fix | 闭环 K3 官方 Strap 管脚与 SPI 启动电平勘误，同步双端索引

- **官方勘误已闭环（Commit `fd016f8`）**：官方开发在 `spacemit-com/docs-chip` 提交了《K3 硬件设计指南》V1.2，正式修复此前并列争议的两大硬件问题：
  1. 第 1.1.5 小节明确 Strap Pin 共有完整的 6 个（GPIO52、GPIO64、GPIO65、GPIO66、GPIO68、GPIO69），彻底移除了旧版笔误出现的 GPIO90。
  2. 启动模式组合修正为 `01 = SPI NOR`、`10 = SPI NAND`，与《K3 数据手册》§2.11.2 完全达成统一，两份官方文档不再冲突。
- **Wiki 知识图谱对齐更新**：
  - 更新 `Evidence/k3_strap_pins_config.md`：解除 conflicted 警告，更新官方统一启动映射表，标记 `verification_status: verified` 及 `verified_at: "2026-10-27"`。
  - 更新 `Knowledge_Atoms/K3启动模式与Strap管脚配置专题档案.md`：移除冲突提示，同步 6 个引脚定义与统一启动逻辑，标记 `verification_status: verified`。
  - 更新 `Developer_Journeys/K3芯片开发快速上手向导.md`：移除第 3 节“待官方确认”警告，对齐官方 V1.2 与数据手册标准。
  - 更新归档 `docs/reviews/stage_b_2026-10-21/k3_strap_pending.json`：追踪状态标记为 `resolved`，停止周期性心跳检查。
- **构建与测试全量回归**：
  - `python3 scripts/lint_wiki_integrity.py` 事实完整性检查 100% 通过；
  - `python3 vault_linker_lint.py` 知识拓扑自检 100% 通过（73 篇物理文档、126 条拓扑双链完全健康）；
  - `python3 scripts/build_mcp_index.py` 重建双端 `wiki_graph.json` 索引并通过一致性校验；
  - MCP Python 与 Worker Runtime 单元测试全部通过。

---

## [2026-10-21] feat | 完成 V100 服务器处理器与机架式服务器整机“点-面-网”知识图谱体系重构与历史纠偏

- **点 (Evidence) 全量补全**：新增 `Evidence/v100_chip_specs.md`（芯片46核=6香山+40自研、64MB SLC、8通道DDR5 4800 MT/s、52 PCIe 5.0、120W TDP、全栈虚拟化硬化参数）与 `Evidence/v100_servers_specs.md`（C2201 2U计算、S5236 4U存储、G5201 4U智算三款机架式服务器横向规格对比表）。
- **面 (Knowledge Atoms) 解耦重构与纠偏**：新建 `Knowledge_Atoms/SpacemiT_V100服务器处理器芯片专题档案.md` 专述服务器处理器微架构、RVH/AIA/IOMMU 全栈硬件虚拟化、RAS 体系与安全引擎；将原包含“工业与边缘”旧名称的文件重构为 `Knowledge_Atoms/SpacemiT_V100系列机架式服务器专题档案.md`，彻底纠正早先将服务器误归类为工业边缘控制设备的历史偏差；旧文档平稳标记为 `deprecated` 并通过 `superseded_by` 维持死链安全。
- **网 / 体 (Index & Product Matrix) 闭环**：更新 `Knowledge_Atoms/Spacemit_产品矩阵与硬件生态全景档案.md` 顶层选型决策树与产品全景表；更新 `index.md` 全栈索引，补齐 V100 模块 1 挂载以及 `Sources/docs-chip` 与 `Sources/docs-product` 原始官方参考源。
- **构建与质量自检**：`vault_linker_lint.py` 拓扑检查 100% 通过（73篇物理文档、126条双链、0死链），`scripts/lint_wiki_integrity.py` 事实完整性检查 100% 通过，`scripts/build_mcp_index.py` 成功重构双端 70 语义原子与 1231 篇原始文档拓扑索引。

---

## [2026-10-21] feat | 落地检索分词代际防混淆、搜索瘦身与看板安全加固

- 落实同事 Review 反馈工程整改：在 `mcp/server.py` 与 `mcp-worker/src/index.ts` 双端实现零依赖中英数字混合分词及 2-gram 回退，强化 K1/K3/V100 芯片代际硬锚点加权与字段阶梯互斥打分，彻底杜绝长词多重累加导致的跨代际混淆；同步覆盖 `search_raw_sources`。
- 实施 `search_wiki` 返回体瘦身契约：移除全量 `node_metadata` 展开，仅保留 9 个轻量关键字段，单次检索体积由 12KB 压减至 2.5KB 内（缩减 80%+），完整元数据保留在单篇读取工具中；同步更新 `docs/MCP_CONTRACT_V1.md` 契约定义与双端单测断言。
- 加固 Worker `/stats` 监控看板：增加 `escapeHtml` 修复动态字段存储型 XSS，增加 D1 写入字段 300 字符截断，支持 `STATS_TOKEN` 看板鉴权保护，并配置 CSP 与安全响应头。
- 静态配图优化与无损压缩：使用自适应调色板优化 `static/` 下 3 张大图，体积从 11.2MB 压缩至 921KB（缩减 92%），拓扑与图片结构自检 100% 通过。
- 双 lint、26 项构建器、12 项 Python 服务测试、4 项最小安装、Worker 回归与 79 次双端真实调用跨端一致性校验全部通过。

---

## [2026-10-21] docs | 标注 K3 两项待确定问题并完成 B1 处置验收

- 用户表示已与开发同步修订，要求两项问题标待确定、待官方 GitHub 更新后再修正 Wiki，并继续 B1 验收。Evidence、Atom 和 K3 Journey 已添加显式待确认说明，两篇冲突节点仍为 conflicted/needs_review，未将开发沟通当作已确认结论。
- 本轮按用户明确安排单独跟踪官方勘误，B1 验收覆盖12项原始stale的逐项diff、正文修正、依赖复核与回归；保留两项争议技术结论，未设置approved。核对发现并补登记PMIC专题新增的K3 Journey入链复核。
- 本轮归档diff与真实Git diff字节一致，12项记录和18条当前入链均通过核对；双lint、26项构建器、6项影响分析、11项Python、4项最小安装、Worker回归、79次跨端调用、TypeScript、索引校验及20题评测通过。后续检查已设置为每天北京时间10:00，官方相关章节无有效修订时保持安静。
- 输入 `85dfa7b`、双端索引 `3c0347e` 已中文提交并推送；[部署 Actions](https://github.com/bbbicycle/spacemit-LLM-wiki/actions/runs/39563225764) 与安装检查成功。独立 smoke、三层待确认说明、保留的冲突提示和两份固定原文均核对通过；确定性重建字节一致，正式索引wiki_worktree_dirty=false。发布证据见 [B1发布记录](docs/reviews/stage_b_2026-10-21/release_b1_acceptance.json)。
- 用户处置依据、原文版本、两项待确定内容及修订后的核对步骤见 [勘误跟踪](docs/reviews/stage_b_2026-10-21/k3_strap_pending.json)，验收证据见 [B1记录](docs/reviews/stage_b_2026-10-21/b1_acceptance.json)。此前日志和发布记录保留原验收状态，当前进度以计划和本轮记录为准。

---

## [2026-10-21] fix | 补录 K3 SPI 启动选择的官方冲突

- 追加逐位核对固定 `docs-chip@2525ee3` 的硬件指南 V1.1 §1.1.5 与数据手册 V1.9 §2.11.2：GPIO66/65 的 10/01 对 SPI NOR/NAND 的映射相反，00→SD/TF→eMMC、11→SD/TF→UFS 一致。上游 fetch 至 `aae85ae`，相关原表未修订；不按日期或单一表格裁决接线。
- Evidence 并列两份原表，专题与 K3 Journey 同步补来源及冲突说明，撤回单方面 SPI 电平结论；明确 GPIO69=1 后仍由 GPIO68 选择 USB/UART。两篇 Strap 节点保持 conflicted/needs_review，B1 等待官方修订/明确答复或对应板型经审定原理图，阶段 B 未全项验收。
- B06 增加数据手册固定片段与原文读取，20 题现为每端 43 次调用、24 个固定片段，全部通过；未运行独立问答模型。同步计划、入口、来源审计与维护说明，保留上一轮 42 次调用的历史记录。
- 本轮双 lint、26 项构建器、6 项影响分析、11 项 Python、4 项最小安装、Worker 回归、79 次跨端调用、TypeScript 与索引校验通过。输入 `11b3b11`、双端索引 `d1b1777` 已推送，[部署 Actions](https://github.com/bbbicycle/spacemit-LLM-wiki/actions/runs/39557662169) 与安装检查成功；独立 smoke、两份固定原表及冲突/关联来源在线核对通过，详情见 [追加发布记录](docs/reviews/stage_b_2026-10-21/release_strap_followup.json)。
- 追加复核与发布证据见 [阶段 B 审计入口](docs/reviews/stage_b_2026-10-21/README.md)。

---

## [2026-10-21] feat | 阶段 B 首轮来源复核、真实查询优化与 20 题评测

- 基于 `7856b16` 逐项复核 12 个 stale 的新旧文件 diff，修正摄像 Lane/时钟、GMAC 边界、K3 CPU/DDR 合并供电与 Buglist 专项要求；检查关联节点，不批量刷新未读来源。7 篇 Journey 补齐直接来源、范围和版本条件，修正包名、量化命令、Buildroot 产物及 ROS 平台组合。
- 索引为 66 current / 0 stale / 0 unknown，节点/原文规模仍为 66/1231；不表示事实全部终审。K3 Strap 概述与功能表矛盾，两个节点保留 conflicted，`K3-STRAP-01` 等待官方确认，B1 验收保持未完成，阶段 B 不宣称全项收口。
- 保存 `/stats` 首轮全保留数据快照（44 调用、2 非成功、1 反馈），根据真实 `P1 P3 PMIC` 未命中补别名并执行生产算法前后复现。唯一审计搜索实际落库后为45/3/1，人工流量单列；不把原文分类23次当回退率，不发送新反馈。I2C3 时序与内部流程仍保留授权资料缺口。
- 新增 20 题固定来源评测与生产双端执行器，覆盖 6 个 domain、历史 stale/unknown 回放及当前冲突/待终审；每端42次、逐题2～3次调用，全部通过。验证工具证据与提示契约，未运行独立模型，不报告模型准确率。评测反查修正 Pi/Pro 旧规格表、MUSE Box误绑来源与 GPIO 版本过度结论；部署 CI 保存评测 artifact。
- 更新项目计划、维护/每周30分钟流程、新鲜度说明、README、Agent、MCP说明及全局索引；用户 Skill 保持冻结。双 lint、26项构建器、6项影响分析、11项Python、4项最小安装、Worker回归、79次跨端调用、TypeScript与索引校验通过。
- 发布输入 `0b68030`、双端索引 `b973a5c` 已推送。正式索引 wiki_worktree_dirty=false，内容哈希 `8151bfecd228497b37f39dd31276b6d9cea6e9b4ca96eadd119666d2212f6dca`；重复构建与索引提交后实际重建字节相同。[部署 Actions](https://github.com/bbbicycle/spacemit-LLM-wiki/actions/runs/39555907376) 与安装检查成功，独立线上 smoke 及 PMIC 别名/Strap 冲突核对通过；最终审计文档提交不改变此部署 ref。
- 审计与开放事项见 [阶段 B 记录](docs/reviews/stage_b_2026-10-21/README.md)，正式发布与线上核对见其中发布记录。

---

## [2026-10-21] feat | 阶段 A1～A4：自解释 MCP、确定性索引与轻量 Skill v1

- 索引 v2.3.0 新增 `build_meta`，聚合来源、计数、freshness 与内容 hash。构建来源取最近一次知识/Sources/构建器输入提交，时间取固定 commit 时间，避免索引自身提交或工程文档改动引起漂移；`--check` 校验两份文件字节与完整元数据。
- Worker 新增 `/health`，校验已加载索引来源、计数、聚合字段和内容哈希，损坏时返回 503；`deployment_ref` 区分实际部署提交，`d1_bound` 仅表示绑定。
- Python 与 Worker 的三个正文工具新增一致 `agent_notice`，搜索新增短 `hint`；保留 stale、unknown、冲突、待终审、废弃、使用范围及代际边界，不写死硬件参数、不改变原文分页。
- 用户 Skill v1 收敛为 3 个文件和 32 行主入口，移除维护指令、路径绑定和具体硬件答案；历史样例移至 `evals/legacy_skill_examples.json`，安装清单同步。Worker 保持生产运营端，Python 仍为标准库 7 核心工具镜像。
- 部署工作流新增手动目标 `ref`、最小安装检查、部署 ref 注入与在线 SSE/检索/原文分页 smoke；维护规范记录同流程重新部署回退。阶段 B 的 12 stale / 7 unknown 保持真实待办，未升级事实核验状态。
- 验证通过：双 lint、26 项构建器测试、6 项上游影响测试、11 项 Python 服务测试、4 项最小安装测试、Worker 运行回归、79 次真实索引跨端调用、7 组状态提示两端比较、TypeScript、Skill 格式校验、119 处本地 Markdown 链接与 diff 检查。正式输入提交后重建，索引提交后再次实际重建字节不变，`wiki_worktree_dirty:false`。
- 发布验收基准 `dfb883481be8fa8661e1042115a3d72a056ab2eb`：[自动部署](https://github.com/bbbicycle/spacemit-LLM-wiki/actions/runs/39540028549) 与 [手动指定完整 ref 重部署](https://github.com/bbbicycle/spacemit-LLM-wiki/actions/runs/39540322273) 均成功。两次在线及独立 smoke 确认 v2.3.0、部署 ref、完整构建元数据与内容哈希一致，SSE、核心工具、搜索、事实及固定来源分页正常。已验证回退所用部署路径，未切回旧版。阶段 A 验收完成，当前线上 ref 以 `/health` 为准。

---

## [2026-10-21] docs | 项目计划 v2.0 收敛近期 A/B 范围并对齐配套文档

- 按新计划将旧 P2/P3 的近期范围收敛为阶段 A（MCP 自解释、轻量版本溯源、用户 Skill 瘦身）和阶段 B（存量 stale/Journey 来源复核、D1 查询驱动迭代、20 题评测）；P4/P5 在公司环境和 RAG 接口就绪后再启动。
- 保留 P0/P1 已完成基线与历史记录；本次仅更新计划和配套文档，不代表 `build_meta`、`/health`、`agent_notice`、Skill 冻结、12 个 stale 复核或 7 个 Journey 来源补齐已经完成。
- 校正实际反馈工具 `report_wiki_issue` 及参数枚举、用户授权边界；明确原文读取固定索引 SHA，`current` 不等于人工批准或全文覆盖，清零必须有逐项核查证据。
- 以 Git 与双端索引作为版本底座，补充确定性构建的来源 SHA/时间策略及重新部署回退要求；保留既有 CI 的 Sources/索引/影响基线自动提交，不自动改写知识正文或升级核验状态。
- 同步 README、安装说明、MCP 契约、维护规范、新鲜度流程、Agent 入口和全局索引的阶段状态与职责分工；联合元数据明确为未来 Gateway 目标模型，避免误报为现有能力。全局索引中已撤回的 K3 热设计指南保留历史路径，移除失效的本地跳转。
- 验证通过：双 lint、4 项最小安装测试、现有双端索引 `--check`、115 处本地 Markdown 链接目标检查与 `git diff --check`。服务代码、知识正文、Sources 和发布索引未变。

---

## [2026-10-20] milestone | 完成 P0 冻结目标与接口并正式闭环

- 正式编写并发布标准化接口规范文档 `docs/MCP_CONTRACT_V1.md`，冻结 7 大核心 MCP 工具的输入输出规范与安全分页约束（默认 200 行，单次最大 500 行）。
- 完成面向未来接入公司 RAG 的联合结果元数据契约定义，固化 `source_kind`（`wiki|company_rag|raw_source`）、`access_scope`（`public|internal|restricted`）、`verification_status`、`freshness` 及 `external_use` 等字段规范。
- 补全涵盖 Wiki 维护者、服务器运维团队、企业 RAG 团队及客户端工程师的四方责任矩阵（RACI），并在 `docs/PROJECT_PLAN.md` 中追加 P0 执行记录与验收闭环。

---

## [2026-10-20] fix | 修正代际混淆、对齐 K3 16核与 K1 标称主频、清除遗留路径死链并加固 Worker 异步日志

- 纠正 `index.md` 中关于 `Evidence/k1_ai_performance_data` 的代际混淆条目，剔除 K3 的 A100 AI Core 误标，更正为 A60 智算核 (AI CPU)。
- 统一 K3 芯片核心数为 16 核（8计算核 + 8智算核），修正 `Evidence/k3_pico_specs.md` 中出现的 8 核笔误，与全景档案及服务器集群规格对齐。
- 明确 K1 标称工作主频为 1.6 GHz（最高支持 2.0 GHz），消除 `Evidence/space_ai_architecture_specs.md` 中“默认 2.0 GHz”与芯片物理规格档案的冲突。
- 清除 `Developer_Journeys/Muse_Pi_开发板快速上手向导.md` 与 `Developer_Journeys/K3_Pico_开发板快速上手向导.md` 中遗留的本地个人绝对路径 `file:///Users/bicycle/...`，恢复为标准相对路径。
- 加固 Cloudflare Worker (`mcp-worker/src/index.ts`)：在 `fetch` 处理函数中引入 `ExecutionContext`，为所有 D1 查询日志与问题报告写入添加 `ctx.waitUntil` 保护，防止 Serverless 环境下异步 Promise 被提前截断。
- 遵循维护原则，Bianbu 相关内容在本次保持现状，留待后续专项完善。

---

## [2026-10-20] maintenance | 完成 P1 Wiki 新鲜度与自愈闭环

- 补齐 27 篇 Evidence、32 篇 Knowledge Atom 的来源字段，覆盖主来源与多文件补充来源，修正专题内机器绝对路径和部分上游移动目录。仅定位来源时保持 `unverified / partial / needs_review`，保留历史事实核验记录。
- 构建器按引用文件在历史 SHA 与当前 SHA 之间的差异计算 freshness，不用子模块 HEAD 变化代替文件变化，也不改写 `verification_status`。当前维护队列为 12 个 stale、7 个无直接来源的 Journey unknown、47 个 current；不将刷新 SHA 当作事实复核。
- 上游影响工具覆盖 frontmatter、Markdown、Wiki 双链与传递依赖，保存可提交基线 `docs/source_baseline.json`，输出结构化变更、受影响节点、未覆盖与删除文件。同步脚本不再吞掉分析错误，CI 保存两类维护报告。
- Python 与 Worker 的原文读取默认 200 行、显式窗口最多 500 行，统一 `has_more / next_start_line` 和 EOF 行为；精炼专题与事实表仍保留整篇语义。
- 验证通过：24 项构建器测试、6 项上游影响测试、10 项 Python 服务测试、4 项最小安装测试，Worker 运行回归、40 次跨端一致性调用与 7 个工具的 schema 对齐，以及类型检查、双 lint、索引一致性、Shell 语法和 diff 检查。
- 增加 freshness、上游基线与分页回归，保持双端索引一致；维护步骤与契约见 [新鲜度与维护闭环](docs/FRESHNESS_MAINTENANCE.md)，项目阶段进度见 [项目计划](docs/PROJECT_PLAN.md)。查询路径仍为只读。

## [2026-10-19] merge | 合并远端知识更新与云端 / 本地最小安装入口

- 整合本地 `c71daa6`（含架构改进 `e381a6f`）与已取得的远端 `bf40d43`：远端有 7 个 Sources 自动同步提交和 1 个 V100 / EtherCAT / DRM / ROS2 知识更新提交 `269531b`。
- 解决 ROS2 事实表、ROS2 专题、产品矩阵、全局索引和日志的 5 处文本冲突。保留本地既有产品事实纠正、固定来源版本和待核验状态，同时保留远端新增专题、官方支持矩阵及原始同步历史。
- V100 旧稿把 C2201 / S5236 / G5201 分别描述为紧凑边缘计算、工业主控、网关；对应官方 `docs-product@97026162fb37562a5e19fa4ca0ada6481e5ff455` 文档定位为计算、存储、智算服务器。保留旧分类冲突说明，当前入口按官方产品定位组织，待人工审核；不由 K 系列能力推导 V100 的 EtherCAT / ROS2 兼容保证。
- ROS2 矩阵保留官方已支持与计划支持的区分，Lyrical 不提前标成可用。K3 电源旧稿称双簇独立供电，而当前官方硬件指南 V1.1 要求 X100 / A100 / VCC_SYS / VDD0V8_DDR 合并供电，专题按固定来源修订并保留冲突说明；显示移植按 U-Boot / Kernel 实际驱动配置，不将 `panel-timing` 或 `dsi-lanes` 宣称为统一接口。
- 保留 [统一安装指南](INSTALL.md) 与 [最小下载清单](install/manifest.json)：云端获取完整 Skill 和 SSE 配置，本地额外获取 Python 服务及发布索引。消费设备不全量克隆、不拉取 Sources、不重建索引。
- 按合并后的五个官方子模块固定版本重建双端索引：66 个精炼节点、1231 个原始资料文件，来源 SHA 与主仓库记录的子模块指针一致。17 项构建器、8 项 Python 服务、4 项最小安装检查通过；Worker 运行回归、36 次跨端一致性调用、TypeScript 检查及两项文档 lint 通过。上述验证不构成全库技术事实已人工审核的声明。

## [2026-10-16] upstream_sync & refactor | 同步官方 GitHub 最新子模块并完成 V100/EtherCAT/DRM/ROS2 知识提炼
*   **同步背景**：拉取主仓库落后远端 `origin/main` 的 4 个 GitHub Actions 自动构建提交（`0c1dd56`），并将 `Sources/` 4 大文档子模块（`docs-chip`, `docs-product`, `docs-buildroot`, `docs-ros`）检出至最新指针。
*   **知识图谱与专题重构成果**：
    1.  **新建 Vital Stone 硬件专题**：创建 [[Knowledge_Atoms/SpacemiT_V100系列工业与边缘计算硬件专题档案]]，系统梳理官方最新释出的 V100 系列（C2201 紧凑边缘计算、S5236 工业智算主控、G5201 智能网关）家族拓扑与定位，并在 [[Knowledge_Atoms/Spacemit_产品矩阵与硬件生态全景档案]] 与 [[index]] 完成全矩阵挂载。
    2.  **K3 硬件电源设计与 Buglist 勘误**：在 [[Knowledge_Atoms/SpacemiT生态板卡与PMIC电源配合专题档案]] 中补充 K3 16 核 CPU（X100 与 A100 双簇独立供电、A100 与 SYS 域共电）拓扑，高亮警示 DDR5/DDR4x 供电必须遵从官方《K3 硬件设计 Buglist》设计规范。
    3.  **EtherCAT 工业总线与驱动热切换**：在 [[Knowledge_Atoms/K1_K3网络通信与千兆网口专题档案]] 中新增第 4 节，详解 IgH EtherCAT Master（支持 CoE/SoE、<1µs 分布式时钟、500µs DC 周期）、板级 DTS 极简使能、基于 sysfs `driver_override` 的 GMAC 驱动动态热切换机制，以及 Linux 6.18 PREEMPT_RT 实时内核支持。
    4.  **Linux DRM/KMS 屏幕驱动移植**：在 [[Knowledge_Atoms/K1_K3显示系统与多媒体输出专题档案]] 中扩充 Linux 内核 DRM/KMS 显示流水线（Plane $\rightarrow$ CRTC $\rightarrow$ Encoder $\rightarrow$ Connector）、MIPI DSI 时序参数（`panel-timing`）配置与复位供电上下电排坑指南。
    5.  **ROS 2 平台支持基准同步**：在 [[Evidence/ros2_platform_specs]] 与 [[Knowledge_Atoms/SpacemiT_ROS2_机器人与具身智能专题档案]] 中精确对齐官方平台支持矩阵（K3 支持 Humble/Jazzy/Lyrical，推荐 Bianbu 4.x；K1 支持 Humble/Jazzy，推荐 Bianbu 2.3.x）及多机通信版本一致性红线。
*   **索引与元数据维护**：同步更新 `index.md` 顶层导航，关联原子 `status` 保持规范标记。

> 历史同步记录保留；其中 V100 产品分类、K3 CPU 供电和 ROS 2 Lyrical 支持状态的勘误见 2026-10-19 合并记录及对应专题。

## [2026-10-13] 修复检索、事实溯源、索引同步与 Agent 规则

- 修复 Python / Worker 生产搜索排序、空输入、类型约束与歧义候选，避免将动线当事实返回。工具输出保留核验、使用范围、冲突和来源定位信息。
- 按 `docs-product@8c851807f2c54e8ba54d568b268100ca727d0777` 复核并修正 [[Evidence/k1_terminal_products_specs]] 的六产品表，MUSE Paper 改为 10.95 寸 LCD、8 / 16 GB、128 / 256 GB；Book / Card 的 M1、Book NVMe、Box eMMC/接口和 Labkit 双网口同时更正，并同步专题、矩阵与索引说明。
- [[Evidence/k3_ai_performance_data]] 添加固定版本、测试条件及官方 Q4_0 基准；历史 0.9s / 15–18 token/s 等数据保留为待核验，不作为标准答案。其余 25 份 Evidence 补完整路径、commit、章节与定位范围，保持未核验状态；明确修正 UFS 2.2、USB Combo、Reachy K3-COM260 / 6DOF 与跨代固件说明。历史热阻/性能缺少条件的记录加警示。
- 索引 v2.1 记录真实构建时间、内容哈希和五模块 SHA；raw URL 固定 SHA并编码中文路径。缺 Sources 时消费已发布索引；缺源或源有修改时禁止重建覆盖。明确标为内部/非公开的条目不进入公共索引。
- 本地同步入口和 CI 同步后重建校验双端索引；CI显式调用部署工作流并传精确 commit，不依赖 token push 间接触发。部署前运行真实实现回归、索引、类型及文档检查。
- 根 Agent 入口压缩为按意图检索与证据规则；维护细则迁到 [维护规范](docs/MAINTENANCE.md)。统一 Skill 和 MCP instructions，允许必要的缺失/冲突/过期核实。
- 验证：17 项生产构建器测试、8 项 Python 服务测试、Worker 回归和 36 次真实索引跨端调用一致性全部通过；双端索引校验、两项文档 lint、Shell/Workflow 语法、TypeScript 与 Wrangler dry-run 通过。临时目录只保留 Python 服务和索引的无 Sources 公网读取成功，覆盖 MUSE Paper 与中文路径。
- 本批为本地可审查修改，未发布。原始读取接口仍允许省略范围返回全文；硬预算/分页与完整模型对照评测不在本次选定范围。Lint与回归测试不等于整库事实认证。

## [2026-08-25] feature & deploy | 构建双层零切片 MCP Server 并部署上线至 Cloudflare Workers
*   **背景与动机**：为了解决外部开发者消费知识库需克隆大仓库和配置本地环境的痛点，构建了专为 Spacemit 知识库定制的 **Model Context Protocol (MCP) Server**。
*   **架构升级 (双层协同)**：
    *   **第一层（精炼知识图谱）**：对 60 个语义原子（7 篇动线、29 篇专题、24 篇事实）建立 85 条双链拓扑索引，杜绝传统 RAG 暴力切片导致的表格截断与上下文丢失。
    *   **第二层（原始资料源穿透）**：扫描 `Sources/` 下 5 大子模块（`docs-chip`, `docs-product`, `docs-buildroot`, `docs-ai`, `docs-ros`），提取 1052 篇原始官方手册的章节与标题大纲，支持按需动态通过 GitHub Raw API 实时穿透拉取。
    *   **规范注入**：将 `Agent.md` 行为准则（【线-面-点】导航、严禁编造、长尾穿透）内置为 MCP 系统指令。
*   **工具实现 (7 大核心 Tools)**：
    *   `search_wiki` / `get_developer_journey` / `read_knowledge_atom` / `get_evidence_fact` / `get_graph_relations` / `search_raw_sources` / `read_raw_source_file`
*   **云端部署与域名绑定**：
    *   构建了基于 Cloudflare Workers 的无服务器运行环境，整体索引压缩至 963 KB，启动延迟仅 15 ms。
    *   成功自动绑定独立顶级域名：`https://mcp.yao1302.xyz/sse`，实测 HTTP 200 与 SSE 握手完全正常。
*   **本地套件与文档**：
    *   创建 `scripts/build_mcp_index.py`、`mcp/test_navigation.py`、`mcp-worker/` 与接入说明 `mcp/README.md`，并在 `README.md` 中补充了 Cursor / Claude Desktop 的接入配置。

## [2026-06-29] ingest | 导入并清洗 K3 开源文档基础源
*   **数据源**：从 GitHub `spacemit-com/docs-chip` 递归抓取 `zh/key_stone/k3` 的核心文件。
*   **导入成果**：
    *   `Sources/docs-chip/zh/key_stone/k3/k3_docs/root_overview.md` (产品简介)
    *   `Sources/docs-chip/zh/key_stone/k3/k3_docs/k3_ds.md` (数据手册)
    *   `Sources/docs-chip/zh/key_stone/k3/k3_hw/k3_hw_design_guide.md` (硬件设计指南)
    *   `Sources/docs-chip/zh/key_stone/k3/k3_hw/k3_thermal_design.md` (热设计指南)
    *   `Sources/docs-chip/zh/key_stone/k3/k3_sw/k3_sdk_user_guide.md` (SDK 使用指南)
*   **处理策略**：通过 Python 脚本清洗了 `read_url_content` 抓取时附加的 HTTP 元数据，还原了最原始的 Markdown 内容。

## [2026-06-29] optimize | 初始化三层网状架构并构建试验性样板
*   **内务建设**：新建了 `index.md` 与 `log.md`。
*   **重构样板 A（热设计）**：
    *   新建原子证据：[[Evidence/k3_thermal_specs]] (提取自 `k3_thermal_design.md` 和 `k3_ds.md`)
    *   新建主题档案：[[Knowledge_Atoms/K3热设计与散热专题档案]] (串联热设计理论、物理参数与原始参考源)
*   **重构样板 B（AI与大模型）**：
    *   新建原子证据：[[Evidence/k3_ai_performance_data]] (提取自 `root_overview.md`)
    *   新建主题档案：[[Knowledge_Atoms/K3大模型本地推理与AI算力专题档案]] (串联算力参数、网络部署与原始参考源)
*   **重构样板 C（启动配置与 Strap Pins）**：
    *   新建原子证据：[[Evidence/k3_strap_pins_config]] (提取自 `k3_hw_design_guide.md`)
    *   新建主题档案：[[Knowledge_Atoms/K3启动模式与Strap管脚配置专题档案]] (串联 Strap Pins 管脚组合、上下拉设计与原始参考源)
*   **重构样板 D（场景旅程）**：
    *   新建快速上手向导：[[Developer_Journeys/K3芯片开发快速上手向导]] (串联热设计、启动配置与大模型部署)
*   **验证状态**：已成功运行本地数据一致性校验，发现并拦截了测试冲突数据。

## [2026-06-29] maintenance | 清理 URL 编码重名文件并建立 Agent 协作规范
*   **文件清理**：清理了由于链接编码问题在 `Developer_Journeys/` 目录下产生的重名文件 `K3%E8%8A%AF%E7%89%87%E5%BC%80%E5%8F%91%E5%BF%AB%E9%80%9F%E4%B8%8A%E6%89%8B%E5%90%91%E5%AF%BC.md`，将完整 5 步内容合并并覆盖至中文命名的 [[Developer_Journeys/K3芯片开发快速上手向导]]。
*   **建立规范**：在根目录下创建了 [[Agent|Spacemit LLM Wiki 运行与协作规范 (Agent.md)]]，定义了知识库在 LLM Wiki 模式下的定位、三层目录结构、YAML 元数据规范以及 Agent 的 Ingest/Talk/Lint 三大工作流，以指导后续人机协同更新。
*   **索引更新**：在 [[index]] 中补充了关于 `Agent.md` 的导航入口。
*   **元数据与数据优化**：
    *   将 [[Developer_Journeys/K3芯片开发快速上手向导]] 的 `type` 从 `deck_pattern` 修正为 `developer_journey`。
    *   将三个 `Knowledge_Atoms/` 主题档案的 `type` 从 `topic_dossier` 修正为 `knowledge_atom`。
    *   在 [[Evidence/k3_ai_performance_data]] 中删除了因自动生成笔误产生的物理上不合理的 `Qwen3-80B-A3B` 模型推理性能数据（该数据与 30B 数据完全一致，且已超出 K3 的 30B 本地运行上限）。

## [2026-06-29] ingest & optimize | 导入 K1 核心源并构建 K1 三层知识体系
*   **原始文件导入**：从 GitHub `spacemit-com/docs-chip` 的 `zh/key_stone/k1/` 目录递归抓取、清洗并分类保存了全部原始文档：
    *   `Sources/docs-chip/zh/key_stone/k1/k1_docs/`：产品简介、数据手册及用户手册。
    *   `Sources/docs-chip/zh/key_stone/k1/k1_hw/`：硬件设计指南、AVL 列表、验证 SOP、常见问题 FAQ、参考资源等。
    *   `Sources/docs-chip/zh/key_stone/k1/k1_sw/`：SDK 使用指南、软件常见问题 FAQ 等。
*   **图片下载与重构优化**：
    *   通过自研同步清洗脚本，下载了 K1 硬件文档引用的全部原理图和设计图图片（保存在 `k1_hw/static/` 目录下）。
    *   将原本无序的哈希乱码图片名称（例如 `XZHWbMYUNol3PuxGJWTcMh6Nnnb.jpg`）**批量重命名为具有明确技术含义的文件名**（例如 `k1_ddr_circuit.jpg`、`k1_reset_circuit.jpg`、`k1_pmic_circuit.jpg` 等共 51 张图片）。
    *   自动扫描并更新了 [k1_hw_design_guide.md](Sources/docs-chip/zh/key_stone/k1/k1_hw/k1_hw_design_guide.md) 中所有的图片引用链接，使其完美渲染并解决关系图谱中“乱码节点”的问题。
*   **构建 K1 三层架构**：
    *   **事实证据层 (Evidence)**：
        *   新建：[[Evidence/k1_thermal_specs]] (工作温度与 TDP 功耗)
        *   新建：[[Evidence/k1_ai_performance_data]] (50KDMIPS通用算力、2.0 TOPS AI算力与 1B 本地大模型推理数据)
        *   新建：[[Evidence/k1_strap_pins_config]] (六类 Strap 配置引脚电平与功能组合)
        *   新建：[[Evidence/k1_hardware_debug_parameters]] (提取自 FAQ 的阻抗要求、休眠功耗及调试电平数据)
    *   **主题档案层 (Knowledge Atoms)**：
        *   新建：[[Knowledge_Atoms/K1大模型本地推理与AI算力专题档案]] (X60双簇架构、TCM加速与零成本编程范式)
        *   新建：[[Knowledge_Atoms/K1启动模式与Strap管脚配置专题档案]] (上电采样、Strap 原理图设计规范)
        *   新建：[[Knowledge_Atoms/K1热设计与功耗专题档案]] (3W~5W 低功耗调压与极简散热方案)
        *   新建：[[Knowledge_Atoms/K1硬件外设接口与物理调试专题档案]] (串口/JTAG物理引脚与供电避坑设计)
        *   新建：[[Knowledge_Atoms/K1系统启动与分区配置专题档案]] (指定 ramfs 启动、自启脚本、its 固件合并与隐藏分区)
        *   新建：[[Knowledge_Atoms/K1驱动调试与设备控制专题档案]] (PD充电、DTS配置I2C、PWM 控制及 GPADC 电压采集)
    *   **开发者旅程层 (Developer Journeys)**：
        *   新建：[[Developer_Journeys/K1芯片开发快速上手向导]] (串联规格熟悉、功耗评估、Strap配置、SDK选择到大模型部署)

## [2026-06-29] optimize | 产品级全量外设、电源管理与开发板并网重构
*   **多媒体与高速外设解构**：
    *   **事实证据层 (Evidence)**：
        *   新建：[[Evidence/k1_k3_display_specs]] (K1与K3显示、硬解码分辨率与接口规格)
        *   新建：[[Evidence/k1_k3_camera_specs]] (CSI 通道与 ISP 并发极限规格)
        *   新建：[[Evidence/k1_k3_network_specs]] (以太网 GMAC 百兆兼容限值与无线参数)
        *   新建：[[Evidence/k1_k3_pcie_usb_specs]] (PCIe 拆分、USB复用与SATA桥接兼容列表)
        *   新建：[[Evidence/muse_pi_vs_pi_pro_specs]] (Muse Pi与Muse Pi Pro开发板级硬件规格对比表)
    *   **主题档案层 (Knowledge Atoms)**：
        *   新建：[[Knowledge_Atoms/K1_K3显示系统与多媒体输出专题档案]] (HDMI静电防护与电平转换、DSI背光与闲置引脚供电)
        *   新建：[[Knowledge_Atoms/K1_K3摄像系统与图像处理专题档案]] (MIPI CSI 走线阻抗、三摄/四摄并发及 DMA 绕行设计)
        *   新建：[[Knowledge_Atoms/K1_K3网络通信与千兆网口专题档案]] (双GMAC单双口设计、百兆PHY不兼容规避与无线SDIO联调)
        *   新建：[[Knowledge_Atoms/K1_K3高速外设接口专题档案]] (PCIe 2.1/3.0 通道分配红线、USB OTG及SATA免驱芯片)
        *   新建：[[Knowledge_Atoms/SpacemiT生态板卡与PMIC电源配合专题档案]] (K1/P1 远端反馈DVFS、P1 闹钟开机BUG避坑及开发板硬件差异编译适配)
*   **电源芯片原始文档并网**：将 PMIC P1/P1S 原始数据手册与 PCB 走线指南并网归档于 `Sources/`。
*   **索引维护**：更新了 [[index]]，挂载所有全新的通用外设专题、开发板对比专题及 PMIC 芯片原始文件。

## [2026-06-29] ingest & optimize | 全量原始文档整理与知识图谱系统化提炼
*   **知识库重命名与物理迁移**：
    *   将知识库目录从 `Spacemit_Docs_K3_Test` 正式重命名为 **`Spacemit LLM Wiki`**，移出 iCloud 目录并存放于本地个人主目录下 `/Users/bicycle/Spacemit LLM Wiki`，避免云端同步冲突。
    *   全局更新了所有 17 个文档中的 120 余处绝对路径链接，将其重定向为新的本地路径格式 `file:///Users/bicycle/Spacemit%20LLM%20Wiki/...`。
    *   在知识库根目录下创建了可双击直接运行的一键更新脚本 `双击更新文档.command`，方便手动一键拉取上游官方文档仓库 `spacemit-com/docs-chip` 的更新。
    *   对含有损坏及还原后多余字节的 `index.md` 进行了字节修复和编码清洗，使其符合 100% 规范的 UTF-8。
*   **文档系统化提炼成果**：
    *   **事实证据层 (Evidence)**：
        *   新建：[[Evidence/k1_material_avl_specs]] (存放 K1 平台经官方认证的 DDR/闪存及外设 AVL 器件选型清单与下载入口)
        *   新建：[[Evidence/p1_pmic_specs]] (提取自 P1 数据手册的各电压轨输出电压、电流极限、绝对最大额定值及引脚封装规格)
        *   新建：[[Evidence/p1s_pmic_specs]] (提取自 P1S 数据手册的各电压轨规格、NC 引脚说明及精简特性)
    *   **主题档案层 (Knowledge Atoms)**：
        *   新建：[[Knowledge_Atoms/K1_DDR_eMMC_AVL兼容性验证SOP专题档案]] (提炼自官方 SOP 的样机配置、商规/工规环境温测试矩阵、`memtester` 与 `fio` 压测指令及判定标准)
        *   新建：[[Knowledge_Atoms/K1软件开发与系统集成FAQ专题档案]] (提炼自 70KB FAQ 文件的多媒体与显示控制、无线网络与蓝牙软件栈部署、全系统性能压力测试指令、USB Gadget 与跨系统分区兼容性配置)
        *   修改：[[Knowledge_Atoms/K1系统启动与分区配置专题档案]] (并入开机自启脚本细节、长按 Power 键消抖与检测机制、U-Boot 阶段通过 DTS 预启电源轨如 `SWITCH_REG1` 的设计方法)
        *   修改：[[Knowledge_Atoms/K1驱动调试与设备控制专题档案]] (并入命令行 GPIO 控制、DTS 临界温控保护临界关机、Type-C 状态检测以及以太网 PHY 指示灯 LCR 寄存器自定义)
        *   修改：[[Knowledge_Atoms/SpacemiT生态板卡与PMIC电源配合专题档案]] (并入 P1/P1S PCB 布局布线规范如 Cin/Cout/SW 走线/FB 远端反馈网络，以及模拟 PHY 供电磁珠隔离红线与测流电阻短接合并规则)
    *   **架构索引与自检 (Lint & Log)**：
        *   更新 [[index]] 索引，挂载了所有全新的专题档案与事实证据节点，彻底清除了尾部的脏行与重复内容。
        *   完成了所有文档的格式与双链自检，确保无破损链接。

## [2026-06-30] ingest & optimize | 目录重构、链接双链化与生态产品文档并网重构
*   **链接双链化与失效路径重定向**：
    *   将库中所有形如 `file:///` 的本地文件绝对路径链接，批量安全重构为 Obsidian 标准的 `[[双向链接]]`（共修复了 17 个文件），从而彻底恢复了图谱连线。
    *   物理上将 `Sources/github_raw` 重命名为 `Sources/docs-chip`，与公司 GitHub 仓库 `docs-chip` 命名一致。
    *   批量重定向了所有指向已失效旧路径的链接，使它们准确指向 `Sources/docs-chip/zh/...` 下真实的物理文档（共修正了 20 个文件）。
*   **生态产品文档 (docs-product) 并网**：
    *   物理上将官方产品文档仓库 `spacemit-com/docs-product` 克隆至本地 `Sources/docs-product` 下。
    *   修改并升级了 [[Agent]] 协作规范，制定了产品文档在“线-面-点”架构中的定位，添加了“产品 ➡️ 芯片”的双链映射规范与自检工作流。
    *   **事实证据层 (Evidence)**：
        *   新建：[[Evidence/k3_pico_specs]] (提取 K3 Pico 规格、网络、存储及 EC 电气数据)
        *   新建：[[Evidence/k3_com260_specs]] (提取 K3 CoM260 核心板与参考载板物理参数)
    *   **主题档案层 (Knowledge Atoms)**：
        *   新建：[[Knowledge_Atoms/Muse_Pi_板级硬件设计专题]] (MUSE Pi/Pro 的 12V PD 供电规范、Strap 拨码启动与 JTAG/UART 调试复用)
        *   新建：[[Knowledge_Atoms/K3_Pico_板级硬件设计专题]] (K3 Pico 的双电源输入优先级、高速 M.2 动态带宽复用、RT24 实时控制直出及双显示逻辑)
        *   新建：[[Knowledge_Atoms/K3_COM260_板级硬件设计专题]] (K3 CoM260 开发套件的 12-Pin 多功能调试接口、CSI 多路复用配置及 DSI 屏线热插拔红线)
    *   **开发者上手动线 (Developer Journeys)**：
        *   新建：[[Developer_Journeys/Muse_Pi_开发板快速上手向导]] (MUSE Pi 系统烧录与首次启动配置，跑通本地 1B 语音模型部署)
        *   新建：[[Developer_Journeys/K3_Pico_开发板快速上手向导]] (K3 Pico 的全功能单线点亮步骤、U-Boot 与 UEFI 启动设置，使用统一内存跑通本地 8B/30B 大模型)
*   **索引注册与自检**：
    *   更新 [[index]] 索引，完整注册了上述新增的生态产品上手动线、板级硬件设计专题与事实数据。
    *   在 [[index]] 的“4. 原始参考源 (Sources)”中登记了 `docs-product` 旗下全部 10 个生态产品的原始文档双链，消除了所有未分类 of 孤立节点。

## [2026-07-02] maintenance | 引入本地 0-Token 拓扑自检工具并净化知识图谱
*   **工具引入**：在知识库根目录下新建了本地 0-Token 拓扑自检脚本 `vault_linker_lint.py`。该脚本基于图论算法和正则表达式，自动检查 YAML Frontmatter 格式与字段合规性校验“线-面-点”引用规则、并检测孤立节点和 `index.md` 挂载状态。
*   **图谱自检与净化**：
    *   首次运行脚本，成功扫出 14 处破损链接和越级引用错误。
    *   **修复特殊文件豁免**：在脚本中豁免了全局控制文件（`index.md`、`log.md`、`Agent.md`）对 `Developer_Journeys` 的拓扑反向引用检查。
    *   **净化说明示例**：对 `log.md` 和 `Agent.md` 里的概念解释和语法说明性质的“伪双向链接”增加了反引号包裹（如将 `[[双向链接]]`、`[[专题名称]]` 改为行内代码格式），防止其在 Obsidian 物理图谱中生成红色坏链垃圾节点。
    *   **重新运行自检**：43 个物理文档 100% 成功通过校验，链接关系彻底健康。

## [2026-08-10] ingest & optimize | 导入 SpacemiT Buildroot SDK 文档并重构构建与内核定制知识体系
*   **原始文件导入**：
    *   克隆 GitHub `spacemit-com/docs-buildroot` 仓库至本地 `Sources/docs-buildroot` 目录，包含 K1 与 K3 基于 Buildroot 构建的 SDK 全套原始指南。
*   **三层架构提炼与知识并网**：
    *   **事实证据层 (Evidence)**：
        *   新建：[[Evidence/buildroot_bsp_specs]] (提取 K1/K3 SDK 核心组件架构、Repo Manifest XML 版本映射、defconfig 方案矩阵及容器/宿主机依赖规格)
        *   新建：[[Evidence/buildroot_compilation_parameters]] (记录 SDK 源码 Repo 下载命令、第三方依赖包 `dl` 离线镜像拉取、Makefile 快捷构建命令表及镜像输出格式)
        *   新建：[[Evidence/esos_rcpu_firmware_specs]] (解构实时 RCPU 固件 `esos.elf` 职责、硬件模块初始化、HDMI Audio 中断转发以及内核启动死锁硬红线)
    *   **主题档案层 (Knowledge Atoms)**：
        *   新建：[[Knowledge_Atoms/Buildroot_嵌入式系统定制与内核编译专题档案]] (系统性串联 Buildroot 整体架构、Docker 容器构建、`make envconfig` 方案选择、`linux-menuconfig`/`uboot-menuconfig` 配置、`esos.elf` 依赖与镜像输出)
    *   **开发者上手动线 (Developer Journeys)**：
        *   新建：[[Developer_Journeys/Buildroot_SDK_快速编译与镜像生成向导]] (提供环境准备 $\rightarrow$ Repo 同步 $\rightarrow$ 交叉编译 $\rightarrow$ 镜像刻录与刷机调试的极简通关路线)
*   **架构索引与自检 (Index & Lint)**：
    *   更新 [[index]] 索引，完整挂载了所有 Buildroot 新节点及 Sources 原始文件索引。
    *   运行自检工具，完成全局 YAML Frontmatter 及图谱连线校验。

## [2026-08-10] ingest & optimize | 导入 SpacemiT ROS 2 & 机器人套件文档并重构具身智能知识体系
*   **原始文件导入**：
    *   导入 `docs-ros` 全套原始指南置于 `Sources/docs-ros/zh/`，涵盖 ROS 2 (Humble/Jazzy) 环境配置、micro-ROS 驱动总线与机器人应用。
*   **三层架构提炼与知识并网**：
    *   **事实证据层 (Evidence)**：
        *   新建：[[Evidence/ros2_platform_specs]] (记录 SpacemiT K1/K3 ROS 2 发行版、CycloneDDS/FastDDS 中间件调优、micro-ROS 串口接口及节点内存/CPU 资源占用)
        *   新建：[[Evidence/robot_hardware_specs]] (记录 Reachy Mini、LeRobot SO101 6-DoF 机械臂及 Linksee 移动机器人物理规格与 ACT/SmolVLA 具身模型推理参数)
    *   **主题档案层 (Knowledge Atoms)**：
        *   新建：[[Knowledge_Atoms/SpacemiT_ROS2_机器人与具身智能专题档案]] (系统性串联 ROS 2 架构、DDS 优化、micro-ROS 硬件桥接及 LeRobot/ACT 具身模型部署)
    *   **开发者上手动线 (Developer Journeys)**：
        *   新建：[[Developer_Journeys/ROS2_机器人与具身智能快速上手向导]] (提供准备 ROS 2 环境 $\rightarrow$ 硬件/micro-ROS 连接 $\rightarrow$ 端侧 LeRobot ACT 推理控制的极简通关路线)
*   **架构索引与自检 (Index & Lint)**：
    *   更新 [[index]] 索引，完整挂载了所有 ROS 2 新节点及 Sources 原始文件索引。
    *   运行自检工具，完成全局 YAML Frontmatter 及图谱连线校验。

## [2026-08-10] architecture & optimize | 全局面向未来拓展的 6 大前瞻技术模块架构重构与元数据标准化升级
*   **架构重构与标准升级**：
    *   在 [[Agent]] 协作规范中确立并标准化了 **6 大前瞻技术模块** 划分（芯片选型、硬件设计、BSP内核驱动、Bianbu OS、工具链调试、端侧 AI / 机器人），为后续持续并网 GitHub 仓（如 `docs-bianbu`, `docs-ai`, `toolchain`）奠定零阻碍可扩展基础。
    *   编写并执行 `update_wiki_domains.py` 自动化标注脚本，为全局 **41 个物理 Atom 与 Evidence 文件** 的 YAML Frontmatter 补全了 `domain` 与 `target_audience` 属性。
*   **工程师导读与排坑框增强**：
    *   为全量 Markdown 节点开篇统一注入了 `💡 工程师导读与排坑焦点` 提示框，明确标注该文档的目标工程师角色、适用研发阶段及核心避坑要点。
*   **全栈索引重构与 100% 拓扑校验**：
    *   重构了 [[index]] 全局导航网络，按 6 大技术模块将场景向导、主题档案、事实数据与 Sources 原始文件进行模块化挂载展示。
    *   运行自检脚本 `vault_linker_lint.py`，全局 **52 个物理 Markdown 文档** 0 警告、0 错误，拓扑健康度达到 100%。

## [2026-08-10] ingest & optimize | 导入 SpacemiT SpaceAI (docs-ai) 软件栈并提炼智算核同构量化与部署体系
*   **原始文件导入**：
    *   解压导入 GitHub `spacemit-com/docs-ai` 至 `Sources/docs-ai/zh/`，涵盖 AI CPU 同构架构理念、IME 矩阵扩展指令及 SpaceAI 计算软件栈。
*   **三层架构提炼与知识并网**：
    *   **事实证据层 (Evidence)**：
        *   新建：[[Evidence/space_ai_architecture_specs]] (提取 A60 智算核同构融合架构、256-bit Vector 1.0、IME 矩阵单元 4x8x4 及其 cpufp 实测 2.046 TOPS Int8 / 533.65 GFLOPS FP16 峰值性能)
        *   新建：[[Evidence/space_ai_software_stack_specs]] (记录 SpaceAI 软件栈多层级交付矩阵、ONNX Runtime `SpaceMITExecutionProvider` 参数、XSlim 模型量化与 Triton/vLLM 规格)
    *   **主题档案层 (Knowledge Atoms)**：
        *   新建：[[Knowledge_Atoms/SpaceAI_端侧大模型量化与部署专题档案]] (系统解构智算核同构原理、XSlim 工具链 PTQ/算子融合、ONNX Runtime EP 接入与 llama.cpp/vLLM 端侧部署)
    *   **开发者上手动线 (Developer Journeys)**：
        *   新建：[[Developer_Journeys/SpaceAI_模型量化与端侧推理快速上手向导]] (提供 ONNX 导出 $\rightarrow$ XSlim 量化校准 $\rightarrow$ ONNX Runtime EP 加速推理的极简通关路线)
*   **索引与自检 (Index & Lint)**：
    *   更新 [[index]] 索引，挂载至 **模块 6：端侧 AI 推理与机器人应用** 之下。
    *   全局运行 `vault_linker_lint.py` 拓扑自检，56 个物理 Markdown 文档 100% 成功通过校验。

## [2026-08-10] architecture & iomap | 多板卡硬件管脚 (IOMAP) 强制结构化提炼与 Agent 规范持久化升级
* **规范持久化升级**：
    * 更新 [[Agent|Agent.md]] 运行与协作规范，在 `Ingest` 工作流中新增 **硬件管脚与 IOMAP 强制结构化红线**，规定后续凡录入或更新包含扩展接口 (Header/Connector) 的板卡/芯片文档，Agent 必须强制将其转换为标准的结构化 Markdown 表格并创建 `*_IOMAP管脚映射专题` 知识原子。
* **硬件管脚结构化并网**：
    * 新建：[[Knowledge_Atoms/MUSE_Pi_26Pin_IOMAP管脚映射专题]] (解构 MUSE Pi 26-Pin 扩展双排插针定义、JTAG/UART/CAN0/SPI3 引脚映射及 DTS 设备树路由表)
    * 新建：[[Knowledge_Atoms/K3_CoM260_40Pin_IOMAP管脚映射专题]] (解构 K3 CoM260 40-Pin 标准扩展排针引脚定义、SPI/I2S/I2C 电平转换信号映射)
    * 新建：[[Knowledge_Atoms/K3_Pico_扩展接口管脚映射专题]] (解构 K3 Pico 26-Pin 与 36-Pin FPC 扩展连接器信号定义、GMAC-MII 网口与工业 CAN/SPI 映射)
* **知识图谱关联与索引更新**：
    * 分别更新 [[Knowledge_Atoms/Muse_Pi_板级硬件设计专题]]、[[Knowledge_Atoms/K3_COM260_板级硬件设计专题]] 及 [[Knowledge_Atoms/K3_Pico_板级硬件设计专题]]，建立向新 IOMAP 专题的双向链接。
    * 更新 [[index]] 索引树，挂载三大板卡的 IOMAP 结构化节点。




---

## [2026-08-10] maintenance | Git Submodule 架构重构 — 绑定 Spacemit 官方 GitHub 仓库

*   **架构升级背景**：将项目从本地静态镜像模式重构为 Git Submodules 架构，`Sources/` 下的五大文档目录直接锚定 Spacemit 官方 GitHub 组织，彻底消除本地副本与官方内容的同步延迟问题。
*   **子模块绑定配置**：
    *   新建 `.gitmodules` 将以下 5 个目录设置为官方 upstream 子模块：
        *   `Sources/docs-chip` → `https://github.com/spacemit-com/docs-chip.git`
        *   `Sources/docs-buildroot` → `https://github.com/spacemit-com/docs-buildroot.git`
        *   `Sources/docs-product` → `https://github.com/spacemit-com/docs-product.git`
        *   `Sources/docs-ai` → `https://github.com/spacemit-com/docs-ai.git`
        *   `Sources/docs-ros` → `https://github.com/spacemit-com/docs-ros.git`
*   **开发者工具升级**：
    *   升级 `双击更新文档.command`（macOS 双击一键同步）。
    *   新建 `update_sources.sh`（Linux / WSL / Terminal 命令行版本）。
    *   新建 `.github/workflows/sync_sources.yml`（GitHub Actions 每日定时自动同步 Spacemit 官方 upstream）。
*   **开源发布**：项目初始化 Git 仓库并推送至 `https://github.com/bbbicycle/spacemit-LLM-wiki`，面向社区开发者开放。
*   **完整性自检**：运行 `vault_linker_lint.py` 通过，60 篇文档 / 5 张静态配图 / 0 死链。

---

## [2026-08-10] ingest | 同步 Spacemit 官方三批 upstream 更新

*   **触发原因**：执行 `git submodule update --remote --merge` 后，检测到三个官方仓库存在实质性内容更新，需逐条审查并同步至对应知识原子。

### `docs-chip` (+28 commits) — 主要变更

| 变更类型 | 官方文件 | 影响知识原子 | 同步状态 |
|---|---|---|---|
| 修改 | K3 eDP 信号命名修正 + 原理图链接升级至 v2.1 | [[Knowledge_Atoms/K3_COM260_板级硬件设计专题]] / [[Knowledge_Atoms/K3_Pico_板级硬件设计专题]] | ✅ 已同步 |
| **删除** ⚠️ | `k3_thermal_design.md`（K3 热设计文档被官方撤回） | [[Knowledge_Atoms/K3热设计与散热专题档案]] | ✅ 已标注官方撤文 |
| 修改 | K3 JTAG TDI/TDO 调试说明更新，新增 `com260_debug_00.png` 配图 | [[Knowledge_Atoms/K3启动模式与Strap管脚配置专题档案]] | ✅ 已同步 |
| 修改 | K3 Datasheet v1.6 — 视频参数、Boot Mode、地址映射 | [[Knowledge_Atoms/K1_K3显示系统与多媒体输出专题档案]] | ✅ 已同步 |
| 修改 | P1 Datasheet 5.3 版本修订 | [[Knowledge_Atoms/SpacemiT生态板卡与PMIC电源配合专题档案]] | ✅ 已同步 |
| 修改 | K1 高速接口章节 (Ch.15) 文档更新 | [[Knowledge_Atoms/K1_K3高速外设接口专题档案]] | ✅ 已同步 |

### `docs-buildroot` (+8 commits) — 主要变更

| 变更类型 | 官方文件 | 影响知识原子 | 同步状态 |
|---|---|---|---|
| **新增** 🆕 | `k3_buildroot/device/secureboot.md`（K3 Secure Boot 安全启动指南） | [[Knowledge_Atoms/K3安全启动SecureBoot开发专题档案]] | ✅ 已新建 |
| 修改 | K3 PCIe 16-bit MSI 问题诊断指南 | [[Knowledge_Atoms/K1_K3高速外设接口专题档案]] | ✅ 已同步 |

### `docs-product` (+47 commits) — 主要变更

| 变更类型 | 官方文件 | 影响知识原子 | 同步状态 |
|---|---|---|---|
| **新增** 🆕 | `k3_rv2768/` — RV2768 White Paper、Redfish、Quick Guide 全套文档 | [[Knowledge_Atoms/K3_RV2768_集群服务器专题档案]] | ✅ 已新建 |
| 修改 | K3 RV2768 系统架构拓扑图更新（多张 `.png` 更新） | [[Knowledge_Atoms/K3_RV2768_集群服务器专题档案]] | ✅ 已同步 |
| 修改 | K1 Muse Box PDF 链接修正 | [[Knowledge_Atoms/Muse_Pi_板级硬件设计专题]] | ✅ 已同步 |

*   **整体同步进度**：全部 11 项变更已完成知识原子同步更新。新建知识原子 2 篇，更新现有知识原子 8 篇。

---

## [2026-08-12] ingest | 同步 Spacemit 官方最新提交 (Power Stone P3 PMIC & SDHC)

*   **触发场景**：根据 `Agent.md` [工作流四] SOP，Agent 自动响应用户“检查并同步 Spacemit 官方 GitHub 最新更新”指令，拉取 remote upstream。
*   **拉取成果**：
    *   `docs-chip` (`bdec867`): 🆕 新增 **Power Stone P3 高性能四相降压 PMIC 芯片** 官方全套文档与原理图架构。
    *   `docs-buildroot` (`30c42c5`): 更新 `08-SDHC.md` (SDHC 调试场景 pinctrl 配置、JTAG 复用调试) 与蓝牙 USB 接口支持。
*   **知识库自动同步与重构**：
    *   新建知识原子：[[Knowledge_Atoms/SpacemiT_P3_PMIC电源芯片专题档案]]（覆盖 32A 大电流、5 种相位组合与 WLCSP 80-ball 封装）。
    *   更新知识原子：[[Knowledge_Atoms/SpacemiT生态板卡与PMIC电源配合专题档案]]（增加对 P3 PMIC 32A 大电流供电拓扑的引述）。
    *   索引挂载：[[index]] 模块 2 正式注册 P3 知识节点与 P3 原始文件链接。
*   **自检状态**：运行 `vault_linker_lint.py` 100% 通过，63 篇物理文档，0 破损链接，0 孤立节点。

---

## [2026-10-04] ingest | 同步 Spacemit 官方五大仓库重大更新 (P3 数据手册、K3 AVL、DPDK、TF调试板、AI Computer方案)

*   **触发场景**：响应用户指令“检查一下spacemit官方github 文档是否有更新，如有更新请我帮我更新知识库相关内容”，触发 `Agent.md` [工作流四] 自动化同步流程。
*   **拉取成果（官方上游五大仓库均有实质性更新）**：
    *   `docs-chip` (`99fc067`): 🆕 新增 **P3 PMIC 数据手册 (V1.0)**（`p3_ds.md` 包含电气参数表与 20+ 图表）、🆕 新增 **K3 关键器件 AVL 列表**（`k3_hw_avl.md`，支持 LPDDR5/UFS/eMMC）。
    *   `docs-buildroot` (`9e710b8`): 🆕 新增 **K3 GMAC DPDK 用户使用指南**（`k3_GMAC_DPDK_user_guide.md`，包含用户态轮询模式驱动与架构图）。
    *   `docs-product` (`3490797`): 🆕 新增 **TF 卡扩展调试子板使用说明**（`tf_card_debug_board.md`，包含 K1/K3 MicroSD 槽复用 JTAG/UART 规范）。
    *   `docs-ai` (`9c9fe87`): 🆕 新增 **AI Computer 解决方案全景与桌面级应用**（File2MD、与会 Yumeet、知了 Zenow、见智 Seewise、点将 Agentforce、SpacemiT AI Lab 在线评估）。
    *   `docs-ros` (`c6f6630`): 更新 K3 具身感知、ORB-SLAM3、激光雷达与 Nav2 路径规划文档。
*   **知识库自动解构与重构落地**：
    *   **新建事实证据 (Evidence)**：
        *   [[Evidence/p3_pmic_specs]] —— Power Stone P3 PMIC 四相 32A/40A 大电流输出、5 种相位模式、COT 瞬态架构与 WLCSP 封装电气数据点。
        *   [[Evidence/k3_material_avl_specs]] —— K3 芯片经官方验证的 LPDDR5、UFS 与 eMMC 厂商物料清单规格。
    *   **更新知识专题 (Knowledge Atoms)**：
        *   [[Knowledge_Atoms/SpacemiT_P3_PMIC电源芯片专题档案]] —— 挂载 `Evidence/p3_pmic_specs`，与最新数据手册对齐。
        *   [[Knowledge_Atoms/K1硬件外设接口与物理调试专题档案]] —— 补充官方 TF 卡调试子板使用方案，明确标出 **K1 与 K3 JTAG TDI/TMS 线序相反** 的关键硬件排坑红线。
        *   [[Knowledge_Atoms/K1_K3网络通信与千兆网口专题档案]] —— 沉淀 K3 GMAC DPDK 用户态旁路网络加速技术方案。
        *   [[Knowledge_Atoms/SpaceAI_端侧大模型量化与部署专题档案]] —— 补充 AI Computer 端侧解决方案全景（File2MD、Yumeet、Zenow、Seewise、Agentforce、AI Lab）。
    *   **全局索引与指引挂载**：
        *   [[index]] 模块 1、模块 2 及末尾 Sources 清单完成新节点与原始文档的注册挂载。
*   **自检状态**：全库运行双重 Linter（`vault_linker_lint.py` + `lint_wiki_integrity.py`），0 死链、0 孤立节点、0 事实混淆，100% 绿色通过。

---

## [2026-10-07] architecture & product-matrix | 建立产品全景生态矩阵 (L0) 与产品特点档案体系 (L1)

*   **重构背景与第一性原理**：
    *   针对用户与 AI 在检索宏观产品谱系、单品特点与衍生硬件时遇到的多跳拼图与盲区痛点，基于 `Agent.md` **“AI 检索效能优先原则”** 实施全面升级，消除纯技术面拆解对产品实体的割裂。
*   **知识库产品覆盖率重大突破**：
    *   官方源头 `Sources/docs-product` 收录的 12 款硬件产品精炼覆盖率从原先的 41.7%（5/12）跃升至 **100% 全覆盖（12/12）**，彻底补齐了 7 款产品的生态盲区。
*   **新建知识资产**：
    *   **L0 顶层生态枢纽**：[[Knowledge_Atoms/Spacemit_产品矩阵与硬件生态全景档案]]（覆盖 K1 普惠家族 8 款产品与 K3 智算家族 4 款产品全景拓扑树、横向选型矩阵与代际物理隔离）。
    *   **L1 衍生终端专题**：[[Knowledge_Atoms/Spacemit_K1生态终端与教学实验套件专题档案]]（系统解构 Muse Book 笔记本、Muse Box 迷你主机、Muse Card 计算卡、Muse Paper 鸿蒙平板、Muse Shelf 云算力架及 RISC-V Labkit 高校教学实验箱）。
    *   **底层事实证据 (Evidence)**：[[Evidence/k1_terminal_products_specs]]（沉淀 6 款生态衍生终端的标准结构物理参数数据表）。
*   **核心单板特点画像注入 (Product Profiles)**：
    *   升级 [[Knowledge_Atoms/K3_Pico_板级硬件设计专题]]：开篇注入一句话定位、4 大杀手级特点（单线 Type-C 65W 点亮、60 TOPS 统一内存、万兆 SFP+、RT24 微秒控制）及 Pico vs CoM260 选型画像。
    *   升级 [[Knowledge_Atoms/Muse_Pi_板级硬件设计专题]]：开篇注入 Muse Pi (标准版) 与 Muse Pi Pro (增强版) 差异化选型速查表（26Pin vs 40Pin、板载音频 PA）。
    *   升级 [[Knowledge_Atoms/K3_COM260_板级硬件设计专题]]：开篇注入计算模组 (SoM) 与底板解耦设计、机器人全栈控制直出与多路 CSI 视觉复用特点。
*   **索引与协同规范联动**：
    *   在 [[Agent|Agent.md]] 确立并持久化 **0. 核心最高准则：AI 检索效能优先原则**，建立兼容软链接 `AGENTS.md`。
    *   更新 [[index]] 全局索引网络，在模块 1 顶部挂载产品生态全景总枢纽与衍生终端档案。
