# 04 - 建立 GPU 硬件心智模型

## 为什么做这个

推理系统的所有优化本质上都在跟 GPU 硬件约束博弈。

类比：你做交易系统时，必须理解"数据库连接池有上限、网络有带宽瓶颈、磁盘 IOPS 有天花板"，才能做容量规划。GPU 的 HBM 容量、内存带宽、计算单元数量就是推理系统的"物理约束"，不建立这个心智模型，后面看 vLLM 的调度策略就不知道它在优化什么。

## 目标

- 能画出 GPU 硬件的简化架构图
- 能解释为什么 Prefill 是 compute-bound、Decode 是 memory-bound
- 能做简单的显存容量计算（模型权重 + KV Cache 能服务多少并发）

## 需要建立的心智模型

```
CPU (Host)  ←── PCIe (64GB/s) ──→  GPU (Device)
                                      ├── HBM (显存)
                                      │   ├── 容量：80GB (A100) / 80GB (H100)
                                      │   ├── 带宽：2TB/s (A100) / 3.35TB/s (H100)
                                      │   └── 存放：模型权重 + KV Cache + 激活值
                                      ├── SM (计算单元)
                                      │   ├── A100: 108 SMs
                                      │   └── 算力：312 TFLOPS (FP16)
                                      └── 瓶颈判断
                                          ├── Prefill: 大矩阵乘法 → compute-bound
                                          └── Decode: 逐 token 读 KV → memory-bound
```

## 核心理解

1. **Prefill 阶段**：处理所有输入 token，计算量大，GPU 算力是瓶颈
2. **Decode 阶段**：每次只生成 1 个 token，计算量小但需要读取整个 KV Cache，HBM 带宽是瓶颈
3. **KV Cache 占显存**：决定了能同时服务多少请求
4. **Roofline Model**：判断一个操作是 compute-bound 还是 memory-bound 的工具

## 简单容量计算示例

```
A100 80GB 显存分配：
- 模型权重 (7B, fp16): 14GB
- 剩余给 KV Cache: ~60GB
- 单个请求 KV Cache (4K context, 32层, 128维): ~1GB
- 最大并发: ~60 个请求
```

## 学习资源

- A100 / H100 架构白皮书（看摘要和关键参数即可）
- "Making Deep Learning Go Brrrr From First Principles" (Horace He 博客)
- Roofline Model 入门解释

## 预计时间

1-2 天（与 01 的学习可以穿插进行）

## 完成标准

- [ ] 能画出 GPU 的简化架构图（HBM/SM/带宽）
- [ ] 能做简单的显存容量计算
- [ ] 能用 roofline 思维判断一个操作的瓶颈
