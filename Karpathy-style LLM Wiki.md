#project #stub

> [!NOTE]
> This note is a stub describing the current direction. The real LLM Wiki is agent-maintained and not included in this demo repo.

## What it is

A second knowledge base that sits alongside the Zettelkasten but is maintained by an AI agent, not by me.

- The **Zettelkasten** stays in my own voice. That's the point of it. Literature notes, atomic notes, and original writing all live there.
- The **LLM Wiki** is different. It's a cross-linked reference built *by* the agent as it ingests sources I feed it: YouTube videos I've watched, podcasts I've listened to, books I want to read, papers I've bookmarked. It's Karpathy-style — dense, linked, agent-authored.

The two are intentionally segregated. If agent-written content leaked into the Zettelkasten it would dilute my own voice. The LLM Wiki is where agent-written content is welcome.

## How it is maintained

- A dedicated Hermes agent owns the wiki directory. It has its own operating rules and re-reads them on every ingest.
- The agent watches for new sources (pasted YouTube links, podcast URLs, PDFs, article links) in an intake location and processes them in the background.
- It writes concept pages, entity pages, source pages, and comparison pages, with wikilinks between them. It maintains an index and a log.
- It does not write into the main vault. The boundary is strict.

## How I surface content from it when I'm reading or writing

This is an open design problem. Two approaches:

- **Agent-mediated search (RAG)** — when I'm reading or writing, I ask the agent to retrieve from the wiki. Keeps the segregation clean; adds latency and friction.
- **Direct graph links** — wiki entries appear as wikilinks in my Obsidian graph alongside my own notes, visually distinguished (folder boundary, prefix convention, CSS marker). Lower friction and better serendipity; requires stricter discipline so agent-authored content never transcludes into my own notes.

Current lean: direct graph links, hardened — folder boundary plus prefix convention plus no-transclusion rule. Switch to agent-mediated if the wiki crosses a few hundred docs or if a voice-leak audit ever fails.

## Why bother

- The Zettelkasten cannot absorb every YouTube video or podcast I come across without drowning my own thinking. The LLM Wiki is a pressure valve.
- Agent-authored cross-linking gets better as the wiki grows. It surfaces connections I would miss.
- It is also insurance: when I want a quick refresher on a topic I've ingested, the wiki is far faster than re-watching.

## Status

In progress. See the Zettelkasten workflow note for how this fits together with the rest of the system.
