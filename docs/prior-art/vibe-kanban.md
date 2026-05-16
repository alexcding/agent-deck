# vibe-kanban (BloopAI) — **SUNSETTING**

**One-liner:** Kanban UI over coding agents with branch/terminal/dev-server access per card. 26.3k★. **Officially sunsetting** as of May 2026.

- **Source:** <https://github.com/BloopAI/vibe-kanban>
- **License:** Apache-2.0
- **Maturity:** 284 releases, 26.3k★. Project is winding down.
- **Stack:** Rust (50%) + TypeScript (46%).

## What it offers (was offering)

- Kanban-style UI for queuing and tracking agent work.
- Per-card workspace: agent runs with branch, terminal, dev server.
- Inline diff review with comments.
- Built-in browser preview with DevTools + device emulation.
- 10+ agent backends (Claude Code, Gemini CLI, Copilot, etc.).
- Docker self-host option.

## Pros (for our project)

- **Even sunsetting, this is a valuable UX reference.** Their workflow is the same as ours.
- **Per-card workspace with dev-server access** is a strong UX pattern for the verifier stage.
- **Inline diff review** as the central human surface.

## Cons (for our project)

- **The project is sunsetting.** That's the most important signal here.
- **No future maintenance.** Forking is the only adoption path, and the codebase is Rust+TS.

## Verdict

**Reference only**, with a *very important meta-lesson*: 26k★ on a kanban-over-agents tool wasn't enough. The market signal is that **kanban-shaped UI may not be the durable shape for this domain.**

This pushes our Phase 3 status app away from kanban and toward something closer to a `git log` / activity-feed model — or a status dashboard like CAO's, not a card board.

## Meta-lessons

1. **Star count is a vanity metric.** 26.3k★ projects shut down. Build for need, not popularity.
2. **Don't over-invest in UX surface** before the pipeline value is proven. vibe-kanban arguably did the UI first and the pipeline-completeness second.
3. **Sunset announcements are gold.** Their post-mortem (if they write one) will tell us what really went wrong in this market.

Recommendation: when our Phase 3 UI lands, check whether vibe-kanban posted a retro. If they did, read it before designing.
