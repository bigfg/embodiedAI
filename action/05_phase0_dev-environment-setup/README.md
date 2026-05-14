# 05 - 云 GPU 开发环境搭建

## 为什么做这个

后续所有实操（跑模型推理、vLLM benchmark、profiling）都需要 GPU 环境。提前搭好环境，避免到时候被环境问题卡住。

## 目标

- 有一台可随时使用的 GPU 开发机
- CUDA + Python + PyTorch 环境就绪
- 能 SSH 登录 + VSCode Remote 开发

## 方案选择

| 平台 | 适合场景 | 大致费用 |
|------|---------|---------|
| AutoDL | 国内最方便，按小时计费 | A100 ¥5-8/小时 |
| RunPod | 海外平台，机型多 | A100 $1.5-2/小时 |
| Lambda Cloud | 稳定，适合长期 | A100 $1.1/小时 |
| 本地（如果有） | 24G+ 显存即可跑 7B | 一次性投入 |

## 操作步骤

### 方案 A：用 Docker（推荐，最省事）

```bash
# 直接用 vLLM 官方镜像，所有依赖已装好
docker run --gpus all -it --rm \
  -p 8000:8000 \
  vllm/vllm-openai:latest \
  bash
```

### 方案 B：手动搭建

```bash
# 1. 确认 CUDA 版本
nvidia-smi

# 2. 创建 Python 环境
conda create -n ai-infra python=3.10
conda activate ai-infra

# 3. 安装核心依赖
pip install torch --index-url https://download.pytorch.org/whl/cu121
pip install vllm transformers accelerate

# 4. 验证
python -c "import torch; print(torch.cuda.is_available())"
```

### VSCode Remote 开发

```bash
# 1. 安装 VSCode Remote-SSH 插件
# 2. SSH 连接 GPU 机器
# 3. 在远程机器上打开项目目录
```

## 预计时间

半天

## 完成标准

- [ ] 能 SSH 登录 GPU 机器
- [ ] `nvidia-smi` 显示正常
- [ ] `python -c "import torch; print(torch.cuda.is_available())"` 返回 True
- [ ] VSCode Remote 可以正常编辑和运行代码
