[返回总览](./README.md)

# 09 · MCP 服务器

## 1. MCP 是什么

MCP（Model Context Protocol）让 Codex 调用外部工具和数据源，例如：

- GitHub、Linear、Slack、Notion。
- 数据库、日志、监控系统。
- 内部文档检索。
- 浏览器、设计稿、文件系统工具。

原则：需要实时数据或私有系统时用 MCP；公开网页优先用 Codex 的 web search；长期流程用 Skill。

---

## 2. 管理命令

```bash
codex mcp
codex mcp list
codex mcp add <name> --url <url>
codex mcp remove <name>
```

会话内查看：

```text
/mcp
```

如果 MCP 需要网页登录或 OAuth，根据提示完成授权。

---

## 3. 配置示例

`config.toml` 中可配置 MCP server。示例结构：

```toml
[mcp_servers.docs]
url = "https://example.com/mcp"
```

不同传输方式和鉴权字段以具体 MCP server 文档为准。

---

## 4. 选择 MCP 的判断标准

适合 MCP：

- 数据经常变化。
- 需要调用私有 API。
- 需要安全鉴权。
- 需要把工具结果结构化返回给 Codex。

不适合 MCP：

- 一次性静态说明。
- 小型纯文本规范。
- 不稳定的网页爬取脚本。
- 高风险生产写操作且没有审批。

---

## 5. 推荐服务器类别

| 类别 | 用途 |
|---|---|
| GitHub | 查 issue、PR、review、CI |
| Linear/Jira | 查任务、更新状态 |
| 文档检索 | 查内部技术文档 |
| 数据库只读 | 排查线上问题，默认只读 |
| 监控日志 | 查错误、指标、trace |
| 浏览器自动化 | UI 回归、截图、端到端检查 |

生产写操作建议单独做权限控制，不要默认暴露给所有会话。

---

## 6. 在 prompt 中使用

```text
请通过 GitHub MCP 查看这个 PR 的 CI 失败原因。
只读分析，不要推送 commit。
```

```text
用文档 MCP 搜索“billing webhook retry”，总结当前实现要求。
```

---

## 7. 排错

| 问题 | 处理 |
|---|---|
| `/mcp` 看不到工具 | 检查配置层级、重启 Codex |
| server unhealthy | 单独运行 server，查看日志 |
| 鉴权失败 | 重新 OAuth，检查 token 权限 |
| 工具返回太慢 | 缩小查询范围，加超时 |
| 输出太大 | 让 server 分页或摘要 |

---

## 8. 安全建议

- 默认只读。
- 写操作需要明确审批。
- 不把生产密钥写进仓库配置。
- 对外部网页内容保持 prompt-injection 警惕。
- 给 MCP server 起清楚的名字，避免误用。
