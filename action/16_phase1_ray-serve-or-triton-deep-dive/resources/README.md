# 16 - 学习资源索引

## 需要克隆的仓库

```bash
# Ray Serve 示例
git clone --depth 1 https://github.com/ray-project/ray.git
# 重点看: ray/python/ray/serve/

# Triton Inference Server
git clone --depth 1 https://github.com/triton-inference-server/server.git
```

## 安装依赖

```bash
pip install "ray[serve]"
# Triton 建议用 Docker: nvcr.io/nvidia/tritonserver
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [Ray Serve 文档](https://docs.ray.io/en/latest/serve/) | 部署和 autoscaling | P0 |
| [Triton 文档](https://docs.nvidia.com/deeplearning/triton-inference-server/) | 模型并发调度 | P0 |
| [Ray Serve vs Triton 对比](https://www.anyscale.com/blog) | 官方对比文章 | P1 |

## 对比维度

| 维度 | 需要回答的问题 |
|------|--------------|
| 适用场景 | 各自最擅长什么场景？ |
| 扩缩容 | 如何自动伸缩？策略是什么？ |
| 多模型管理 | 如何部署和切换多个模型？ |
| 性能 | overhead 有多大？ |
| 运维复杂度 | 部署和维护难度？ |
