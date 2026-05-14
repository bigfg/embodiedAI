# 01 - 学习资源索引

## 已下载的资料

### 论文 & 博客（`papers/` 目录）

| 文件 | 内容 | 阅读优先级 |
|------|------|-----------|
| `attention-is-all-you-need.pdf` | 原始论文，重点看架构图和 Section 3 | P1 |
| `illustrated-transformer.html` | Jay Alammar 图解博客（本地 HTML，图片需联网） | P0 - 最先读 |
| `vllm-pagedattention.pdf` | vLLM PagedAttention 论文，理解 KV Cache 管理 | P1 |
| `transformer-inference-arithmetic.html` | Kipply 的推理性能分析博客，讲清 compute/memory bound | P0 - 系统视角核心 |

### 在线资源（收藏用）

- Illustrated Transformer 原始链接: https://jalammar.github.io/illustrated-transformer/
- Transformer Inference Arithmetic: https://kipp.ly/transformer-inference-arithmetic/
- vLLM Blog: https://blog.vllm.ai/

## 需要手动克隆的代码仓库

GitHub 需要代理才能访问，请设置代理后执行：

```bash
# 设置代理（根据你的实际代理地址修改）
export https_proxy=http://127.0.0.1:7890
export http_proxy=http://127.0.0.1:7890

# 在 resources/ 目录下执行
cd /Users/didi/github/embodiedAI/action/01_phase0_transformer-inference-workflow/resources

# 1. Harvard NLP Annotated Transformer - 论文的可运行实现
git clone --depth 1 https://github.com/harvardnlp/annotated-transformer.git

# 2. Karpathy nanoGPT - 最精简的 GPT 实现（~300行核心代码）
git clone --depth 1 https://github.com/karpathy/nanoGPT.git
```

## 推荐阅读顺序

1. **Illustrated Transformer** → 建立直觉，理解 Q/K/V 和注意力机制的数据流
2. **Attention Is All You Need** Section 3 → 对照论文确认架构细节
3. **Transformer Inference Arithmetic** → 从系统视角理解 Prefill/Decode 的性能特征
4. **vLLM PagedAttention 论文** → 理解 KV Cache 为什么是推理系统的核心瓶颈
5. **nanoGPT 源码** → 看一个完整但最小化的实现，验证理解
6. **annotated-transformer** → 带注释的完整 Transformer 实现，可运行

## 完成自测

读完后，你应该能回答：
- 一个 prompt 从输入到输出，在 GPU 上经历了哪些计算步骤？
- Prefill 和 Decode 各自的瓶颈是什么？为什么？
- KV Cache 从哪来、存什么、为什么占显存？
- 为什么 batch size 对 Decode 阶段的利用率至关重要？
