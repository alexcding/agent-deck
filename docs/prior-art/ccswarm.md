# ccswarm (nwiizo)

**One-liner:** Rust framework for orchestrating Claude Code CLI across specialized agent roles (frontend, backend, DevOps, QA) with git-worktree isolation.

- **Source:** <https://github.com/nwiizo/ccswarm>
- **License:** MIT
- **Maturity:** v0.4.3. Mixed implementation status per their README.
- **Stack:** Rust (99.5%).

## What it offers

- Native PTY session management (no tmux dependency).
- Git worktree isolation.
- Real-time TUI monitoring.
- Template system with variable substitution.
- Specialized agent roles.

## Pros (for our project)

- **PTY without tmux** is interesting — if we wanted to avoid the tmux 3.3+ requirement on macOS, this approach is a reference.
- **Rust** gives them a fast, single-binary distribution.
- **Real-time TUI** is a nicer-than-CAO supervision surface for solo dev.

## Cons (for our project)

- **Incomplete.** Their README admits "start command exits immediately" and "ParallelExecutor framework exists but isn't wired to core orchestrator."
- **Stub-only ACP integration.**
- **macOS/Linux only.** Same as us, but no Windows is documented as a gap.
- **Rust** is a separate ecosystem; we'd struggle to extend.
- **Solo maintainer, early dev** — risk profile worse than CAO.

## Verdict

**Reject for v1.** Revisit if they reach a stable 1.0 and the parallel-executor wiring lands. Their PTY-without-tmux approach is the most interesting differentiator worth watching.
