# 19 - 学习资源索引

## 需要克隆的仓库

```bash
# llama.cpp - 最轻量的端侧推理
git clone --depth 1 https://github.com/ggerganov/llama.cpp.git

# MLC-LLM - 编译优化多平台推理
git clone --depth 1 https://github.com/mlc-ai/mlc-llm.git

# ExecuTorch - Meta 端侧推理框架
git clone --depth 1 https://github.com/pytorch/executorch.git
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [llama.cpp README](https://github.com/ggerganov/llama.cpp) | 快速上手端侧推理 | P0 |
| [MLC-LLM 文档](https://mlc.ai/mlc-llm/) | 编译优化方案 | P1 |
| [ExecuTorch 文档](https://pytorch.org/executorch/) | Meta 端侧方案 | P1 |
| [GGUF 格式说明](https://github.com/ggerganov/ggml/blob/master/docs/gguf.md) | 模型量化格式 | P1 |

## 实操目标

在非 GPU 设备（Mac M 系列 / ARM 开发板）上跑通推理：
1. llama.cpp 编译 + 运行
2. 测量延迟和内存占用
3. 对比不同量化级别（Q4/Q8/FP16）

## 推荐顺序

1. llama.cpp 编译运行（最快出结果）
2. 量化对比实验
3. 了解 MLC-LLM 和 ExecuTorch 的设计差异
