# Prior Art — Pros & Cons Files

One file per evaluated source. Each is written from our project's perspective
(build a ticket-to-PR harness on macOS using Claude Code CLI / Codex CLI),
not as a neutral review.

Format per file:
- One-line summary
- License, maturity, last activity (fetched 2026-05-15)
- What it offers
- **Pros** for our project
- **Cons** for our project
- **Verdict** — one of: **adopt**, **cherry-pick**, **watch**, **reference only**, **reject**

## Top of mind reassessments from this research

1. **[composio-agent-orchestrator](composio-agent-orchestrator.md)** is closer to our design
   than CAO. Plugin slots (Runtime / Agent / Workspace / Tracker / SCM / Notifier / Terminal)
   match the abstractions we'd build. **Phase 0 must spike this vs. CAO before
   committing to a substrate.**
2. **[bernstein](bernstein.md)** is the most engineering-disciplined project in
   the catalog — deterministic Python scheduler, HMAC audit chain, signed agent
   cards. Steal patterns liberally.
3. **[open-swe](open-swe.md)**, **[swe-agent](swe-agent.md)**, **[openhands](openhands.md)**
   are the credible competitors. We must benchmark against them on SWE-bench-lite or
   real tickets. If they out-resolve us, our differentiation is too thin.
4. **[vibe-kanban](vibe-kanban.md) sunsetting** is a market signal — 26.3k★
   wasn't enough to sustain a kanban-shaped UI for agents. Don't over-invest
   in UX before the pipeline value is proven.
5. **[goose](goose.md)** is the Linux-Foundation-governed alternative agent
   backend. If Claude Code CLI ever stops being viable, this is the
   replacement candidate.

## Orchestration substrates (primary candidates)

| File | Verdict |
|---|---|
| [composio-agent-orchestrator.md](composio-agent-orchestrator.md) | **evaluate in Phase 0** (potential substitute for CAO) |
| [awslabs-cli-agent-orchestrator.md](awslabs-cli-agent-orchestrator.md) | **adopt** (v1 substrate unless ComposioHQ spike wins) |
| [bernstein.md](bernstein.md) | **strong reference** (deterministic-scheduler discipline + HMAC audit) |
| [claude-code-agent-teams.md](claude-code-agent-teams.md) | **watch** (built-in, experimental) |
| [conductor.md](conductor.md) | **reference only** (closed-source) |
| [acpx.md](acpx.md) | **watch** (ACP alpha; long-term right answer) |
| [ralph-orchestrator.md](ralph-orchestrator.md) | **cherry-pick** (backpressure-gate pattern, Telegram HITL) |
| [claude-flow.md](claude-flow.md) | **reference only** (swarm patterns; alpha despite 51k★) |
| [ccswarm.md](ccswarm.md) | **reject** (incomplete) |
| [agentmanager.md](agentmanager.md) | **cherry-pick** (6-layer kill switch design) |

## Ticket-to-PR competitors (benchmark targets)

| File | Verdict |
|---|---|
| [open-swe.md](open-swe.md) | **reference / benchmark target** (cloud-only) |
| [swe-agent.md](swe-agent.md) | **reference** (ACI design, mini-SWE-agent, SWE-bench discipline) |
| [openhands.md](openhands.md) | **reference / heavyweight alternative** (73.7k★) |
| [remote-swe-agents.md](remote-swe-agents.md) | **reference** (AWS deployment pattern) |

## Backend CLIs / forks

| File | Verdict |
|---|---|
| [codex-headless.md](codex-headless.md) | **cherry-pick if needed** (only if mainline #4219 doesn't land) |
| [just-every-code.md](just-every-code.md) | **reference only** (CDP bridge, consensus pattern) |
| [aider.md](aider.md) | **reference / future alternative backend** |
| [goose.md](goose.md) | **reference / future alternative backend** (LF-governed) |

## Codex-side harnesses

| File | Verdict |
|---|---|
| [my-codex.md](my-codex.md) | **reference only** (Boss meta-orchestrator + Briefing Vault patterns) |
| [codexia.md](codexia.md) | **reference only** (AGPL; UX reference) |

## Claude Code-side harnesses / plugins

| File | Verdict |
|---|---|
| [wshobson-agents.md](wshobson-agents.md) | **cherry-pick** (subagent definitions + workflows) |
| [oh-my-claudecode.md](oh-my-claudecode.md) | **cherry-pick** (plan/prd/exec/verify/fix prompts) |
| [claude-code-by-agents.md](claude-code-by-agents.md) | **reference only** (mentions + OAuth) |

## Generic harnesses & background-loop systems

| File | Verdict |
|---|---|
| [dexto.md](dexto.md) | **reject** (Elastic License) |
| [openharness.md](openharness.md) | **reference only** (academic framework, different layer) |
| [aeon.md](aeon.md) | **reference for background-maintenance loop** (cron-+-skill on GHA) |

## UX / kanban references

| File | Verdict |
|---|---|
| [vibe-kanban.md](vibe-kanban.md) | **reference + cautionary tale** (sunsetting) |

## Adjacent ecosystem (not deeply evaluated)

See [ecosystem.md](ecosystem.md) — orchestrators surfaced in
awesome-cli-coding-agents and andyrewlee/awesome-agent-orchestrators that
weren't worth a full file (sage, claude-squad, Wit, sortie, symphony, gnap,
orc, scion, dorothy, parallel-code, amux, jean, ralphy, toryo, Dex, lalph,
wreckit, etc.).

## What changed this round

- **27 evaluated projects, up from 13.**
- New verdict layer: "evaluate in Phase 0" for ComposioHQ/agent-orchestrator.
- Three SWE-agent-family projects added (open-swe, swe-agent, remote-swe-agents).
- The cautionary tale (vibe-kanban) is the most important UX-shape lesson.
- Confirmed the "deterministic scheduler, LLM does work, not coordination"
  discipline from Bernstein matches our research-doc principle.
