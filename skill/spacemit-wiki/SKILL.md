---
name: spacemit-wiki
description: "查询进迭时空（SpacemiT）K1/K3/V100、MUSE 系列与开发板、Bianbu OS、Bianbu Agentic、Buildroot BSP、SpaceAI 和 ROS 2 的规格、引脚、驱动与部署资料，通过 spacemit-wiki MCP 或本地知识库获取带来源和状态的证据。"
---

# SpacemiT Wiki · 检索行为契约 v1

## 1. 适用范围与接入

涉及 SpacemiT 芯片、板卡、系统、工具链或端侧 AI 时，优先调用 `spacemit-wiki` MCP，不能用模型记忆猜测具体规格或命令。

- **优先走本地路径**：若当前客户端的 `spacemit-wiki` 已配置为 `local`（stdio，指向本地 `mcp/server.py`），所有精炼知识与图谱检索均在本地执行；若本地同时存在与索引匹配的 `Sources/` 原文（默认 `<运行目录>/Sources/`，可用 `SPACEMIT_WIKI_SOURCES` 指定），`read_raw_source_file` 也会直读本地文件，不再访问线上 MCP。若已在本地打开完整仓库但未连上 MCP，按根目录 `AGENTS.md` 在 `Developer_Journeys/`、`Knowledge_Atoms/`、`Evidence/` 与 `Sources/` 定向查找。
- **云端连接**：使用 `cloud` 模式（优先 Streamable HTTP `/mcp`，兼容 Legacy SSE `/sse`）按需获取证据。

Skill 不等于 MCP 已连接；工具参数以实际 schema 为准。仅在用户要求安装或修复接入时读取 [接入说明](mcp.md)，普通问答不改配置。

## 2. 按需检索漏斗

1. 明确芯片代际、具体板型、软硬件版本和任务；名称不明用 `search_wiki`，必要时向用户澄清。
2. 直达精炼正文：步骤用 `get_developer_journey`，技术专题用 `read_knowledge_atom`，引脚/电气/性能事实用 `get_evidence_fact`；需要依赖关系时用 `get_graph_relations`。摘要只用于定位，无需机械遍历每层。
3. 精炼证据缺失、冲突、`stale/unknown` 或用户要求核实原文时，用 `search_raw_sources` 定位，再用 `read_raw_source_file` 定向读取。默认 200 行、显式范围最多 500 行，按 `has_more / next_start_line` 续读。原文固定于索引版本，不保证实时上游。

复用已加载且仍适用的证据。普通问题以 1～3 次调用为目标，证据不足继续必要核实；核心结论已获支持即停止。不读取整库或完整索引来回答单个问题。

### 文档/规格审计

审计产品介绍、规格表或对外材料时，不套用普通问答的 1～3 次调用预算，但必须控制重复查询：

1. 先抽取待核 claim 表，按芯片代际和板型分组（K1/M1、K3、V100 分开；K3 Pico-ITX、K3 Shelf、RV2768 分开）。
2. 每组先用 `search_wiki` 定位，再用精确 ID 调 `get_evidence_fact` / `read_knowledge_atom`；同一节点、同一问题不重复搜索。
3. 只有知识库无对应 evidence/atom、结果冲突或 `stale/unknown/unverified` 且影响结论、文档说法与 evidence 不一致、或用户要求核实上游时，才 `search_raw_sources` + `read_raw_source_file`；已有 evidence 且 `source_file`/`source_section` 对得上时直接采信，不再额外读原文。
4. 原文带 `start_line`/`end_line`，按 `has_more` 续读；不一次读整篇或整库。
5. 不跨代际/板型合并查询；合并只用于同一节点、同一问题的重复查询。合并结果必须核对 `id`、`chip`、`product`、`source_file`。
6. 输出按“已核对 / 需复核 / 无出处”分类，保留来源、适用条件、审核状态与 `external_use` 限制。

## 3. 回答与证据纪律

- 遵循返回的 `agent_notice` 和 `hint`，结合元数据及正文核实；旧服务没有可选提示字段时也须检查状态。
- 引用来源文件或节点及适用条件。`current` 只代表声明来源在固定快照下无变化；`verified` 不等于人工批准，`needs_review` 须说明待终审；保留撤回、冲突、过期和使用范围提示。
- 参数绑定芯片代际、板型和版本。接线核对物理 Pin、信号/GPIO 编号、连接方向、供电和电平；命令核对 OS、SDK、内核和工具版本，不能跨平台套用。
- 性能需注明模型、精度、设备和测量条件；Dense/MoE、总参数和激活参数分别说明，不能从算力推断模型保证。
- `external_use:false` 不用于对外事实承诺；遵守资料访问权限。证据不足或 MCP 不可用时说明限制，仅用已确认适用的证据，无法确认就说明未知，不编造。
- 发现缺失或错误先说明；仅经用户明确授权，且服务提供该工具时，才调用 `report_wiki_issue` 反馈。接受反馈不等于已持久化或修复。

## 4. 只读边界

问答不自动修改用户文件、知识库或客户端配置，不执行仓库同步、Git 提交推送或发送反馈。维护须有独立任务授权；查询日志可由服务端记录。
