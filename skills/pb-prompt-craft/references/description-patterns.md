# Description Patterns — Good and Bad Examples

## Skill Descriptions (Trigger Phrases)

Skill descriptions must contain natural-language trigger phrases so the system activates the skill when users ask relevant questions.

### Good: Rich Trigger Phrases

```yaml
description: >
  This skill should be used when the user asks to "create plugin",
  "scaffold", "plugin structure", "plugin.json", "CLAUDE.md",
  "plugin layout", "new plugin", or needs guidance on Claude Code
  plugin architecture.
```

Why: covers multiple ways users phrase the same need.

### Bad: Generic Description

```yaml
description: Provides information about plugin patterns.
```

Why: no trigger phrases, won't activate on natural user queries.

### Bad: Too Narrow

```yaml
description: >
  Use when the user says "show me plugin patterns".
```

Why: only matches one exact phrase.

## Command Descriptions

Command descriptions appear in help listings. Keep them action-oriented and under 80 characters.

### Good

```yaml
description: Scaffold a new Claude Code plugin with full directory structure
```

```yaml
description: Validate plugin structure, naming conventions, and token budget
```

### Bad

```yaml
description: This command helps you create a new plugin project
```

Why: "This command helps you" is filler.

```yaml
description: Lint
```

Why: too vague, doesn't explain what gets validated.

## Agent Descriptions

Agent descriptions define the agent's role. First sentence should state what the agent is.

### Good

```yaml
description: File generation specialist for scaffolding plugin components
```

```yaml
description: Read-only validation specialist for structure and prompt quality checks
```

### Bad

```yaml
description: An agent that can help with various tasks related to creating files
```

Why: vague, uses filler ("An agent that can help with various tasks").

## Plugin Description (plugin.json)

One line, under 120 characters. State what the plugin does, not what it is.

### Good

```
"description": "Scaffold, validate, and optimize Claude Code plugins with token-efficient prompts"
```

### Bad

```
"description": "A helpful toolkit for developers who want to build Claude Code plugins"
```

Why: "A helpful toolkit for developers who want to" is filler. State the action.

## Pattern Summary

| Component | Pattern | Max Length |
|-----------|---------|-----------|
| Skill description | Trigger phrases: "when user asks to X, Y, Z" | 200 chars |
| Command description | Action verb + object + qualifier | 80 chars |
| Agent description | Role noun + specialization | 80 chars |
| Plugin description | Verb list + domain | 120 chars |

## Anti-Patterns to Avoid

1. Starting with "This is..." or "This skill/command/agent..."
2. Using "helps", "assists", "provides" — state the action directly.
3. Listing implementation details in descriptions (save for body).
4. Duplicating the component name in the description.
5. Using jargon that users wouldn't naturally type.
