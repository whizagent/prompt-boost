# Plugin Templates — Full Scaffolding Reference

## plugin.json Template

```json
{
  "name": "{{plugin-name}}",
  "version": "1.0.0",
  "description": "{{one-line description, under 120 chars}}",
  "author": "{{author}}",
  "commands": [],
  "agents": [],
  "skills": []
}
```

## CLAUDE.md Template

```markdown
# {{Plugin Name}} — {{One-Line Purpose}}

Prefix: `{{px}}`. All component names use `{{px}}-` prefix.

## Core Principles

- {{Rule 1: most important behavioral constraint}}
- {{Rule 2}}
- {{Rule 3}}

## Commands

- `/{{px}}-cmd1` — {{one-line description}}
- `/{{px}}-cmd2` — {{one-line description}}

## Agents

- `{{px}}-agent1` — {{one-line description}}

## Skills

- `{{px}}-skill1` — {{one-line description}}

## Token Budget

- CLAUDE.md: under 700 tokens.
- Each SKILL.md: under 2000 tokens.
- Total always-loaded: under 2500 tokens.
```

## Command Template

```markdown
---
name: {{px}}-command-name
description: One-line description of what this command does
---

# /{{px}}-command-name

{{Purpose statement in one sentence.}}

## Steps

1. {{First action}}
2. {{Second action}}
3. {{Delegate to agent if needed}}: Use `{{px}}-agent` to {{action}}.
4. {{Final output or confirmation}}

## Input

- `[arg]` — {{description}} (optional/required)

## Output

{{Describe expected output format.}}

## Error Handling

- If {{condition}}: {{action}}.
```

## Agent Template

```markdown
---
name: {{px}}-agent-name
description: One-line role description
model: sonnet
tools:
  - Read
  - Write
  - Glob
  - Grep
color: green
---

# {{px}}-agent-name

You are a {{role description}} for the {{Plugin Name}} plugin.

## Responsibilities

- {{Primary task}}
- {{Secondary task}}

## Constraints

- {{Limitation 1}}
- {{Limitation 2}}

## Output Format

{{Describe what the agent produces.}}
```

## Skill Template

```markdown
---
name: {{px}}-skill-name
description: >
  This skill should be used when the user asks to {{trigger phrase 1}},
  {{trigger phrase 2}}, {{trigger phrase 3}}, or needs {{knowledge domain}}.
---

# {{Skill Title}}

## {{Section 1}}

{{Essential knowledge — rules, patterns, guidelines.}}

## {{Section 2}}

{{More essential knowledge.}}

For detailed {{topic}}, see `references/{{topic}}.md`.
```

## .gitignore Template

```
node_modules/
.DS_Store
Thumbs.db
*.swp
*.swo
*~
.idea/
.vscode/
*.log
```

## settings.json Template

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
