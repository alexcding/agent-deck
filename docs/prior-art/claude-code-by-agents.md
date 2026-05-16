# baryhuang/claude-code-by-agents

**One-liner:** Desktop + API for multi-agent Claude Code using `@mention` routing, OAuth via Claude subscription instead of API keys.

- **Source:** <https://github.com/baryhuang/claude-code-by-agents>
- **License:** MIT
- **Maturity:** Early stage. 868★. Single agent room (multi-room planned).
- **Stack:** Deno/TypeScript.

## What it offers

- Multi-agent chat where users address agents by `@name`.
- Local + remote agents in the same room.
- No API key required — uses existing Claude subscription via Claude CLI auth.
- Web and desktop interfaces.
- Dynamic agent add/remove via web UI.

## Pros (for our project)

- **`@mention` is a great human interaction model** when multiple tickets are in flight — useful UX reference for Phase 3.
- **Subscription auth (no API key)** is the right model for solo devs; ties cost to existing plan instead of per-token billing.
- **MIT.**

## Cons (for our project)

- **Conversational UX, not ticket-pipeline.** Their unit of work is a chat message; ours is a ticket → PR pipeline.
- **Single agent room** is the current scope — they explicitly call out multi-room as TODO.
- **Deno/TypeScript** — yet another stack.
- **Early-stage** — README is bigger than the code in places.
- **No headless mode advertised.** Their thing is chat with a UI.

## Verdict

**Reference only.** Borrow the OAuth flow concept (lean on `gh`-style subscription auth), borrow `@mention` as a future UX. Don't build on this codebase.
