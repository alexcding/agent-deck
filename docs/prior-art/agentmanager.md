# AgentManager (simonstaton)

**One-liner:** Human-on-the-loop platform for running up to 100 concurrent Claude Code CLI agents with a 6-layer kill switch, cost tracking, inter-agent messaging.

- **Source:** <https://github.com/simonstaton/AgentManager>
- **License:** MIT
- **Maturity:** Early. 22★ / 210 commits / 56 open issues.
- **Stack:** Docker + Express + Next.js. Optional Google Cloud Run + Terraform.

## What it offers

- Up to 100 concurrent agents in isolated workspaces.
- **6-layer kill switch:** process termination → token rotation → remote GCS kill.
- Real-time streaming UI: agent terminals, costs, agent-tree topology.
- Inter-agent message bus.
- Git worktree GC.
- Per-agent / per-model cost tracking.
- Pause/resume.

## Pros (for our project)

- **The kill switch is the headline.** README says it was born from a real incident — that's exactly the kind of hard-won lesson worth copying. Our `deck kill <ticket-id>` should be designed with this depth in mind.
- **Cost tracking per agent** is a metric we don't yet have in our plan; should add.
- **Agent-tree topology UI** is the right view when 5+ tickets are in flight.

## Cons (for our project)

- **Docker-only.** Heavy for a Mac-local v1.
- **Google Cloud Run for production deploy.** Vendor-locked.
- **Early (22★)** — small community.
- **Kill switch is platform-level**, can't undo merged PRs or revoke external tokens (their own admission). Our harness has the same fundamental limit.

## Verdict

**Reference.** Don't depend on. Steal:

1. **The 6-layer kill-switch model**: process → token rotate → remote-state purge. We should design `deck kill` with the same layers from day 1.
2. **Per-agent cost tracking** as a first-class metric. Add to our metrics table in `harness-research.md §6`.
3. **Agent-tree UI** for our future status app.

The lesson their incident-born kill switch teaches: **expect to need to kill an agent, fast, with conviction.** Build for it before you need it.
