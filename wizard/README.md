# Workflow Wizard

> [!NOTE]
> **Under development.** This directory is a placeholder for a downloadable Claude Code skill that walks a new user through setting up the full workflow step by step. The rest of the repo (README, workflow notes, SOPs, templates) is sufficient to understand *what* the workflow is. The wizard is for users who want guided *setup* help on their own machine.

## What it will be

A single Claude Code skill (plus any required assets) that a user drops into their own `~/.claude/skills/` directory. Invoking the skill — via a slash command or conversational trigger — starts a guided onboarding session:

1. **Obsidian basics** — installing Obsidian, headers, wikilinks, templates, Bases, graph view. Walked through with small hands-on exercises.
2. **Minimal GTD** — building a to-do list in the format used here. The wizard explains that the structure is modular; the user decides how much of it to adopt.
3. **Simple Zettelkasten** — the user picks (or is given) a short article they find meaningful. The wizard has them read it aloud via voice memo, speaking page numbers and reactions. Then it shows how Claude formats the resulting transcript into a literature note.
4. **Atomic notes and re-linearization** — the wizard helps the user pull one clean idea out of the lit note into an atomic note, then walks through re-linearizing a cluster of atomic notes into a short essay or thesis.
5. **Karpathy-style LLM Wiki** — set up the separate agent-maintained knowledge base. The wizard scaffolds the directory, seeds the operating rules, and ingests one source as a demo.
6. **Dedicated agents** — point the user at the agent-stack documentation. Walks through deploying a minimal Hermes agent (on Fly.io or locally) and wiring it to Claude Code.
7. **Self-sovereignty and backups** — the "build a floor" conversation. Local compute options, offline library, geographic replication. The wizard helps the user pick a sensible first step for their budget.

## Why split reference mode from guided mode

Reading a README is enough for a technical user who wants to adopt a pattern. But the full workflow is more than a pattern — it's a set of habits, templates, skills, and agents that have to be installed and learned together. A wizard that sits next to the user, asking and answering, is a better fit for people who want help rather than a how-to.

It's also a way to keep the top-level repo light. The reference docs do not need to be a tutorial — the wizard handles that.

## Status

Nothing in this directory is functional yet. This README documents the intent. Implementation will follow once the reference docs in the repo root stabilize.
