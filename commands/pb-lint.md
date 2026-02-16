---
name: pb-lint
description: Validate plugin structure, naming conventions, and token budget
user_invocable: true
---

# /pb-lint [path]

Validate a Claude Code plugin for structural correctness, naming conventions, language compliance, and token budget.

## Arguments

- `path` — Plugin root directory (optional, defaults to current directory). Must contain `.claude-plugin/plugin.json`.

## Steps

1. Detect plugin root. If `path` provided, use it. Otherwise search upward for `.claude-plugin/plugin.json`.

2. Delegate to `pb-reviewer` agent to perform all checks:

### Structure Checks
- `.claude-plugin/plugin.json` exists and is valid JSON.
- Required manifest fields: name, version, description, author.
- All paths in commands/agents/skills arrays resolve to existing files.
- Skill directories contain `SKILL.md`.
- No orphan files (files in component dirs not registered in manifest).

### Naming Checks
- Plugin name is kebab-case.
- All component names start with plugin prefix.
- Frontmatter `name` field matches filename/directory.
- All files use kebab-case naming.

### Language Checks
- Scan `CLAUDE.md`, all command/agent/skill `.md` files for non-English content.
- Flag non-ASCII text blocks (excluding code blocks and file paths).
- `README.md` is exempt.

### Quality Checks
- Skill descriptions contain trigger phrases.
- Command descriptions are action-oriented.
- No duplicate instructions across components.

### Token Budget
- Estimate token count for each context-consuming file.
- Check against limits: CLAUDE.md (700), SKILL.md (2000), total always-loaded (2500).

## Output

Summary table:
```
Errors:   X
Warnings: Y
Suggestions: Z
```

Then list each finding with severity, file path, line number, and description.

## Error Handling

- No plugin root found: error with suggestion to run `/pb-init`.
- Invalid JSON in plugin.json: report parse error location.
