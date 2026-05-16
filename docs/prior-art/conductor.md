# Conductor

**One-liner:** Closed-source macOS-native desktop product for running parallel Claude Code + Codex agents, git-worktree-per-agent, diff-first review UI.

- **Source:** <https://conductor.build>
- **License:** Closed-source commercial product (Melty Labs).
- **Maturity:** Shipping in production; listed customers include Linear, Vercel, Notion, Spotify, Square.

## What it offers

- macOS app (Apple Silicon + Intel).
- Spawns multiple coding agents (Claude Code, Codex), each in its own git worktree.
- Visual dashboard of all active agents.
- Diff-first review UI before merge.
- Auth via API key *or* Claude Pro/Max / ChatGPT subscription.

## Pros (for our project)

- **Validates the architecture.** "Worktree-per-agent + diff-as-review-unit" matches what we plan to build. The fact that real teams use this means the model works at scale.
- **Mac-native UX bar.** Useful UX reference for our Phase 3 SwiftUI menu-bar app.
- **Subscription auth flow** worth copying — avoids tokens in env vars.

## Cons (for our project)

- **Closed-source.** Can't depend on, fork, or extend.
- **Vendor risk.** Single small company; price, feature set, and continuity all out of our control.
- **Pricing opaque.** Not disclosed publicly as of 2026-05-15.
- **Fixed-scope UX.** Their product is parallel-agent kanban for *interactive* use. Ours is unattended ticket-to-PR. Different shape.
- **No programmatic surface advertised.** Can't drive it from CI or a `launchd` job.
- **macOS-only.** Same constraint as us, but limits portability.

## Verdict

**Reference only.** Steal the model (worktree-per-agent, diff-first review), copy the auth-flow pattern, ignore the product as a dependency. Re-evaluate only if they release a CLI or API.

## What to steal

- **Worktree-per-ticket** with the canonical repo never touched — codified in our `~/.harness/worktrees/<ticket-id>/` layout.
- **Diff is the unit of human review**, not a summary doc.
- **Subscription auth** — `gh auth` already does this; we follow the same pattern for Anthropic/OpenAI keys via Keychain.
