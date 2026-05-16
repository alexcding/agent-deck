# OpenHands (formerly OpenDevin)

**One-liner:** Multi-mode (SDK/CLI/GUI/Cloud/Enterprise) AI software-engineer platform. **73.7k★** — one of the largest open agent projects.

- **Source:** <https://github.com/All-Hands-AI/OpenHands>
- **License:** MIT core; enterprise directory source-available with paid license.
- **Maturity:** Very high. 6,730+ commits. Adopted by major companies per their README.
- **Stack:** Python + React.

## What it offers

- **SDK:** composable Python library; define agents locally or at scale.
- **CLI:** terminal entry point.
- **Local GUI:** desktop app with REST API + React frontend.
- **Cloud:** hosted version with GitHub/GitLab auth.
- **Enterprise:** self-hosted Kubernetes with VPC isolation.
- Slack / Jira / Linear integrations.
- Multi-user collaboration + RBAC (in enterprise).
- Eval infra and benchmarks built in.

## Pros (for our project)

- **The SDK is the most interesting layer for us.** Python-embeddable agent loop with sandbox abstraction.
- **Production-grade integrations** for tickets (Jira, Linear) — saves us writing adapters.
- **Sandbox abstraction** mirrors Open SWE's. Useful pattern.
- **Eval infra** is rare in this space.

## Cons (for our project)

- **Massive surface area.** Hard to embed; easy to inherit complexity.
- **Sandbox-centric.** Built around Docker / cloud sandboxes; running on a Mac with a local worktree isn't their primary mode.
- **Enterprise features are licensed.** Mixed-license repo invites confusion.
- **Same-layer as Claude Code CLI** — adopting OpenHands means dropping Claude Code, not adding orchestration on top.

## Verdict

**Reference / heavyweight alternative.** Don't use for v1. The project's scale (73.7k★, major-company adoption) makes it the most credible threat to "yet another harness" projects — if our work isn't differentiating against OpenHands, we should reconsider.

Differentiation angle: **OpenHands is sandbox-cloud-first**; we are **Mac-local-first with strict taste-invariant enforcement**. Different shape, but the user has to know they could pick OpenHands instead.

## What to steal

- **Ticket integrations (Jira, Linear)** — read their adapters as reference.
- **Eval infra pattern.** We need our own SWE-bench-like harness for measuring resolution rate; OpenHands has done this work.
- **SDK design** (composable Python agent loop) — if we ever drop Claude Code CLI for an embedded agent, this is the reference.
