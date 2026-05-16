# oh-my-claudecode (Yeachan-Heo) — "OMC"

**One-liner:** Plugin/CLI that enhances Claude Code Agent Teams with `team-plan → team-prd → team-exec → team-verify → team-fix` pipeline + Codex/Gemini side-cars + cost-routing.

- **Source:** <https://github.com/yeachan-heo/oh-my-claudecode>
- **License:** MIT
- **Maturity:** v4.14.0, 226 releases, 34k★. Production.
- **Install:** `npm i -g oh-my-claude-sisyphus` or Claude Code marketplace plugin.

## What it offers

- A staged pipeline (`plan → prd → exec → verify → fix`) that maps **1:1 onto our six pipeline stages**.
- 19 agent types; tmux workers for Codex / Gemini panes for parallelism.
- Smart model routing (Haiku for simple tasks → claimed 30–50% token savings).
- Auto-skill extraction (pulls reusable debug patterns out of completed work).
- Notifier integrations: Telegram, Discord, Slack.
- OpenClaw gateway support (ACP-adjacent).

## Pros (for our project)

- **Pipeline shape matches ours.** This is the strongest "look someone already did the pipeline" signal in the prior art.
- **MIT, plugin-shaped.** We can study the prompts and routing logic.
- **Cost-routing** is a real concern we'll hit; their Haiku-for-simple pattern is borrowable.
- **Auto-skill extraction** dovetails with our cross-ticket-lessons file (`harness-research.md §7 q7`).
- **Loop-on-verify-fail** is exactly what we want from the executor↔verifier edge.

## Cons (for our project)

- **Built on Claude Code Agent Teams.** Inherits its experimental-flag warnings.
- **Requires tmux** + optional Codex/Gemini CLIs — same as us, but worth flagging.
- **34k★ but single maintainer** — popular ≠ safe.
- **Package naming confusion** (repo vs npm name) is a smell about packaging discipline.
- **"19 agent types" is sprawl** — same anti-pattern as my-codex.
- **TypeScript/Node ecosystem.** Our harness is Python; bridging is awkward.

## Verdict

**Cherry-pick.** Read their prompts for each pipeline stage; they've already empirically tuned what works. Specifically:

1. **Steal the `team-prd` stage prompt** — our planner step. Their PRD format is likely better than what we'd write from scratch.
2. **Steal the `team-fix` loop semantics** — when verifier fails, what gets passed back to executor.
3. **Auto-skill extraction** as a Phase 3 background-maintenance job (research doc §3.5 GC loop).

Don't depend on their package; we're a different language and a different orchestration substrate.
