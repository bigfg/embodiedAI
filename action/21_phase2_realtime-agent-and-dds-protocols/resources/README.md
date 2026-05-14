# 21 - 学习资源索引

## 需要克隆的仓库

```bash
# Fast-DDS (eProsima) - 最主流的开源 DDS 实现
git clone --depth 1 https://github.com/eProsima/Fast-DDS.git

# ROS2 示例（基于 DDS）
git clone --depth 1 https://github.com/ros2/examples.git
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [DDS 规范简介](https://www.omg.org/spec/DDS/) | 协议规范 | P1 |
| [Fast-DDS 文档](https://fast-dds.docs.eprosima.com/) | 实现参考 | P1 |
| [ROS2 DDS 概念](https://docs.ros.org/en/humble/Concepts/About-Different-Middleware-Vendors.html) | ROS2 如何用 DDS | P1 |
| [DDS vs MQTT vs Kafka 对比](https://www.rti.com/blog/dds-vs-mqtt-vs-kafka) | 协议对比 | P2 |

## 核心学习点

1. DDS QoS 策略（Deadline, Reliability, Durability）
2. DDS vs MQ 的设计哲学差异
3. 实时性保证机制
4. ROS2 的 DDS 抽象层（RMW）
