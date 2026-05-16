# Aider

**One-liner:** Terminal pair-programming agent, multi-LLM, git-native (auto-commits with generated messages). One of the most popular open coding agents.

- **Source:** <https://github.com/Aider-AI/aider>
- **License:** Apache-2.0
- **Maturity:** Very mature. v0.86.0. 44.9k★ / 13k+ commits.
- **Stack:** Python (80%).

## What it offers

- Multi-provider: Claude 3.7 Sonnet, DeepSeek R1/V3, OpenAI o-series, GPT-4o, plus local models.
- Auto-commits per edit with LLM-generated commit messages.
- Repo-map: builds a map of the codebase for context.
- Watch mode for IDE integration.
- Apache-2.0.

## Pros (for our project)

- **Python ecosystem.** Could be embedded as a library — `aider.coders.Coder` is accessible.
- **Provider-agnostic.** If we want a multi-LLM backend without bespoke per-provider integration, Aider already did it.
- **Auto-commit + commit-message generation** is a solved sub-problem we don't have to redo.
- **Repo-map** is a strong locator-stage primitive.

## Cons (for our project)

- **Designed for interactive pair-programming**, not unattended ticket work. Headless / scripted mode is not the headline feature.
- **No real plan-execute-verify pipeline.** It's "edit + test + commit," not "plan → multi-step execute → verify."
- **Different abstraction.** Aider is the agent; Claude Code is the agent. Same layer. Picking it means *replacing* the backend, not adding orchestration.

## Verdict

**Reference / future alternative backend.** Don't use for v1 (Claude Code CLI is the primary). If we ever need a Python-embeddable agent (e.g. for a CI integration where shelling out to Claude Code is awkward), Aider is the right answer.

## What to steal

- **Repo-map** as a locator-stage tool: pre-built repo map, indexed by symbol, fed to the planner.
- **Auto-generated commit messages** in our executor's per-step commit.
