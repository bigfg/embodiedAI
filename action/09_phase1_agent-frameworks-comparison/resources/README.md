# 09 - 学习资源索引

## 需要克隆的仓库

```bash
# LangGraph - 最主流的 Agent 框架
git clone --depth 1 https://github.com/langchain-ai/langgraph.git

# CrewAI - 多 Agent 协作框架
git clone --depth 1 https://github.com/crewAIInc/crewAI.git

# AutoGen - 微软的多 Agent 框架
git clone --depth 1 https://github.com/microsoft/autogen.git
```

## 安装依赖

```bash
pip install langgraph crewai autogen-agentchat
pip install langchain-openai  # LLM provider
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [LangGraph 官方教程](https://langchain-ai.github.io/langgraph/) | 状态图构建 | P0 |
| [CrewAI 文档](https://docs.crewai.com/) | 多 Agent 编排 | P1 |
| [AutoGen 文档](https://microsoft.github.io/autogen/) | 对话式 Agent | P1 |

## 对比任务定义

实现相同任务："搜索网页 → 总结内容 → 写报告" 的 3 步 Agent

## 推荐顺序

1. LangGraph（最主流，优先掌握）
2. CrewAI（多 Agent 协作视角）
3. AutoGen（对比参考）
