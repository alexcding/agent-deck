# just-every/code ("Every Code")

**One-liner:** Codex CLI fork in Rust with multi-provider orchestration, CDP browser, consensus/race agent commands.

- **Source:** <https://github.com/just-every/code>
- **License:** Apache-2.0
- **Maturity:** Very active. v0.6.98 (May 2026). 383 releases, 229 forks, 3.8k★.

## What it offers

- Multi-provider: OpenAI, Claude, Gemini, Qwen, DeepSeek; ChatGPT Plus auth + API keys.
- Browser tooling: Chrome DevTools Protocol + internal headless browser, "Code Bridge" Sentry-style local bridge for runtime errors/console.
- Multi-agent commands: `/plan` (consensus across models), `/solve` (race), `/code` (consensus + worktree), `/auto` (long-running self-healing).
- Auto Review: background ghost-commit watcher.
- Sandbox modes (read-only, workspace-write) + approval policies.
- MCP support.

## Pros (for our project)

- **Browser/runtime evidence layer is already built** — close to what we want for the verifier stage (research doc §3.2 runtime legibility).
- **Multi-provider out of the box.** If we ever want planner cross-checking we get it for free.
- **`/auto` long-running self-healing** is conceptually our executor stage.
- **Apache-2.0**, forkable.
- **Active maintenance** (frequent releases).

## Cons (for our project)

- **Codex-centric.** Built around Codex's UX patterns and TUI, not a clean library.
- **Big surface area.** 383 releases means it's its own project, not a substrate we can ride.
- **Node.js 20+ dependency** — yet another runtime alongside our Python.
- **Tight coupling between agent, UI, and orchestration.** Hard to use just the orchestrator pieces.
- **Same upstream stability concerns as Codex** (provider terms, API changes).
- **Not affiliated with OpenAI** — explicit disclaimer; future OpenAI changes can break it.

## Verdict

**Reference only.** Mine for ideas (CDP bridge, consensus pattern, ghost-commit watcher), but don't depend on. Our verifier should expose the same runtime evidence (logs, metrics, screenshots) as a separate MCP server, not via this fork.

## Ideas worth borrowing

- **CDP MCP server.** Reuse their approach for our `runtime.screenshot` / `runtime.cdp_eval` tools.
- **Consensus on plans.** Run the planner twice on different models, diff the plans; high disagreement → bump risk class.
- **Ghost-commit watcher.** Background diff-classifier that flags churned code for cleanup loop.
