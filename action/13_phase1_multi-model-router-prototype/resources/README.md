# 13 - 学习资源索引

## 参考项目

```bash
# LiteLLM - 多模型代理（参考设计）
git clone --depth 1 https://github.com/BerriAI/litellm.git

# OpenRouter 的 API 文档作为设计参考
# https://openrouter.ai/docs
```

## 技术栈

```bash
pip install fastapi uvicorn httpx pydantic
pip install prometheus-client  # 监控
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [LiteLLM GitHub](https://github.com/BerriAI/litellm) | 多模型代理参考 | P1 |
| [FastAPI 文档](https://fastapi.tiangolo.com/) | Web 框架 | P1 |
| [Nginx 负载均衡文档](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/) | 经典设计参考 | P2 |

## 实现目标

一个能路由请求到不同模型后端的 Gateway：
1. 路由：根据 model_id 分发
2. 负载均衡：Round Robin / Least Connections
3. 健康检查 + 自动摘除
4. 基础监控

## 可对接后端

- vLLM 实例（本地或远程）
- OpenAI API（降级后端）
