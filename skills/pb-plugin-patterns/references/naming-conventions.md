# Naming Conventions — Rules & Examples

## Plugin Name

- Format: `kebab-case`, lowercase, no underscores.
- Length: 2-30 characters.
- Must be descriptive of the plugin's purpose.

| Good | Bad | Why |
|------|-----|-----|
| `prompt-boost` | `PromptBoost` | Not kebab-case |
| `code-review` | `cr` | Too short, unclear |
| `api-tester` | `my-awesome-api-testing-tool` | Too long |

## Prefix

- Format: 2-3 lowercase letters, derived from plugin name.
- Used as `prefix-` on all component names.
- Must be unique within a project's plugin set.

| Plugin | Prefix | Rationale |
|--------|--------|-----------|
| `prompt-boost` | `pb` | First letters |
| `code-review` | `cr` | First letters |
| `api-tester` | `at` | First letters |
| `doc-generator` | `dg` | First letters |

## Component Names

All components use `prefix-descriptive-name` format in kebab-case.

### Commands
- Pattern: `prefix-verb` or `prefix-verb-noun`
- Must start with prefix.
- Use action verbs: init, add, lint, optimize, test, publish.

| Good | Bad | Why |
|------|-----|-----|
| `pb-init` | `init-plugin` | Missing prefix |
| `pb-add` | `pb-add-new-component` | Too verbose |
| `pb-lint` | `pb-linter` | Use verb, not noun |

### Agents
- Pattern: `prefix-role-noun`
- Name describes what the agent is, not what it does.

| Good | Bad | Why |
|------|-----|-----|
| `pb-scaffolder` | `pb-scaffold` | Agent is a noun (role) |
| `pb-reviewer` | `pb-review-agent` | Don't suffix with "agent" |

### Skills
- Pattern: `prefix-knowledge-domain`
- Name describes the knowledge area.
- Directory name matches skill name.

| Good | Bad | Why |
|------|-----|-----|
| `pb-plugin-patterns` | `pb-patterns` | Be specific about domain |
| `pb-prompt-craft` | `pb-prompt-optimization-techniques` | Too long |

## File Names

- Commands: `commands/prefix-name.md`
- Agents: `agents/prefix-name.md`
- Skills: `skills/prefix-name/SKILL.md`
- References: `skills/prefix-name/references/topic-name.md`

All files use kebab-case. Skill directories match the skill name exactly.

## Frontmatter `name` Field

Must match the file/directory name exactly (without `.md` extension):
- Command file `commands/pb-init.md` → `name: pb-init`
- Agent file `agents/pb-scaffolder.md` → `name: pb-scaffolder`
- Skill dir `skills/pb-plugin-patterns/` → `name: pb-plugin-patterns`
