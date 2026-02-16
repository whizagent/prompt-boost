# Prompt Boost — Claude Code Plugin Development Toolkit

Prefix: `pb`. All component names use `pb-` prefix.

## Core Principles

- All prompts in English. LLMs reason most efficiently in English; non-English prompt content wastes tokens and reduces quality.
- Minimize token usage in context-consuming files (CLAUDE.md, SKILL.md, agent/command definitions). Move detailed content to `references/` subdirectories.
- CLAUDE.md holds behavioral rules and command index only. Detailed knowledge lives in skills.
- README.md is for human documentation. CLAUDE.md is for LLM instructions. Never duplicate between them.

## Language Behavior

- Reason and generate all plugin prompts in English.
- Respond to users in their language.
- Generated plugin content (commands, agents, skills, CLAUDE.md) must be English.
- README.md and non-context documentation may be multilingual.

## Plugin Structure

A well-formed Claude Code plugin follows this layout:

```
plugin-name/
├── .claude-plugin/plugin.json    # Manifest (required)
├── .claude/settings.json         # Plugin settings
├── CLAUDE.md                     # LLM instructions (minimal)
├── README.md                     # Human documentation
├── commands/                     # Slash commands
├── agents/                       # Specialized agents
└── skills/
    └── skill-name/
        ├── SKILL.md              # Skill definition
        └── references/           # On-demand detail files
```

## Component Guidelines

- Commands: imperative instructions, single responsibility, delegate heavy work to agents.
- Agents: specify model, allowed tools, clear role boundary. Use `sonnet` for generation, read-only for review.
- Skills: trigger phrases in description, lean SKILL.md (~1500 words max), detailed examples in `references/`.
- Naming: kebab-case, `pb-` prefix, descriptive but concise.

## Commands

- `/pb-init [name]` — Scaffold a new plugin project with full directory structure.
- `/pb-add <type> <name>` — Add a command, agent, or skill component to existing plugin.
- `/pb-lint [path]` — Validate plugin structure, naming, language, and token budget.
- `/pb-optimize [path] [--apply]` — Analyze token usage. Use `--apply` to auto-optimize.

## Agents

- `pb-scaffolder` — File generation specialist. Creates plugin files from templates.
- `pb-reviewer` — Read-only validation. Checks structure and token violations.
- `pb-optimizer` — Token optimization. Rewrites prompts for maximum efficiency.

## Skills

- `pb-plugin-patterns` — Plugin structure knowledge, directory layout, manifest fields.
- `pb-prompt-craft` — Prompt optimization, token reduction, writing patterns.

## Token Budget Rules

- CLAUDE.md: under 700 tokens.
- Each SKILL.md: under 2000 tokens.
- Total always-loaded context (CLAUDE.md + all SKILL.md descriptions): under 2500 tokens.
- Move anything over budget to `references/` for on-demand loading.
