# OpenAI Codex 完整使用教程（中文）

> 适用版本：Codex CLI / Codex App / IDE Extension / Codex Cloud（2026 年）
> 维护：本地教程套件 · 最后更新 2026-06-30

Codex 是 OpenAI 的 AI 编程 agent，可在终端、桌面应用、IDE 和云端任务中使用。它可以读取代码、修改文件、运行命令、做代码审查、管理工作树，并通过 Skills、Subagents、Hooks、MCP、Plugins、AGENTS.md 和 `.codex/config.toml` 扩展工作流。

---

## 教程目录

| 序号 | 文档 | 内容概要 |
|---|---|---|
| 00 | [README](./README.md) | 本文（总览与导航） |
| 01 | [安装与入门](./01-安装与入门.md) | 安装、登录、第一次对话、目录结构 |
| 02 | [核心概念与工作流](./02-核心概念与工作流.md) | CLI/App/Cloud、权限、上下文、工作树 |
| 03 | [斜杠命令大全](./03-斜杠命令大全.md) | 常用 `/command` 与命令行子命令 |
| 04 | [快捷键速查](./04-快捷键速查.md) | TUI 操作、Vim 模式、复制与中断 |
| 05 | [配置与设置](./05-配置与设置.md) | config.toml、AGENTS.md、权限、模型、环境变量 |
| 06 | [Subagents 子代理](./06-Subagents子代理.md) | 子代理定位、启用、调度与排错 |
| 07 | [Skills 技能](./07-Skills技能.md) | Skill 结构、触发方式、编写与分发 |
| 08 | [Hooks 钩子](./08-Hooks钩子.md) | 生命周期钩子、信任、规则和安全护栏 |
| 09 | [MCP 服务器](./09-MCP服务器.md) | 添加 MCP、鉴权、调试、推荐场景 |
| 10 | [必装插件推荐](./10-必装插件推荐.md) | 插件、市场、团队插件包与迁移 |
| 11 | [高效使用技巧](./11-高效使用技巧.md) | 提示词、上下文、测试、并行和审查 |
| 12 | [常见问题与排错](./12-常见问题与排错.md) | 登录、安装、权限、MCP、Windows、Git 问题 |

---

## 60 秒上手

```bash
# 1. 安装 CLI（常见 npm 方式）
npm install -g @openai/codex

# 2. 启动并登录
codex

# 3. 在项目目录中提问
cd ~/my-project
codex "阅读 README，总结项目结构和本地运行命令"
```

Windows 用户也可以安装 Codex App：

```powershell
winget install Codex -s msstore
```

启动后输入 `/help` 或 `/status` 查看当前会话状态，输入 `/permissions` 调整权限策略。

---

## 推荐学习路径

- **新手（半小时）**：01 → 02 → 04 → 03
- **想稳定改代码**：05 → 11 → 12
- **想扩展工作流**：07 → 08 → 09 → 10
- **想多人协作/自动化**：06 → 09 → 10 → 11

---

## 获取帮助

- Codex 入口：<https://chatgpt.com/codex>
- 官方文档：<https://developers.openai.com/codex>
- CLI 帮助：`codex --help`
- 诊断：`codex doctor`
