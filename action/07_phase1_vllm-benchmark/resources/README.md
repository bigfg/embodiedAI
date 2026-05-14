# 07 - 学习资源索引

## 需要的仓库（复用 06 的 vLLM）

```bash
# vLLM 内置 benchmark 工具在 benchmarks/ 目录
# 确保已安装 vLLM: pip install vllm
```

## Benchmark 脚本

```bash
# vLLM 内置的 benchmark 脚本
vllm/benchmarks/benchmark_serving.py
vllm/benchmarks/benchmark_throughput.py
vllm/benchmarks/benchmark_latency.py
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [vLLM Benchmark 文档](https://docs.vllm.ai/en/latest/performance_benchmark/) | 官方 benchmark 方法 | P0 |
| [ShareGPT 数据集](https://huggingface.co/datasets/anon8231489123/ShareGPT_Vicuna_unfiltered) | 真实对话长度分布 | P1 |

## 测试矩阵

| 维度 | 取值范围 | 目的 |
|------|---------|------|
| batch_size | 1,4,8,16,32 | 找到吞吐饱和点 |
| input_len | 128,512,1024,2048 | 观察 Prefill 开销 |
| output_len | 64,128,256,512 | 观察 Decode 开销 |
| concurrency | 1,4,8,16,32 | 观察排队效应 |
