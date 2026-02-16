---
name: pb-init
description: Scaffold a new Claude Code plugin with full directory structure
user_invocable: true
---

# /pb-init [plugin-name]

Scaffold a new Claude Code plugin project with all required files and directories.

## Steps

1. If `plugin-name` not provided, ask the user for:
   - Plugin name (kebab-case)
   - One-line description (under 120 chars)
   - Author name
   - Components to include: commands, agents, skills (multi-select, all default)

2. Derive prefix from plugin name (first letter of each word, 2-3 chars, lowercase). Confirm prefix with user.

3. Check target directory. If `plugin-name/` already exists, warn and ask to proceed or abort.

4. Delegate to `pb-scaffolder` agent to generate:
   - `.claude-plugin/plugin.json` — manifest with provided metadata
   - `.claude/settings.json` — minimal read permissions
   - `CLAUDE.md` — from template, filled with plugin name, prefix, selected components
   - `README.md` — basic structure with plugin name and description
   - `.gitignore` — standard ignores
   - Empty `commands/`, `agents/`, `skills/` directories (based on selection)

5. Optionally run `git init` in the new directory (ask user).

## Output

Display:
- Created directory tree
- Next steps: "Use `/pb-add` to add components"

## Error Handling

- If directory exists and user aborts: exit with no changes.
- If plugin name is invalid (not kebab-case): suggest corrected name.
- If prefix conflicts with known plugins: suggest alternative.
