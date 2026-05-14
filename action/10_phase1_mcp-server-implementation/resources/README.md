# 10 - 学习资源索引

## 需要克隆的仓库

```bash
# MCP 官方 SDK
git clone --depth 1 https://github.com/modelcontextprotocol/python-sdk.git

# MCP 官方示例
git clone --depth 1 https://github.com/modelcontextprotocol/servers.git
```

## 安装依赖

```bash
pip install mcp
```

## 在线资源

| 资源 | 用途 | 优先级 |
|------|------|--------|
| [MCP 官方文档](https://modelcontextprotocol.io/) | 协议规范 | P0 |
| [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) | 实现参考 | P0 |
| [MCP Servers 示例](https://github.com/modelcontextprotocol/servers) | 参考实现 | P1 |

## 实现目标

一个包含 3 个工具的 MCP Server：
1. `query_database` — 查询交易数据
2. `call_external_api` — 调用外部服务
3. `get_user_info` — 获取用户信息

## 推荐顺序

1. 阅读 MCP 官方文档的 Core Concepts
2. 看 python-sdk 的 examples
3. 动手实现 Server
4. 实现 Client 并联调
