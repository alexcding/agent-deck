# acpx / Agent Client Protocol (ACP)

**One-liner:** Headless CLI client for the Agent Client Protocol — structured JSON IPC between agents instead of PTY scraping.

- **Source:** <https://github.com/openclaw/acpx>
- **License:** MIT
- **Maturity:** Alpha. v0.8.0 (May 2026). README warns of breaking changes.

## What it offers

- Background agents over stdin/stdout speaking ACP (typed messages: thinking, tool calls, diffs, auth handshakes, session lifecycle).
- Built-in adapters for ~15 coding agents (Claude Code via `claude-agent-acp`, Codex via `codex-acp`, Gemini, Copilot, Cursor, etc.).
- Persistent multi-turn sessions across invocations.
- Prompt queueing, named workstreams, cooperative cancel (`session/cancel` instead of SIGKILL).
- `--no-wait` fire-and-forget.

## Pros (for our project)

- **Structured outputs.** No regex on terminal scrollback to extract a plan or a tool-call. JSON envelopes match our state-dir artifact model directly.
- **Multi-turn sessions** match our per-stage executor that commits N times.
- **Cooperative cancellation** matters for `deck kill <ticket-id>`.
- **Same protocol across backends.** If we ever move from Claude Code to Codex or Gemini for a stage, no integration work — just a different adapter.
- **MIT license**, can fork.

## Cons (for our project)

- **Alpha.** API churn is expected. We'd ship on shifting ground.
- **Ecosystem support uneven.** Each agent ships its own ACP adapter; coverage of the full spec varies.
- **Routing model** (walks git roots) is opinionated; cross-repo and detached-HEAD edge cases mentioned as limitations.
- **Adds a protocol layer** between us and the agent. CAO does its job today with tmux/MCP; adding ACP buys cleaner IPC but doubles the moving parts.
- **No web UI / dashboard.** Pure CLI.

## Verdict

**Watch.** v1 runs on CAO (tmux/MCP). Re-evaluate when ACP hits 1.0 and Claude Code + Codex both ship stable ACP adapters in their official trees. ACP is the long-term right answer; CAO is the right answer today.

## Migration path (when revisited)

- Replace CAO's MCP routing with ACP sessions.
- Keep CAO's tmux as a *human-attach* surface for debugging; not as the transport.
- Stage runners become ACP clients; their JSON output goes straight to state-dir artifacts.
