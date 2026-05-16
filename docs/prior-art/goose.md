# Goose (Block → AAIF / Linux Foundation)

**One-liner:** Extensible open-source AI agent (install/execute/edit/test) with desktop+CLI, MCP-native, 15+ LLM providers. **Linux Foundation-governed.**

- **Source:** <https://github.com/block/goose>
- **License:** Apache-2.0
- **Maturity:** 45.3k★ / 4.6k forks. v1.34.1. Active.
- **Stack:** Rust (49%) + TypeScript (45%).
- **Governance:** Agentic AI Foundation under Linux Foundation.

## What it offers

- Multi-interface: desktop app (Mac/Linux/Windows), CLI, API.
- 15+ LLM providers: Anthropic, OpenAI, Google, Ollama, OpenRouter, Azure, Bedrock.
- **MCP-native:** 70+ extension integrations.
- Headless / CLI support for terminal workflows.
- Subscription-auth bridging via ACP protocol.

## Pros (for our project)

- **Linux Foundation governance.** Strongest governance posture in the catalog. Lowest "project gets abandoned" risk.
- **MCP-native, 70+ extensions.** If we adopt MCP as our harness tool surface (we are), Goose's extension catalog is a goldmine.
- **Multi-LLM out of the box** with subscription auth.
- **Cross-platform desktop** — including Windows, which extends our story if we ever need it.
- **Apache-2.0.**

## Cons (for our project)

- **Same-layer as Claude Code CLI.** Goose *is* the agent. To use it, we'd replace Claude Code; not add it.
- **Rust+TypeScript build** is heavy for embedding.
- **Block / AAIF transition is recent** — governance is healthy but stable patterns are still settling.

## Verdict

**Strong reference; future alternative backend.** For v1, Claude Code is primary. If Anthropic ever does something that disqualifies Claude Code CLI as a backend (license change, deprecation), **Goose is the leading replacement candidate** — better governed than Aider, more extensible than OpenHands' SDK, MCP-native.

## What to steal

- **MCP extension catalog** as a reference for our `harness MCP server` tool surface. We don't have to invent these.
- **ACP-based subscription auth** — Goose has solved "use my ChatGPT Plus / Claude Pro subscription instead of API keys."
- **Linux Foundation governance as a north star** — if our harness ever matures into a community project, this is the model.
