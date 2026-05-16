# SWE-agent (Princeton)

**One-liner:** Academic origin of the "LM takes a GitHub issue and produces a fix" pattern. Introduced the **Agent-Computer Interface (ACI)**. NeurIPS 2024. SOTA on SWE-bench among open-source.

- **Source:** <https://github.com/SWE-agent/SWE-agent>
- **License:** MIT
- **Maturity:** 19.2k★ / 2,158 commits. Production-ready as research-grade software.

## What it offers

- Single YAML configures the entire agent.
- ACI design: LM-friendly tool surface (smaller, sharper than raw shell).
- Maximal-agency philosophy: the LM drives, the harness is the skin.
- SOTA on SWE-bench verified + full with Claude 3.7 (Feb 2025).
- Mini-SWE-agent variant: 65% accuracy, minimal code complexity — a stripped-down reference impl.
- Dual-purpose: bug-fixing, security audits, competitive coding.

## Pros (for our project)

- **The original ACI insight** — that LM-facing tools should be designed *for an LM*, not borrowed from human CLI — is foundational. We should consciously design our MCP tool surface this way.
- **YAML-as-agent-config** is a clean pattern; cf. Dexto and Aeon doing the same.
- **Mini-SWE-agent** is a great teaching reference for what minimum-viable looks like.
- **MIT.**

## Cons (for our project)

- **Research project**, not a production harness. Eval-loop and benchmark plumbing dominate the codebase.
- **Single-agent, single-issue.** No pipeline, no parallelism, no PR review loop.
- **Python/LM-loop, not CLI orchestration.** Same layer as OpenHarness; not a substrate.
- **Performance varies hugely by repo structure.** Their docs explicitly say "well-structured repos with clear issue definitions."

## Verdict

**Reference for prompts and ACI design.** Read mini-SWE-agent in full; design our `repo.search`, `repo.callers`, `repo.read` tool semantics with their ACI lens. Benchmark our harness on a SWE-bench-lite subset to keep ourselves honest.

## What to steal

- **ACI as a discipline.** When designing a tool, ask: would an LM use this exactly right, or do they need a half-paragraph of prose context every call? If the latter, the tool is wrong.
- **Single-YAML config** as the agent's external face. Even our complex pipeline can have YAML config per stage.
- **SWE-bench-lite** as our north-star eval set, alongside real tickets.
