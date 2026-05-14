# 22 - ROS2 生态认知建立

## 为什么做这个

ROS2 是机器人软件的"操作系统"，所有机器人云端系统最终都要与 ROS2 对接。不需要精通 ROS2 开发，但必须理解其架构和概念，才能设计与之协作的云端系统。类比：你不需要会写 Android App，但做后端需要理解 Android 的推送机制和生命周期。

## 目标

- 建立对 ROS2 架构的整体认知
- 理解 Node、Topic、Service、Action 等核心概念
- 能判断哪些逻辑该放在机器人端、哪些该放在云端

## 学习内容

1. ROS2 架构：Node → Topic/Service/Action → Executor
2. 生命周期管理：Managed Node 的状态机（类比微服务的健康检查+优雅启停）
3. Launch 系统：多节点编排（类比 K8s 的 Deployment/Pod 编排）
4. 参数系统：运行时配置（类比配置中心的动态下发）

## 经验映射

| ROS2 概念 | 你的经验对应 |
|-----------|------------|
| Node | 微服务实例 |
| Topic (Pub/Sub) | 消息队列 |
| Service (Req/Resp) | RPC 调用 |
| Action (长时间任务) | 异步任务 + 进度回调 |
| Launch file | K8s YAML / Docker Compose |
| Managed Node 生命周期 | 微服务优雅启停 |

## 不需要深入的部分

- 具体的传感器驱动开发
- URDF/运动学建模
- Navigation/SLAM 算法细节

## 预计时间

Phase 2（第 18-24 月）

## 完成标准

- [ ] 能画出 ROS2 系统的整体架构图
- [ ] 理解 ROS2 与云端系统的接口边界
- [ ] 能设计"云端调度 + ROS2 执行"的协作方案
