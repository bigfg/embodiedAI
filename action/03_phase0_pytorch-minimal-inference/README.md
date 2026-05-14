# 03 - PyTorch 最小集：跑通一次 7B 模型推理

## 为什么做这个

PyTorch 是 AI 系统的"运行时"。

类比：你做 Java 交易系统时不需要写 JVM，但必须理解 JVM 的内存模型（堆/栈/GC）才能做性能调优。PyTorch 在 AI Infra 中的角色类似——你需要理解模型如何加载到显存、tensor 如何在 GPU 上布局，才能理解推理引擎为什么要做那些优化。

## 目标

- 用 HuggingFace transformers 跑通一次 7B 模型推理
- 观察显存变化，理解模型加载过程
- 建立"模型权重占多少显存、KV Cache 占多少"的量化直觉

## 实操步骤

```python
# 1. 加载模型，观察显存占用
from transformers import AutoModelForCausalLM, AutoTokenizer
import torch

model_name = "meta-llama/Llama-2-7b-hf"  # 或其他 7B 模型
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(
    model_name, 
    torch_dtype=torch.float16,  # 观察 fp16 vs fp32 的显存差异
    device_map="auto"
)

# 2. 跑一次推理
inputs = tokenizer("The future of AI infrastructure is", return_tensors="pt").to("cuda")
outputs = model.generate(**inputs, max_new_tokens=100)
print(tokenizer.decode(outputs[0]))

# 3. 观察显存
# 运行前后分别执行 nvidia-smi，对比显存变化
```

## 需要理解的

- tensor 是什么：多维数组 + GPU 上的内存块
- `model.load()` 时发生了什么：模型权重从磁盘加载到 GPU HBM
- `dtype` 的影响：fp32(4B/param) vs fp16(2B/param) vs fp8(1B/param)
- 7B 模型 fp16 约占 14GB 显存（7B × 2 bytes）

## 预计时间

半天（前提：环境已就绪，见 05）

## 完成标准

- [ ] 成功跑通一次 7B 模型推理
- [ ] 能说出模型加载前后显存变化了多少
- [ ] 能解释 fp16 和 fp32 对显存的影响
