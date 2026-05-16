# Aeon (aaronjmars)

**One-liner:** Configure-once, walk-away autonomous agent running on **GitHub Actions** with 90+ skills. Cron tick → match skill in `aeon.yml` → Claude Code runs it → commit output → notify.

- **Source:** <https://github.com/aaronjmars/aeon>
- **License:** MIT
- **Maturity:** Active.

## What it offers

- YAML-configured (`aeon.yml`) with skills + schedules.
- 90+ pre-built skills: deep research, PR review, market monitoring, Vercel deploys, RSS digest, HN digest, paper digest, github-monitor, github-issues, etc.
- Runs entirely on GitHub Actions (no server, no Mac).
- Self-scoring of outputs; degradation detection; auto-patches failing skills.
- Commits outputs back to the repo; notifies via configured channels.
- 6 starter templates: crypto tracker, research digest, code reviewer, social monitor, deploy watcher, community manager.

## Pros (for our project)

- **GHA-as-runtime** is the most-server-less deployment model we could ask for. Useful pattern even if we don't adopt it.
- **Skill format is shareable with Claude Code** — composable.
- **Self-scoring + degradation detection** is a real cleanup-loop instance (research doc §3.5 GC).
- **MIT.**

## Cons (for our project)

- **Periodic-task model, not pipeline.** Aeon's unit of work is a skill firing on cron; ours is a ticket flowing through stages. Different shape.
- **Lock-in to GitHub Actions.** No local-Mac story.
- **No real verifier stage.** Skills self-score, which is exactly what our research doc warns against (§2.5 verification ≠ self-verification).

## Verdict

**Reference for background-maintenance loop.** Aeon's mode of operation maps onto our `harness-research.md §3.5` cleanup loop (stale-doc scanner, drift scanner, etc.). Steal the cron-+-skill pattern for the harness's *background-maintenance agent*, not for the main ticket pipeline.

## What to steal

- **Cron-+-skill pattern** for background maintenance:
  - stale-doc scanner: weekly
  - drift scanner: weekly
  - flaky-test tracker: daily
  - repeated-failure classifier: daily
- **`aeon.yml`-style schedule + skill manifest** for our `.harness/maintenance.yml`.
