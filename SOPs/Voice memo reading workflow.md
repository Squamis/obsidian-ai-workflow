#SOP

# Voice memo reading workflow

Read a physical book. Dictate your notes and reactions into Apple Voice Memo. Paste the transcript into the vault. Claude routes everything into the right literature note.

## Setup

- **Capture:** Apple Voice Memo on iPhone (or any STT that produces a clean text transcript).
- **Destination:** `voice memo intake.md` at the vault root.
- **Processor:** the `voice-memo-intake` skill in `.claude/skills/voice-memo-intake/` reads the intake, routes content, and clears the file.
- **Optional:** an auto-pipeline (iOS Shortcut or desktop STT) that drops the transcript into the vault for you. Manual copy-paste works fine until that is built.

## Capture rules while reading

- **State the page number** every time you move to a new page. It becomes the anchor for the lit note. "Page 117, chapter 30..."
- **Speak the quote or idea in your own words.** You are writing the lit note out loud. Don't just read the book verbatim.
- **Narrate your reactions.** "This reminds me of X", "I disagree because Y", "this links back to [[Z]]".
- **Give direct instructions to the agent when they come up.** "Hey Claude, while you're processing this, add 'look into topic X' to my to-do list." These asides are extracted and routed separately.
- **Do not worry about filler.** Claude strips `um`, `uh`, `you know`, etc. before the content lands in the lit note, but counts them first and tracks them in `List of verbal filler patterns I catch myself using.md` so you can notice and work on them over time.

## Processing rules (handled by the skill, but worth knowing)

- Sections in the intake are newest-first (because of how copy-pasting works). They are processed oldest-first so the lit notes stay in page order.
- Each lit-note section is routed into the **existing** literature note for that source — the content is adapted to match the existing note's format (headers, bullet style, page convention). New lit notes are only created when no matching one exists.
- Transcription errors get cleaned up (Apple garbles names, technical terms, chapter numbers). Unclear phrases are marked `[voice memo unclear]` rather than invented.
- Agent-asides are pulled out and routed to the TO DO LIST per the standard intake rules.
- Verbal fillers are counted and logged to the speech-pattern tracker.
- After processing, the intake file is cleared so it's ready for the next session.

## Why this beats typing

- No break in reading flow.
- Pause-and-reread is effortless (unlike audiobooks).
- Comprehension, retention, and context recall all improve.
- Formatting and spelling cleanup are entirely offloaded to the agent.
- The physical separation from a computer reduces distraction.
- Verbal skills (eloquence, cutting filler) improve as a side effect.

## Open problems

- **Auto-transcript pipeline** — currently the transcript is copy-pasted manually. An iOS Shortcut (or a desktop STT setup) could write the transcript directly into the vault.
- **End-of-utterance in unstructured passages** — when the transcript has no page anchors, the skill sometimes merges multiple thoughts. The capture rule is: *always* state the page number before switching.
