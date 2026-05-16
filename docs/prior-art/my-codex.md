# my-codex (sehoon787)

**One-liner:** Codex CLI mega-harness: Boss meta-orchestrator + 330+ pre-configured agents + 200+ skills + 3 MCP servers.

- **Source:** <https://github.com/sehoon787/my-codex>
- **License:** MIT
- **Maturity:** Active. Weekly GitHub-Actions upstream syncs from 9 sources.

## What it offers

- **Boss** meta-orchestrator: discovers agents at runtime, classifies intent, routes via 4 priority tiers (skill → specialist → multi-agent → fallback). Never writes code itself.
- Agents in `~/.codex/agents/` as TOML (model, reasoning, instructions).
- 21 agent-pack categories activated by `--profile`.
- **Briefing Vault** in `.briefing/` — persistent session memory (decisions, learnings, telemetry).
- 3 MCP servers bundled: Context7, Exa, grep.app.
- Model routing: o3-high (Boss/orchestrators), o3-medium (workers), o4-mini (advisory).
- One-command install, weekly auto-sync.

## Pros (for our project)

- **Boss tier-routing pattern** is a clean intent classifier — useful for our intake stage.
- **Briefing Vault** is essentially the per-ticket state dir + the cross-ticket lessons file we sketched in `harness-research.md §7 q7`.
- **TOML agent definitions** are a nice declarative format. Could inform our `.harness/runtime.yml`.
- **MIT** — forkable, library-like reuse possible.

## Cons (for our project)

- **Codex-only.** Doesn't help with Claude Code primary backend.
- **Heavy install** (330+ agents, 200+ skills). Hard to integrate as a library; it's an end-user product.
- **Upstream sprawl.** Aggregates 9 sources; version conflicts and curation drift are real.
- **Cost.** Heavy o3-high reliance for Boss & orchestrators implies expensive runs.
- **Routing requires careful task framing** — admitted in their own pros/cons.
- **No tmux/PTY orchestration** — sequential routing through Boss; our parallel-stage model is different.

## Verdict

**Reference only.** Don't install or depend on. Steal:

1. The **Boss intent-classifier** pattern for our `intake` stage.
2. The **Briefing Vault** structure for cross-ticket memory.
3. The **TOML agent definition** format for `.harness/agents/*.toml` if we ever go beyond hardcoded prompts.
