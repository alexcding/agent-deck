# ComposioHQ/agent-orchestrator

**One-liner:** Production-ready parallel-agent orchestrator. Each agent gets its own worktree, branch, PR. Routes CI failures and review comments back to agents. Plugin slots for runtime/agent/workspace/tracker/SCM/notifier/terminal.

- **Source:** <https://github.com/ComposioHQ/agent-orchestrator>
- **License:** MIT
- **Maturity:** v0.8.0 (May 2026). 7.1k★ / 1,223 commits / 3,288 tests.
- **Stack:** TypeScript (88.8%).

## What it offers

- Per-agent isolation: worktree + branch + PR per task.
- **Automatic feedback routing:** CI failures and review comments fed back to the agent.
- **Agent-agnostic:** Claude Code, Codex, Aider, Cursor, others.
- **Runtime-agnostic:** tmux (macOS/Linux), ConPTY/process (Windows), Docker.
- **Plugin architecture** with 7 slots:
  - **Runtime** (how to spawn the agent process)
  - **Agent** (which CLI to invoke)
  - **Workspace** (worktree / sandbox)
  - **Tracker** (ticket source: GitHub Issues, Linear, etc.)
  - **SCM** (GitHub, GitLab, etc.)
  - **Notifier** (where to post status)
  - **Terminal** (display / interaction)
- Dashboard for supervision.
- 61 PRs merged; comprehensive docs.

## Pros (for our project)

- **The plugin-slot taxonomy is exactly the abstraction layer we sketched.** Their Runtime/Agent/Workspace/Tracker/SCM/Notifier/Terminal maps almost 1:1 onto our pipeline-stage tool families.
- **MIT, very active, well-tested.** Production credibility we can ride.
- **Already handles CI-fix and review-comment loops** — the PR↔executor↔verifier edges we'd otherwise build.
- **Runtime/agent-agnostic.** We could swap Claude Code ↔ Codex with one plugin swap.
- **TypeScript** — yes, different from our Python plan, but it means a thin Python CLI driving a TypeScript orchestrator over a JSON API is viable.

## Cons (for our project)

- **TypeScript stack.** Our plan was Python. Bridging is awkward; cost: a JSON-RPC or HTTP API layer.
- **Opinionated** about worktrees and the specific plugin slots. Forcing our pipeline into their slots may not fit cleanly.
- **One central orchestrator** is a potential bottleneck at scale (their own admission).
- **Limited human-in-the-loop refinement** beyond notifications.
- **No conflict resolution between concurrent agents** on the same repo (also their admission).

## Verdict

**Evaluate in Phase 0 as a CAO alternative.** This is the project that most closely matches what we were going to build. Concrete spike: implement our "intake → locator → planner" stages on top of their plugin model. If the slots fit, **adopt** instead of CAO. If they don't, fall back to CAO (verdict: adopt).

This is the single most important reassessment from this research round.

## What to evaluate during the spike

1. Can their **Tracker plugin slot** model our intake stage (parse + enrich)?
2. Can we run a **pipeline of stages** in their model, or is it strictly one-agent-per-task?
3. How does their **feedback routing** (CI/review) compose with our verifier stage?
4. How heavy is the **TS↔Python bridge** in practice?

If 1-3 are clean and 4 is acceptable: adopt ComposioHQ instead of CAO.
