# Slides

An AI agent skill for creating presentations. Works with any AI coding agent — Claude Code, Codex CLI, Cursor, Windsurf, or anything that reads markdown instructions.

## What This Is

A methodology for creating slide decks with AI agents that actually produces good results. Born from the frustration of AI agents generating random, unfocused presentations — too much text, wrong diagrams, lost narrative — and discovering a structured process that works.

The core insight: **don't generate the whole deck at once.** Instead, follow a five-phase process:

1. **Foundation Setup** — Define audience, duration, style, theme, and ground rules
2. **Outline** — The human provides the narrative flow (AI does NOT generate this)
3. **Initial Generation** — AI creates a complete first draft (too much text is fine)
4. **Segment-by-Segment Review** — Go through logical groups of 1-2 slides, critique and refine in 2-3 rounds each
5. **Final Full-Deck Review** — Check consistency, narrative arc, and style across the whole presentation

The full methodology is in [`skills/create-presentation/SKILL.md`](skills/create-presentation/SKILL.md).

## How to Use

### Option 1: Reference directly

Point your AI agent to this file and ask it to follow the process:

```
Follow the methodology in skills/create-presentation/SKILL.md to help me create a presentation.
```

### Option 2: Install as a skill

Copy the skill into your project so your agent picks it up automatically whenever you mention slides or presentations.

**Claude Code:**
```bash
mkdir -p .claude/commands
cp skills/create-presentation/SKILL.md .claude/commands/create-presentation.md
```

**Codex CLI:**
```bash
# Append to your AGENTS.md or copy the file into your project
mkdir -p .agents/skills/create-presentation
cp skills/create-presentation/SKILL.md .agents/skills/create-presentation/SKILL.md
```

**Cursor:**
```bash
mkdir -p .cursor/rules
cp skills/create-presentation/SKILL.md .cursor/rules/create-presentation.md
```

**Any other agent:**
Copy `skills/create-presentation/SKILL.md` to wherever your agent reads its instructions from. It's just a markdown file.

## Framework Agnostic

This skill works with any slide framework — reveal.js, Slidev, Marp, plain HTML, or anything else. The methodology is about the process of building slides with an AI, not about any specific technology.

## License

MIT
