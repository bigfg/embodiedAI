# 15 - 学习资源索引

## 参考项目

```bash
# LiteLLM - 最接近的竞品
git clone --depth 1 https://github.com/BerriAI/litellm.git

# Kong Gateway - 经典 API Gateway 设计参考
# https://github.com/Kong/kong
```

## 技术栈

```bash
# 核心
pip install fastapi uvicorn httpx pydantic

# 可靠性
pip install tenacity  # 重试库
pip install circuitbreaker  # 熔断器

# 监控
pip install prometheus-client
pip install opentelemetry-api opentelemetry-sdk

# 测试
pip install pytest pytest-asyncio httpx
pip install locust  # 压测工具
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [LiteLLM 源码](https://github.com/BerriAI/litellm) | 竞品分析 | P1 |
| [Token Bucket 算法](https://en.wikipedia.org/wiki/Token_bucket) | 限流实现参考 | P1 |
| [Circuit Breaker Pattern](https://martinfowler.com/bliki/CircuitBreaker.html) | 熔断设计 | P1 |

## 项目结构（目标）

```
ai-gateway/
├── core/
│   ├── router.py
│   ├── load_balancer.py
│   ├── rate_limiter.py
│   ├── circuit_breaker.py
│   └── metrics.py
├── server/
│   └── api.py
├── tests/
├── docker-compose.yaml
└── README.md
```
