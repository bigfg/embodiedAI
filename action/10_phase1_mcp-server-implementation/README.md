# 10 - 实现一个 MCP 工具调用 Server

## 为什么做这个

MCP 是 Agent 连接外部世界的标准协议，正在成为行业事实标准。类比：就像支付系统要对接银行的接口规范一样，Agent 要对接工具也需要标准协议。动手实现一个，比只读文档理解深 10 倍。

## 目标

- 理解 MCP 协议的核心设计
- 实现一个可运行的 MCP Server（如查数据库 + 调 API）
- 实现对应的 Client 调用

## 实现内容

一个 MCP Server，暴露以下工具：
1. `query_database` — 查询交易数据（模拟你熟悉的场景）
2. `call_external_api` — 调用外部服务
3. `get_user_info` — 获取用户信息

## 经验映射

- MCP Server ≈ 你做过的"统一接口网关"
- Tool schema 定义 ≈ API 接口契约（类似 protobuf/swagger）
- Server ↔ Client 通信 ≈ RPC 调用

## 交付物

- 可运行的 MCP Server + Client 代码
- 一份 MCP 协议核心设计分析笔记

## 预计时间

第 5-6 周

## 完成标准

- [ ] MCP Server 能正常启动并注册工具
- [ ] Client 能发现工具并成功调用
- [ ] 能解释 MCP 协议的核心概念（tools/resources/prompts）
