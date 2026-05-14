# 07 - 部署 vLLM 做性能 Benchmark

## 为什么做这个

纸上得来终觉浅。类比：你做交易系统也是先压测才知道瓶颈在哪。跑 benchmark 能建立对"推理请求长什么样"的体感——延迟分布、吞吐瓶颈、batch size 对性能的影响。

## 目标

- 独立部署 vLLM 服务
- 完成多维度 benchmark
- 建立推理系统性能特征的直觉

## 实操步骤

### 1. 部署 vLLM

```bash
# 用 OpenAI 兼容 API 启动
python -m vllm.entrypoints.openai.api_server \
  --model meta-llama/Llama-2-7b-hf \
  --dtype float16 \
  --max-model-len 4096
```

### 2. Benchmark 维度

| 变量 | 取值 | 观察指标 |
|------|------|---------|
| Batch size | 1, 4, 8, 16, 32 | throughput (tokens/s), latency P50/P99 |
| Input length | 128, 512, 1024, 2048 | Prefill 延迟, 显存占用 |
| Output length | 64, 128, 256, 512 | Decode 延迟, 总时间 |
| 并发数 | 1, 4, 8, 16, 32 | QPS, 队列等待时间 |
| 模型大小 | 7B, 13B (如果显存够) | 资源利用率 |

### 3. 使用 vLLM 内置 benchmark 工具

```bash
python benchmarks/benchmark_serving.py \
  --backend vllm \
  --model meta-llama/Llama-2-7b-hf \
  --num-prompts 100 \
  --request-rate 4
```

## 交付物

Benchmark 报告，包含：
- 不同 batch size 下的 throughput 曲线
- 延迟分布图（P50/P95/P99）
- 显存使用情况分析
- 瓶颈分析（哪些配置下是 compute-bound，哪些是 memory-bound）

## 预计时间

第 5-6 周

## 完成标准

- [ ] vLLM 部署成功并能正常服务请求
- [ ] 完成至少 3 个维度的 benchmark
- [ ] 能解释"为什么 batch size 增大到某个点后 throughput 不再增长"
- [ ] 输出 benchmark 报告
