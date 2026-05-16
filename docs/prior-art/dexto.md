# Dexto (truffle-ai)

**One-liner:** Agent harness + production coding agent with CLI/Web/API/MCP modes, 50+ LLMs, 30+ MCP integrations.

- **Source:** <https://github.com/truffle-ai/dexto>
- **License:** **Elastic License 2.0** (proprietary with commercial restrictions).
- **Maturity:** Beta. ~590 commits, 620★.

## What it offers

- Both a harness and a shipped coding agent on top.
- YAML-configured agents (model + tools, hot-swappable).
- Sub-agent spawning (the coding agent spawns explore-agent for codebase analysis).
- 50+ LLM support with mid-conversation switching.
- 30+ MCP integrations (Puppeteer, Linear, ElevenLabs, ...).
- Persistent sessions, memory, observability, human-in-the-loop.
- Local-first option with Ollama/GGUF.

## Pros (for our project)

- **YAML agent config + tool swap** is a clean model — close to what we sketched.
- **Built-in Linear MCP** would save us writing one.
- **Local-first / Ollama** is a nice escape hatch.

## Cons (for our project)

- **Elastic License 2.0.** Restricts hosted/SaaS use; ambiguous for us. Major risk if we ever externalize the harness. Probably workable for solo-dev use, but not a substrate.
- **Beta.** Stability unproven.
- **Redundant with CAO.** CAO is Apache-2.0, more mature, AWS-backed.
- **Their coding agent is a competitor to ours** — building on their substrate means competing on their UX terms.

## Verdict

**Reject** as a substrate. The license alone makes it riskier than CAO for no orchestration capability we'd be missing.

If we later want a "local-first / Ollama" mode and Dexto has matured, revisit then.
