# 08 - 学习资源索引

## 需要克隆的仓库

```bash
# SGLang 源码
git clone --depth 1 https://github.com/sgl-project/sglang.git
```

## 需要下载的论文

```bash
# Orca 论文 - Continuous Batching 原始提出
# https://www.usenix.org/system/files/osdi22-yu.pdf
curl -o orca-continuous-batching.pdf "https://www.usenix.org/system/files/osdi22-yu.pdf"

# SGLang 论文
# https://arxiv.org/pdf/2312.07104
curl -o sglang-radixattention.pdf "https://arxiv.org/pdf/2312.07104"
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [Orca 论文](https://www.usenix.org/system/files/osdi22-yu.pdf) | Continuous Batching 原理 | P0 |
| [SGLang 论文](https://arxiv.org/pdf/2312.07104) | RadixAttention 设计 | P0 |
| [SGLang GitHub](https://github.com/sgl-project/sglang) | 源码参考 | P1 |

## SGLang 重点阅读文件

```
sglang/
├── srt/managers/
│   ├── schedule_batch.py     — batch 调度逻辑
│   └── router/
│       └── radix_cache.py    — ★ RadixAttention 核心
```

## 推荐阅读顺序

1. Orca 论文 → 理解 continuous batching 的动机和设计
2. 对比 static batching vs continuous batching（画图）
3. SGLang 论文 → 理解 RadixAttention
4. SGLang radix_cache.py → 看实现
5. 对比 vLLM PagedAttention vs SGLang RadixAttention
