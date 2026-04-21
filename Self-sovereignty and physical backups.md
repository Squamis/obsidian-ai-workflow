#project #stub

> [!NOTE]
> This note is a stub. Nothing here is ready-to-deploy — these are the directions I'm moving in.

## The worry

LLM providers that launch open tend to close over time. APIs get expensive, usage gets metered, terms shift, capabilities get gated. If my entire workflow depends on a provider that is free to ratchet access, I am one policy change away from losing it.

The response is not to avoid cloud LLMs — they are genuinely the best reasoning I can access right now. The response is to **build a floor** under myself so that if the cloud stack ever goes dark or hostile, I still have something usable.

Chris Dixon's framing in *Read Write Own* is the inspiration here — ownership and portability at the infrastructure layer.

## The floor I'm building toward

### Local compute

A self-hosted inference box capable of running Gemma-class models. Not intended as a daily driver — intended as insurance.

- **Entry tier** — single used high-VRAM consumer GPU. Runs small models. Useful but not "real" insurance.
- **Mid tier** — dual consumer GPUs with NVLink, or a Mac Studio with 128 GB+ unified memory. Runs mid-size models at usable speed. This is the first tier that is actually a viable fallback.
- **High tier** — workstation-class GPUs (e.g. RTX Pro 6000-class) or a maxed Mac Studio. Runs 70B-class models at good speed. Overkill today, but cheap-ish compared to multi-year API bills.

Current lean: build the mid tier first. Entry is too weak to be real insurance; high is premature for a threat that has not materialized.

### Offline library

A large local store for the sources I want to keep no matter what: book PDFs, paper PDFs, podcast audio, saved YouTube transcripts and summaries, my own writing archive.

- Primary storage: NAS (Synology or DIY TrueNAS) at home.
- Offsite leg: a storage box in a different jurisdiction for resilience (EU provider, independent of US cloud).
- Catalog: SQLite plus markdown summaries plus a simple full-text index. Simple enough that the catalog can be rebuilt from the files if it ever corrupts.
- Agent-accessible: mounted over NFS/SMB locally, accessible via Tailscale remotely. Agents can query it the same way they query the vault.

### Geographic replication

Over time, a second copy of the library at a trusted second site. ZFS send, or second NAS with replication. Not urgent. Matters when the library is large enough that re-acquiring it would hurt.

## Principles

- **Floor, not ceiling.** The point is a safety net, not to move daily usage away from cloud LLMs. Optimize the cloud stack for speed and power; optimize the local stack for durability.
- **Portability over performance.** The local stack should run open-weight models that I can actually download and keep, not proprietary systems I'm borrowing from another provider.
- **Offline-reconstructable.** If the internet went away tomorrow, the important parts of my knowledge (books, papers, the vault, the LLM wiki) should still exist on disks I control.
- **Selective openness, not total lockdown.** The vault's contents can be partly shared — I write in public. The principle is that I choose what is shared and when, and the default is local.

## Status

Planning. Research has been done on hardware tiers, offsite storage options, and cost profiles. Purchases have not been made.
