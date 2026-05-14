# 08 - 学习 Continuous Batching + SGLang RadixAttention

## 为什么做这个

Continuous batching 解决的是"请求长度不一如何高效合批"——类比交易系统中"不同商户结算周期不一致时如何批量处理"。RadixAttention 则是更高级的缓存策略，用 Radix Tree 做 prefix 复用。

## 目标

- 理解 continuous batching 相比 static batching 的优势
- 理解 SGLang 的 RadixAttention 缓存机制
- 能画出完整的推理请求生命周期图

## 学习内容

1. **Orca 论文** — continuous batching 的原始提出
2. **SGLang 源码** — RadixAttention 和 router 模块
3. 对比：vLLM 的 PagedAttention vs SGLang 的 RadixAttention

## 经验映射

- Continuous batching ≈ 交易系统的请求合并与流式处理
- RadixAttention ≈ HDFS 的块级去重 + 前缀共享

## 交付物

- 推理请求完整生命周期图（从接收到返回的每一步）
- vLLM vs SGLang 的调度策略对比笔记

## 预计时间

第 7-10 周

## 完成标准

- [ ] 能解释 continuous batching 为什么比 static batching 吞吐高
- [ ] 能画出推理请求的完整生命周期图
- [ ] 能对比 vLLM 和 SGLang 的核心差异
