# Obsidian + Claude Code: A GTD/Zettelkasten AI Workflow

A demo Obsidian vault showing how to combine **Getting Things Done (GTD)**, **Zettelkasten**, and **Claude Code** into a unified personal knowledge management system.

This is a sanitized demo version of my real vault — same structure, same workflow, fake content. Open it in Obsidian to see the full graph, Dataview queries, and link structure.

## What This Is

A hybrid PKM system where:
- **GTD** handles task management (what to do, when, in what order)
- **Zettelkasten** handles knowledge capture (reading → notes → original thinking → published writing)
- **Claude Code** handles the organizational grunt work (intake processing, research, note formatting, template enforcement)

The key insight: **AI handles logistics, you handle thinking.** Claude processes intake, routes tasks, does research passes, and maintains consistency. You read the books, form opinions, make the creative connections.

## How It Works

### The CLAUDE.md Rules File

The `.claude/CLAUDE.md` file is the secret weapon. It teaches Claude how your vault works:
- How the TO DO list is organized (intake → next steps vs. at computer)
- How to route new items to the right section
- When to use which template
- Formatting preferences and workflow rules

This persists across sessions — Claude doesn't need to re-learn your system every time. Think of it as an API contract between you and your AI assistant.

### GTD: The TO DO List

`TO DO LIST.md` is the central hub, organized into:

| Section | Purpose |
|---------|---------|
| **Intake** (High/Med/Low) | New items to be triaged |
| **Next Steps** | Actions NOT requiring a computer |
| **At Computer** | Computer-based tasks (tiered by priority) |
| **Projects** | Links to detailed project notes |
| **Waiting On Others** | External dependencies |
| **Delegated** | Tasks assigned to Claude or others |
| **Some Day** | Future ideas |

Claude processes intake by routing items to the correct section, date-stamping moves, and removing completed items. Actions live here, not scattered in project notes.

### Zettelkasten: The Knowledge Pipeline

```
Raw Source → Literature Notes → Atomic Notes → Published Writing
```

1. **Literature Notes** — Read a book/article/video, capture ideas in your own words using the template. Tag with `#lit #book #reading`.
2. **Edit & Refine** — Tighten language, add links to existing notes, fill gaps. Move tag to `#editing`.
3. **Atomic Notes** — Extract single ideas into standalone notes (Question → Evidence → Conclusion format). These are the building blocks.
4. **Connect** — Link atomic notes to each other. Clusters form naturally — these are essay outlines waiting to happen.
5. **Write** — Use note clusters to draft blog posts, essays, or presentations. Tag source as `#completed`.

The `Active Reading list.md` uses **Dataview queries** to auto-organize content by processing status — no manual list maintenance.

### Templates

| Template | Purpose |
|----------|---------|
| `GSD project template` | GTD project with purpose, outcomes, next actions |
| `Literature Note Template` | Book/article processing with chapters, quotes, takeaways |
| `Atomic Note Template` | Single idea: question, evidence, conclusion |
| `Person template` | Simple CRM for contacts |
| `Video Note Template` | Video content processing |
| `Fleeting Idea template` | Quick thought capture |

### How Claude Fits In

| Task | Who Does It |
|------|-------------|
| Intake processing & routing | Claude |
| Research & skeleton notes | Claude |
| Template enforcement & tagging | Claude |
| Spelling/formatting cleanup | Claude |
| Reading the actual book | You |
| Forming opinions & making connections | You |
| Deciding what matters | You |
| Writing original content | You |

## Vault Structure

```
vault/
├── .claude/
│   └── CLAUDE.md              ← Rules file for Claude Code
├── Templates/                  ← Note templates
├── SOPs/                       ← Standard operating procedures
├── TO DO LIST.md              ← GTD central hub
├── Active Reading list.md     ← Dataview-powered reading pipeline
├── Zettelkasten workflow.md   ← Process documentation
├── [Literature Notes].md      ← Book/article notes (#lit)
├── [Atomic Notes].md          ← Single-idea notes (Question/Evidence/Conclusion)
├── [Project Notes].md         ← GTD project notes (#project)
├── [Person Notes].md          ← CRM contacts (#CRM)
└── [Fleeting Ideas].md        ← Quick captures
```

## Recommended Obsidian Plugins

- **Dataview** — Dynamic queries that auto-organize notes by tags/status (powers the reading list)
- **Obsidian Git** — Version control for your vault
- **Whisper / WhisperFlow** — Speech-to-text for quick capture
- **Vim keybindings** — If you're into that

## Getting Started

1. Clone this repo
2. Open the folder as a vault in Obsidian
3. Install the Dataview community plugin (needed for Active Reading list queries)
4. Explore the graph view to see how notes cluster
5. Read `.claude/CLAUDE.md` to see how the AI integration works
6. If you use Claude Code, point it at this vault and it will follow the rules

## Philosophy

> Help me learn and be ready for working with AI while not letting my thinking be taken over. Augment, don't replace.

The system is designed so that:
- **Structure enables AI assistance** — consistent templates and clear routing rules mean Claude can actually help, not just hallucinate
- **Writing forces clarity** — the Zettelkasten pipeline makes you articulate ideas in your own words
- **Knowledge compounds** — linked atomic notes build on each other over time; ideas from one book connect to ideas from another
- **Less is more** — minimal formatting, plain text over elaborate markdown, only the structure that earns its keep

## License

MIT — use this structure however you want.
