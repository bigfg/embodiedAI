# 12 - GPU Profiling + K8s GPU 调度学习

## 为什么做这个

类比用 JProfiler/Arthas 做 Java 应用性能分析——不实操就只有纸面认知。跑一遍 GPU profiling 才能建立"推理请求消耗了什么资源"的直觉。K8s GPU 调度则是 AI 集群管理的事实标准。

## 目标

- 能用 nvidia-smi / nsight 做推理性能分析
- 理解 K8s GPU 调度机制（device plugin / MIG / time-slicing）
- 能设计多租户 GPU 集群的资源分配策略

## 实操内容

### GPU Profiling

```bash
# 1. 实时监控
watch -n 1 nvidia-smi

# 2. 推理过程中观察
nvidia-smi dmon -s pucvmet -d 1

# 3. Nsight Systems profiling（如果环境允许）
nsys profile python your_inference_script.py
```

### K8s GPU 调度

- device plugin：K8s 如何发现和分配 GPU
- MIG：把一张 A100 切分为多个实例（类比数据库多租户）
- time-slicing：多个 Pod 共享一张 GPU（类比 CPU 时间片）

## 经验映射

- GPU 集群调度 ≈ 交易系统的多机房流量调度
- MIG 切分 ≈ 数据库的多租户隔离
- 弹性伸缩 ≈ 大促扩容

## 交付物

- Profiling 截图 + 瓶颈分析文档
- 多租户 GPU 集群资源分配策略设计

## 预计时间

第 3-12 周（持续推进，优先级 15%）

## 完成标准

- [ ] 能用 nvidia-smi 分析推理过程的显存和计算利用率
- [ ] 能解释 MIG 和 time-slicing 的区别和适用场景
- [ ] 能设计一个多租户 GPU 资源分配方案
