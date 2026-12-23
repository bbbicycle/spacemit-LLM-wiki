---
type: knowledge_atom
title: "Bianbu Agentic 与 BiBit 桌面助理专题档案"
status: "needs_review"
created: "2026-12-05"
updated: "2026-12-23"
aliases: ["Bianbu_Agentic与BiBit桌面助理专题档案", "Bianbu Agentic", "BiBit", "BiBit桌面助理", "AI Computer解决方案", "bi-bit"]
domain: edge_ai_robotics
target_audience: [AI应用开发者, Bianbu桌面用户, 系统集成工程师]
source_file: "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/index.md"
source_commit: "04c85790b21e0cb0af4799203856f11f64896cce"
source_locator: "Bianbu Agentic；BiBit 桌面助理；快速开始；Runtime 管理与监控；安全；能力中心；AI Computer 解决方案与 AI Infra"
source_resolution: "resolved"
verification_status: "unverified"
source_checked_at: "2026-12-23"
source_note: "2026-12-23 按 docs-ai@04c85790 复核：agentic 路径已迁移至 solutions/agent_harness/agentic；新增 AI Infra 测试页；llmsdk.md、speechsdk.md 已删除；未在物理 K1/K3 Bianbu 桌面环境实机运行验证。"
source_origin: "https://github.com/spacemit-com/docs-ai"
source_related_file: ["Sources/docs-ai/zh/solutions/aicomputer_solution/index.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/index.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/quickstart.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/agent-hub.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/runtime/index.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/runtime/models.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/runtime/mcp.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/runtime/security.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/faq.md", "Sources/docs-ai/zh/application_tools/index.md", "Sources/docs-ai/zh/application_tools/ai-infra/index.md", "Sources/docs-ai/zh/solutions/aicomputer_solution/demos/index.md"]
source_related_commit: ["04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce", "04c85790b21e0cb0af4799203856f11f64896cce"]
---
# Bianbu Agentic 与 BiBit 桌面助理专题档案

> [!TIP]
> **💡 工程师导读与排坑焦点**：详解面向 SpacemiT K 系列设备的 Agent OS 底座 **Bianbu Agentic**、系统原生桌面助理 **BiBit**（`bi-bit`）的安装与首次配置、Agent Hub 能力中心、Runtime MCP/本地模型边界、安全沙箱（`securityd`），以及最新 AI Computer 解决方案矩阵。
> **目标读者**：`AI 应用开发者 / Bianbu 桌面用户 / 系统集成工程师` | **技术领域**：`edge_ai_robotics`

---

## 1. 产品定位与分层架构

**Bianbu Agentic** 是面向 SpacemiT K 系列设备的智能体系统底座（Agent OS），负责承载运行时调度、沙箱隔离与 Skill/MCP 基础设施；**BiBit** 则是构建其上的 Bianbu 系统原生桌面助理与人机交互入口，采用 **端侧能力优先 + 端云协同** 路线。

```mermaid
graph TD
    Entry["交互入口: BiBit 桌面主窗口 / 托盘快速对话 / 悬浮球 / CLI (bibit)"] --> Client["BiBit 桌面客户端 (体验层交互 / 截图 / 日程 / 记忆)"]
    Client --> Runtime["Bianbu Runtime (专家调度 / 能力中心 / 工具与技能 / MCP / 插件)"]
    Runtime --> Security["Securityd 安全沙箱 (allow/ask/deny · ro-bind/bind · seccomp · DLP · 哈希链审计)"]
    Runtime --> Models["模型与知识底座 (AI Gateway 本地 LLM/向量模型 · 云端 API Key · 进迭社区知识库)"]
```

*   **端侧闭环与核心能力**：支持端侧意图识别、自然语言系统操控（亮度、终端、网络、软件安装按步确认）、本地文件语义向量检索、本地文档解析（PDF/Word → Markdown）、快捷截图提问、日程提醒及用户记忆管理。
*   **CLI 快捷入口**：支持终端运行 `bibit`、`bibit "你的问题"`，以及通过 `bibit --doctor` 一键诊断运行环境。

---

## 2. 安装与首次配置要点

### 2.1 安装 BiBit（`bi-bit`）
若 Bianbu 应用菜单中未预装 BiBit，可在已启用对应 Bianbu 软件源的设备上安装，或使用设备提供方匹配的 `riscv64` `.deb` 包安装：

```bash
sudo apt update
sudo apt install bi-bit
# 或使用本地匹配的 deb 包：
sudo apt install './bi-bit_<版本>_riscv64.deb'
```

### 2.2 首次连接与模型配置边界
*   **连接状态确认**：打开 BiBit 后，需等待主窗口上方显示 **Bianbu Runtime 已连接**（部分设备显示“已连接”）再操作；若显示“正在启动”“未连接”或“连接失败”，先检查网络与 Runtime 服务状态。
*   **未配置云端模型时的可用范围**：Runtime 已连接但尚未选定全局模型时，窗口会提示 **API Key 未配置**；此时云端对话暂不可用，但**打开浏览器等本地端侧指令仍可执行**。
*   **配置模型路径**：在 **设置 → 管理 → 模型列表** 添加服务商与 API Key 并点击 **测试连接** 后启用，**严禁将 API Key 粘贴到聊天消息中**。快速对话窗口目前仅支持键盘输入。

---

## 3. 能力中心 (Agent Hub)、本地模型与 MCP 管理

### 3.1 能力中心 (Agent Hub)
侧栏 **能力中心** 由 Agent Hub 插件提供（若缺失需前往 **设置 → 扩展** 启用插件并重启 BiBit），包含三个页签：
*   **我的能力**：查看目标 Agent（如 `bibit`）已安装能力和自动检测到的本地自定义资源；删除**自定义**资源会不可逆删除本地文件。
*   **能力市场**：按全部 / `Skill` / `Plugin` / `Mcp` / `Expert` 筛选并安装或升降级能力。
*   **设置（APC API Key）**：用于上传本地满足 **Power 格式 v2** 的自定义资源至 [SpaceMiT 开发者平台](https://developer.spacemit.com)（发布说明限 200 字符以内，上传前须确认内容适合公开）。

### 3.2 本地模型与 Runtime 管理边界
*   **本地模型只读监控（设置 → 管理 → 本地模型）**：仅只读展示 **AI Gateway**（或 `Bibit Intent`）提供的大语言模型与向量模型状态（如 `运行中`、`加载中`、`已加载`、`未加载`、`未在 AI Gateway 注册`）及下载进度；**BiBit 不会在该页面触发模型下载、加载或卸载**，实际启停须由 AI Gateway 管理。
*   **独立 MCP Server 管理（设置 → 管理 → MCP）**：
    *   用于通过启动命令（例如 `npx -y @modelcontextprotocol/server-filesystem /data/projects`）安装和管理独立 MCP Server，安装后需在 **专家** 配置页为对应专家勾选启用。
    *   **命令安全约束**：启动命令**不经过 Shell 直接执行**；不要把密码、令牌写入启动命令。插件随包自带的 MCP 在 **插件** 页随插件展示，不会在 MCP 页重复列出。
*   **无“管理/监控”分组时**：到 **设置 → 扩展** 检查 Runtime 管理扩展是否安装并启用。

---

## 4. Runtime 安全控制中心与沙箱隔离

**设置 → 管理 → 安全** 依赖 **`securityd 已连接`**，按所选 **当前 Agent** 分别配置六项策略：

| 管理页签 | 核心机制与配置要点 |
| :--- | :--- |
| **Agent 安全模式** | 区分 **标准模式**（工具按策略执行，DLP、文件/网络边界及系统调用过滤生效）与 **YOLO · 高风险**（工具默认放行，跳过 DLP、文件/网络限制和审批，**不装载 seccomp**，仅保留审计）。**发送暂停请求**仅记审计与通知，不代表立即中止任务。 |
| **能力管理** | 针对单个工具或未映射默认行为设置 `allow`（直接放行）、`ask`（调用前确认）或 `deny`（拒绝）。 |
| **安全权限设置** | 设置只读路径（`--ro-bind`）、读写路径（`--bind`，路径须以 `/` 开头且不含 `..`）以及网络模式（允许全部 / 白名单域名通配符 / 全部拒绝 / 学习模式）。**保存后仅对新启动或重启后的 Worker 生效**，系统固定屏蔽路径不可修改。 |
| **系统调用黑名单** | 按架构（默认随本机内核，可选 `riscv64` / `x86_64`）勾选拦截 syscall（如 `ptrace`），仅在标准模式沙箱下装载。 |
| **DLP / PII** | 按敏感信息类型配置**脱敏**或**放行**，并提供 **DLP 文本试扫**；YOLO 模式下不执行 DLP 扫描。 |
| **审计** | 记录安全 Hook、权限判定和策略变更，支持**校验哈希链**验证日志完整性；分享审计日志前需脱敏个人路径与密钥。 |

---

## 5. AI Computer 生态全景与旧版应用工具文档调整

根据 `Sources/docs-ai/zh/solutions/aicomputer_solution/index.md`、`solutions/index.md`、`demos/index.md` 与 `zh/application_tools/index.md`（commit `04c85790`）：

### 5.1 AI Computer 解决方案矩阵
| 类别 / 方案 | 定位与主要能力（详见 `docs-ai` 对应页面） |
| :--- | :--- |
| **Agent Harness（Bianbu Agentic / BiBit）** | 面向 K 系列设备的 Agent OS 底座与原生系统级桌面助理，提供运行时、记忆、安全与 MCP/Skill 扩展 |
| **边缘视觉智能** | **见智 (Seewise)** 自然语言视频检索，以及 4/9/12 路实时 YOLO 视频分析（K3 12 路 YOLOv5n 实测 135.35 FPS） |
| **语音智能** | **与会 (Yumeet)** 本地会议助手与 1～8 路实时 ASR（在线 Zipformer + 离线 Qwen3-ASR） |
| **本地知识库** | **File2MD** 文档转 Markdown 与 **知了 (Zenow)** 本地知识库检索问答 |
| **AI NAS** | 面向 K1/K3 的网络存储 + 本地 AI 索引、检索与问答，支持 Buildroot 或 Debian 环境 |
| **数字人** | 运行在 Agent Harness 上的语音交互虚拟接待，支持本地或云端模式（使用指南待补充） |
| **应用 Demo** | `demos/ai_agent/` 覆盖 Claude Code、OpenClaw、Hermes、DeepSeek Harness；`demos/other/` 覆盖点将 (Agentforce) 与 SpacemiT AI Lab |

### 5.2 应用软件栈整合与旧文档下线说明
*   **应用软件栈分层**：`zh/application_tools/index.md` 现分为 **AI INFRA**（新增 `ai-infra/index.md`，含 2026-12-15 的 K3/Bianbu 4.0.9 模型测试结果 306 条）与 **AI SDK**；AI SDK 承接 Agent、AI Robot、AI Computer 应用能力封装。
*   **已下线旧文档**：`zh/application_tools/` 已删除 `llmsdk.md`、`speechsdk.md`（临时版本并入 AI SDK），此前还删除了 `langchain.md`、`llamaindex.md`、`localai.md`、`ollama.md`、`openwebui.md`；端侧模型推理与本地智能体集成应改查 [[Knowledge_Atoms/SpaceAI_端侧大模型量化与部署专题档案|SpaceAI 专题]]、[[Knowledge_Atoms/K3大模型本地推理与AI算力专题档案|K3 大模型推理专题]] 及本专题的 **Bianbu Agentic** 体系。

---

## 6. 关联知识节点与原始出处

*   底层模型量化与引擎：[[Knowledge_Atoms/SpaceAI_端侧大模型量化与部署专题档案|SpaceAI 端侧大模型量化与部署专题档案]]
*   AI Infra 基准：[[Evidence/k3_ai_infra_benchmark_specs|K3 AI Infra 模型基准数据]]
*   芯片级大模型推理：[[Knowledge_Atoms/K3大模型本地推理与AI算力专题档案|K3 大模型本地推理与 AI 算力专题档案]] · [[Evidence/k3_ai_performance_data|K3 AI 性能数据]]
*   [Bianbu Agentic 与 BiBit 概览（原始文档）](../Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/index.md)
*   [BiBit 快速开始与安装（原始文档）](../Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/quickstart.md)
*   [BiBit Runtime 管理与监控（原始文档）](../Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/runtime/index.md)
*   [BiBit Runtime 安全控制中心（原始文档）](../Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/agent_harness/agentic/user_guide/runtime/security.md)
*   [AI Computer 解决方案汇总（原始文档）](../Sources/docs-ai/zh/solutions/aicomputer_solution/index.md)
*   [AI Computer 解决方案导航（原始文档）](../Sources/docs-ai/zh/solutions/aicomputer_solution/solutions/index.md)
*   [AI Infra 性能数据（原始文档）](../Sources/docs-ai/zh/application_tools/ai-infra/index.md)
