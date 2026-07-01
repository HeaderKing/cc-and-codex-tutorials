[返回总览](./README.md) · 上一篇：[06 子代理](./06-Subagents子代理.md)

# 07 · Skills 技能

Skill 是一段可复用的"工作流指令包"。当用户输入 `/skill-name` 或输入内容匹配 Skill 描述时，Claude 自动加载这段指令到当前对话——你不需要每次都从头复制提示词。

> 与 Subagent 的区别：Skill 在主对话里运行，会读到主上下文；Subagent 是独立子会话。

---

## 1. Skill 的本质

Skill = 一个目录，含 `SKILL.md`（指令）+ 可选的脚本、模板、参考资料。Claude 在以下时机自动激活：

1. 用户显式调用 `/skill-name args`
2. 用户输入命中 `description` 中描述的场景（语义匹配）
3. 另一个 Skill 在指令里 `Skill(...)` 调用

---

## 2. Skill 目录结构

```
~/.claude/skills/tdd-cycle/
├── SKILL.md            ← 必须，含 frontmatter + 指令
├── templates/
│   ├── test.template.ts
│   └── feature.template.ts
├── scripts/
│   └── run.sh
└── examples/
    └── example.md
```

`SKILL.md` 示例：

````markdown
---
name: tdd-cycle
description: 强制走 TDD 循环：先写失败测试 → 写最小实现 → 重构。当用户说"加个功能"、"修个 bug"或主动要求 TDD 时激活。
arguments: <feature 描述>
allowed-tools: Read, Edit, Write, Bash(npm test:*), Bash(pnpm test:*)
model: sonnet
---

# 工作流

1. 理解需求：用一句话复述用户的功能/bug 描述。
2. 写一个失败测试：
   - 把测试放在与目标文件同名的 `*.test.ts`
   - 模板见 ./templates/test.template.ts
3. 运行测试，确认它失败：`pnpm test <path>`
4. 写最小实现，让测试变绿。
5. 重构：在测试保持绿的前提下，改善命名/结构。
6. 报告：列出新增的测试用例、改动文件、测试覆盖率变化。

# 禁止
- 不要先写实现再补测试
- 不要 mock 数据库（这个项目要求 hit 真实 PG）
- 不要 skip 失败的测试
````

---

## 3. 常见内置 Skills（来自官方与 everything-claude-code 插件）

| Skill | 作用 |
|---|---|
| `/init` | 生成 CLAUDE.md |
| `/loop` | 让 Claude 自主循环执行任务直到达到目标 |
| `/hookify` | 把对话中发现的"问题行为"自动转成 Hook |
| `/remember` | 强制把当前事实保存进 memory |
| `/forget` | 删除 memory 条目 |
| `/update-codemaps` | 重新生成 `docs/CODEMAPS/*` |
| `/update-docs` | 同步 README、guides |
| `/clean-up` | 跑 knip/depcheck 清理死代码 |
| `/opensource-pipeline` | 三步开源化（fork → sanitize → package） |

输入 `/skills` 查看完整列表。

---

## 4. 自定义 Skill 编写要点

写好 description 是关键——它直接决定 Claude 是否能"想到"调用你的 Skill。

烂示例：`description: 一个工具`
好示例：`description: 当用户报告 React 组件性能差、首屏慢、重渲染过多，或想做 Profiler/虚拟列表/memo 优化时激活`

**指令结构推荐**：

```markdown
# 触发条件
列举哪些情境必须用，哪些不该用。

# 输入
列举该 Skill 期望的输入信息。

# 步骤
1. 第一步...
2. 第二步...

# 输出格式
明确说明用 Markdown 表格 / OpenAPI / 代码块。

# 禁止
列举不可做的事。

# 参考
- 模板：./templates/x.md
- 示例：./examples/y.md
```

---

## 5. Skill 调用其他 Skill / Subagent

```markdown
# 在 SKILL.md 中
完成步骤 3 后，请调用 Skill(/run-tests)。
对于跨文件分析，请用 Agent(subagent_type=Explore) 而非自己 grep。
```

---

## 6. 团队复用：Skills 模板库

把 `<project>/.claude/skills/` 提交 git，团队成员克隆即用。
常见团队模板：

| Skill | 团队场景 |
|---|---|
| `/deploy-staging` | 一键部署到 staging（含烟测 + Slack 通知） |
| `/migrate` | 生成 + 应用数据库迁移 |
| `/release-notes` | 根据 commits 生成发布说明 |
| `/incident` | 事故响应流程（拉日志 + 通知 oncall） |
| `/onboard` | 新成员入职：跑 setup.sh + 解释架构 |

---

## 7. Skill vs Slash Command vs Subagent

| 维度 | Slash Command | Skill | Subagent |
|---|---|---|---|
| 触发 | 仅显式 `/name` | `/name` 或语义匹配 | 主 Claude 决定 |
| 上下文 | 主对话 | 主对话 | 独立子对话 |
| 工具白名单 | 是 | 是 | 是 |
| 调用其他 Skill | 否 | 是 | 是 |
| 适用 | 简单复用提示词 | 工作流（多步骤、含模板） | 隔离/并行/独立审查 |

---

## 8. 调试 Skill

- `/skills` 列出加载的 Skills（含描述、路径）
- 启动时 `CLAUDE_DEBUG=1` → 日志会显示 Skill 是否被触发、用了哪个分支
- Skill 没被识别？多半是 description 太模糊。在用户消息里直接 `/skill-name` 强制调用一次，观察是否能跑通。

---

**下一步**：[08 · Hooks 钩子](./08-Hooks钩子.md)
