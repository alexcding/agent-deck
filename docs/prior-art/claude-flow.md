# claude-flow (recently renamed "Ruflo")

**One-liner:** Hive-mind multi-agent platform for Claude Code: swarms with hierarchical/mesh topologies, neural-pattern self-learning, 100+ specialized agents.

- **Source:** <https://github.com/ruvnet/claude-flow>
- **License:** MIT
- **Maturity:** v3.7.0-**alpha**. 51.5k★ / 6,458 commits / 1,483 releases.
- **Stack:** TypeScript primarily.

## What it offers

- Swarm coordination: hierarchical + mesh topologies with consensus.
- SONA neural patterns; trajectory learning from successful tasks.
- HNSW-indexed AgentDB vector memory.
- 12 auto-triggered background agents (audit, optimization, test gen).
- 100+ specialized agents.
- Federation for cross-org collaboration.
- 32 native plugins.
- Two install modes: Claude Code plugin (slash commands) or full CLI install with MCP server.

## Pros (for our project)

- **Mature swarm-coordination patterns** — if we ever scale past 1 agent / 1 ticket, this is the reference for hierarchical+mesh topologies.
- **Background-agent pattern** matches our research-doc §3.5 cleanup loop.
- **Trajectory learning from successful tasks** maps onto our cross-ticket-lessons file.
- **MIT.**

## Cons (for our project)

- **v3.7.0-alpha despite 51.5k stars.** Star count ≠ stability. Treat with caution.
- **Steep learning curve despite automation claims** — their own README acknowledges this.
- **"Hive-mind / neural patterns / SONA" framing** smells like overdesign. Our pipeline is 6 stages; we don't need swarm theory.
- **TypeScript-heavy.** Python harness + TS swarm = bridge work.
- **Workspace pollution.** `.claude/` and `.claude-flow/` directories proliferate.

## Verdict

**Reference for swarm patterns; not adopted.** The 51.5k★ deserves a look, but the alpha status + complexity + framing suggest we don't want to ride it. Read their plugin architecture and background-agent definitions; ignore the swarm coordination unless we ever need parallel agents on the same ticket (we don't, v1).
