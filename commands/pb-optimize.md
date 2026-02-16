---
name: pb-optimize
description: Analyze and optimize token usage in plugin prompts
user_invocable: true
---

# /pb-optimize [file|dir] [--apply]

Analyze token usage and optionally apply optimizations to plugin prompt files.

## Arguments

- `file|dir` — Target file or directory (optional, defaults to plugin root).
- `--apply` — Apply optimizations automatically (default: analyze only).

## Steps

1. Detect plugin root via `.claude-plugin/plugin.json`.

2. Determine scope:
   - If specific file: analyze that file only.
   - If directory: analyze all `.md` files in it.
   - If no argument: analyze entire plugin.

3. Run analysis via `pb-reviewer`:

### Token Analysis
- Count words and estimate tokens (`words * 1.3` prose, `chars / 4` code).
- Categorize: always-loaded vs on-demand.
- Calculate total always-loaded cost.

### Optimization Scan
- Non-English content → **must delete** (highest priority).
- Oversized files → move content to `references/`.
- Redundant instructions → deduplicate (keep in CLAUDE.md only).
- Filler words, passive voice, meta-commentary → compress.
- Inline examples → relocate to `references/`.

4. If `--apply`: delegate to `pb-optimizer` to execute changes.

## Optimization Priority

| Priority | Issue | Action |
|----------|-------|--------|
| 1 | Non-English content | Move to README.md |
| 2 | Over token budget | Move to references/ |
| 3 | Duplicated rules | Remove from components, keep in CLAUDE.md |
| 4 | Filler/meta-commentary | Rewrite concisely |
| 5 | Verbose prose | Compress to bullets/tables |

## Output

### Analysis Mode (default)

```
File                          Tokens  Limit   Status    Issues
CLAUDE.md                       624    700    OK        -
skills/foo/SKILL.md            2340   2000    OVER      +850 tokens, Chinese content
────────────────────────────────────────────────────────────────
Always-loaded total            2964   2500    OVER

Run with --apply to fix automatically.
```

### Apply Mode (--apply)

```
Optimizing skills/foo/SKILL.md...
- Moved Chinese section to README.md (lines 45-78): -420 tokens from context
- Compressed prose to bullets: -180 tokens
- Moved examples to references/: -250 tokens
Before: 2340 | After: 1490 | Saved: 850 tokens (36%)

README.md updated with multilingual content.
Total context saved: 1240 tokens (28%)
```

## Error Handling

- No plugin root: suggest `/pb-init`.
- File not found: list available files.
- Non-markdown file: skip with warning.
