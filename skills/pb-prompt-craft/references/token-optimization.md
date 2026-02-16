# Token Optimization Techniques

## Technique 0: Relocate Multilingual Content (CRITICAL)

Non-English content in prompt files is the #1 token waste. Move it to README.md, not delete.

**Before (in SKILL.md, 180 tokens):**
```
## 规则

所有文件必须使用 kebab-case 命名。

## Regras

Todos os arquivos devem usar kebab-case.
```

**After SKILL.md (12 tokens):**
```
All files must use kebab-case naming.
```

**After README.md (added sections):**
```markdown
## 中文

所有文件必须使用 kebab-case 命名。

## Português

Todos os arquivos devem usar kebab-case.

## Español / 日本語 / Français / Deutsch
[Other language content as needed]
```

**Context savings: 93%** (content moved to on-demand README)

**Rule: Move ALL non-English content to README.md. README is the designated multilingual location for any language (zh, pt, es, ja, fr, de, etc.).**

## Technique 1: Remove Filler Words

Before (38 tokens):
```
Please try to generate the file if possible. You should make sure that
the output is valid JSON and that it follows the schema correctly.
```

After (18 tokens):
```
Generate valid JSON following the schema.
```

Savings: 53%

## Technique 2: Imperative Over Passive

Before (22 tokens):
```
The files should be created in the commands directory and they should
be named using kebab-case format.
```

After (10 tokens):
```
Create files in `commands/` using kebab-case.
```

Savings: 55%

## Technique 3: Tables Over Prose

Before (45 tokens):
```
The CLAUDE.md file should be under 700 tokens. Each SKILL.md file
should be under 2000 tokens. Command files should be under 1200 tokens.
Agent files should be under 900 tokens. The total always-loaded context
should be under 2500 tokens.
```

After (30 tokens):
```
| Component | Limit |
|-----------|-------|
| CLAUDE.md | 700 tokens |
| SKILL.md | 2000 tokens |
| Command | 1200 tokens |
| Agent | 900 tokens |
| Always-loaded total | 2500 tokens |
```

Savings: 33% (and more scannable)

## Technique 4: Progressive Disclosure

Before (in SKILL.md, 200 tokens of examples):
```
## Examples

### Example 1: Creating a simple command
[... 15 lines of example ...]

### Example 2: Creating a complex command
[... 20 lines of example ...]
```

After (in SKILL.md, 15 tokens):
```
For command examples, see `references/command-examples.md`.
```

Savings: 92% from always-loaded context

## Technique 5: Deduplicate Across Components

Problem: CLAUDE.md says "use English only", and three commands each repeat "all generated content must be in English".

Fix: State the rule once in CLAUDE.md. Commands inherit it automatically. Remove from individual commands.

## Technique 6: Code Blocks as Specs

Before (35 tokens):
```
The plugin.json file must have a name field which is a string in
kebab-case, a version field which follows semver format, a description
field which is a string, and an author field which is a string.
```

After (20 tokens):
```json
{
  "name": "kebab-case-string",
  "version": "1.0.0",
  "description": "string",
  "author": "string"
}
```

Savings: 43%

## Technique 7: Eliminate Meta-Commentary

Remove these patterns — they add tokens without information:

| Remove | Why |
|--------|-----|
| "Note:" / "Important:" / "Remember:" | Just state the rule |
| "This is because..." | Only explain if reasoning prevents misuse |
| "As mentioned above..." | LLMs don't need cross-references |
| "Make sure to..." | Redundant with imperative form |
| "It is recommended that..." | Just state the recommendation |

## Technique 8: Compress Conditional Logic

Before (30 tokens):
```
If the user provides a plugin name, use that name. If the user does
not provide a plugin name, ask the user for the plugin name before
proceeding.
```

After (14 tokens):
```
Use provided plugin name, or ask for one if missing.
```

Savings: 53%

## Measurement

Estimate tokens: `word_count * 1.3` for English text. For code blocks, use `character_count / 4`.

Always-loaded cost = CLAUDE.md tokens + sum of all SKILL.md description field tokens.

## Automated Optimization

Use `/pb-optimize --apply` to automatically:

1. Delete all non-English content (highest priority).
2. Remove filler words and meta-commentary.
3. Compress prose to bullets/tables.
4. Move oversized content to `references/`.
5. Deduplicate rules across components.

The `pb-optimizer` agent executes these transforms while preserving functional meaning.
