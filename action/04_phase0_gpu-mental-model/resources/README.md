# 04 - 学习资源索引

## 需要下载的资料

```bash
# A100 白皮书（从 NVIDIA 官网下载）
# https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/a100/pdf/nvidia-a100-datasheet.pdf

# H100 白皮书
# https://resources.nvidia.com/en-us-tensor-core
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [Making Deep Learning Go Brrrr](https://horace.io/brrr_intro.html) | GPU 性能分析入门（强烈推荐） | P0 |
| [A100 Datasheet](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/a100/pdf/nvidia-a100-datasheet.pdf) | 关键参数查询 | P1 |
| [Roofline Model 入门](https://docs.nersc.gov/tools/performance/roofline/) | 判断 compute/memory bound | P1 |
| [CUDA Programming Guide - Memory Hierarchy](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#memory-hierarchy) | GPU 内存层次结构 | P2 |

## 关键参数速查表（记住这些数字）

| GPU | HBM 容量 | HBM 带宽 | FP16 算力 | 关键比值 |
|-----|---------|---------|----------|---------|
| A100 | 80 GB | 2 TB/s | 312 TFLOPS | 156 ops/byte |
| H100 | 80 GB | 3.35 TB/s | 989 TFLOPS | 295 ops/byte |
| 4090 | 24 GB | 1 TB/s | 165 TFLOPS | 165 ops/byte |

## 推荐阅读顺序

1. Making Deep Learning Go Brrrr → 建立 GPU 性能分析直觉
2. A100 Datasheet 关键参数 → 记住几个核心数字
3. Roofline Model → 学会判断操作瓶颈
4. 结合 01 的 Transformer Inference Arithmetic → 验证 Prefill/Decode 的瓶颈分析
