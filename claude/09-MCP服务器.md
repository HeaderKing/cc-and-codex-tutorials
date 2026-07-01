[返回总览](./README.md) · 上一篇：[08 Hooks](./08-Hooks钩子.md)

# 09 · MCP 服务器

MCP（Model Context Protocol）是 Anthropic 开源的协议，让 LLM 能以统一方式调用外部工具/数据源。任何 MCP 服务器添加到 Claude Code 后，它的工具就和内置工具一样可用。

> 一句话：MCP = LLM 的"USB-C 接口"。

---

## 1. 添加 MCP 服务器

### 方式 A：`claude mcp` 命令（推荐）

```bash
# 添加官方 GitHub MCP
claude mcp add github \
  --command "npx" --args "-y @modelcontextprotocol/server-github" \
  --env "GITHUB_PERSONAL_ACCESS_TOKEN=ghp_xxx"

# 列出已配置
claude mcp list

# 删除
claude mcp remove github
```

### 方式 B：直接编辑 `settings.json`

```jsonc
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxx" }
    },
    "postgres": {
      "command": "uvx",
      "args": ["mcp-server-postgres", "--connection-string", "postgresql://..."]
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@context7/mcp-server"]
    }
  }
}
```

### 方式 C：远程 HTTP/SSE MCP

```jsonc
{
  "mcpServers": {
    "my-saas": {
      "url": "https://mcp.mycompany.com/v1",
      "headers": { "Authorization": "Bearer xxx" }
    }
  }
}
```

重启 `claude` 后生效；`/mcp` 查看健康状态。

---

## 2. 强烈推荐的 MCP 服务器

| 服务器 | 包名 | 作用 |
|---|---|---|
| Context7 | `@context7/mcp-server` | 拉取最新版库文档（React/Next.js/Supabase 等），告别过期知识 |
| GitHub | `@modelcontextprotocol/server-github` | 操作 PR/Issue/仓库/搜索 |
| Filesystem | `@modelcontextprotocol/server-filesystem` | 跨目录文件操作（沙箱外） |
| Postgres | `mcp-server-postgres` | 直接 SQL 查询 + Schema 内省 |
| Sqlite | `@modelcontextprotocol/server-sqlite` | 本地 SQLite 查询 |
| Puppeteer / Playwright | `@modelcontextprotocol/server-puppeteer` | 浏览器自动化、截图、爬取 |
| Brave Search | `@modelcontextprotocol/server-brave-search` | Web 搜索（隐私友好） |
| Exa Search | `exa-mcp` | 语义化搜索（适合"找类似 X 的页面"） |
| Slack | `@modelcontextprotocol/server-slack` | 读写频道、发送通知 |
| Memory (KG) | `@modelcontextprotocol/server-memory` | 知识图谱式持久记忆 |
| Sequential-Thinking | `@modelcontextprotocol/server-sequential-thinking` | 显式分步推理 |
| Linear / Jira | `@tacticiankerala/mcp-linear` 等 | 任务管理集成 |
| Notion | `@notionhq/notion-mcp-server` | 读写 Notion 页面 |
| Figma | `figma-mcp` | 读 Figma 设计稿、生成代码 |
| AWS / GCP / Azure | 各家官方 mcp-server | 云资源管理 |
| Stripe | `@stripe/mcp` | 支付、订阅管理 |
| Sentry | `@sentry/mcp-server` | 错误监控查询 |

完整列表：<https://github.com/modelcontextprotocol/servers>

---

## 3. 调用 MCP 工具

添加后，工具名格式为 `mcp__<server>__<tool>`，例如：

```
> 用 GitHub MCP 查我仓库中所有 open 状态、带 bug 标签的 issue
> 用 Postgres MCP 查询 orders 表里今天的订单数
> 用 Context7 查 Next.js 15 的 Server Actions 文档
```

Claude 会自动选择正确的 MCP 工具。

---

## 4. MCP 资源（Resources）

除工具外，MCP 服务器还可暴露资源（只读数据流）：

```
ListMcpResourcesTool                 # 列出全部资源
ReadMcpResourceTool(server, uri)     # 读取具体资源
```

例如 GitHub MCP 暴露 `repo://owner/name/blob/main/README.md`。

---

## 5. 自己写一个 MCP 服务器

最小 Node.js 实现：

```ts
import { McpServer } from "@modelcontextprotocol/sdk/server";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio";
import { z } from "zod";

const server = new McpServer({ name: "my-tool", version: "0.1.0" });

server.tool("hello", { name: z.string() }, async ({ name }) => ({
  content: [{ type: "text", text: `Hello, ${name}!` }]
}));

await server.connect(new StdioServerTransport());
```

```bash
node my-mcp.js   # 通过 settings.json 注册即可被 Claude 使用
```

详见 <https://modelcontextprotocol.io>。

---

## 6. 调试 MCP

| 命令 | 作用 |
|---|---|
| `/mcp` | 健康检查 + 工具列表 |
| `claude mcp list` | CLI 列出 |
| `claude mcp logs <name>` | 查看服务器 stdout/stderr |
| `CLAUDE_DEBUG=1 claude` | 详细协议日志 |

**常见问题**：
- "工具不出现" → 重启 claude；检查 stdin/stdout 是否被脏数据污染（MCP 用 stdio 通信，禁止 server 往 stdout 写非协议日志）
- "权限被拒" → 在 `permissions.allow` 中加 `mcp__<server>__*`
- "超时" → 增加 `timeout.tool`，或异步实现

---

## 7. 与 Hooks/Skills 组合

- 用 SessionStart Hook 自动 `claude mcp add ...` 注册项目特有 MCP
- 用 Skill 把"什么时候该用 GitHub MCP 而不是 gh CLI"成文档化

---

**下一步**：[10 · 必装插件推荐](./10-必装插件推荐.md)
