# ralph-orchestrator (mikeyobrien)

**One-liner:** "Ralph Wiggum technique" — keep agents in a loop with **backpressure gates** (tests/lint/typecheck) and **hat-based personas** until the task completes. Multi-backend, Telegram human-in-the-loop.

- **Source:** <https://github.com/mikeyobrien/ralph-orchestrator>
- **License:** MIT
- **Maturity:** v2.9.3 (42 releases). 2.9k★. Active.
- **Stack:** Rust (81%) + TypeScript (14%) + Python (2%).

## What it offers

- "Hats" = personas (code-assist, debug, research, review, pdd-to-code-assist).
- **Backpressure gates:** tests / lint / typecheck reject incomplete work — this is exactly the "errors are prompts" model from our research doc §3.3.
- Multi-backend: Claude Code, Gemini CLI, Codex, Kiro, Copilot CLI.
- **RObot Telegram bot** for human-in-the-loop: agents block on questions, humans send mid-loop guidance.
- Web dashboard (alpha).
- MCP server mode.

## Pros (for our project)

- **Backpressure-gates pattern matches our verifier↔executor edge.** Read their gate definitions; they've empirically tuned this.
- **Telegram human-in-the-loop is the best "agent blocks on a question" pattern I've seen.** Most others surface to a UI; Telegram works while you're away from your Mac.
- **Multi-backend with one orchestrator** — proves it can be done cleanly.
- **MIT.**

## Cons (for our project)

- **Rust toolchain dep.** Heavier setup.
- **MCP-workspace-per-instance** complicates multi-repo. We're single-repo v1, so fine, but limits future.
- **"Hats" abstraction is novel** — adds a vocabulary to learn that doesn't map exactly to our stages.
- **Alpha web dashboard** — unstable.

## Verdict

**Cherry-pick.** Read in detail; they have empirical wins. Specifically:

1. **Backpressure-gate definitions** for tests/lint/typecheck.
2. **Telegram bot** as a human-in-the-loop pattern — we should consider adding this for "plan approval" notifications when the user is away from their Mac.
3. **Multi-backend in one orchestrator** — confirms our flag-gated Codex backend is feasible.

Don't depend on their codebase; the Rust+TS+Python stack is heavy.
