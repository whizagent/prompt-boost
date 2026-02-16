---
name: pb-add
description: Add a command, agent, or skill component to an existing plugin
user_invocable: true
---

# /pb-add <type> <name>

Add a new component to an existing Claude Code plugin.

## Arguments

- `type` — Component type: `command`, `agent`, or `skill` (required).
- `name` — Component name without prefix (required). Prefix is auto-applied.

## Steps

1. Detect plugin root by searching upward for `.claude-plugin/plugin.json`. If not found, error: "No plugin detected. Run `/pb-init` first."

2. Read `plugin.json` to get plugin prefix and existing components.

3. Build full component name: `{prefix}-{name}` in kebab-case.

4. Check for conflicts: if component file already exists, warn and ask to proceed.

5. Delegate to `pb-scaffolder` agent to generate the component file:
   - `command` → `commands/{prefix}-{name}.md` with command frontmatter and template.
   - `agent` → `agents/{prefix}-{name}.md` with agent frontmatter. Ask user for model (default: sonnet) and tools.
   - `skill` → `skills/{prefix}-{name}/SKILL.md` with skill frontmatter + `references/` directory.

6. Update `plugin.json` to register the new component path.

## Output

Display:
- Created file path(s)
- Updated `plugin.json` entry
- Reminder: "Edit the generated file to add your specific logic."

## Error Handling

- No plugin root found: suggest `/pb-init`.
- Invalid type: list valid types.
- Name not kebab-case: auto-correct and confirm.
- Duplicate component: ask to overwrite or rename.
