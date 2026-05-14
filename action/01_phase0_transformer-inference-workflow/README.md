# 01 - 理解 Transformer 推理流程（系统视角）

## 为什么做这个

你不需要能从头实现 Transformer，但你需要理解"推理请求的 workload 特征"。

类比：你做交易系统时，不需要懂商户的业务逻辑，但必须知道"这个请求要查几次 DB、写几次缓存、耗时分布是什么样的"，才能设计调度策略。推理系统同理——不懂 workload 特征，就没法设计调度器。

## 目标

- 能用自己的话解释：一个 prompt 从输入到输出，在 GPU 上经历了什么
- 能说清 Prefill 和 Decode 两个阶段各自的瓶颈
- 能解释 KV Cache 是什么、为什么占显存、为什么需要管理

## 学习内容

1. **The Illustrated Transformer** (Jay Alammar 博客)
   - 逐图阅读，重点理解 Q/K/V 的计算流程
   - 理解 Multi-Head Attention 的输出就是后来 KV Cache 要管理的东西

2. **Attention Is All You Need** (原始论文)
   - 重点看架构图和 Section 3
   - 跳过数学证明，理解整体数据流

3. **LLM Inference Performance Engineering** (vLLM 团队博客)
   - 从系统视角理解 Prefill/Decode 两阶段
   - 理解为什么 Decode 是 memory-bound

## 需要理解的核心概念

- Prefill 阶段：一次性处理所有输入 token，compute-bound
- Decode 阶段：逐个生成 token，memory-bound（受限于 HBM 带宽）
- 自回归：每次只生成一个 token，前一个的输出是后一个的输入
- KV Cache：Attention 计算的中间产物，缓存以避免重复计算

## 预计时间

3-5 天（每天 2-3 小时）

## 完成标准

- [ ] 能画出 Transformer 推理的数据流图（Input → Embedding → Attention → FFN → Output）
- [ ] 能解释为什么 Decode 阶段是 memory-bound
- [ ] 能说清 KV Cache 的来源和作用
