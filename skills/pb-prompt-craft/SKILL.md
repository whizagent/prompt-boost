---
name: pb-prompt-craft
description: >
  Use when user asks to "optimize tokens", "reduce tokens", "minimize tokens",
  "prompt optimization", "token budget", "compress prompt", "remove bilingual",
  "english only", "token efficient", or needs to minimize token usage in
  Claude Code plugin prompts.
---

# Prompt Craft — Token Optimization

## Mandatory Rules (Non-Negotiable)

1. **English ONLY** in context files. Move non-English content to README.md.
2. **Delete filler words**: "please", "try to", "if possible", "make sure to", "note that".
3. **Delete meta-commentary**: "This is important because", "As mentioned above", "Remember:".
4. **Imperative only**: "Generate file" not "You should generate a file".

## Multilingual Content Handling

| File | Non-English Content |
|------|---------------------|
| CLAUDE.md | Move to README.md |
| SKILL.md | Move to README.md |
| commands/*.md | Move to README.md |
| agents/*.md | Move to README.md |
| README.md | Allowed (multilingual OK) |

README.md is the designated location for all multilingual documentation.

## Token Budget (Hard Limits)

| Component | Limit | Action if Over |
|-----------|-------|----------------|
| CLAUDE.md | 700 | Move to skills |
| SKILL.md | 2000 | Move to references/ |
| Command | 1200 | Simplify steps |
| Agent | 900 | Narrow scope |
| Always-loaded total | 2500 | Critical - must reduce |

## Compression Techniques

| Before | After | Savings |
|--------|-------|---------|
| "Please try to X if possible" | "X" | 70% |
| "The file should be created" | "Create file" | 50% |
| "Note: You must Y" | "Y" | 60% |
| Paragraph of rules | Bullet list | 40% |
| Prose schema | JSON block | 40% |
| Chinese/Portuguese section | Move to README.md | 100% from context |

## Progressive Disclosure

```
SKILL.md: rules + patterns (~1500 words)
references/: examples, templates, edge cases
```

Move anything not essential for immediate use to `references/`.

## Common Waste Patterns

- Duplicating CLAUDE.md rules in commands
- Inline examples (should be in references/)
- Explaining "why" a rule exists
- Keeping bilingual content "for reference"

## Quality Check

- Each sentence adds unique information? ✓
- No instruction contradicts another? ✓
- Zero non-English content? ✓
- Under token budget? ✓

For examples, see `references/token-optimization.md`.
For description patterns, see `references/description-patterns.md`.
