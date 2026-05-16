# Adjacent Ecosystem (not deeply evaluated)

Projects surfaced in the awesome-cli-coding-agents directory that are close
to our problem space but were not part of the original plan. Flagged here
so we don't reinvent and can revisit if priorities shift.

Last surveyed: 2026-05-15. Not fetched in depth; entries are stub summaries.

## Orchestrators

| Project | What | Why it's relevant |
|---|---|---|
| **sage** | Pure bash agent orchestrator. Wave-based plan execution, git worktree isolation, ACP-capable, MCP, headless CI mode, 295 bats tests. | Zero-dep alternative to CAO. Bash makes the state layer awkward but the "wave" pattern is interesting. |
| **claude-flow** | Multi-agent swarms for Claude Code. | Swarm patterns; check before scaling parallelism. |
| **Bernstein** | Deterministic parallel execution. | Worth a look if our verification ever becomes non-deterministic (it shouldn't). |
| **ralph-orchestrator** | Looping execution. | Single-loop pattern; simpler than CAO but probably too narrow. |
| **Aeon** | Autonomous GitHub Actions framework. | If we ever run the harness inside GHA instead of locally. |
| **gastown** | Persistent work tracking. | Closest to our state-dir model; compare schemas when stable. |

## Session managers

| Project | What | Why it's relevant |
|---|---|---|
| **Claude Squad** | tmux-based multi-session harness. | Lighter-weight tmux orchestration than CAO; consider as fallback. |
| **cmux** | Parallel runner. | Possibly simpler than CAO for the "run N agents in N worktrees" use case. |
| **vibe-kanban** | Kanban UI over agent tasks. | UX reference for our Phase 3 status app. |
| **Superset** | Terminal for agents. | Just a terminal UI; not a substrate. |

## Infrastructure / tools

| Project | What | Why it's relevant |
|---|---|---|
| **claude-code-router** | Provider routing. | If we want to route Claude Code through different model endpoints (e.g. self-hosted, A/B testing) without changing our code. |
| **agent-browser** | Headless browser as agent tool. | Drop-in for the `runtime.screenshot` MCP tool slot. Compare with Playwright MCP and chrome-cdp MCP before choosing. |
| **OneCLI** | Credential vault. | Reference for Keychain-backed token model. Probably overkill for solo-dev v1. |
| **Wit** | AST-locking to prevent merge conflicts in parallel agents. | **Important if we ever run multiple agents on the same worktree concurrently** — not in v1, but flag for v2. |

## Recommendations

- **Re-evaluate sage** if CAO becomes a problem. Pure bash + worktree + ACP could replace CAO with smaller dependency surface, at the cost of writing more of the state plumbing ourselves.
- **Adopt agent-browser or Playwright MCP** for the verifier's browser-evidence tool. Don't write our own.
- **Watch Wit** when our concurrency model evolves beyond one-ticket-per-worktree.
- **Watch Aeon** if we end up running the harness inside CI rather than on a Mac.
