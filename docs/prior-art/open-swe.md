# Open SWE (LangChain)

**One-liner:** Open-source, async, **cloud-hosted** coding agent. Mention `@openswe` from Slack/Linear/GitHub; it executes in a remote sandbox and opens a draft PR.

- **Source:** <https://github.com/langchain-ai/open-swe>
- **License:** MIT
- **Maturity:** Active. 9.8k★ / 1.1k forks / 736 commits.
- **Stack:** LangGraph + Deep Agents.

## What it offers

- Cloud sandbox per task (Modal, Daytona, Runloop, or LangSmith).
- ~15 curated tools: shell, file ops, `gh` CLI, Linear/Slack.
- AGENTS.md for repo-level conventions; metadata injected from issue/thread.
- Subagent orchestration; deterministic middleware for queue checks and error handling.
- GitHub OAuth; auto-creates draft PRs; accepts follow-up via PR comments or @-mention.
- Linear/Slack integration: mention bot, get 👀 reaction, get PR back.

## Pros (for our project)

- **Most mature open-source ticket-to-PR system in the wild.** Worth reading their LangGraph state machine as a reference.
- **AGENTS.md + source-of-truth pattern** matches our research-doc §3.3.
- **Draft PR + follow-up-via-comments pattern** is the right human-in-the-loop shape.
- **Multi-sandbox abstraction** is a useful design pattern even if we don't use it.

## Cons (for our project)

- **Cloud-only.** No local execution; doesn't match our Mac-host model.
- **Sandbox-provider dependency.** Modal/Daytona/Runloop/LangSmith — adds vendor surface.
- **Async-only.** No interactive attach. Their flow is "trigger → wait → PR"; we want both.
- **LangGraph stack.** Heavier than CAO; Python but a different idiom (graph state machines).
- **No "harness as a discipline" framing.** Closer to "agent that ships PRs" — most of the constraint/feedback discipline we want would need to be added.

## Verdict

**Reference / benchmark target.** When our harness is running, benchmark against Open SWE on the same set of tickets to see resolution rate, verification tax, churn. If they're crushing us, our differentiation needs to be sharper. Don't depend on their stack.

## What to steal

- **LangGraph state machine for the pipeline.** Their explicit graph is a clean way to model the 6 stages; we should at least look before settling on file-state-only handoff.
- **AGENTS.md + structured metadata injection** at task start.
- **Draft PR with auto-link-back to ticket** is the right default.
