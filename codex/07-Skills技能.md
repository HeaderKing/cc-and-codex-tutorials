[返回总览](./README.md)

# 07 · Skills 技能

## 1. Skill 的本质

Skill 是给 Codex 的可复用工作流包。一个 Skill 通常包含：

- `SKILL.md`：触发条件和执行步骤。
- `scripts/`：可选脚本。
- `references/`：可选参考资料。
- `assets/`：可选资源。

Codex 会先看到技能名称、描述和路径，只有决定使用时才读取完整 `SKILL.md`。

---

## 2. 目录结构

```text
.agents/
  skills/
    api-review/
      SKILL.md
      references/
        checklist.md
      scripts/
        collect-openapi.js
```

最小 `SKILL.md`：

```md
---
name: api-review
description: Review REST API changes for compatibility, status codes, schemas, and tests.
---

Use this skill when the user asks for API compatibility review.

Steps:
1. Read the changed route handlers and schema files.
2. Check request/response compatibility.
3. Verify tests cover success and failure paths.
4. Output findings ordered by severity.
```

---

## 3. 存放位置

| 范围 | 位置 | 用途 |
|---|---|---|
| 仓库 | `.agents/skills` | 团队共享项目技能 |
| 用户 | `~/.agents/skills` | 个人跨项目技能 |
| 管理员 | `/etc/codex/skills` | 机器或容器默认技能 |
| 系统 | Codex 内置 | 官方内置技能 |

---

## 4. 触发方式

显式触发：

```text
$api-review 检查这个 PR 的接口兼容性
```

或：

```text
/skills
```

隐式触发依赖 `description`。描述要短、明确、带触发词，也要说明不适用范围。

---

## 5. 编写要点

好的 Skill：

- 只解决一个明确任务。
- 输入、步骤、输出格式清楚。
- 明确禁止事项。
- 参考资料按需读取。
- 脚本只做确定性工作。

差的 Skill：

- “提升所有开发效率”这种范围太大。
- 把整本文档塞进 `SKILL.md`。
- 无条件读取大量文件。
- 自动执行危险命令。

---

## 6. 启用与禁用

在 `~/.codex/config.toml`：

```toml
[[skills.config]]
path = "/path/to/skill/SKILL.md"
enabled = false
```

修改后重启 Codex。

---

## 7. Skill 与 Plugin

| 概念 | 用途 |
|---|---|
| Skill | 定义可复用工作流 |
| Plugin | 分发和安装 Skill、MCP、hooks、assets、apps 等 |

如果只是本项目使用，放 `.agents/skills`。如果要给别人安装，打包成 Plugin。

---

## 8. 调试 Skill

检查清单：

- `name` 是否唯一。
- `description` 是否能匹配用户话术。
- 是否放在 Codex 会扫描的位置。
- 是否重启或刷新过 Codex。
- 是否有同名 Skill 冲突。
- 输出格式是否足够严格。
