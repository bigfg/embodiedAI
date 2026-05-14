# 15 - AI Gateway 开源项目（跳槽准备）

## 为什么做这个

如果选择"走（跳槽）"路径，你需要一个能放在 GitHub 上、面试官可以直接看代码的项目。它展示的能力（路由、限流、熔断、监控）跟你交易系统的网关经验高度重合，但场景是 AI，证明你能做迁移。

## 定位

轻量级多模型推理路由与负载均衡系统——"AI 版的 Nginx"。

## 项目结构

```
ai-gateway/
├── core/
│   ├── router.py           # 路由策略
│   ├── load_balancer.py    # 负载均衡
│   ├── rate_limiter.py     # 限流器（Token Bucket）
│   ├── circuit_breaker.py  # 熔断器
│   └── metrics.py          # 监控埋点
├── server/
│   └── api.py              # FastAPI 服务
├── tests/
├── docker-compose.yaml     # 一键启动（Gateway + vLLM + Prometheus）
└── README.md               # 架构图 + 设计决策
```

## 核心设计点

1. **级联熔断**：单实例超时→重试→实例级熔断→降级到其他模型→降级到外部 API
2. **请求优先级队列**：高优请求可抢占低优 slot
3. **优雅退化**：模型加载失败从路由表摘除，用替代模型响应

## 面试准备

| 必问问题 | 准备回答 |
|---------|---------|
| 限流策略为什么选 Token Bucket？ | 对比漏桶/固定窗口/滑动窗口 |
| 所有后端挂了怎么办？ | failover→降级→友好错误 |
| 能支撑多少 QPS？ | 做过 benchmark，瓶颈在 LLM |
| 和 OpenRouter/LiteLLM 区别？ | 定位差异 + 独特设计 |

## 预计时间

第 2-6 月（可与 14 并行，周末推进）

## 完成标准

- [ ] GitHub 仓库完整（代码+测试+文档+Docker）
- [ ] docker-compose up 一键启动可体验
- [ ] 有 benchmark 数据
- [ ] README 含清晰的架构图和设计决策说明
