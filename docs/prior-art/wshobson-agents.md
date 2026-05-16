# wshobson/agents

**One-liner:** 80 Claude Code plugins / 185 specialized agents / 153 skills / 16 workflow orchestrators — modular, MIT, very large.

- **Source:** <https://github.com/wshobson/agents>
- **License:** MIT
- **Maturity:** Production-active. 35.5k★ / 3.9k forks / 381 commits. Recently updated for Opus 4.7 / Sonnet 4.6 / Haiku 4.5.

## What it offers

- Claude Code plugin ecosystem: install only the plugins you need; each plugin loads its own agents/commands.
- Pre-built workflow orchestrators (full-stack dev, security audit, ML pipeline, incident response).
- PluginEval framework for evaluating plugin quality.
- Gemini CLI extension + Agent Teams plugin.
- Three-tier model strategy (cost/capability).

## Pros (for our project)

- **Drop-in subagent definitions** that we can reuse verbatim for stages (security-reviewer, test-runner, etc.).
- **Workflow orchestrators are exactly the shape we need** for things like "incident-response-plan" — useful as ticket templates.
- **MIT, modular.** No license drama; pull only what we need.
- **Battle-tested** — 35k★ means many people have hit edge cases first.
- **Agent Teams plugin** is interesting because it ports their model to Claude Code's native team feature.

## Cons (for our project)

- **Big inventory.** Easy to over-install and pay token costs we don't need.
- **Tightly coupled to Claude Code.** Codex backend won't see these.
- **No orchestration substrate** — these are plugins/agents, not a pipeline runner. We still need CAO.
- **Single maintainer** (William Shobson). Healthy now; vendor risk in 2-3 years if life happens.

## Verdict

**Cherry-pick.** Install the specific plugins our stages map onto:

- `security-reviewer` → planner risk classifier input.
- `test-runner` → executor's per-step test hook.
- `incident-response` workflow orchestrator → ticket template for ops-incident-shaped tickets.

Pin commit SHAs in our `.harness/runtime.yml` so updates are explicit. Treat the rest as a library to browse, not a default install.
