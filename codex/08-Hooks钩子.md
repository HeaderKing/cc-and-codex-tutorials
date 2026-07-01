[返回总览](./README.md)

# 08 · Hooks 钩子

## 1. Hook 是什么

Hook 是 Codex 生命周期中的自动化检查或动作。它可用于：

- 命令执行前阻断危险操作。
- 文件修改后运行格式化。
- 会话开始时注入状态。
- 输出前做合规检查。
- 任务完成后发送通知。

Hooks 默认应该小、快、可解释。不要把复杂业务逻辑全塞进 hook。

---

## 2. 常见用途

| 用途 | 示例 |
|---|---|
| 安全护栏 | 阻断 `git push --force`、删除生产数据 |
| 质量门禁 | 修改 TS 文件后跑 `pnpm typecheck` |
| 上下文注入 | 自动附加当前分支、测试命令 |
| 团队规范 | 禁止提交 `.env`、密钥、构建产物 |
| 通知 | 长任务完成后发 Slack 或系统通知 |

---

## 3. 配置位置

项目级 hook 通常放在：

```text
.codex/hooks.json
.codex/config.toml
```

用户级 hook 放在 `~/.codex` 相关配置中。

项目 hook 只有在项目被信任后才应加载。第一次看到新 hook，不要盲目信任，先读脚本。

---

## 4. 安全示例

示例脚本：阻断强推 main。

```bash
#!/usr/bin/env bash
set -euo pipefail

cmd="${CODEX_COMMAND:-}"

if printf '%s' "$cmd" | grep -Eq 'git push .*--force' && printf '%s' "$cmd" | grep -Eq '(main|master)'; then
  echo "Blocked: force push to main/master is not allowed."
  exit 1
fi
```

具体环境变量和事件字段以当前 Codex 版本的 hook 文档为准。

---

## 5. 格式化示例

```bash
#!/usr/bin/env bash
set -euo pipefail

if git diff --name-only | grep -E '\.(ts|tsx|js|jsx)$' >/dev/null; then
  pnpm prettier --write .
fi
```

注意：格式化 hook 可能改动大量文件。建议先限制到本次修改文件。

---

## 6. 信任与审查

每次新增或变更 hook：

1. 读脚本源码。
2. 确认不会上传密钥或源代码。
3. 确认不会删除外部目录。
4. 确认不会绕过测试。
5. 确认失败信息清楚。

---

## 7. 与 Rules 的关系

Rules 更像声明式约束；Hooks 更像可执行动作。

- “不要修改 generated 文件”适合规则。
- “如果修改 generated 源文件，自动运行 codegen”适合 hook。
- “阻断危险命令”适合 hook 或权限策略。

---

## 8. 排错

| 问题 | 处理 |
|---|---|
| 正常命令被拦 | 用 `/hooks` 查看触发的 hook |
| Hook 找不到命令 | 检查 PATH 和 shell 环境 |
| Hook 太慢 | 减少扫描范围，改成按文件触发 |
| Hook 结果不稳定 | 移除网络依赖和非确定性输入 |
| Hook 无法信任 | 禁用它，改成手动命令 |
