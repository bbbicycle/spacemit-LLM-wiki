---
type: knowledge_atom
title: "SpacemiT ROS 2 机器人与具身智能专题档案"
status: "needs_review"
created: 2026-08-10
updated: "2026-12-23"
aliases: [SpacemiT_ROS2_机器人与具身智能专题档案, ROS 2 & Embodied AI Dossier, SpacemiT Robotics Guide]
domain: edge_ai_robotics
target_audience: [机器人工程师, 具身 AI 开发者]
source_file: "Sources/docs-ros/zh/root_overview.md"
source_commit: "b1e5800f7c23eb55da7fe192a84955cfb43076ae"
source_locator: "简介；ROS 2；Robot SDK"
source_resolution: "partial"
verification_status: "unverified"
source_checked_at: "2026-12-23"
source_note: "2026-12-23 同步 docs-ros@ef907f2：Unitree Go2 新增手动 SuperMimic（策略/模型增至 8 个，go2_ctrl 1ms 与推理 20ms 回调周期说明）、K3 目标检测补充 K1 适用边界与默认素材路径；此前 ROS 2 平台支持基线保留，未实机验证。"
source_origin: "https://github.com/spacemit-com/docs-ros"
source_related_file: ["Sources/docs-ros/zh/k3/06-系统与平台/6.6-ROS2/6.6.1-ROS2-INSTALL.md", "Sources/docs-ros/zh/k1/06_Robot_development/6.1_OS_Preparation/6.1.2_ROS2_Installation.md", "Sources/docs-ros/zh/k3/03-参考方案/3.1-桌面机器人Reachy-mini.md", "Sources/docs-ros/zh/k3/04-AI与算法/4.2-视觉/4.2.1-目标检测.md", "Sources/docs-ros/zh/k3/03-参考方案/3.6-四足机器人Unitree-Go2.md", "Sources/docs-ros/zh/k3/03-参考方案/3.4-人形机器人/index.md", "Sources/docs-ros/zh/k3/05-机器人开发/5.3-定位导航/5.3.5-spacemit-vslam.md"]
source_related_commit: ["b1e5800f7c23eb55da7fe192a84955cfb43076ae", "b1e5800f7c23eb55da7fe192a84955cfb43076ae", "b1e5800f7c23eb55da7fe192a84955cfb43076ae", "ef907f2053b1d55757c82d573e84a41dcea12f0c", "ef907f2053b1d55757c82d573e84a41dcea12f0c", "b1e5800f7c23eb55da7fe192a84955cfb43076ae", "b1e5800f7c23eb55da7fe192a84955cfb43076ae"]
---

# SpacemiT ROS 2 机器人与具身智能专题档案

> [!TIP]
> **💡 工程师导读与排坑焦点**：详解 ROS 2 架构、micro-ROS 串口总线、LeRobot SO101 ACT 模仿学习与 SLAM 导航。
> **目标读者**：`机器人工程师 / 具身 AI 开发者` | **技术领域**：`edge_ai_robotics`

本专题档案系统性解构基于 SpacemiT K1 与 K3 RISC-V 芯片平台的 ROS 2（Robot Operating System）软件架构与具身智能（Embodied AI）应用生态。包含 ROS 2 Humble/Jazzy 运行时搭建、DDS 通信调优、micro-ROS 串口/硬件总线桥接、模仿学习模型 (ACT / SmolVLA) 端侧部署，以及 Reachy Mini、SO101 机械臂、Linksee 移动机器人的开发实践。

---

## 1. ROS 2 系统架构与中间件集成

SpacemiT 为端侧机器人开发提供了从底层 Linux 内核到上层机器人框架的全栈支持：

```mermaid
graph TD
    Hardware[K1 / K3 RISC-V SoC & 生态开发板] --> BSP[SpacemiT BSP & Linux Kernel 6.6/6.18]
    BSP --> RCPU[RCPU 固件 - K1 esos.elf / K3 rt24_os0及os1]
    BSP --> ROS2[ROS 2 Humble / Jazzy 运行时]

    subgraph Middleware [中间件 & 通信总线]
        ROS2 --> DDS[Cyclone DDS / Fast DDS 组网调优]
        ROS2 --> MicroROS[micro-ROS Agent - UART/USB 桥接]
        BSP --> CAN[SocketCAN / PWM / GPIO 硬件接口]
    end

    subgraph EmbodiedAI [具身智能与机器人应用]
        ROS2 --> Reachy[Reachy Mini - 桌面交互与视觉跟踪]
        ROS2 --> LeRobot[LeRobot SO101 - ACT/SmolVLA 模仿学习抓取]
        ROS2 --> Linksee[Linksee - 2D/3D SLAM 建图与 Nav2 导航]
        ROS2 --> RL[MuJoCo 强化学习步态策略推理]
    end
```

### 1.1 官方芯片与 ROS 2 平台支持基准

根据 `docs-ros@808d02c1bd11cf0d4376555919bd61c90e38d853` 的平台支持列表（来源与适用条件见 [[Evidence/ros2_platform_specs|SpacemiT ROS 2 平台规格表]]）：

| 芯片型号 | 当前支持的 ROS 2 版本 | 规划支持的 ROS 2 版本 | 当前推荐的操作系统 |
| :---: | :---: | :---: | :---: |
| **K3** | **Humble、Jazzy** | **Lyrical**（计划支持） | **Bianbu 4.x**（4.0.1 起）、**Ubuntu 26.04**（`resolute-porting` 源 + 白名单 Pinning） |
| **K1** | **Humble、Jazzy** | — | **Bianbu 2.3.x**（`bianbu-desktop-lite` 需配置 Qt5 `Pin-Priority: 1101`） |

Lyrical 是平台适配规划，尚未正式提供；K3 Ubuntu 26.04 需导入 `bianbu-archive-keyring.gpg` 并通过 `/etc/apt/preferences.d/bianbu-ros2` 限制仅拉取 `ros-humble-*`/`ros-jazzy-*` 等白名单包（其余设为 `-1`）；K1 在 `bianbu-desktop-lite`（LXQt）下则需为 `noble-ros` 的 Qt5 包设置 `Pin-Priority: 1101`。各版本的软件包、驱动和功能支持范围以平台文档及发布说明为准，当前 SDK 示例主要基于 Humble。

> [!IMPORTANT]
> **多机通信版本一致性红线**：
> 官方建议**机器人端与上位机/工控机使用相同的 ROS 2 发行版**（例如统一采用 Humble 或统一采用 Jazzy），并按对应示例配置通信中间件、网络和 `ROS_DOMAIN_ID`。ROS 2 上游不保证不同发行版之间的节点通信兼容。

---

## 2. ROS 2 环境配置与 DDS 调优

### 2.1 Bianbu OS 与 Docker 部署

按上表对应的 Bianbu 系统和平台配套软件源安装 ROS 2 RISC-V 软件包，具体步骤使用各平台安装指南。下面保留既有 Docker 示例，复现前需核对镜像可用性、版本与板型，不将其等同于任意 Ubuntu 系统均可直接安装：

```bash
# 启动 ROS 2 镜像容器
docker run -it --net=host --privileged -v /dev:/dev spacemit/ros:humble-desktop
```

### 2.2 多节点 DDS 网络通信优化

对于需要同时传输 MIPI CSI 图像帧或 3D 激光雷达点云的机器人节点，利用 K1/K3 芯片的双 GMAC 以太网与 Cyclone DDS 进行多播流量调优：

```bash
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

详细参数见 [[Evidence/ros2_platform_specs|ROS 2 平台支持与 DDS 参数]]。

---

## 3. micro-ROS 与底层硬件总线桥接

为了实现毫秒级硬件电机控制，SpacemiT 方案支持将高层逻辑运行于 K1/K3 主核，而将底层 PWM / 编码器计数交付给协同 MCU，并通过 `micro-ROS` 节点通信：

```bash
# 启动 micro-ROS Agent 串口节点
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyS1 -b 115200
```

板级 JTAG / UART 与串口物理排针参考 [[Knowledge_Atoms/Muse_Pi_板级硬件设计专题|Muse Pi 板级硬件设计专题]] 与 [[Knowledge_Atoms/K3_COM260_板级硬件设计专题|K3 COM260 板级硬件设计专题]]。

---

## 4. 具身智能 (Embodied AI) 模仿学习与端侧部署

SpacemiT 提供了从轻量级端侧抓取到多模态具身大模型的多层级端侧部署支持：

### 4.1 SO101 机械臂与 LeRobot 模仿学习 (K1 / K3 分级方案)

* **K1 平台（2.0 TOPS AI / 8 核 X60 算力）**：
  * 支持轻量级 **ACT (Action Chunking with Transformers)** 模仿学习抓取策略。
  * 历史记录中的 **25 FPS** 尚未找到测试出处和条件，不作为已验证性能；见 [[Evidence/robot_hardware_specs|待复核机器人模型记录]]。
  * 命令行运行：
    ```bash
    python3 -m lerobot.scripts.control_robot --robot-type so101 --policy-type act --eval
    ```
* **K3 平台（60 TOPS AI / 8 核 A100 智算核）**：
  * 支持参数量更大的 **SmolVLA (Vision-Language-Action)** 多模态具身策略模型。
  * **待核验适配记录**：SmolVLA 的 4 子图拆解、执行后端及 **8 FPS** 闭环控制记录尚未完整定位官方出处，使用前需核对 SDK 版本、模型和测试条件。

### 4.2 Reachy Mini 桌面机器人 (K3-COM260)

官方 Reachy Mini Lite 适配方案使用 **K3-COM260**，头部为 **6 自由度**，外设包括 Sony IMX708 摄像头、PDM MEMS 数字麦克风、扬声器和 XL330 舵机。方案集成视觉跟随与 VAD / ASR / LLM / TTS 语音交互，支持纯本地模型或云端模型；官方该章节没有限定为 SpaceLLM 1B。来源定位见 [[Evidence/robot_hardware_specs|Reachy Mini 硬件记录]]。

### 4.3 Linksee 移动机器人 SLAM 导航 (K3 Pico / Muse Pi)

通过硬解码 (MPP) 处理 CSI 摄像头视频流，结合激光雷达点云，在 K3 Pico 上跑通 Cartographer 2D SLAM 建图与 Nav2 路径规划。

### 4.4 机器人视觉感知与 SpaceMIT EP 推理优化 (YOLOv8/11/12)

在 `spacemit_robot` 机器人视觉组件中，目标检测与跟踪算法（YOLOv8、YOLOv5、YOLOv11 与 YOLO12）统一复用了底层 `yolov8` 部署流水线：
* **编译与 Wheel 安装**：在 `components/model_zoo/vision` 目录下编译并安装 `spacemit_vision` wheel 包。
* **执行提供者 (EP) 独占规范**：YAML 配置文件中的 `providers` **必须单独配置 `SpaceMITExecutionProvider`**，严禁与 `CPUExecutionProvider` 并列配置，防止引发运行时动态回退。
* **多线程调优**：推荐通过配置 `SPACEMIT_EP_INTRA_THREAD_NUM`（如 2~8 线程）实现计算吞吐与延迟的最佳平衡，详见 [[Evidence/ros2_platform_specs]]。

### 4.5 四足机器人 Unitree Go2 与人形机器人（K3）
* **Unitree Go2 四足控制（K3）**：应用包 `unitree_go2` 在 K3 大核 Linux 上运行 ROS 2 控制程序；运控线程 `go2_ctrl` 每 1 ms 检查状态并更新电机目标，策略推理回调组每 20 ms（约 50 Hz）更新动作。ONNX 策略覆盖平地行走/导航/AI/双目跟随、综合地形、手动 **SuperMimic**、招手、前跳、坐下、倒地自起、舞蹈等（下载脚本校验 8 个模型文件）；硬件支持 **Go2 定制底板**（大核 UART 直连 `new_bigcore` 或 RPMsg 小核转发 `new_smallcore`）与 **K3/CoM260 USB 转四路 RS485**（`legacy_usb`）两种接入方式。
* **人形机器人模块化 SDK（K3）**：覆盖 Unitree G1/H1_2/R1/Go1、青龙、天工 2 与灵龙 L1 V1.4 共 7 款机型；采用“应用层 + 共享运行时（`driver_runtime`/`control_runtime`/`hmi_runtime`）+ 组件层”三层架构，同一框架通过 `--sim`/`--real` 切换 MuJoCo 仿真或 `whole_body` 实机控制，进程通信支持 `shm`（同机）与 `udp`（跨机）。

### 4.6 SpacemiT VSLAM 双目定位与建图（K3）
* `middleware/ros2/slam/spacemit-vslam` 是面向 K3（Bianbu 4.0.1 + ROS 2 Humble）的双目定位与三维重建应用，由 `camera_io` → `vio`（位姿）+ `las2`（`stereo_matching` 深度）→ `esdf_drm`（TSDF/ESDF 渲染）组成。
* **硬件前置条件**：必须使用支持**内嵌曝光时间戳与 IMU** 的双目 UVC 相机并完成 Kalibr 标定，普通 UVC 相机缺少所需元数据无法直接运行；当前桌面示例默认关闭回环，且暂不支持保存或加载地图重定位。

详细硬件与 AI 模型性能对比详见 [[Evidence/robot_hardware_specs|SpacemiT 机器人硬件与具身 AI 模型参数规格]]。
