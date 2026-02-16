---
name: pb-prompt-craft
description: >
  This skill should be used when the user asks to "write prompt", "optimize tokens",
  "reduce tokens", "improve prompt", "prompt engineering", "token budget",
  "token count", "prompt quality", "concise prompt", or needs help writing
  efficient, clear prompts for Claude Code plugin components.
---

# Prompt Craft — Prompt Optimization Knowledge

## Token Optimization Principles

1. **English only** in context-consuming files. LLMs process English most efficiently. Non-English prompts use 2-4x more tokens for equivalent meaning.

2. **Progressive disclosure**. SKILL.md holds essential knowledge (~1500 words). Detailed examples, templates, and edge cases go in `references/` (loaded on-demand).

3. **Imperative form**. Write commands as direct instructions: "Generate file" not "You should generate a file" or "The assistant will generate a file".

4. **No filler**. Remove hedging ("please", "try to", "if possible"), meta-commentary ("this is important"), and redundant context the LLM already knows.

5. **Structured over prose**. Use bullet points, tables, and code blocks. They parse faster and use fewer tokens than equivalent paragraphs.

## Token Budget Guidelines

| Component | Target | Hard Limit |
|-----------|--------|------------|
| CLAUDE.md | ~500 words | 700 tokens |
| SKILL.md | ~1500 words | 2000 tokens |
| Command .md | ~800 words | 1200 tokens |
| Agent .md | ~600 words | 900 tokens |
| Total always-loaded | — | 2500 tokens |

"Always-loaded" = CLAUDE.md + all SKILL.md description fields. This is the baseline context cost of your plugin.

## Prompt Writing Patterns by Component

### Commands
- Start with a one-line purpose statement.
- List steps as numbered instructions.
- Specify agent delegation: "Use `agent-name` to perform X."
- Include expected output format.
- End with error handling: what to do if detection fails, user cancels, etc.

### Agents
- Define role in first sentence: "You are a file generation specialist."
- List allowed actions explicitly.
- Specify constraints: read-only, no Bash, specific directories only.
- Keep under 600 words — agents should be focused, not encyclopedic.

### Skills
- Frontmatter description must contain trigger phrases (how users naturally ask for this knowledge).
- SKILL.md body: essential patterns and rules only.
- Reference files: full examples, before/after comparisons, edge cases.

## Common Token Wastes

- Repeating CLAUDE.md rules in commands/agents (they already have access).
- Including examples inline when they could be in `references/`.
- Using passive voice or verbose constructions.
- Adding "Note:", "Important:", "Remember:" prefixes — just state the rule.
- Explaining why a rule exists (unless the reasoning prevents misapplication).

## Quality Signals

Good prompt characteristics:
- Each sentence adds unique information.
- No instruction contradicts another.
- Component boundaries are clear (no overlapping responsibilities).
- Trigger phrases in skill descriptions match natural user language.
- Generated content follows the same conciseness standards.

For detailed optimization techniques with before/after examples, see `references/token-optimization.md`.
For description pattern library, see `references/description-patterns.md`.
