# OpenHarness (HKUDS)

**One-liner:** Open-source Python framework for building AI agents — wraps LLM + tools + skills + memory + permission system. "Ohmo" personal-agent included.

- **Source:** <https://github.com/HKUDS/OpenHarness>
- **License:** MIT
- **Maturity:** v0.1.9 (May 2026), 12.6k★, 114 passing tests. Young but active.

## What it offers

- Python framework wrapping LLM with 43+ tools (file I/O, shell, web search, MCP).
- Skills system (on-demand markdown knowledge).
- Multi-agent coordination, subagent spawning, task management.
- Multi-level permission framework.
- Persistent memory across sessions.
- Multi-provider: Anthropic, OpenAI-compat, Moonshot/Kimi, Copilot, Ollama, 8+ more.
- MCP HTTP transport, auto-compaction, auth manager.
- Compatible with `anthropics/skills` and Claude Code plugins.
- "Ohmo" — built-in personal agent for chat platforms.

## Pros (for our project)

- **MIT** + Python — same language as our planned harness, easy to pull pieces.
- **Auto-compaction & memory** are non-trivial features they've already solved.
- **Skills-compatible with Claude Code's format** — reusable artifacts across systems.
- **Built-in MCP HTTP transport** — could be our `harness MCP server` foundation.
- **Permissions framework** matches our "least-privilege tool budget" design.

## Cons (for our project)

- **v0.1.x.** Pre-1.0; expect breaking changes.
- **Big surface area; not a substrate.** It *is* a harness; building our harness *on* their harness is double-wrapping.
- **Doesn't orchestrate CLI agents** the way CAO does — it runs the agent loop itself (LLM calls + tools).
- **Different abstraction.** We orchestrate *Claude Code CLI as a black box*; they replace it with their own loop. Mixing both is incoherent.

## Verdict

**Reference only.** They're solving the layer below us (be-the-agent), we're solving the layer above (drive-the-agent-CLI). The two only collide if we ever decide to drop Claude Code CLI and run our own LLM loop — at which point OpenHarness is the first place to look.

Until then, treat as: read their permission system and skills loader for ideas, don't import.
