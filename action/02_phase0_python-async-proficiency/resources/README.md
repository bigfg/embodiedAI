# 02 - 学习资源索引

## 需要克隆的仓库

```bash
# vLLM 源码 - 主要阅读对象
git clone --depth 1 https://github.com/vllm-project/vllm.git

# FastAPI 官方 tutorial（可选，async 参考）
git clone --depth 1 https://github.com/tiangolo/fastapi.git
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [Python asyncio 官方文档](https://docs.python.org/3/library/asyncio.html) | async/await 语法参考 | P1 |
| [FastAPI 官方教程](https://fastapi.tiangolo.com/async/) | async web server 模式 | P1 |
| [Pydantic 文档](https://docs.pydantic.dev/) | 数据模型定义 | P2 |
| [Type Hints Cheat Sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html) | 类型标注速查 | P2 |

## 重点阅读文件（在 vLLM 仓库内）

```
vllm/entrypoints/openai/api_server.py  — 请求入口，全 async
vllm/engine/async_llm_engine.py        — 异步引擎封装
vllm/entrypoints/openai/serving_chat.py — chat API 实现
```

## 推荐阅读顺序

1. Python asyncio 官方文档 → 掌握 async/await 语法
2. FastAPI async 教程 → 理解 async web server 模式
3. vLLM api_server.py → 实战阅读大型 async 项目
4. Pydantic 文档 → 理解 vLLM 中的数据模型定义
