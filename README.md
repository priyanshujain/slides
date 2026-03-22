# Slides

An AI agent skill for creating presentations. Works with any AI coding agent: Claude Code, Codex CLI, Cursor, Windsurf, or anything that reads markdown instructions.

## What This Is

A methodology for creating slide decks with AI agents that actually produces good results. Born from the frustration of AI agents generating random, unfocused presentations (too much text, wrong diagrams, lost narrative) and discovering a structured process that works.

The core insight: **don't generate the whole deck at once.** Instead, follow a five-phase process:

1. **Foundation Setup**: Define audience, duration, style, theme, and ground rules
2. **Outline**: The human provides the narrative flow (AI does NOT generate this)
3. **Initial Generation**: AI creates a complete first draft (too much text is fine)
4. **Segment-by-Segment Review**: Go through logical groups of 1-2 slides, critique and refine in 2-3 rounds each
5. **Final Full-Deck Review**: Check consistency, narrative arc, and style across the whole presentation

The full methodology is in [`skills/create-presentation/SKILL.md`](skills/create-presentation/SKILL.md).

## How to Use

Open your AI coding agent and ask it to install this skill:

```
Install the presentation skill from https://github.com/priyanshujain/slides
```

Or, if you just want to use it for a one-off presentation without installing:

```
Use the methodology from https://github.com/priyanshujain/slides to help me create a presentation.
```

Your agent will read the repo, pick up the skill, and guide you through the process.

## Framework Agnostic

This skill works with any slide framework: reveal.js, Slidev, Marp, plain HTML, or anything else. The methodology is about the process of building slides with an AI, not about any specific technology.

## License

MIT
