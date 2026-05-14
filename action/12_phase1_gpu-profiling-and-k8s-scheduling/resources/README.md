# 12 - 学习资源索引

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [NVIDIA Nsight Systems](https://developer.nvidia.com/nsight-systems) | GPU profiling 工具 | P0 |
| [K8s Device Plugin](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/) | GPU 调度机制 | P1 |
| [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/) | K8s GPU 管理 | P1 |
| [MIG User Guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/) | A100 切分 | P2 |

## 实操命令速查

```bash
# 实时监控
watch -n 1 nvidia-smi

# 详细监控（power/utilization/clock/memory/temp）
nvidia-smi dmon -s pucvmet -d 1

# Nsight profiling
nsys profile -o report python inference.py
nsys stats report.nsys-rep

# K8s GPU 资源查看
kubectl describe node | grep -A5 "nvidia.com/gpu"
kubectl get pods -o wide | grep gpu
```

## 推荐顺序

1. nvidia-smi 基础监控（配合 07 benchmark 一起做）
2. Nsight Systems profiling（需要环境支持）
3. K8s GPU device plugin 机制
4. MIG / time-slicing 多租户方案
