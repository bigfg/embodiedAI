# 17 - 学习资源索引

## 需要克隆的仓库

```bash
# LangGraph - 研究其 checkpoint 实现
git clone --depth 1 https://github.com/langchain-ai/langgraph.git
# 重点: langgraph/checkpoint/
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [LangGraph Checkpointing](https://langchain-ai.github.io/langgraph/concepts/persistence/) | 当前最主流的 Agent 状态持久化 | P0 |
| [Temporal Workflow State](https://docs.temporal.io/workflows#state) | 工作流状态管理参考 | P1 |
| [Event Sourcing Pattern](https://martinfowler.com/eaaDev/EventSourcing.html) | 设计模式参考 | P2 |

## 研究方向

1. LangGraph 的 checkpoint 机制：如何存储、如何恢复
2. 状态的序列化方案：哪些可以序列化、哪些不能
3. 恢复策略：从哪个点恢复、恢复后上下文是否完整

## 你的经验直接映射

- Agent checkpoint ≈ 交易系统的断点续传
- 状态恢复 ≈ 对账补偿
- 执行日志 ≈ 交易流水（replay + audit）
