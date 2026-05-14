# 11 - 学习资源索引

## 需要克隆的仓库

```bash
# LangGraph - 参考其 checkpoint 机制
git clone --depth 1 https://github.com/langchain-ai/langgraph.git

# Temporal - 工作流引擎参考（Go/Python SDK）
git clone --depth 1 https://github.com/temporalio/sdk-python.git
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [Saga Pattern 详解](https://microservices.io/patterns/data/saga.html) | 核心设计模式回顾 | P0 |
| [Temporal 文档](https://docs.temporal.io/) | 工作流引擎参考 | P1 |
| [LangGraph Persistence](https://langchain-ai.github.io/langgraph/concepts/persistence/) | Agent 状态持久化参考 | P1 |

## 你已有的经验（直接复用）

- Saga 补偿模式设计与实现
- TCC（Try-Confirm-Cancel）模式
- 交易系统的断点续传
- 幂等性设计
- 超时控制 + 关单机制

## 设计目标

实现一个 Agent 执行框架，包含：
1. 步骤级重试（可配置重试策略）
2. 补偿回滚（失败时回退已完成步骤）
3. 全局/步骤级超时
4. Checkpoint 持久化（中断后可恢复）
5. 幂等执行（重复调用不产生副作用）
