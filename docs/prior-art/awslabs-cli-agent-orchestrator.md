# awslabs/cli-agent-orchestrator (CAO)

**One-liner:** Hierarchical supervisor/worker for CLI coding agents via tmux + MCP, 7 backends, localhost web UI.

- **Source:** <https://github.com/awslabs/cli-agent-orchestrator>
- **License:** Apache-2.0
- **Maturity:** Production-active. v2.1.1 (2026-04-28). 583★ / 102 forks / 137 commits on main.
- **Install:** `uv tool install git+https://github.com/awslabs/cli-agent-orchestrator.git@main`

## What it offers

- Three orchestration primitives: `handoff` (sync), `assign` (async), `send_message` (inbox).
- Per-agent isolated tmux session with a unique `CAO_TERMINAL_ID`.
- Local HTTP server at `localhost:9889` routes MCP tool calls between agents.
- Web dashboard, session restore, cron-scheduled flows, plugins, skills.
- Seven CLI backends: Kiro, Claude Code, Codex, Gemini, Kimi, Copilot, Q.
- Cross-provider mixing (supervisor on one model, workers on others).
- Profiles declare `role` and `allowedTools`; CAO translates per provider.

## Pros (for our project)

- **Does what we need today.** Supervisor → worker, tool restrictions, cross-provider, audit logs — all the orchestration mechanics we'd otherwise build.
- **Apache-2.0, AWS-backed.** Permissive license; less governance risk than a single-maintainer repo.
- **tmux + PTY means human can attach** mid-ticket and steer (`tmux attach`). Important for the loop-back stages where verification fails.
- **Persistent terminal logs** in `~/.cao/logs/terminal/` give us an audit trail per stage.
- **MCP-native** matches our plan to expose harness tools via MCP.
- **Flows** (cron-scheduled sessions) cover a slice of `launchd` use without us writing it.
- **Cross-platform** (Linux + macOS); tmux availability is the only host constraint.

## Cons (for our project)

- **Localhost-only by design.** Fine for v1; non-trivial to add auth for multi-user / remote later.
- **Tool restriction enforcement is uneven** (only 5 of 7 backends have hard enforcement). Claude Code is in the good 5, so this barely matters for us in v1.
- **Tmux 3.3+ required.** macOS ships older; users must `brew install tmux`. Captured in `deck doctor`.
- **OpenCode integration uses polling fallback.** Not a backend we use.
- **Terminal auto-delete after handoff** complicates debug; mitigated by persistent logs.
- **One abstraction more between us and the backend** — bugs can live in CAO. Need to pin versions and have a "drop CAO" exit plan.

## Verdict

**Adopt** as the v1 runtime substrate. Pin to a known-good tag; thin adapter layer in our code so we can fork or drop if CAO stalls. The "thin orchestrator we'd write" is essentially CAO; reusing it saves 4–6 weeks of work and we still own the ticket-to-PR pipeline on top.

## Risks to monitor

- Active development means moving APIs; watch their releases.
- AWS-Labs projects can get archived. Have a fork path ready.
- If they pivot toward Kiro-only enforcement, our Claude Code support could regress.
