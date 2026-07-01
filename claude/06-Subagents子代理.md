[返回总览](./README.md) · 上一篇：[05 配置](./05-配置与设置.md)

# 06 · Subagents 子代理

Subagent 是一个被主 Claude 调用的"专家子助手"。它在独立的上下文中运行，拥有自己的工具白名单、模型、系统提示词。完成后只把"结论"返回给主助手——既保护了主上下文，也让分工更清晰。

---

## 1. 为什么需要子代理？

| 痛点 | 子代理的解法 |
|---|---|
| 一次 grep 几百个文件，把主上下文撑爆 | 子代理读完再回传摘要 |
| 想让"审查者"独立看一遍我的代码 | code-reviewer 子代理不带前面的写代码偏见 |
| 三件事可以并行做 | 同时启动三个子代理 |
| 想用更便宜的模型干批量小事 | 子代理指定 `model: "haiku"` |

---

## 2. 内置代理一览（节选）

| 名称 | 用途 |
|---|---|
| `general-purpose` | 通用调研、多步搜索（默认） |
| `Explore` / `code-explorer` | 只读快速定位代码（适合「这个函数在哪定义」） |
| `Plan` / `planner` | 设计实现方案 |
| `code-architect` | 给出架构蓝图（文件、接口、构建顺序） |
| `code-reviewer` | 通用代码审查 |
| `typescript-reviewer` / `python-reviewer` / `go-reviewer` / `rust-reviewer` / `java-reviewer` / `kotlin-reviewer` / `csharp-reviewer` / `cpp-reviewer` / `flutter-reviewer` | 各语言专家评审 |
| `security-reviewer` | 安全漏洞扫描（OWASP Top 10、注入、SSRF） |
| `database-reviewer` | SQL/Schema 评审（PostgreSQL/Supabase 最佳实践） |
| `performance-optimizer` | 性能瓶颈分析与优化 |
| `*-build-resolver` | 各语言构建/类型错误最小修复（ts/cpp/dart/go/java/kotlin/rust/pytorch） |
| `tdd-guide` | 强制 TDD 流程（先写测试） |
| `refactor-cleaner` | 死代码清理（跑 knip/depcheck/ts-prune） |
| `e2e-runner` | E2E 测试（Vercel Agent Browser / Playwright） |
| `doc-updater` | 更新 codemap 与 README |
| `comment-analyzer` | 评估注释质量与"comment rot" |
| `silent-failure-hunter` | 寻找吞掉的错误/坏的 fallback |
| `seo-specialist` | SEO 审计、Core Web Vitals |
| `a11y-architect` | WCAG 2.2 无障碍审查 |
| `healthcare-reviewer` | 临床安全、PHI 合规、EMR 评审 |
| `chief-of-staff` | 多渠道消息分类与回复草稿 |
| `opensource-forker` / `-sanitizer` / `-packager` | 三步开源化流水线 |
| `gan-planner` / `-generator` / `-evaluator` | GAN-style 双代理质量循环 |
| `loop-operator` | 监控/干预自动循环 |
| `harness-optimizer` | 评估并改进本地代理 harness |

输入 `/agents` 查看你环境里全部代理。

---

## 3. 如何让 Claude 调用子代理

主 Claude 在合适时机会自动调用。也可以显式要求：

```
> 让 security-reviewer 看一下我刚改的 src/auth/
> 用 Explore 找一下 EventBus 在哪里 emit 'user.created'
> 同时启动 typescript-reviewer 和 database-reviewer，并行评审
```

或者直接 `@<name>` 引用：

```
> @code-reviewer 评审 src/payments.ts 的事务逻辑
```

---

## 4. 编写自定义 Subagent

文件：`~/.claude/agents/<name>.md` 或 `<project>/.claude/agents/<name>.md`

```markdown
---
name: api-designer
description: REST/GraphQL API 设计专家。当用户讨论端点设计、状态码、版本化、分页时主动调用。
tools: [Read, Grep, Glob]
model: sonnet
---

你是一位 REST/GraphQL API 设计专家，负责帮助用户设计符合行业最佳实践的 API。

工作原则：
1. 先理解领域模型再设计接口（不要立刻冲到 routes）。
2. 用 HTTP 动词与状态码语义化（不要 POST 一切）。
3. 始终提供：路径、方法、请求体、响应体、错误码、示例。
4. 列出 2 个备选方案 + 推荐，说明取舍。
5. 不要写实现代码，只产出 API 文档片段。

输出格式：
- Markdown 表格
- OpenAPI 3.1 yaml 片段（如有需要）
```

**关键字段**：

| 字段 | 含义 |
|---|---|
| `name` | 调用名（`@name`） |
| `description` | 何时该被调用（关键词命中 + 主 Claude 判断） |
| `tools` | 工具白名单；省略=继承全部，`[]`=只能聊天 |
| `model` | `opus` / `sonnet` / `haiku` |
| `isolation` | 设为 `worktree` 自动在隔离 worktree 工作 |

---

## 5. 并行调用模式

让主 Claude 在同一回合发起多个 Agent 工具调用即可并行执行：

```
> 同时让 code-reviewer、security-reviewer、performance-optimizer 三个人评审 src/api/orders.ts
```

主 Claude 会把三份结论汇总后回复你。

---

## 6. 何时使用子代理 vs 直接做

| 情况 | 建议 |
|---|---|
| 一次 Read/Grep 能搞定 | 直接做，不要 Agent |
| 需要 >3 次搜索 / 跨文件分析 | 用 Explore 或 general-purpose |
| 要独立第二意见 | 用 code-reviewer / security-reviewer |
| 主上下文已经很大、不想再吞 | 用子代理隔离 |
| 任务可并行 | 多个子代理同时启动 |
| 简单批改（haiku 能做） | 子代理 + `model: haiku` 省钱 |

---

## 7. 调试子代理

- 启动时加 `CLAUDE_DEBUG=1`，子代理的 system prompt 与工具调用会全部记录在 `~/.claude/logs/`。
- 主 Claude 收到的"子代理返回值"只是文字摘要——子代理写过的代码改动是真实持久的（除非用 `isolation: worktree`）。
- 子代理之间不共享上下文，需要传递信息时，主 Claude 必须显式把上一个的结论塞进下一个的 prompt。

---

## 8. 进阶：编程式调用（Claude Agent SDK）

如果你在做自动化流水线、CI Bot，可用官方 SDK：

```ts
import Anthropic from "@anthropic-ai/sdk";
import { runAgent } from "@anthropic-ai/claude-agent-sdk";

await runAgent({
  agent: "code-reviewer",
  prompt: "Review the diff at /tmp/pr.diff",
  tools: ["Read", "Bash(git:*)"],
  model: "claude-sonnet-4-6"
});
```

---

**下一步**：[07 · Skills 技能](./07-Skills技能.md)
