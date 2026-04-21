#project #stub

> [!NOTE]
> This note is a stub describing the current direction. Implementation is in progress — nothing in this demo repo deploys an agent.

## Why agents on top of a PKM system

The vault is good at *storing* knowledge. Agents are good at *acting on it*. Once the data is clean and the routing rules are explicit, spinning up purpose-specific agents becomes cheap — the hard work was done in making the vault legible.

Agents I'm actively building or have deployed:

- **Household assistant** — shared to-do list, mutual calendar visibility, household-rhythm nudges. Target users are me and my partner, who has not yet been agent-fluent. Slow onboarding, low friction.
- **Work-specific team agent** — deployed on Fly.io with a Telegram MVP. Segregated from my personal vault entirely (separate repo, persistent memory in its own directory).
- **Personal LLM Wiki maintainer** — owns the agent-authored knowledge base (see [[Karpathy-style LLM Wiki]]). Strict boundary: never writes into the main vault.
- **Day-job agent** — augments work tasks inside an old-school corporate environment. Constrained: data cannot leave the approved cloud, no API keys available, must interact with Teams/Excel/email as a user.

## Shape of the stack

- **Framework:** Hermes-style agents. I run the agent logic in containers.
- **Hosting:**
  - Lightweight / latency-sensitive: Fly.io.
  - Heavy reasoning / privacy-sensitive: local host.
- **Cost saving:** agents spin out Claude Code for heavy lifting whenever possible. The persistent agent process is minimal; the expensive reasoning is bursted on demand.
- **Voice I/O:** a separate voice-router project ([experiment](#)) uses xAI's standalone STT and TTS WebSocket APIs to talk to any of the agents through a normal microphone and speaker. Routing layer decides which agent to hand the transcript to.

## Design principles that are working

- **One agent, one job.** Do not build a monolith. The household agent has no business knowing about real-estate contracts.
- **Persistent memory lives with the agent, not with me.** Each agent owns its own directory / repo for the data it curates.
- **Model swappable.** Agents call out to whichever model makes sense (Claude for reasoning, Gemma locally for bulk / compliance). Provider lock-in is a long-term risk (see [[Self-sovereignty and physical backups]]).
- **Claude Code as the hands.** The agent decides *what* to do; Claude Code is how it *does* anything non-trivial (reading files, writing code, running commands). This keeps the agent itself simple.

## Status

In progress. The real-estate team agent is deployed. The household and day-job agents are mid-build. The LLM Wiki maintainer is scaffolded.
