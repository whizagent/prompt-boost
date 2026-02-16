# Prompt Boost — Claude Code Plugin Development Toolkit

[English](#english) | [中文](#中文)

---

## English

### What is Prompt Boost?

A Claude Code plugin that helps you create, validate, and optimize Claude Code plugins. It automates scaffolding, enforces best practices, and keeps your plugin's token footprint minimal.

### Why?

Plugin prompts consume context tokens every time they load. Most developers don't optimize for this, leading to bloated context windows and degraded LLM performance. Prompt Boost solves this with:

- Automated scaffolding with token-efficient templates
- Structure and naming validation
- Token budget analysis and optimization suggestions
- English-only prompt enforcement (LLMs reason most efficiently in English)

### Installation

Add to your project's `.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "prompt-boost@local": true
  }
}
```

### Commands

| Command | Description |
|---------|-------------|
| `/pb-init [name]` | Scaffold a new plugin project |
| `/pb-add <type> <name>` | Add a command, agent, or skill |
| `/pb-lint [path]` | Validate structure and prompts |
| `/pb-optimize [path]` | Analyze and reduce token usage |

### Quick Start

```bash
# Create a new plugin
/pb-init my-plugin

# Add components
/pb-add command hello
/pb-add agent worker
/pb-add skill knowledge-base

# Validate
/pb-lint

# Optimize
/pb-optimize
```

### Plugin Structure

```
your-plugin/
├── .claude-plugin/plugin.json    # Manifest (required)
├── .claude/settings.json         # Permissions
├── CLAUDE.md                     # LLM instructions (keep minimal)
├── README.md                     # Human documentation
├── commands/                     # Slash commands
├── agents/                       # Specialized agents
└── skills/
    └── skill-name/
        ├── SKILL.md              # Skill definition
        └── references/           # On-demand detail files
```

### Token Budget

| Component | Limit |
|-----------|-------|
| CLAUDE.md | 700 tokens |
| SKILL.md | 2000 tokens |
| Command .md | 1200 tokens |
| Agent .md | 900 tokens |
| Always-loaded total | 2500 tokens |

### Design Principles

1. All plugin prompts in English — LLMs process English most efficiently.
2. Progressive disclosure — essential knowledge in SKILL.md, details in `references/`.
3. Minimal CLAUDE.md — behavioral rules and command index only.
4. Clear component boundaries — commands orchestrate, agents execute, skills inform.

### Roadmap

- v1.0: `/pb-init`, `/pb-add`, `/pb-lint`, `/pb-optimize`
- v1.1: `/pb-doctor` — diagnose plugin loading failures
- v1.2: `/pb-publish` — prepare for marketplace
- v2.0: `/pb-test` — generate test scenarios per component

### License

MIT

---

## 中文

### 什么是 Prompt Boost？

一个帮助你创建、验证和优化 Claude Code 插件的 Claude Code 插件。它自动化脚手架搭建，强制执行最佳实践，并将插件的 token 占用降到最低。

### 为什么需要它？

插件提示词每次加载都会消耗上下文 token。大多数开发者不会为此优化，导致上下文窗口膨胀和 LLM 性能下降。Prompt Boost 通过以下方式解决：

- 使用 token 高效模板自动搭建脚手架
- 结构和命名规范验证
- Token 预算分析和优化建议
- 强制使用英文编写提示词（LLM 处理英文效率最高）

### 安装

在项目的 `.claude/settings.json` 中添加：

```json
{
  "enabledPlugins": {
    "prompt-boost@local": true
  }
}
```

### 命令

| 命令 | 说明 |
|------|------|
| `/pb-init [名称]` | 搭建新插件项目 |
| `/pb-add <类型> <名称>` | 添加命令、代理或技能组件 |
| `/pb-lint [路径]` | 验证结构和提示词 |
| `/pb-optimize [路径]` | 分析并减少 token 使用 |

### 快速开始

```bash
# 创建新插件
/pb-init my-plugin

# 添加组件
/pb-add command hello
/pb-add agent worker
/pb-add skill knowledge-base

# 验证
/pb-lint

# 优化
/pb-optimize
```

### 设计原则

1. 所有插件提示词使用英文 — LLM 处理英文效率最高。
2. 渐进式披露 — 核心知识在 SKILL.md，详细内容在 `references/`。
3. 精简 CLAUDE.md — 仅包含行为规则和命令索引。
4. 清晰的组件边界 — 命令编排，代理执行，技能提供知识。

### 许可证

MIT
