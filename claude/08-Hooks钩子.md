[返回总览](./README.md) · 上一篇：[07 Skills](./07-Skills技能.md)

# 08 · Hooks 钩子

Hooks 是 Claude Code 在特定事件触发时执行的 Shell 命令。它把"应该总是发生"的逻辑从对话提示词里抽出来，写成代码——以后无论 Claude 是否记得，都会被强制执行。

> 想象：每次 Claude 准备 `git push --force` 都被一个脚本拦下；每次会话结束都自动写日志；每次工具调用前都跑安全审计。

---

## 1. 八种钩子事件

| 事件 | 触发时机 | 常用场景 |
|---|---|---|
| `SessionStart` | 启动会话时 | 加载额外上下文、显示注意事项 |
| `SessionEnd` | 退出会话时 | 写日志、清理临时文件 |
| `UserPromptSubmit` | 用户按回车后 | 改写/扩展 prompt、检测敏感词 |
| `PreToolUse` | 工具调用前 | 阻断危险命令、要求二次确认 |
| `PostToolUse` | 工具调用后 | 自动格式化、跑测试、生成 diff 摘要 |
| `Notification` | Claude 弹通知时 | 接入 Slack/钉钉/桌面通知 |
| `Stop` | Claude 主动停止响应时 | 检查是否有未完成的 TODO |
| `SubagentStop` | 子代理结束时 | 把子代理结论存档 |

---

## 2. 注册方式

放在 `~/.claude/settings.json` 或项目 `.claude/settings.json`：

```jsonc
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/block-dangerous.sh"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "pnpm exec prettier --write" }
        ]
      }
    ],
    "SessionEnd": [
      { "hooks": [{ "type": "command", "command": "echo 会话结束于 $(date)" }] }
    ]
  }
}
```

`matcher` 支持工具名、正则、`*`，或 Bash 命令模式（`Bash(rm:*)`）。

---

## 3. Hook 脚本接口

脚本通过 stdin 接收 JSON：

```json
{
  "event": "PreToolUse",
  "tool": "Bash",
  "toolInput": { "command": "rm -rf /" },
  "sessionId": "abc-123",
  "cwd": "/path/to/project"
}
```

脚本通过 退出码 与 stdout/stderr 控制流程：

| 退出码 | 含义 |
|---|---|
| `0` | 放行（继续执行工具） |
| `1` | 阻断（错误信息到 stderr 显示给 Claude，让它换方法） |
| `2` | 阻断且静默（不告诉 Claude，仅日志） |

stdout 输出会作为"系统提示"插入对话（让 Claude 看到）。

---

## 4. 示例：阻断 `git push --force` 到 main

`.claude/hooks/no-force-push.sh`：

```bash
#!/usr/bin/env bash
input="$(cat)"
cmd=$(echo "$input" | jq -r '.toolInput.command // ""')

if echo "$cmd" | grep -Eq 'git push.*--force.*\b(main|master)\b'; then
  echo "禁止 force push 到 main/master。请创建 PR 或与团队同步。" >&2
  exit 1
fi
exit 0
```

`settings.json`：

```json
{
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash", "hooks": [
        { "type": "command", "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/no-force-push.sh" }
      ]}
    ]
  }
}
```

---

## 5. 示例：保存后自动格式化 + 类型检查

```jsonc
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit(*.{ts,tsx})|Write(*.{ts,tsx})",
        "hooks": [
          { "type": "command", "command": "pnpm exec prettier --write" },
          { "type": "command", "command": "pnpm exec tsc --noEmit || true" }
        ]
      }
    ]
  }
}
```

---

## 6. 示例：用户提交 prompt 时自动注入当前 git 状态

`.claude/hooks/inject-git-status.sh`：

```bash
#!/usr/bin/env bash
status=$(git -C "$CLAUDE_PROJECT_DIR" status --short 2>/dev/null)
if [ -n "$status" ]; then
  echo "<system-reminder>当前未提交变更：\n$status\n</system-reminder>"
fi
```

```json
{ "hooks": { "UserPromptSubmit": [
  { "hooks": [{ "type": "command", "command": "$CLAUDE_PROJECT_DIR/.claude/hooks/inject-git-status.sh" }]}
]}}
```

---

## 7. 示例：Notification → Slack

```jsonc
{
  "hooks": {
    "Notification": [
      { "hooks": [
        { "type": "command",
          "command": "curl -s -X POST $SLACK_WEBHOOK -d \"{\\\"text\\\":\\\"$(jq -r .message)\\\"}\"" }
      ]}
    ]
  }
}
```

---

## 8. 调试钩子

- `/hooks` 列出当前已注册钩子
- 启动 `CLAUDE_DEBUG=1` → 日志里能看到每个 hook 的 stdin/stdout/exit code
- 临时禁用：`ECC_DISABLED_HOOKS=PreToolUse:Bash:no-force-push claude`
- 钩子脚本第一行务必加 `#!/usr/bin/env bash` 并 `chmod +x`

---

## 9. 安全最佳实践

| 风险 | 缓解 |
|---|---|
| Hook 脚本被恶意覆盖 | 脚本所在目录加 git 权限保护 + code review |
| stdin JSON 被 shell 注入 | 用 `jq -r` 而非 `$(echo $input...)` |
| 超时阻塞会话 | 钩子内部 `timeout 5s ...` 限制 |
| 钩子写入失败导致 Claude 阻塞 | 关键钩子建议 `exit 0` + 仅日志 |

---

## 10. 与 Skills/Subagents 的协作

- Hook 强制、Skill 鼓励、Subagent 隔离
- Hook 适合"必须"的约束（合规、安全）
- Skill 适合"提倡"的工作流（可被忽略但应被遵循）
- Subagent 适合"独立第二意见"或"并行子任务"

---

**下一步**：[09 · MCP 服务器](./09-MCP服务器.md)
