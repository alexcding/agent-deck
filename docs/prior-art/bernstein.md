# Bernstein (chernistry)

**One-liner:** **Deterministic Python scheduler** (no LLM in the coordination loop) orchestrating 44 CLI coding agents in parallel worktrees. HMAC-SHA256 audit chain, signed agent cards, per-artifact lineage.

- **Source:** <https://github.com/chernistry/bernstein>
- **License:** Apache 2.0
- **Maturity:** 361★ / 37 forks / ~3,769 PyPI downloads/day. Solo-maintained.

## What it offers

- One initial LLM call decomposes the goal into tasks. Everything after is deterministic Python: spawning, verification, merging, retries.
- 44 CLI agent adapters.
- Git worktree isolation.
- **HMAC-SHA256 audit chain (RFC 2104)** — tamper-evident logging.
- **Signed agent cards** via detached JWS (RFC 7515) with Ed25519 keys.
- Per-artifact lineage with customer-key signing.
- Quality gates: lint, typecheck, PII scan.
- MCP server mode for editor integration.
- Optional Cloudflare Workers execution.
- On-prem / air-gap deployment profiles.

## Pros (for our project)

- **"Deterministic scheduler, LLM does work, not coordination"** is a discipline we should adopt. Aligns with `harness-research.md §4.1.2` ("determinism owns the floor").
- **HMAC-chained audit log** is the right answer for compliance-shaped use cases. Even outside compliance, a tamper-evident log is hard to argue against.
- **44 adapters** is exhaustive coverage; their adapter pattern is reusable.
- **Apache 2.0.**
- **Python** — same language as our planned harness; library-level reuse is possible.
- **PII scan as a quality gate** is a great default we should copy.

## Cons (for our project)

- **Solo maintainer.** Project-continuity risk; can't get an SLA.
- **Heavy for solo-dev use** — audit chain + signing + per-artifact lineage is overkill for the v1 use case.
- **Cloudflare-Workers integration** isn't a fit for our local-Mac story.
- **Different abstraction.** Bernstein orchestrates "tasks → agents"; we want a 6-stage pipeline. The fit isn't quite right.

## Verdict

**Strong reference; pull specific patterns.** Don't depend on. Specifically:

1. **HMAC audit chain.** Implement a lighter version: each `events.jsonl` line carries `prev_hash + hash(content) → next_hash`. Cheap, gives us tamper-evidence.
2. **Deterministic scheduler discipline.** The LLM writes code; *we* write the orchestration. No LLM judging "is the verifier done."
3. **PII scan gate.** Add to executor's per-step gate.
4. **Adapter pattern for backends.** Their 44-adapter coverage proves the abstraction.

This is the most engineering-disciplined project I've seen in the catalog.
