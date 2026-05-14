# 21 - 实时 Agent 与 DDS 协议研究

## 为什么做这个

机器人系统要求毫秒级实时通信，而互联网系统通常只需要"尽力而为"的延迟。DDS（Data Distribution Service）是机器人/自动驾驶的通信基础设施，理解它才能设计实时 Agent 系统。类比：DDS 之于机器人 ≈ 消息队列之于交易系统，但增加了实时性和 QoS 保证。

## 目标

- 理解 DDS 的 QoS 策略和实时保证机制
- 对比 DDS vs Kafka/RocketMQ 的设计哲学差异
- 设计能满足实时约束的 Agent 通信方案

## 研究内容

1. DDS 核心概念：Topic、DataWriter/DataReader、QoS Policy
2. 实时性保证：Deadline、Latency Budget、Transport Priority
3. 可靠性模型：Best Effort vs Reliable（对比 MQ 的 at-least-once/exactly-once）
4. ROS2 如何基于 DDS 构建通信层

## 经验映射

| 你的经验 | DDS 对应概念 |
|---------|-------------|
| Kafka Topic + Partition | DDS Topic + Key |
| MQ 的 ACK 机制 | DDS Reliable QoS |
| 消息超时重传 | DDS Deadline + Liveliness |
| 发布订阅模式 | DDS DCPS (Data-Centric Publish-Subscribe) |

## 关键差异理解

- 交易系统：可接受百毫秒延迟，追求数据不丢
- 机器人系统：追求微秒级延迟，可接受部分数据丢弃（最新状态覆盖旧状态）

## 预计时间

Phase 2（第 15-24 月）

## 完成标准

- [ ] 能解释 DDS 的 QoS 策略及其适用场景
- [ ] 完成 DDS vs MQ 的对比分析文档
- [ ] 设计一个满足实时约束的 Agent 通信方案原型
