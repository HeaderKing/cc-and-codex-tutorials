# Claude Code 完整使用教程（中文）

> 适用版本：Claude Code 2.x（2026 年）｜模型：Opus 4.7 / Sonnet 4.6 / Haiku 4.5
> 维护：本地教程套件 · 最后更新 2026-05-20

Claude Code 是 Anthropic 官方推出的 AI 编程命令行工具，可在终端、桌面应用、IDE 插件（VS Code/JetBrains）和 Web（claude.ai/code）中使用。它不仅是「聊天机器人 + Shell」，更是一个可编排的智能体平台：你可以通过 **Skills（技能）**、**Subagents（子代理）**、**Hooks（钩子）**、**MCP（模型上下文协议服务器）**、**Plugins（插件市场）** 五大机制深度定制工作流。

---

## 教程目录

| 序号 | 文档 | 内容概要 |
|---|---|---|
| 00 | [README](./README.md) | 本文（总览与导航） |
| 01 | [安装与入门](./01-安装与入门.md) | 安装、登录、第一次对话、目录结构 |
| 02 | [核心概念与工作流](./02-核心概念与工作流.md) | Plan/Edit/Auto-accept 模式、上下文管理、记忆系统 |
| 03 | [斜杠命令大全](./03-斜杠命令大全.md) | 所有内置 `/command` 详解 + 自定义命令 |
| 04 | [快捷键速查](./04-快捷键速查.md) | 键盘快捷键、Vim 模式、行编辑 |
| 05 | [配置与设置](./05-配置与设置.md) | settings.json、CLAUDE.md、环境变量、权限模型 |
| 06 | [Subagents 子代理](./06-Subagents子代理.md) | 内置代理、自定义代理、并行调度 |
| 07 | [Skills 技能](./07-Skills技能.md) | Skills 工作原理、编写自定义 Skill |
| 08 | [Hooks 钩子](./08-Hooks钩子.md) | 8 种钩子类型、安全护栏、自动化 |
| 09 | [MCP 服务器](./09-MCP服务器.md) | 添加 MCP、推荐服务器、调试 |
| 10 | [必装插件推荐](./10-必装插件推荐.md) | 官方与社区精选插件清单 |
| 11 | [高效使用技巧](./11-高效使用技巧.md) | 提示词工程、上下文优化、并行化 |
| 12 | [常见问题与排错](./12-常见问题与排错.md) | FAQ、故障诊断、性能调优 |

---

## 60 秒上手

```bash
# 1. 安装（任选其一）
npm install -g @anthropic-ai/claude-code             # npm
curl -fsSL https://claude.ai/install.sh | bash       # 一键脚本
brew install --cask claude-code                      # macOS

# 2. 启动并登录
claude

# 3. 在项目目录内对话
cd ~/my-project
claude "帮我读一下 README，总结这个项目"
```

启动后输入 `/help` 查看全部命令，输入 `/?` 查看快捷键。

---

## 推荐学习路径

- **新手（半小时）**：01 → 02 → 04 → 03
- **想定制工作流**：05 → 08 → 07 → 06
- **想扩展能力**：09 → 10
- **想用得更省/更快**：11 → 12

---

## 获取帮助

- 官方文档：<https://docs.claude.com/claude-code>
- 命令行帮助：`claude --help` / 会话内 `/help`
- 反馈 Bug：<https://github.com/anthropics/claude-code/issues>
- 系统状态：<https://status.anthropic.com>
