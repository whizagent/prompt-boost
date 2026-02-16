---
name: pb-optimize
description: Analyze token usage and suggest optimizations for plugin prompts
user_invocable: true
---

# /pb-optimize [file|dir]

Analyze token usage in plugin prompt files and suggest specific optimizations.

## Arguments

- `file|dir` — Target file or directory (optional, defaults to plugin root). Accepts individual `.md` files or directories.

## Steps

1. Detect plugin root via `.claude-plugin/plugin.json`.

2. Determine scope:
   - If specific file: analyze that file only.
   - If directory: analyze all `.md` files in it.
   - If no argument: analyze entire plugin.

3. Delegate to `pb-reviewer` agent to:

### Token Analysis
- Count words and estimate tokens for each file (`words * 1.3` for prose, `chars / 4` for code blocks).
- Categorize files: always-loaded (CLAUDE.md, SKILL.md descriptions) vs on-demand (references, README).
- Calculate total always-loaded token cost.

### Optimization Scan
- Flag oversized files (over component-specific limits).
- Detect redundant instructions (same rule stated in multiple files).
- Find non-English content in prompt files.
- Identify inline content that should move to `references/`.
- Spot filler words, passive voice, verbose constructions.
- Check for meta-commentary ("Note:", "Important:", "Remember:").

## Output

### Token Budget Table

```
File                          Words  Est. Tokens  Limit   Status
CLAUDE.md                       480         624    700    OK
skills/pb-foo/SKILL.md         1200        1560   2000    OK
skills/pb-bar/SKILL.md         1800        2340   2000    OVER
─────────────────────────────────────────────────────────
Always-loaded total                        2184   2500    OK
```

### Optimization Suggestions

For each finding:
- File path and line range.
- Current text (brief excerpt).
- Suggested rewrite.
- Estimated token savings.

## Error Handling

- No plugin root found: error with suggestion to run `/pb-init`.
- File not found: list available files.
- Non-markdown file: skip with warning.
