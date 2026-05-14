# 24 - 学习资源索引

## 这是综合性架构设计任务，资源来自前面所有阶段的积累

## 参考项目和论文

```bash
# NVIDIA Isaac - 机器人 AI 平台
# https://developer.nvidia.com/isaac

# Google DeepMind Robotics
# https://deepmind.google/research/robotics/
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [NVIDIA Isaac 文档](https://developer.nvidia.com/isaac) | 具身智能平台参考 | P1 |
| [RT-2 论文](https://arxiv.org/abs/2307.15818) | 机器人大模型 | P1 |
| [Mobile ALOHA](https://mobile-aloha.github.io/) | 具身操作参考 | P2 |
| [论文: A Survey on Embodied AI](https://arxiv.org/abs/2407.06886) | 综述 | P1 |

## 前置依赖（来自前面阶段）

- Phase 1：推理系统设计能力（06-08）
- Phase 2：边缘部署 + 实时通信（19-21）
- Phase 2：ROS2 生态理解（22）
- Phase 3：集群调度（23）

## 核心设计目标

分级推理链路：
- L1 反射级（端侧，<10ms）：紧急避障
- L2 技能级（端侧，<100ms）：抓取、导航
- L3 规划级（云端，<1s）：任务分解
- L4 认知级（云端，<10s）：复杂推理

## 你的独特价值

纯 AI 研究者不懂大规模系统工程
纯系统工程师不懂 AI 推理特性
你的组合正好覆盖两端
