# 02 - Python 异步编程和大型项目阅读能力

## 为什么做这个

AI 生态的事实标准语言是 Python——vLLM、LangGraph、Ray、PyTorch 全是 Python。

类比：就像做 Android 系统开发绕不开 Java/Kotlin，做 AI Infra 绕不开 Python。你不需要用 Python 写生产系统（很多公司底层仍然用 Go/C++），但必须能流畅阅读和调试 Python 代码，否则连源码分析这一步都走不动。

## 目标

- 能流畅阅读 vLLM 级别的大型 Python 项目
- 能跑通和修改 AI 相关代码
- 理解 Python 异步模型（vLLM 的 API server 基于 asyncio）

## 学习内容

### 如果你的主力是 Java/Go（3-4 天即可）

重点补：
1. **async/await + asyncio** — vLLM 的 API 层全是异步的
2. **type hints** — 现代 Python 项目大量使用类型标注
3. **dataclass / pydantic** — 数据模型定义方式
4. **decorator** — 框架中大量使用
5. **generator / yield** — 流式响应的基础

### 不需要学的

- Python 基础语法（你作为资深工程师秒懂）
- Django/Flask 等 Web 框架（AI Infra 用 FastAPI）
- Python 性能优化（底层用 C++/CUDA）

## 实操建议

1. clone vLLM 仓库，先浏览目录结构
2. 从 `vllm/entrypoints/openai/api_server.py` 入手，跟着请求链路往下读
3. 遇到不熟悉的语法现学现查

## 预计时间

3-4 天（可与 01 并行）

## 完成标准

- [ ] 能看懂 vLLM 的 async API server 代码
- [ ] 能独立安装依赖、跑通 vLLM 的 example
- [ ] 能用 type hints 和 dataclass 写一个简单的数据模型
