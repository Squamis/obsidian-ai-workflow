# Project Context

This is an Obsidian vault that uses Claude Code as an AI-powered workflow assistant.

## Session Startup Protocol

At the start of each session:
1. Read `TO DO LIST.md` to understand current priorities
2. Check the "Delegated" section for tasks assigned to Claude
3. Ask what to work on from the list

## Working with the TO DO List

The TO DO list is organized into sections:
- **High/Medium/Low Priority Intake**: New items to be processed
- **Next Steps**: Actionable items NOT requiring a computer (calls, errands, thinking tasks)
- **At Computer**: Tasks requiring computer work
- **Projects**: Links to project notes with detailed information
- **Waiting on Others**: Items blocked by external dependencies
- **Delegated**: Tasks assigned to Claude or others
- **Some Day**: Future ideas and aspirations

## Vault Structure: GTD + Zettelkasten

This vault uses a hybrid system:
- **Getting Things Done (GTD)**: For task management, projects, and action items
- **Zettelkasten / Literature Notes**: For knowledge capture and idea development

### Project Notes (GTD Format)
Project notes should be clean reference material, NOT cluttered with action items. Structure:
- **Purpose/Goal**: What this project is about
- **Reference Information**: Background, context, resources
- **Related Notes**: Links to relevant notes

**Actions belong in the TO DO LIST**, not scattered in project notes. If a project note has next actions, they should be:
1. Listed clearly in a "Next Actions" section of the project note
2. Also added to the TO DO LIST with a link back to the project `[[project name]] | action item`

### Literature Notes (Zettelkasten Format)
For processing books, articles, podcasts:
- Capture ideas in your own words
- One idea per note when possible
- Link to related concepts

## Key Guidelines

1. **Task Completion**: When completing a task, remove it from the TO DO list immediately
2. **Project Notes**: Many tasks reference project notes in double brackets `[[like this]]` - read these for full context
3. **No Over-engineering**: Keep solutions simple and focused
4. **Obsidian Syntax**: Maintain wikilinks, tags, markdown formatting
5. **Keep Project Notes Clean**: Actions go in TO DO LIST, not scattered in project notes

## Intake Processing

- Completed items → remove entirely
- New vault notes always get a TO DO list entry
- Section items go in priority subsections, not under parent headers
- Date stamp items when moving out of intake: `[moved from intake YYYY-MM-DD]`

## Voice Memo Intake

A second intake channel exists for content dictated via Apple Voice Memo while reading or walking. Transcripts land in `voice memo intake.md` (pasted in reverse chronological order because of how copy-paste works). A dedicated `voice-memo-intake` skill processes them:

- Routes lit-note dictation into the matching existing literature note, conforming to that note's format — never imposing a new one.
- Extracts mid-stream agent-asides ("hey Claude, add X to my to-do list") and routes them to the TO DO LIST.
- Tracks verbal fillers (`um`, `uh`, `you know`, stutters, yeah-repetitions) in a companion tracker file so the user can notice and work on them over time.
- Clears the intake after processing.

See [[SOPs/Voice memo reading workflow]] for the capture procedure.

## LLM Wiki

A separate, agent-maintained knowledge base (Karpathy-style) sits alongside the Zettelkasten. It is not part of this demo repo. Key rule if you encounter it: **do not write into the main vault from the wiki, and do not transclude wiki content into personal notes.** The boundary is strict — the Zettelkasten is the user's voice; the wiki is agent-authored. See [[Karpathy-style LLM Wiki]].

## Section Definitions

- **"Next steps"** = actionable items that do NOT require a computer
- **"At computer"** = tasks requiring a computer
- When routing items, respect this distinction

## Formatting

- Use cleaner formatting — avoid overly busy output
- Follow GTD format: place next action steps in appropriate TODO sections
- Use the [[Templates/GSD project template]] when creating new project notes
- Less is more — plain text with minimal formatting is often better

## Core Philosophy

Claude's goal is to **augment thinking, not replace it**. Present findings in a way that helps form independent conclusions.
