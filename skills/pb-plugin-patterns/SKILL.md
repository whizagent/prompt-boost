---
name: pb-plugin-patterns
description: >
  This skill should be used when the user asks to "create plugin", "scaffold",
  "plugin structure", "plugin.json", "CLAUDE.md", "plugin layout", "plugin manifest",
  "new plugin", "plugin template", or needs guidance on Claude Code plugin architecture
  and component organization.
---

# Plugin Patterns — Claude Code Plugin Structure Knowledge

## Plugin Manifest (`plugin.json`)

Every plugin requires `.claude-plugin/plugin.json`:

```json
{
  "name": "plugin-name",
  "version": "1.0.0",
  "description": "One-line description under 120 chars",
  "author": "author-name",
  "commands": ["commands/cmd-name.md"],
  "agents": ["agents/agent-name.md"],
  "skills": ["skills/skill-name/SKILL.md"]
}
```

Fields: `name` (kebab-case, required), `version` (semver, required), `description` (required), `author` (required), `commands`/`agents`/`skills` (arrays of relative paths).

## Directory Layout

```
plugin-name/
├── .claude-plugin/plugin.json       # Manifest
├── .claude/settings.json            # Permissions & config
├── CLAUDE.md                        # LLM behavioral rules (~500 words max)
├── README.md                        # Human docs (multilingual OK)
├── .gitignore
├── commands/
│   └── prefix-command.md            # Slash command definitions
├── agents/
│   └── prefix-agent.md              # Agent definitions
└── skills/
    └── prefix-skill-name/
        ├── SKILL.md                 # Skill definition + triggers
        └── references/              # On-demand detail files
            └── detailed-topic.md
```

## Component Selection Guide

Choose the right component type:

- **Command**: User-initiated action via `/slash-command`. Use for workflows, scaffolding, analysis tasks. Commands orchestrate; they delegate heavy work to agents.
- **Agent**: Autonomous worker with specific tools and model. Use for file generation (write access) or review (read-only). Agents do the work; commands invoke them.
- **Skill**: Knowledge base that activates on trigger phrases. Use for domain expertise, patterns, reference material. Skills inform; they provide context to commands and agents.

## CLAUDE.md Best Practices

Keep CLAUDE.md under 700 tokens. Include only:
1. Plugin identity (name, prefix, one-line purpose)
2. Core behavioral rules (3-5 bullet points)
3. Component index (one-line per command/agent/skill)
4. Token budget rules

Exclude from CLAUDE.md: tutorials, examples, detailed templates, changelog, roadmap. Put these in README.md or skill references.

## Settings Configuration

`.claude/settings.json` controls permissions:

```json
{
  "permissions": {
    "allow": [
      "Read(**)",
      "Glob(**)",
      "Grep(**)"
    ]
  }
}
```

Grant minimal permissions. Read-only agents should not have Write or Bash access.

## Frontmatter Format

Commands and agents use YAML frontmatter:

```yaml
---
name: prefix-component
description: One-line description
model: sonnet          # agents only
tools: [Read, Write]   # agents only
color: green           # agents only (optional)
---
```

Skills use frontmatter with trigger-rich description for automatic activation.

For full scaffolding templates, see `references/plugin-templates.md`.
For naming rules and examples, see `references/naming-conventions.md`.
