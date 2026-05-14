# 05 - 学习资源索引

## 不需要克隆仓库，操作为主

## 平台选择参考

| 平台 | 链接 | 特点 |
|------|------|------|
| AutoDL | https://www.autodl.com | 国内最方便，A100 ¥5-8/h |
| RunPod | https://www.runpod.io | 海外，机型丰富 |
| Lambda Cloud | https://lambdalabs.com/service/gpu-cloud | 稳定 |
| 阿里云 PAI-DSW | https://www.aliyun.com/product/bigdata/learn | 国内大厂 |

## 必装软件清单

```bash
# Python 环境
conda create -n ai-infra python=3.10
conda activate ai-infra

# 核心依赖
pip install torch --index-url https://download.pytorch.org/whl/cu121
pip install vllm transformers accelerate
pip install fastapi uvicorn pydantic
pip install jupyter ipython

# 开发工具
pip install black ruff mypy  # 代码格式化/lint
```

## VSCode 插件清单

- Remote-SSH（远程开发）
- Python（语法支持）
- Pylance（类型检查）
- Jupyter（notebook 支持）

## 验证脚本

```python
# save as verify_env.py, run on GPU machine
import torch
print(f"PyTorch: {torch.__version__}")
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"GPU: {torch.cuda.get_device_name(0)}")
print(f"GPU Memory: {torch.cuda.get_device_properties(0).total_mem / 1e9:.1f} GB")

import vllm
print(f"vLLM: {vllm.__version__}")
print("Environment ready!")
```
