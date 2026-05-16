# codex-headless (barnii77 fork)

**One-liner:** "Slightly very hacky" fork of OpenAI's `codex` CLI that adds `--session-id` so headless multi-turn works.

- **Source:** <https://github.com/barnii77/codex-headless>
- **License:** Apache-2.0 (inherited).
- **Maturity:** Experimental. 407 commits, no releases. Self-described "hacky."

## What it offers

- `--session-id <UUID>` flag — references session files in `~/.codex/sessions` to preserve multi-turn context that mainline `--quiet` cannot.
- Inherits `-q` / `--quiet` (newline-separated JSON output).
- Otherwise tracks upstream `openai/codex`.

## Pros (for our project)

- **Closest thing to a real headless Codex** until mainline addresses [issue #4219](https://github.com/openai/codex/issues/4219).
- **Apache-2.0.** Forkable and embeddable.
- **Stays close to upstream** — features land here approximately when upstream ships them.

## Cons (for our project)

- **Single-maintainer fork.** Vanishes whenever the maintainer moves on; we'd hold the bag.
- **No releases / tags.** Pinning to commit-SHA is mandatory and brittle.
- **Self-described "hacky."** README explicitly warns.
- **Manual stdout parsing & dedup** on the consumer side. State management leaks to us.
- **Upstream Codex CLI itself is "experimental, under active development, may contain bugs"** per OpenAI's own warning.
- **macOS uses Seatbelt** for sandboxing — we'd need to verify it plays with our worktree layout and TCC pre-blessing.

## Verdict

**Cherry-pick — only if needed.** Codex is the secondary backend behind a feature flag in our plan. If mainline ships native headless before we wire Codex, ignore this fork entirely. If not, pin to a known-good SHA and isolate behind our backend adapter so swapping back to mainline is one diff.

## Concrete plan

1. Watch [openai/codex#4219](https://github.com/openai/codex/issues/4219). When it merges, drop this fork.
2. Until then, optional dep: `deck doctor` reports Codex backend as "available (via codex-headless)" if installed; absent → falls back to Claude Code (which is the primary anyway).
3. Cap Codex usage to **planner cross-checking** in v1 — bounded surface area, easy to remove.
