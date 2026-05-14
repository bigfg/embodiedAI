# 03 - 学习资源索引

## 需要克隆的仓库

```bash
# HuggingFace transformers - 模型加载和推理
git clone --depth 1 https://github.com/huggingface/transformers.git
```

## 需要下载的模型（在 GPU 环境上执行）

```bash
# 选择一个 7B 模型（需要 HuggingFace 账号 + GPU 环境）
# 方案 A: Llama-2-7b（需要申请权限）
huggingface-cli download meta-llama/Llama-2-7b-hf

# 方案 B: Qwen-7B（国内可直接下载）
huggingface-cli download Qwen/Qwen2-7B

# 方案 C: 先用小模型验证流程（1.5B，不需要大显存）
huggingface-cli download Qwen/Qwen2-1.5B
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [HuggingFace Transformers 快速开始](https://huggingface.co/docs/transformers/quicktour) | 模型加载基本操作 | P0 |
| [HuggingFace Model Hub](https://huggingface.co/models) | 模型选择 | P1 |
| [PyTorch CUDA 语义文档](https://pytorch.org/docs/stable/notes/cuda.html) | GPU 内存管理 | P1 |

## 推荐操作顺序

1. 先用小模型（1.5B）跑通完整流程
2. 观察 `nvidia-smi` 显存变化
3. 换 7B 模型，对比显存差异
4. 尝试 fp32 vs fp16 加载，观察差异
