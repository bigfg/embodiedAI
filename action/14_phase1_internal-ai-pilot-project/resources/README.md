# 14 - 学习资源索引

## 这是一个实战项目，资源以内部数据和工具为主

## 需要的外部工具

```bash
pip install langchain langgraph openai
pip install chromadb  # 向量数据库（V2 用）
pip install fastapi uvicorn
pip install prometheus-client  # 监控
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [LangGraph 文档](https://langchain-ai.github.io/langgraph/) | Agent 编排框架 | P0 |
| [ChromaDB 文档](https://docs.trychroma.com/) | 向量检索（V2） | P1 |
| [Prometheus + Grafana](https://prometheus.io/docs/) | 监控方案 | P1 |

## 内部资源需求（需要自行获取）

- [ ] 交易异常的历史数据样本（脱敏后）
- [ ] 现有规则引擎的判断逻辑文档
- [ ] 当前人工审核的准确率/效率数据（作为 baseline）
- [ ] LLM API 访问权限（公司内部或第三方）

## 项目阶段

```
V1: 规则初筛 + LLM 二次判断（MVP）
V2: + 向量检索历史案例
V3: + Agent 编排（多工具协作）
```

## 关键话术提醒

不要说"我要做 AI 转型"
要说"我有一个方案能降低 50% 的人工审核成本"
