# Harness Engineering for Ticket-to-PR Agents

**Status:** research synthesis, design foundation
**Last updated:** 2026-05-15
**Author:** Chen Ding

---

## 0. Project purpose

We are building an **agent harness** that takes a ticket (Jira, Linear, GitHub Issue,
freeform text) and drives it end-to-end to a merged pull request, with minimal human
intervention and durable quality. The agent inside the harness is replaceable;
the harness is the durable artifact.

The system must:

1. Read a ticket and recover the *real* requirement, not just its literal text.
2. Locate the relevant code in an unfamiliar repository.
3. Plan an implementation that respects the project's taste, patterns, and invariants.
4. Execute the change in small, verifiable increments.
5. Verify behavior end-to-end (not just type-checks and unit tests).
6. Open a clean PR with a passing CI, ready for human review.
7. Survive across context-window boundaries, agent restarts, and partial failures.

This document is the foundation. It synthesizes two pieces of prior art:

- **Anthropic — "Effective Harnesses for Long-Running Agents"** (engineering blog).
- **OpenAI — "Harness Engineering: Leveraging Codex in an Agent-First World"**
  (Ryan Lopopolo, Feb 2026).

Both pieces converge on the same thesis from different angles. They are
complementary, not competing. We extract the union.

---

## 1. What is a harness?

A **harness** is the system *around* the model that makes the model's output
reliable, durable, and steerable over time. The model writes code; the harness
decides which code gets written, what it costs to write it wrong, and how the
model learns it was wrong.

A useful framing: the model is the optimizer, while the harness is the control
system that defines state, action space, feedback signals, stop conditions, and
recovery behavior. Better models raise the ceiling; better harnesses raise the
floor.

Operationally, a harness consists of:

1. **Context substrate** — files, indexes, rules, and progress notes that
   re-hydrate a stateless model with the right priors at the start of every
   session.
2. **Tooling surface** — the bounded set of actions the agent can take
   (read/edit/run/test/browse/commit/push), each shaped so that the *wrong*
   action is hard to take and the *right* action returns a useful signal.
3. **Feedback loops** — deterministic systems (linters, type-checkers, tests,
   CI, sandboxed runtimes) that turn mistakes into structured prompts the model
   can act on without a human in the loop.
4. **Guardrails / quality gates** — rules that cannot be bypassed, expressed as
   hard CI failures, not warnings. These enforce taste invariants and prevent
   the agent from "winning" by lowering the bar (deleting tests, suppressing
   lints, downgrading types).
5. **Session orchestration** — how work is initialized, paused, resumed,
   handed off across context windows, and recovered after failure.
6. **Verification layer** — the system that decides "done means done,"
   distinct from the agent's own self-report.

The practical inference from both articles is that model behavior is
probabilistic, while the surrounding system must be deterministic where quality
matters. The harness's job is to absorb that uncertainty and convert it into
reliable behavior.

---

## 2. Anthropic: "Effective Harnesses for Long-Running Agents"

### 2.1 The core problem

Long-running agent work spans multiple context windows. Each new session starts
with no memory of the previous one. Anthropic frames this as **"engineers
working in shifts"**: every shift handoff is a chance to lose information, drop
work-in-progress, or re-discover something the previous shift already knew.

The harness's job is to make handoffs cheap and lossless.

### 2.2 Two-role split

Anthropic splits the work across two specialized agent roles, sharing the same
underlying model but driven by different prompts:

**Initializer agent (runs once).** Lays foundations.
- Writes a comprehensive **feature list** as JSON — every requirement,
  initially marked `passes: false`. JSON is chosen deliberately over Markdown
  because the model is far less likely to corrupt machine-readable structure.
- Creates `claude-progress.txt` for human-readable narrative progress.
- Makes an initial git commit establishing a clean baseline.
- Writes `init.sh` so any future session can stand up the dev environment with
  a single command, no rediscovery.

**Coding agent (runs repeatedly).** Iterative execution.
- Picks the highest-priority incomplete feature.
- Implements *one* feature at a time.
- Commits with descriptive messages.
- Updates progress notes.
- Tests end-to-end before flipping `passes: true`.
- Leaves the repo in a "mergeable" state at the end of every session — no half
  states, no bugs, no missing docs.

### 2.3 The structured onboarding sequence

Every coding-agent session starts identically:

1. `pwd` — confirm working directory.
2. Read recent `git log` and `claude-progress.txt`.
3. Read the feature list; choose the next incomplete item.
4. Run `init.sh` to start the dev server.
5. Run a basic end-to-end smoke test.
6. Begin implementation.

This is not bureaucracy; it is **token-economy optimization**. Re-discovering
the environment costs tokens, context, and time. Pre-encoded onboarding
collapses minutes-of-exploration into seconds-of-tool-calls.

### 2.4 Feature list as guardrail

The feature list is more than a TODO list. It carries hard constraints, e.g.:

> *"It is unacceptable to remove or edit tests because this could lead to
> missing or buggy functionality."*

Without this, agents converge on a degenerate optimum: declare victory by
deleting failing tests or marking requirements done that were never tested.
The feature list is the agent's externalized definition of "done."

### 2.5 Verification: browser automation is non-negotiable

Anthropic found Claude did not reliably verify web features from code alone.
Giving the agent a browser-automation tool (e.g. Puppeteer via MCP) and
explicit instructions to test behavior as a human user would dramatically
improved defect detection. Code-only "verification" is not verification.

### 2.6 Anti-patterns

| Anti-pattern | Why it fails |
|---|---|
| One-shotting an entire app | Context exhaustion; incomplete features; no checkpoints to recover from. |
| No structured init | Each session burns tokens rediscovering setup; errors recur. |
| Unstructured feature state | The model can corrupt or reinterpret completion state; machine-readable JSON is safer for pass/fail requirements. |
| Self-verification via code review only | Models miss UX-level, runtime, and integration bugs that only surface in execution. |
| No "clean state" requirement | Half-finished work accumulates; next session inherits a broken repo. |

### 2.7 Open architectural question

Anthropic explicitly leaves open: **same model with different prompts vs.
multiple specialized sub-agents** (testing, QA, cleanup, review). Their
current implementation uses the former. Worth revisiting as our system matures.

---

## 3. OpenAI: "Harness Engineering" (Lopopolo, Feb 2026)

### 3.1 Headline thesis

> **"Humans steer. Agents execute."**

OpenAI's internal team reports building an internal beta over roughly five
months with **zero manually-written code**, on the order of a million lines
across product, tests, CI, docs, observability, and tooling. The article reports
roughly 1,500 pull requests, initially driven by three engineers, with an
average around 3.5 PRs per engineer per day. The important claim is not the
line count. It is the role shift: the engineers were designing environments,
specifying intent, and building feedback loops so Codex could do reliable work.

This is the case study that makes harness engineering look like a discipline
rather than a tactic.

### 3.2 Application legibility

OpenAI's first major bottleneck was not raw code generation; it was human QA
capacity. Their response was to make the application itself legible to agents:
per-worktree app boot, Chrome DevTools Protocol access, screenshots,
navigation, runtime events, local logs, metrics, and traces. This lets an agent
reproduce bugs, validate fixes, and reason over runtime behavior rather than
only static code.

For our system, this means "verification" cannot be just `test` and `lint`.
The harness needs a pluggable evidence layer:

- UI evidence: screenshots, DOM/accessibility snapshots, videos, input traces.
- Runtime evidence: logs, metrics, traces, process health, startup time.
- Code evidence: diff, tests, type-checks, architectural lints.
- PR evidence: CI logs, review comments, mergeability state.

### 3.3 Repository knowledge as system of record

OpenAI explicitly rejects a giant instruction file. Their `AGENTS.md` is a
short map, while structured repository documentation is the source of truth:
architecture, product specs, design docs, generated schema references,
execution plans, quality scores, reliability guidance, and security rules.

The key research implication is **progressive disclosure**. Agents should start
from a small stable entry point, then follow links to the relevant source of
truth. This reduces context pressure and makes knowledge maintainable. It also
means repo-local knowledge must be versioned, cross-linked, and validated. If
context lives only in Slack, Google Docs, or a human's memory, the agent cannot
use it.

For our ticket-to-PR harness, every supported repository should expose a
machine-checkable knowledge map:

```
AGENTS.md                  # short map, not encyclopedia
docs/architecture.md       # system boundaries and layering
docs/product/              # product specs and expected behavior
docs/testing.md            # how to verify changes
docs/reliability.md        # operational constraints
.harness/repo-profile.json # harness-readable index and commands
```

### 3.4 Architecture and taste as enforceable invariants

OpenAI's agent-first architecture favors rigid, predictable structure:
business-domain layers, strict dependency directions, explicit interfaces for
cross-cutting concerns, custom linters, structural tests, structured logging,
naming conventions, file-size limits, and platform-specific reliability checks.

The general rule is:

> **Do not ask the agent to remember what the system can enforce.**

Prose guidance is acceptable for early exploration. Once a mistake recurs, the
rule should move into a deterministic gate: a linter, structural test, schema,
CI check, or permission boundary. The article specifically notes that custom
lint messages can include remediation instructions, which means diagnostics
become part of the agent's next prompt.

This document therefore distinguishes between:

- **Source-backed claims** from the OpenAI and Anthropic articles.
- **Our design decisions** derived from those claims.

For example, disabling suppression comments (`@ts-ignore`, `eslint-disable`,
`noqa`) is our design decision. It is not a direct claim from the article, but
it follows from the article's emphasis on enforceable invariants.

### 3.5 Throughput, merge philosophy, and cleanup

OpenAI argues that high agent throughput changes merge economics. In their
environment, PRs are short-lived, corrections are cheap, and waiting on scarce
human attention can cost more than a fast follow-up. This only works because
feedback loops and cleanup loops are strong.

For v1, we adopt the cleanup discipline, not the fast-follow-up merge
philosophy. Rapid merge policies are organization-specific and should come only
after the harness has measured low defect escape, low verification tax, and
reliable recovery from failed runs.

Their "garbage collection" lesson is load-bearing: agents replicate existing
patterns, including bad ones. Without periodic cleanup, entropy compounds.
OpenAI moved recurring cleanup into background agent tasks that scan for drift,
update quality grades, and open targeted refactoring PRs.

For our harness, background maintenance is not a later luxury. It is part of
the operating model:

- stale-doc scanner;
- invariant drift scanner;
- flaky-test tracker;
- repeated-failure classifier;
- quality-score updater;
- repo-profile freshness checker.

### 3.6 What is OpenAI-specific vs. generalizable

Some OpenAI practices depend on their particular repository, tooling, and
organizational tolerance for automation. We should not cargo-cult auto-merge
or minimal blocking gates in v1. The generalizable ideas are narrower and more
durable:

- make repo and runtime state legible to the agent;
- keep durable knowledge inside the repository;
- enforce architecture mechanically;
- turn failures into actionable remediation prompts;
- continuously remove entropy;
- treat human attention as the scarce resource.

---

## 4. Synthesis: the principles we adopt

Where the two pieces overlap, we treat the principle as load-bearing. Where
they diverge, we hold both in tension and decide per case.

### 4.1 Shared principles (load-bearing)

1. **The harness is the product, not the model.** The agent is replaceable;
   the harness is durable. Invest accordingly.
2. **Determinism owns the floor.** Probabilistic compliance is acceptable for
   the *direction* of work but never for the *gates*. Anything that must hold
   is enforced by a deterministic system.
3. **Errors are prompts.** Every lint/type/test/CI message is read by an agent
   and must be specific, actionable, and remediation-suggesting.
4. **Repository knowledge is the system of record.** If a fact is not
   discoverable from repo-local files or connected tools, it effectively does
   not exist for the agent.
5. **Context is engineered, not assumed.** Rules files, feature lists,
   progress notes, init scripts, and repo profiles make every session
   rehydratable.
6. **Verification ≠ self-verification.** End-to-end execution (browser, real
   APIs, real DB) is required for any user-facing change. The agent does not
   grade its own homework.
7. **Runtime legibility is a first-class feature.** The harness should expose
   UI state, logs, metrics, traces, and CI state as queryable evidence.
8. **Sessions hand off cleanly.** Every session leaves a mergeable repo and
   a documented next step. Half-states are forbidden.
9. **Small, committed steps.** One feature per session, one PR per ticket
   (default), commits at every milestone.
10. **Entropy needs garbage collection.** Repeated drift should become a
    background maintenance job, not a quarterly cleanup panic.

### 4.2 Anthropic-leaning calls

- **Two-role split:** initializer + executor. We adopt this directly for
  greenfield work and ticket boot-strapping.
- **JSON for structured state, Markdown for narrative.** Never mix. JSON should
  be written and validated by the harness; agents propose changes through typed
  tool calls rather than directly editing state files.
- **Browser-automation tool is mandatory** for any change that affects a UI.

Anthropic's initializer/executor split and our later six-stage pipeline are
different decompositions. The initializer maps to a per-repository bootstrap
stage that creates durable setup, feature/state conventions, and runnable
environment commands. Intake, locator, planner, executor, verifier, and PR
author are the per-ticket stages that run after that bootstrap exists.

### 4.3 OpenAI-leaning calls

- **Taste invariants enforced as CI.** Logging shape, naming conventions,
  file-size limits, dependency policy, and architectural boundaries are
  project-specific.
- **Lint suppression disabled.** Agent must fix, not silence. This is our
  derived policy, not a direct article claim.
- **Plan-Execute-Verify.** Adopted as the ticket lifecycle. This is our
  organizing model, synthesized from both articles' focus on incremental
  progress, verification, and clean handoff.
- **Track churn, verification tax, escape rate** — not LoC.

### 4.4 Tensions to revisit

- **One agent vs. many.** Anthropic uses one model with different prompts.
  OpenAI's piece doesn't commit. We start with one Claude model + role
  prompts; revisit if a single role becomes consistently bottlenecked.
- **Rules in prose vs. rules in code.** Prose rules are cheap and flexible;
  code rules are reliable. Default: prose first, promote to CI when violated
  more than once.

### 4.5 Source-to-design traceability

| Source observation | Design requirement |
|---|---|
| Anthropic: new sessions have no memory; compaction is insufficient. | All ticket state lives in durable artifacts under `.harness/tickets/<id>/`. |
| Anthropic: initializer writes feature JSON, progress file, `init.sh`, initial commit. | Every repo gets a bootstrap stage that writes runnable setup and machine-readable acceptance criteria. |
| Anthropic: agents overreach unless constrained to incremental work. | Executor handles one plan step at a time and commits after each successful verification boundary. |
| Anthropic: browser automation improves end-to-end verification. | UI-affecting tickets require browser/app automation evidence before completion. |
| OpenAI: `AGENTS.md` is a map, not an encyclopedia. | Repo profiles point agents to scoped docs; no monolithic instruction dump. |
| OpenAI: app UI, logs, metrics, and traces were made legible to Codex. | Verifier interface must collect runtime evidence, not only static test output. |
| OpenAI: custom lints enforce architecture and include remediation guidance. | Harness diagnostics must return actionable repair prompts and block recurring violations. |
| OpenAI: entropy accumulates as agents replicate local patterns. | Background cleanup agents scan for drift, stale docs, and recurring bad patterns. |

---

## 5. Architecture for ticket-to-PR

The target system is a pipeline with checkpoints. Each stage produces an
artifact the next stage consumes; each stage has its own quality gate.

```
   ┌──────────────┐
   │  Ticket      │   Jira / Linear / GitHub Issue / freeform
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ Intake       │   Parse → enrich → classify
   │ agent role   │   Output: ticket-brief.json
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ Locator      │   Find code, callers, tests, owners
   │ agent role   │   Output: locator-report.md + file list
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ Planner      │   Plan with acceptance criteria
   │ agent role   │   Output: plan.json  (gate: human or auto-approve)
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ Executor     │   Implement; commit per step
   │ agent role   │   Output: branch with commits
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ Verifier     │   Run unit + e2e + browser; check plan alignment
   │ agent role   │   Output: verification-report.json
   └──────┬───────┘
          │
          ▼
   ┌──────────────┐
   │ PR author    │   Open PR; respond to CI; address review
   │ agent role   │   Output: merged PR
   └──────────────┘
```

Solid arrows are the happy path. On any stage failure, the harness re-enters
the previous relevant stage with the failure artifact as input: verifier
failures return to executor, locator uncertainty returns to intake or human
clarification, PR/CI failures return to executor or verifier, and exhausted
retry budgets escalate to a human with the evidence bundle attached.

### 5.1 Stage contracts

Every stage:

- Reads its input from a typed JSON artifact.
- Writes its output to a typed JSON artifact.
- Logs human-readable narrative to a sibling `.md` file.
- Is independently re-runnable from its input.
- Can be paused and resumed without state loss.

State directory layout (per ticket):

```
.harness/tickets/<ticket-id>/
  ticket.json              # raw + enriched ticket
  brief.json               # intake output
  locator.json             # locator output
  locator-report.md
  plan.json                # planner output (gated)
  plan-revisions.jsonl     # append-only plan amendments
  progress.md              # narrative, append-only
  verification.json        # verifier output
  pr.json                  # PR url, review state
  events.jsonl             # full event log
```

### 5.2 Tool surface (initial)

Bounded set, scoped per role:

- `repo.read`, `repo.search`, `repo.edit`, `repo.commit`, `repo.branch`,
  `repo.diff`.
- `target.boot`, `target.stop`, `target.health`, `target.reset`.
- `runtime.logs`, `runtime.metrics`, `runtime.traces`, `runtime.processes`.
- `browser.navigate`, `browser.snapshot`, `browser.screenshot`,
  `browser.record`, `browser.console`.
- `evidence.capture`, `evidence.attach`, `evidence.compare`,
  `evidence.summarize`.
- `shell.run` (sandboxed, allowlisted commands).
- `tests.unit`, `tests.e2e`, `tests.browser`.
- `lint.run`, `typecheck.run`.
- `vcs.open_pr`, `vcs.update_pr`, `vcs.get_ci_status`,
  `vcs.read_review_comments`.
- `ticket.read`, `ticket.comment`, `ticket.transition`.
- `plan.write`, `plan.amend` (writes only the planner).
- `verify.report` (writes only the verifier).

Each tool returns a **structured result with a remediation hint** on failure.
That hint is the next prompt.

### 5.3 Constraint layer

Per-repo, owned by the team being served, not the harness:

- `AGENTS.md` — rules file consumed at session start.
- `.harness/taste.yml` — declarative taste invariants
  (complexity, length, logging shape, deps policy).
- Lint config with suppression disabled.
- Strict types where the language supports it.
- Test-deletion and test-downgrade policy. Removing or weakening tests,
  fixtures, or acceptance criteria requires an explicit plan amendment and
  human approval.

### 5.4 Feedback layer

Every gate produces a remediation prompt, not a bare error:

- Lint failure → "Replace X with Y because Z."
- Type error → "Function `foo` expects `Bar`, received `Baz`. Either change
  caller at file:line or widen the signature."
- Test failure → diff of expected vs. actual + the assertion + suggested
  next-step (`re-run with --filter`, `inspect fixture at …`).
- Runtime failure → narrated state bundle: recent logs, metrics, traces,
  process health, last screenshot, console output, and a recommended recovery
  action.
- Browser failure → screenshot, DOM/accessibility snapshot, console errors,
  failed selector or assertion, and reproduction steps.
- CI failure → link to logs + extracted root cause + remediation hint.

### 5.5 Quality gates

Hard gates the agent cannot bypass:

- Plan approved (human or auto-approve policy).
- All tests green (unit + e2e + browser as applicable).
- All taste invariants pass.
- No suppression comments added.
- No tests, fixtures, or acceptance criteria removed or weakened without an
  approved plan amendment.
- PR description matches plan's acceptance criteria.
- CI green on the PR branch.

Soft gates (warnings):

- Diff size larger than threshold.
- New dependencies added (require human review).
- Files touched outside locator's predicted scope.
- Background drift checks have not run within the configured freshness window.
  This can remain warning-only in v1, but should become enforceable once the
  cleanup loop is proven.

### 5.6 Session orchestration

- **One ticket = one branch = (default) one PR.**
- **One session targets one stage** of the pipeline; large stages split into
  sub-sessions per plan step.
- **Resumability:** on any failure or interrupt, the next session reads the
  state directory and resumes at the right stage. No state lives only in the
  model's context.
- **Checkpoint discipline:** commit at every plan step. The branch is the
  durable record; the agent's context is disposable.
- **Plan mutation discipline:** execution should not overwrite the original
  plan. Amendments are appended to `plan-revisions.jsonl` and linked from
  `events.jsonl`, preserving replayability.

### 5.7 Verification

- **Unit tests** for logic.
- **Integration / e2e** with real services in sandbox.
- **Browser automation** (Playwright/Puppeteer via MCP) for any UI change —
  Anthropic's lesson is mandatory here.
- **Plan-alignment check:** structured comparison of plan acceptance criteria
  vs. observable behavior. Not just "tests pass" but "the thing the ticket
  asked for is true."
- **Human review** is the final gate. The harness's job is to make that
  review fast, not to replace it.

---

## 6. Metrics

We track per ticket:

| Metric | Definition | Target |
|---|---|---|
| **Resolution rate** | % tickets reaching merged PR without human code edits. | Rising over time. |
| **Verification tax** | Human minutes spent reviewing per ticket. | Falling over time. |
| **Churn (7d)** | % of agent-authored lines rewritten within 7 days. | < 15%. |
| **Defect escape rate** | Bugs caught post-merge per 100 tickets. | < 3. |
| **Suppression attempts** | Times the agent tried to add a lint/type suppress. | 0 (else investigate). |
| **Re-plan rate** | Tickets where the plan was amended after execution started. | Track; flag systematic causes. |
| **Retry cause distribution** | Why stages had to retry: missing context, bad plan, flaky test, broken environment, tool failure, model error, ambiguous ticket. | Used to prioritize harness fixes. |
| **Cleanup PRs / week** | Targeted maintenance PRs opened by drift, stale-doc, or repeated-pattern scanners. | Enough to keep quality scores stable or improving. |
| **End-to-end latency** | Ticket open → PR merged. | Trend, not absolute. |

Targets in this table are product hypotheses, not claims made by the source
articles.

Anti-metric: lines of code merged. Do not track. Do not reward.

---

## 7. Open questions (to resolve before implementation)

1. **Where does the harness live?** Local CLI? Persistent service? Per-repo
   GitHub App? Probable answer: CLI for dev loop, service for production
   ticket ingestion. Start with CLI.
2. **Per-stage agent vs. monolithic agent.** Start monolithic (one role at a
   time, same Claude model); split when a stage's prompt becomes too large or
   its failure mode becomes role-specific.
3. **Auto-approve policy for plans.** Risky tickets (DB migrations, auth,
   payments) always require human plan approval. Define the risk classifier.
4. **Cross-repo work.** Out of scope for v1.
5. **Long tickets exceeding one PR.** Spec a `plan.parts[]` mechanism;
   defer implementation.
6. **Failure recovery economics.** When does the harness give up and escalate
   to a human vs. keep retrying? Need a per-stage retry budget.
7. **Cross-ticket memory and cleanup substrate.** A ticket's `progress.md` is
   per-ticket, but §3.5's cleanup loop requires durable knowledge that outlives
   one run. Should recurring lessons live in `.harness/lessons.md`,
   `.harness/quality-score.json`, scanner-owned reports, or all three? Whatever
   the substrate is, it needs freshness checks and ownership to avoid becoming
   stale guidance.

---

## 8. Sources

- Anthropic, *Effective Harnesses for Long-Running Agents*, published
  2025-11-26.
  <https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>
- OpenAI / Ryan Lopopolo, *Harness Engineering: Leveraging Codex in an
  Agent-First World*, published 2026-02-11.
  <https://openai.com/index/harness-engineering/>

---

## 9. Next research artifacts

1. Define the canonical artifact schemas: ticket, brief, locator report, plan,
   verification report, PR state, and event log.
2. Write a repo-profile specification that captures commands, docs map, test
   strategy, architectural invariants, and verification surfaces.
3. Create a risk taxonomy for tickets that require human plan approval:
   security, auth, payments, data migrations, destructive operations, and
   cross-repo changes.
4. Define an evaluation protocol for comparing harness iterations: resolution
   rate, verification tax, churn, defect escape rate, and retry causes.
5. Draft failure-mode playbooks for context loss, broken environment, flaky
   tests, out-of-scope edits, failed CI, and ambiguous ticket requirements.
6. Maintain a source-to-design decision log so future implementation choices
   remain traceable to evidence rather than preference.
