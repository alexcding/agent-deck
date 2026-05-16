# Claude Code Agent Teams (built-in)

**One-liner:** Anthropic's native multi-agent feature: one Claude Code lead, multiple teammates, shared task list, mailbox messaging. **Experimental, opt-in.**

- **Source:** <https://code.claude.com/docs/en/agent-teams>
- **License:** Part of Claude Code (proprietary client; usage under Anthropic terms).
- **Maturity:** Experimental. Requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Needs Claude Code v2.1.32+.

## What it offers

- One lead session spawns teammates; each teammate has its own context window.
- Shared task list with self-claim, file locking, dependency-aware unblock.
- Mailbox messaging between teammates (not only lead-driven).
- Two display modes: in-process (any terminal) or split panes (tmux / iTerm2).
- Plan-approval mode: teammate stays read-only until lead approves the plan.
- Hooks: `TeammateIdle`, `TaskCreated`, `TaskCompleted` — exit code 2 to block/feedback.
- Teammates can reference subagent definitions for role reuse.
- Team config & tasks live under `~/.claude/teams/<team>/` and `~/.claude/tasks/<team>/`.

## Pros (for our project)

- **Zero extra dependency.** No CAO, no tmux server (split-pane mode does want tmux but in-process doesn't).
- **Native Claude Code semantics.** Permissions, settings layering, hooks all just work.
- **Plan-approval hook is exactly our planner gate.** `TaskCompleted` exit-2 maps cleanly to verifier failures.
- **File-locked task list** is durable, which our pipeline needs.
- **Plays nicely with `~/.claude/settings.json` taste invariants** — same constraint layer for everyone.

## Cons (for our project)

- **Experimental flag.** Anthropic can change semantics any release. Hard to build on if we want production reliability.
- **No session resumption with in-process teammates.** Lead can't reattach to running teammates after `/resume`; teammates orphan. Severe for a long-running ticket pipeline.
- **One team per lead, no nested teams.** Our 6-stage pipeline likely needs nested or sequential teams; this caps us.
- **Lead is fixed for the team's lifetime.** Can't promote/transfer leadership — awkward for unattended runs.
- **Permissions set at spawn only.** Can't enforce per-stage tool budgets at spawn time the way CAO's profiles do.
- **No HTTP API.** Hard to wire to a `launchd` job or to a SwiftUI status app.
- **Token cost is real.** Each teammate is a separate Claude instance.
- **Lead may shut down team early or start working itself** instead of delegating — documented failure mode.

## Verdict

**Watch.** Phase 0 spike to confirm whether this can do steps 7.1–7.6 without CAO; expectation is **no** because of session-resume and one-team-per-lead constraints. Revisit when it exits experimental and gains nested teams + persistent in-process teammates.

If it ever ships those features, we should re-evaluate whether CAO is still needed.

## Concrete integration ideas (if revisited)

- Use Agent Teams *inside* one CAO worker: CAO orchestrates the pipeline; one stage's worker is a Claude Code team for parallel research/planning.
- Use the hooks layer regardless of orchestration: `TaskCompleted` is a clean place to gate "step done" on lint+typecheck.
