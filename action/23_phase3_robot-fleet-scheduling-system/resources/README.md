# 23 - 学习资源索引

## 参考项目

```bash
# Open-RMF - 开源机器人集群管理框架
git clone --depth 1 https://github.com/open-rmf/rmf.git

# MAPF 算法实现（Multi-Agent Path Finding）
git clone --depth 1 https://github.com/Jiaoyang-Li/CBSH2-RTC.git
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [Open-RMF 文档](https://osrf.github.io/ros2multirobotbook/) | 多机器人调度参考 | P0 |
| [MAPF 综述论文](https://arxiv.org/abs/1906.08291) | 多 Agent 路径规划 | P1 |
| [K8s Scheduler 源码](https://github.com/kubernetes/kubernetes/tree/master/pkg/scheduler) | 调度算法参考 | P2 |
| [Amazon Kiva 论文/博客](https://www.amazonscience.com/) | 仓库机器人调度参考 | P2 |

## 你的经验直接复用

- 订单路由/负载均衡 → 任务分配
- 分布式锁/死锁检测 → 路径冲突解决
- 节点故障→任务迁移 → 机器人故障转移
- 多机房最优分配 → 全局调度优化

## 核心设计问题

1. 任务分配算法（匈牙利算法 / 拍卖算法）
2. 路径协调（CBS / Priority-based）
3. 死锁检测与恢复
4. 动态重调度（故障/充电触发）
