# Action Plan

按时间线排列的行动目录，每个子目录对应一个具体任务。

## Phase 0：前置准备（第 1-2 周）

| # | 目录 | 任务 | 预计时间 |
|---|------|------|---------|
| 01 | transformer-inference-workflow | 理解 Transformer 推理流程（系统视角） | 3-5 天 |
| 02 | python-async-proficiency | Python 异步编程和大型项目阅读能力 | 3-4 天 |
| 03 | pytorch-minimal-inference | PyTorch 最小集：跑通一次 7B 模型推理 | 半天 |
| 04 | gpu-mental-model | 建立 GPU 硬件心智模型 | 1-2 天 |
| 05 | dev-environment-setup | 云 GPU 开发环境搭建 | 半天 |

## Phase 1：AI Infra 立足（第 3 周 - 第 18 个月）

**时间分配建议：推理系统 60% / Agent Runtime 25% / GPU调度 15%**

| # | 目录 | 任务 | 预计时间 |
|---|------|------|---------|
| 06 | vllm-scheduler-source-analysis | 精读 vLLM 调度器源码 | 第 3-4 周 |
| 07 | vllm-benchmark | 部署 vLLM 做性能 benchmark | 第 5-6 周 |
| 08 | continuous-batching-and-sglang | 学习 continuous batching + SGLang | 第 7-10 周 |
| 09 | agent-frameworks-comparison | 体验 LangGraph/CrewAI/AutoGen 对比 | 第 3-4 周 |
| 10 | mcp-server-implementation | 实现一个 MCP 工具调用 Server | 第 5-6 周 |
| 11 | agent-reliable-execution-framework | 设计可靠执行的 Agent 框架原型 | 第 7-10 周 |
| 12 | gpu-profiling-and-k8s-scheduling | GPU profiling + K8s GPU 调度学习 | 第 3-12 周 |
| 13 | multi-model-router-prototype | 实现多模型路由+负载均衡原型 | 第 2-3 月 |
| 14 | internal-ai-pilot-project | 内部 AI 试点项目（交易异常检测 Agent） | 第 2-6 月 |
| 15 | ai-gateway-opensource-project | AI Gateway 开源项目（跳槽准备） | 第 2-6 月 |
| 16 | ray-serve-or-triton-deep-dive | 深入 Ray Serve / Triton 调度逻辑 | 第 3-6 月 |
| 17 | agent-state-checkpoint-recovery | Agent 状态持久化与恢复研究 | 第 4-6 月 |
| 18 | career-decision-and-job-search | 职业决策：留/走/混合 + 面试准备 | 持续 |

## Phase 2：Edge + Agent 架桥（第 12-30 个月）

| # | 目录 | 任务 | 预计时间 |
|---|------|------|---------|
| 19 | edge-inference-deployment | 端侧模型部署实操 | 第 12-18 月 |
| 20 | cloud-edge-collaboration-architecture | 云边协同推理架构设计 | 第 15-24 月 |
| 21 | realtime-agent-and-dds-protocols | 实时 Agent + DDS/Zenoh 通信协议 | 第 15-24 月 |
| 22 | ros2-ecosystem-cognition | ROS2 生态认知建立 | 第 18-30 月 |

## Phase 3：Robot Cloud 落点（第 24-48 个月）

| # | 目录 | 任务 | 预计时间 |
|---|------|------|---------|
| 23 | robot-fleet-scheduling-system | 机器人舰队调度系统设计 | 第 24-36 月 |
| 24 | embodied-ai-inference-infra | Embodied AI 推理基础设施 | 第 30-48 月 |
