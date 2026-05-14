# 06 - 学习资源索引

## 需要克隆的仓库

```bash
# vLLM 源码（如果 02 已克隆则复用）
git clone https://github.com/vllm-project/vllm.git
cd vllm && git checkout v0.6.0  # 固定版本，避免代码变动干扰阅读
```

## 重点阅读文件（按阅读顺序）

```
1. vllm/entrypoints/openai/api_server.py     — 请求入口
2. vllm/engine/llm_engine.py                  — 引擎主循环 (step函数)
3. vllm/engine/async_llm_engine.py            — 异步引擎封装
4. vllm/core/scheduler.py                     — ★ 核心：调度逻辑
5. vllm/core/block_manager.py                 — ★ 核心：显存块管理
6. vllm/sequence.py                           — 请求/序列的数据结构
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [vLLM 论文 (已在01下载)](../01_phase0_transformer-inference-workflow/resources/papers/vllm-pagedattention.pdf) | PagedAttention 设计原理 | P0 |
| [vLLM 官方文档](https://docs.vllm.ai/) | 配置和 API 参考 | P1 |
| [vLLM GitHub Issues/Discussions](https://github.com/vllm-project/vllm/discussions) | 设计决策讨论 | P2 |

## 阅读策略

1. 先跑通 vLLM 服务（结合 07 benchmark），有体感后再读源码
2. 带着问题读：一个请求从进入到返回经历了什么？
3. 重点标注：调度决策点、显存分配/释放时机、抢占逻辑
