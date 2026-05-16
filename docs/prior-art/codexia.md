# Codexia (milisp)

**One-liner:** Tauri desktop app for Codex CLI + Claude Code with scheduler, worktrees, headless remote-control web server, MCP/skills marketplaces.

- **Source:** <https://github.com/milisp/codexia>
- **License:** Dual: AGPL-3.0 / commercial.
- **Maturity:** v0.29.0, 51 releases, 1,250+ commits, 680★. macOS / Linux / Windows.

## What it offers

- React + TypeScript + Zustand + shadcn frontend; Tauri v2 + Rust backend.
- Headless Axum web server for remote automation.
- Task scheduler for recurring agent jobs.
- Built-in git worktree management.
- IDE editor + prompt notepad.
- MCP server + skills marketplaces.
- Data preview (PDF/XLSX/CSV).
- Themes, analytics.

## Pros (for our project)

- **UX reference for our Phase 3 SwiftUI menu-bar app.** Especially the worktree browser and scheduler views.
- **Headless web server pattern** is the right shape for our `deck`'s future remote-control surface.
- **macOS install via Homebrew** — quality-of-life bar for our distribution.

## Cons (for our project)

- **AGPL-3.0 is a non-starter** for any code we'd embed. Commercial license is an option, but introduces vendor relationship.
- **Tauri/Rust desktop app** — not a library or substrate.
- **Optionality is its product.** It's a UX shell over Codex + Claude Code, not a pipeline.
- **Requires both CLIs installed** — fine; same constraint we have.
- **Single maintainer** — vendor risk.

## Verdict

**Reference only.** Don't depend on; absolutely don't copy code (AGPL viral concern). Use as a UI/UX bar for our own future status app.

## Ideas worth borrowing

- **Worktree browser as a first-class view** — once we have N tickets in flight, the user wants to see the worktree list with status badges.
- **Scheduler tab** — `launchd`-backed view of upcoming/recurring runs.
- **Per-ticket prompt notepad** — append to our `progress.md` from a UI input.
