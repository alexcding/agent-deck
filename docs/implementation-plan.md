# Implementation Plan: Ticket-to-PR Harness on macOS

**Status:** plan v1, ready to start phase 0
**Last updated:** 2026-05-15
**Companion doc:** `docs/harness-research.md` (principles & architecture)
**Author:** Chen Ding

---

## 0. Goals & non-goals

### In scope (v1)

- Single developer Mac (Apple Silicon, macOS 15+) as the host.
- One or more local Git repositories as targets.
- Tickets from: GitHub Issues via `gh` (primary), Jira and Linear via fetch
  adapters, freeform Markdown (for testing).
- Pipeline stages: intake → locator → planner → executor → verifier → PR.
- Replaceable coding-runner interface. v1 must not depend on Claude Code CLI.
  Any coding CLI or model runner must pass a capability probe before use.
- Deterministic local CLIs do as much non-reasoning work as possible: `gh`,
  `git`, `rg`, repo-native test/build commands, and browser automation.
- Local-only orchestration. No multi-tenant server.

### Explicit non-goals (v1)

- Cloud-hosted scheduling. Use this from your own machine.
- Cross-repo refactors.
- Auto-merge. PRs always wait for human review.
- Production multi-user deployment / SSO / RBAC.
- Replacing interactive coding tools for casual coding. The harness serves
  *unattended ticket work*, not pair-programming.

---

## 1. Prior art (and what we adopt vs. ignore)

This is **not** a greenfield problem. The substrate already exists in pieces.
Our value is in the ticket-shaped pipeline, taste invariants, and verification
layer — not in wrapping every operation in an agent call.

| Project | What it gives us | Adopt? |
|---|---|---|
| **awslabs/cli-agent-orchestrator (CAO)** | tmux + MCP supervisor/worker, primitives `handoff`/`assign`/`send_message`, multiple CLI backends, localhost HTTP, web dashboard. | **Optional.** Evaluate only if direct runner invocation is insufficient. Do not make Phase 0 depend on CAO. |
| **Claude Code Agent Teams** | Built-in coordination from one Claude session to spawned children via a shared task list. Experimental, opt-in. | **No v1 dependency.** Useful reference for multi-agent failure modes, not a substrate. |
| **Conductor (mac, closed)** | Git-worktree-per-agent, diff-first review UI, Claude+Codex. | **Steal the model**: worktree per ticket, diff is the unit of human review. Do not depend on the product. |
| **sage** | Bash orchestrator, wave-based plan execution, git worktree isolation, ACP, headless CI mode. | Cherry-pick: wave-based execution as a pattern; worktree isolation. Otherwise pass — bash makes the state layer awkward. |
| **acpx / Agent Client Protocol** | Structured protocol to coding agents instead of PTY scraping. | **Watch.** Adopt when our backends speak ACP. Until then, use direct subprocess adapters or an optional orchestration adapter. |
| **codex-headless (fork)** | Adds genuine headless mode to Codex CLI. Mainline Codex has had headless gaps historically. | **Maybe.** Use only if current Codex CLI fails our capability probe. Pin if adopted. |
| **just-every/code, my-codex, Dexto, OpenHarness** | Various Codex-centric harnesses with sub-agents, skills, browser tools. | Reference for ergonomics. Not a dependency. |
| **wshobson/agents, oh-my-claudecode** | Claude Code multi-agent recipes. | Reference for prompt shapes. Not a dependency. |

**Decision:** v1 owns the state machine and deterministic adapters directly.
Coding runners are replaceable subprocesses behind a small interface. CAO,
Codex forks, or other orchestrators are implementation options, not the
foundation.

---

## 2. Runner and adapter selection

### 2.1 Deterministic CLIs first

The harness should not ask a model to fetch, parse, or summarize data that a
local tool can return as structured output.

- GitHub: `gh issue view --json`, `gh pr create`, `gh pr checks`,
  `gh pr view --json`, `gh api` for gaps.
- Git: `git worktree`, `git diff --name-status`, `git status --porcelain`,
  `git log`, `git show`, `git rev-parse`.
- Code search: `rg`, `git grep`, language-server index later if needed.
- Build/test: commands declared in `.harness/repo-profile.json`.
- Browser/runtime evidence: Playwright or Chrome DevTools Protocol wrappers.
- Jira/Linear: prefer official REST/GraphQL adapters with Keychain tokens; use
  installed CLIs only when they provide stable JSON output.

This keeps prompts smaller, avoids leaking credentials into model context, and
makes failures reproducible.

### 2.2 Coding-runner contract

The coding runner is replaceable. It may be Codex CLI, another coding CLI, a
local model wrapper, or a direct API-backed worker. It must satisfy this
contract before a stage can use it:

- accepts a non-interactive task with explicit `cwd`;
- supports timeout and cancellation;
- can run without access to ticket/PR provider credentials;
- returns either validated JSON or calls a typed submit command;
- preserves logs/transcripts as evidence;
- can be confined to a worktree;
- has a documented failure mode when it asks for interactive input;
- can be capability-probed by `deck doctor`.

The runner is never the system of record. It proposes plans, edits files, or
summarizes evidence; the harness validates and commits durable state.

### 2.3 Selection rule

Per-stage runner and adapter settings live in `.harness/runtime.yml`:

```yaml
fetchers:
  github: gh
  jira: rest
  linear: graphql

runners:
  default: codex
  per_stage:
    intake: deterministic
    locator: deterministic_with_runner_summary
    planner: codex
    executor: codex
    verifier: deterministic_with_runner_summary
  cross_check:
    planner: optional_second_runner
```

---

## 3. macOS-specific concerns

### 3.1 Process model

- **Foreground orchestration:** `deck run` owns the stage state machine as a
  user process. No system daemon in v1.
- **Long-running tickets:** optional `launchd` user agent for unattended
  execution after the walking skeleton works.
  `~/Library/LaunchAgents/dev.agentdeck.harness.plist` with `RunAtLoad=false`,
  `KeepAlive=false`, started on demand.
- **Sleep handling:** macOS sleeps interrupt running agents and verifier
  processes. Wrap the whole ticket run, or each stage invocation, with
  `caffeinate -i -w <pid>`.

### 3.2 Filesystem isolation per ticket

- Canonical ticket state lives in the target repo under
  `.harness/tickets/<ticket-id>/`.
- One **git worktree per ticket**, under `.harness/worktrees/<ticket-id>/` or
  a configured cache path. The state file records the chosen path.
- Worktrees are throw-away; the canonical repo stays clean.
- FSEvents-based file watch (via `fswatch` or `watchman`) feeds the verifier
  with "what just changed" without re-walking the tree.

### 3.3 Secrets

- All API keys live in **macOS Keychain**, not env files.
- Use service names such as `harness/github`, `harness/jira`,
  `harness/linear`, and `harness/runner/<name>`; harness reads them via
  `security find-generic-password`.
- Fetch/PR adapters inject only the keys they need. Coding runners do not
  receive ticket-provider or PR-provider tokens.
- GitHub auth via `gh auth login` (token already in Keychain).

### 3.4 Sandbox + permissions

- macOS TCC will prompt on first access to Documents, Desktop, etc. Pre-bless
  the harness binary with **Full Disk Access** only if the target repo lives
  in a protected location; otherwise scope to its directory.
- File-system permissions: agents run as the user; no privilege boundary
  between agents. Network sandboxing via per-process firewall rules is **out
  of scope v1**.

### 3.5 Notifications

- `osascript -e 'display notification ...'` for "ticket done / blocked"
  pings. Cheap and native.
- Optional: `terminal-notifier` for richer affordances (click → open PR).

### 3.6 UI

- Phase 0 / 1: CLI + structured logs + `deck status`.
- Later: optional local dashboard reading the same state directory. Pure
  read-only at first; later, "approve plan" / "kill stage" buttons.

---

## 4. System architecture (concrete)

```
┌──────────────────────────────────────────────────────────────────────┐
│  deck CLI  (single user-facing entry point)                          │
│  ─ deck ticket pull <source> <id>                                     │
│  ─ deck run <ticket-id> [--from-stage N] [--dry-run]                  │
│  ─ deck status [<ticket-id>]                                          │
│  ─ deck plans approve/reject <ticket-id>                              │
│  ─ deck verify <ticket-id>                                            │
│  ─ deck pr open/sync <ticket-id>                                      │
└─────────────────────┬────────────────────────────────────────────────┘
                      │ writes/reads
                      ▼
┌──────────────────────────────────────────────────────────────────────┐
│  State dir:  <target-repo>/.harness/tickets/<ticket-id>/              │
│  ticket.json  brief.json  locator.json  plan.json                     │
│  plan-revisions.jsonl  progress.md  verification.json  pr.json        │
│  events.jsonl  locks/  evidence/                                      │
└─────────────────────┬────────────────────────────────────────────────┘
                      │
                      ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Stage runners  (one process per stage invocation)                    │
│  Each is a Python entry point that:                                   │
│    1. Reads inputs from state dir                                     │
│    2. Acquires a per-ticket/stage lock                                │
│    3. Calls deterministic adapters first                              │
│    4. Invokes a coding runner only when reasoning/editing is needed   │
│    5. Validates runner output through schema or typed submit command  │
│    6. Atomically writes the stage artifact and event records          │
│    7. Exits with status code = next-stage hint                        │
└─────────────────────┬────────────────────────────────────────────────┘
                      │ adapter calls
                      ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Harness adapter layer                                                │
│  Commands and APIs owned by the harness, not by the model:            │
│    ticket.read    ticket.comment    ticket.transition                 │
│    plan.write     plan.amend                                          │
│    verify.report  evidence.attach  evidence.summarize                 │
│    target.boot    target.health     runtime.logs                      │
│    runtime.metrics runtime.screenshot                                 │
│    repo.profile   repo.search       repo.callers                      │
│    vcs.branch     vcs.diff         vcs.commit                         │
└─────────────────────┬────────────────────────────────────────────────┘
                      │ uses
                      ▼
┌──────────────────────────────────────────────────────────────────────┐
│  Adapters                                                             │
│   - GitHub Issues / PRs       (via gh CLI)                            │
│   - Jira                      (via REST or stable JSON CLI)           │
│   - Linear                    (via GraphQL or stable JSON CLI)        │
│   - Browser automation        (Playwright / Chrome DevTools Protocol) │
│   - Repo profile              (reads .harness/repo-profile.json)      │
│   - Coding runner             (Codex/other CLI/API wrapper)           │
└──────────────────────────────────────────────────────────────────────┘
```

### Key decisions

- **One process per stage invocation.** Stages do not share Python memory or
  agent context. Inter-stage communication is **files in the state dir**.
  This is the durable handoff demanded by `harness-research.md §5.1`.
- **Deterministic adapters before agents.** Fetching, PR/CI state, repo
  search, test execution, evidence capture, and commits are harness-owned.
- **Coding runner is replaceable.** If a runner can edit files, it edits only
  inside the worktree. The harness inspects the diff, runs gates, and commits.
- **No provider tokens in prompts.** Ticket and PR APIs are called by adapters,
  then summarized into artifacts for the runner.

---

## 5. CLI surface: `deck`

Single Python entry point installed via `uv tool install agent-deck`.

```
deck doctor                                    # check git, gh, rg, runner, keychain
deck repo init                                 # bootstrap .harness/ in a target repo
deck repo profile show|edit
deck ticket pull github <owner/repo>#<n>       # ingest a ticket
deck ticket pull jira <KEY-123>
deck ticket pull linear <ENG-456>
deck list                                      # list tickets by status
deck status <ticket-id>                        # detailed state for one ticket
deck run <ticket-id> [--from intake|locator|planner|executor|verifier|pr]
deck plan show <ticket-id>
deck plan approve|reject <ticket-id>
deck verify <ticket-id> [--evidence-only]
deck pr open <ticket-id>
deck pr sync <ticket-id>                       # respond to CI / review
deck kill <ticket-id>                          # stop in-flight stage
deck logs <ticket-id> [--stage executor]
```

All commands operate on the repo-local state directory. The CLI is a thin layer
over deterministic stage runners; the selected coding runner is an
implementation detail.

---

## 6. Repo bootstrap: `deck repo init`

This is the **initializer agent** from Anthropic's piece, made deterministic
and idempotent. Run once per target repo.

Creates inside the target repo:

```
.harness/
  repo-profile.json   # commands, doc map, test strategy, invariants
  taste.yml           # declarative invariants enforced as CI
  feature-list.json   # for greenfield / large-feature repos
  tickets/            # per-ticket canonical state
  worktrees/          # optional repo-local worktree root
init.sh                 # one-command dev env startup
AGENTS.md               # short map (NOT encyclopedia), points to docs/
```

The bootstrap stage is the only place that runs at first-time install. It is
not part of per-ticket flow.

---

## 7. Per-stage runtime mechanics

Each subsection follows the same template: **input → process → output → gate**.

### 7.1 Intake

- **Input:** raw ticket payload (URL or pasted JSON).
- **Process:** deterministic fetch adapter reads the ticket. GitHub uses `gh`
  JSON output; Jira/Linear use REST/GraphQL or stable JSON CLIs. A coding
  runner may summarize ambiguity, but it does not fetch provider data itself.
- **Output:** `brief.json` — normalized requirement, acceptance criteria
  candidates, risk hints (auth, payments, data migration).
- **Gate:** schema validation. No human approval.

### 7.2 Locator

- **Input:** `brief.json` + `repo-profile.json`.
- **Process:** deterministic repo search via `rg`, `git grep`, language-aware
  helper commands, and repo-profile hints. A coding runner may synthesize the
  locator report from collected evidence. No edits.
- **Output:** `locator.json` + `locator-report.md`.
- **Gate:** schema validation. Soft warn if predicted scope > N files.

### 7.3 Planner

- **Input:** `brief.json` + `locator.json` + `repo-profile.json`.
- **Process:** coding runner receives only sanitized ticket/repo evidence and
  writes a typed plan through schema-validated output or a submit command.
  Optional second-opinion runner is configurable.
- **Output:** `plan.json` (append-only structure: `{revisions: [{...}]}`).
- **Gate:** **human approval required** by default for risky tickets
  (auth, payments, data migration, destructive). Auto-approve allowed only
  for whitelisted ticket labels (`docs`, `chore`, `test-only`).

### 7.4 Executor

- **Input:** approved `plan.json`.
- **Process:** new git worktree under the configured worktree root. Coding
  runner receives one approved plan step at a time and can edit only inside
  that worktree. The harness owns test execution, diff inspection, and commit
  creation. Wraps the stage in `caffeinate`.
- **Output:** branch with N commits.
- **Gate:** each step must pass `lint.run` + `typecheck.run` before commit.
  Suppression comments, test deletion, fixture weakening, and acceptance
  criteria downgrade are linted or diff-checked as forbidden unless approved by
  a plan amendment.

### 7.5 Verifier

- **Input:** branch + `plan.json`.
- **Process:** deterministic verifier runs tests, collects runtime evidence
  (logs, metrics, screenshots via Playwright/CDP), and checks plan alignment.
  A coding runner may summarize failure causes from the evidence bundle.
- **Output:** `verification.json` with structured pass/fail per acceptance
  criterion + attached evidence (paths to screenshots, logs).
- **Gate:** all acceptance criteria pass; all taste invariants pass.

### 7.6 PR

- **Input:** verified branch + `plan.json` + `verification.json`.
- **Process:** harness opens PR via `gh`, writes description from plan +
  evidence summary, monitors CI, and fetches review comments. Requested changes
  create a new executor/verifier loop; a coding runner may draft the response
  or patch, but `gh` remains the PR control plane.
- **Output:** PR URL in `pr.json`; status transitions tracked.
- **Gate:** CI green; human merges. Harness never merges.

---

## 8. Implementation phases

### Phase 0 — Walking skeleton (target: 1 week)

- `deck doctor`, `deck repo init`, `deck ticket pull github`.
- State dir layout and JSON schemas (intake/brief/plan/verification).
- One end-to-end run on a **deliberately trivial ticket** (e.g. "fix typo in
  README") with **human-driven** locator/plan/execute/verify stages. The
  coding runner does nothing yet; we prove the artifact chain.
- Success criterion: a typo-fix PR is opened by `deck pr open` reading only
  state dir files we wrote by hand.

### Phase 1 — Single-agent automation (target: 2 weeks)

- Add deterministic fetch adapters for GitHub, local repo search, and PR/CI
  status.
- Add coding-runner invocation for planner only, behind a capability probe.
- Human still approves plan and runs executor manually.
- Add `lint.run`, `typecheck.run`, suppression-comment forbid rule.
- Add Playwright/CDP wrapper for browser evidence.
- Success criterion: 5 tickets in a row reach "plan approved" without
  human edits to `brief.json` or `plan.json`. ≥3 of them are valid plans.

### Phase 2 — Executor + verifier (target: 3 weeks)

- Worktree-per-ticket executor with per-step commit and lint gate.
- Verifier collects runtime evidence and writes structured report.
- `deck pr open` and `deck pr sync` (responds to a single round of review).
- Success criterion: 5 tickets reach a green-CI PR with **zero** human code
  edits, on a real (but small) repo. Verification tax measured per ticket.

### Phase 3 — Production hardening (target: 4 weeks)

- Optional second coding runner wired as cross-checker on planner.
- Risk classifier for auto-approve eligibility.
- `launchd` user-agent for unattended runs.
- Read-only local dashboard.
- Background drift / stale-doc scanner (the §3.5 cleanup loop from research
  doc).
- Success criterion: 20 tickets / 2 weeks at < 5 min verification tax each,
  defect-escape rate < 5%.

### Phase 4 — Optional

- CAO, ACP, or another orchestration substrate if direct runner invocation
  becomes insufficient.
- Multi-repo work.
- Cloud scheduling (probably via separate Anthropic scheduling product, not
  built in here).

---

## 9. Risks & mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Selected coding runner lacks reliable non-interactive mode | Med | High | Capability probe in `deck doctor`; keep runner replaceable; planner automation blocked until probe passes. |
| Selected coding runner asks for interactive input mid-stage | Med | Med | Stage timeout + transcript capture; mark blocked and resume from state after human intervention or runner swap. |
| Deterministic provider CLI changes JSON fields | Med | Med | Use version checks and adapter contract tests for `gh`, Jira, Linear, and git commands. |
| Browser automation flakiness | High | Med | Per-evidence retries + screenshot-on-fail; mark UI tickets with a `flaky-verify` hint label. |
| Macbook sleep mid-ticket | High | Low | `caffeinate` wrapper around every long-running stage or whole `deck run`; resume-from-state if killed. |
| TCC prompts in unattended mode | Med | Med | Pre-bless harness binary; document Full Disk Access opt-in. |
| Auth token leak via prompt | Low | High | Tokens never enter prompts; deterministic adapters hold them; runners see sanitized artifacts only. |
| Agents try to suppress lints | High | Med | Lint rule forbids suppressions; verifier checks diff for added suppress comments. |
| Plan amended after execution starts | High | Med | `plan.json` is append-only with revisions; re-plan rate is a tracked metric. |

---

## 10. Achievability assessment

**Yes, this is achievable.** The basis:

1. **The deterministic pieces exist today.** `gh`, `git`, `rg`, Playwright,
   Chrome DevTools Protocol, fswatch/watchman, macOS Keychain, `launchd`, and
   `caffeinate` are mature enough for the harness substrate.
2. **The hard part is not engineering, it is taste.** Whether the harness
   produces good PRs depends on the *target repo's* taste invariants and
   error-message quality — both of which are the user's responsibility per
   `harness-research.md §3.4`. The harness is the lever; the repo's CI is
   the fulcrum.
3. **The coding runner is the main variable.** The plan isolates that risk
   behind capability probes and keeps Phase 0 model-free.
4. **Phase 0 is small enough to start now.** State dir + schemas + a typo-fix
   PR with hand-written artifacts is a 1–3 day spike. If that doesn't feel
   right, the design is wrong and we should revise before automating.
5. **The failure modes are known.** Risks above are pre-identified and
   mitigated; nothing in §9 is a research-level unknown.

What would change this answer to "no":

- If no acceptable coding runner can satisfy the non-interactive contract.
- If running multiple CLI agents in parallel on the same Mac caused
  unacceptable performance under typical hardware (test in phase 1).
- If macOS sandboxing in a future release blocked required subprocess,
  worktree, or browser automation.

None of these is currently in motion. Proceed.

---

## 11. First three concrete tasks

1. **`deck doctor`** — implement the dependency check (Python 3.10+, `git`,
   `gh`, `rg`, selected coding runner if configured, Keychain entries present).
   One Python file, exits 0/1. *Acceptance:* runs clean on this Mac and prints
   a capability matrix.
2. **State-dir schemas** — write JSON schema files for `ticket`, `brief`,
   `locator`, `plan`, `verification`, `pr`, and `events`. Use `pydantic` for
   runtime validation. *Acceptance:* `python -m agent_deck.schemas.validate
   sample/brief.json` passes.
3. **Typo-fix PR (manual artifacts)** — fork a sandbox repo; hand-write a
   `brief.json` and `plan.json`; run a stub `deck pr open` that uses `gh` to
   open the PR with the plan as description. *Acceptance:* a real PR exists
   on a real GitHub repo, opened by the CLI, with no agent involved yet.

These three close the loop on whether the foundation is sound before we add
any model into the pipeline.

---

## 12. Sources

- awslabs/cli-agent-orchestrator — <https://github.com/awslabs/cli-agent-orchestrator>
- GitHub CLI manual — <https://cli.github.com/manual/>
- sage (bash orchestrator) — search "sage orchestrator agent claude code"
- codex-headless — <https://github.com/barnii77/codex-headless>
- acpx (ACP headless client) — <https://github.com/openclaw/acpx>
- just-every/code (Codex fork w/ orchestration) — <https://github.com/just-every/code>
- Codex CLI headless issue — <https://github.com/openai/codex/issues/4219>
- awesome-cli-coding-agents — <https://github.com/bradAGI/awesome-cli-coding-agents>
- Companion research synthesis — `docs/harness-research.md`
