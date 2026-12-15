# Antigravity Execution Plan — AI Trading Arthur

**Version:** 1.0  
**Date:** 15 December 2026  
**Owner:** Arthur Reezan  
**Execution target:** `main` (owner-authorized)  
**Active scope:** M0–M1 only until their acceptance gates pass  
**Status:** Agent handoff / execution instructions; not evidence of implementation

> This document turns the existing PRD, Master Blueprint, AGENTS contract, SKILLS procedures, OPEN_TASKS and Dashboard Blueprint into an executable sequence for Antigravity. It does not claim that any runtime component or test has been implemented. Antigravity must inspect the repository before choosing package paths or creating scaffolding.

## 1. Mission and source of truth

Build AI Trading Arthur as one local-first, auditable multi-market research and simulation system. The Quant Research Engine is an integrated subsystem, not a second trading product.

Read in this order before coding:
1. `AGENTS.md` — mandatory safety, authority and Git rules.
2. `README.md` and `docs/agent/PROJECT_STATE.md` — current status.
3. `docs/agent/DECISIONS.md` — active owner decisions.
4. `docs/agent/OPEN_TASKS.md` — milestone checklist and dependencies.
5. `PRD_AI_TRADING_ARTHUR.md` — product requirements and numeric examples.
6. `MASTER_BLUEPRINT_PLAN.md` and `PLAN_AI_TRADING_ARTHUR.md` — architecture and M0–M7 gates.
7. `SKILLS.md` — required task procedures.
8. `DASHBOARD_BLUEPRINT.md` — dashboard scope and deferred dependencies.

If documents conflict, follow the precedence in AGENTS.md. Do not revive superseded historical decisions. If a genuine conflict or missing owner decision blocks safe implementation, stop and report options and consequences; do not silently choose.

## 2. Locked project invariants

These are not tuning suggestions. Do not change them without a new explicit owner decision and a dated decision record.

- One shared simulated portfolio: **Rp1,000,000 per trial across venues**.
- Baseline risk: **0.25% per trade**, **1% daily cap**, at most **2 entries/day**, at most **1 globally open position**.
- Separate drawdown trials at **3%** and **5%**, with identical per-trade risk.
- Legacy risk profiles **1.40%** and **2.25%** remain disabled by default.
- Markets: discovered forex instruments, crypto, and IDX equities. Report actual discovered, verified, data-ready and replay-eligible coverage; never imply full coverage without evidence.
- Initial implementation/replay focus: crypto spot and cash equities. Other products require verified contract, calendar, fee, settlement and venue mechanics.
- Modes: RESEARCH, HISTORICAL_REPLAY and PROSPECTIVE_SHADOW. LIVE remains disabled. Broker demo requires separate adapter and account verification.
- SQLite WAL is durable state authority; JSONL/CSV/HTML/reports are derived artifacts.
- Replay, shadow and permitted adapters share canonical sizing, risk, fill, cost, ledger and PnL logic.
- Dashboard is a separate read-only process, loopback-only (`127.0.0.1)); no order, credential, risk, ledger, kill-switch, mode or LIVE mutation path.
- AI/research agents cannot mutate risk configuration, ledger, credentials, kill switch, execution mode or LIVE permission.
- No arbitrary generated Python without a hardened sandbox. No worker farm before serial determinism and ledger reconciliation pass.
- Documentation is not implementation evidence. Use SPECIFIED / IMPLEMENTED / TESTED / VERIFIED / BLOCKED accurately.

## 3. Execution protocol

### 3.1 One vertical slice at a time

Work only on the active milestone and its explicitly approved dependencies. Do not start M2, M3, dashboard runtime, M5 workers or M6 agent orchestration while M0–M1 are active. Do not build broad placeholder scaffolding.

For each task:
1. State the task ID, expected behavior and acceptance criteria.
2. Inspect existing implementation and tests before editing.
3. List intended files, dependencies and risks.
4. Implement the smallest complete vertical slice.
5. Add or update tests alongside behavior.
6. Run the narrow tests, then the available regression suite.
7. Inspect diff, status, generated files and possible secret/data leakage.
8. Update handover documents with actual evidence.
9. Commit a coherent unit to `main` under the owner-authorized repository policy.
10. Report exact commit SHA, files, commands, results, limitations and next task.

### 3.2 No assumed paths or tooling

The file targets below are logical responsibilities, not a mandate to create those exact paths. During reconnaissance, identify existing conventions and reuse them. Before adding a dependency or framework, review Python/Linux compatibility, maintenance, license, security and necessity. Record why a new dependency is required.

Do not invent test commands. Discover configured commands from repository files, CI, pyproject, Makefile, tox/nox configuration or existing docs. If no test harness exists, propose the smallest one and explain the choice before adding it.

### 3.3 Evidence labels

- **SPECIFIED:** requirement exists in project docs.
- **IMPLEMENTED:** code exists and implements it.
- **TESTED:** named test/command was actually run; include result.
- **VERIFIED:** behavior was demonstrated against appropriate fixtures/data or end-to-end evidence.
- **BLOCKED:** cannot safely proceed; include missing dependency or decision.
- **NOT IMPLEMENTED:** no implementation evidence exists.

Never upgrade a status based only on a design document, code inspection, a test that was not run, or synthetic fixtures presented as market history.

## 4. Phase 0 — Mandatory repository reconnaissance (first task)

**Task ID:** ATX-000  
**Goal:** establish the real repository state and a safe implementation plan without changing runtime code.

Inspect and report:

1. Git state: current branch, HEAD SHA, clean/dirty status, tracked/untracked files, recent commits. Do not discard or overwrite pre-existing user changes.
2. Repository tree: source packages, scripts, configuration, docs, tests, CI, examples and generated artifacts.
3. Runtime: Python version constraints, Linux assumptions, entry points, CLI, package/build configuration and dependency lock state.
4. Persistence: any existing SQLite/database schema, migrations, WAL settings, event/ledger structures and serialization conventions.
5. Domain modules: catalog, instrument specs, risk, sizing/MVC, fills, fees, PnL, allocator, adapters, replay, reporting and dashboard—mark each found/not found/partial.
6. Test/quality tooling: unit/integration tests, fixtures, formatter, linter, type checker, security checks and CI workflows. Record exact commands and whether they were run.
7. Security: secret patterns and ignore rules, network-capable code, subprocess use, file writes, broker/API integrations. Do not print secret values.
8. Documentation consistency: identify conflicting requirements, missing decisions and stale status claims.
9. Dependency/licensing concerns and any external data dependencies.

**Deliverable:** a concise reconnaissance report committed to an appropriate existing agent-doc location (reuse conventions; do not create duplicate reports if one already exists), plus an implementation map with:
- existing components to reuse;
- gaps for M0 and M1;
- proposed files/modules only after inspection;
- tests and commands available;
- blockers/owner decisions;
- task ordering and estimated scope.

**Acceptance gate ATX-000:**
- Git state and baseline SHA recorded.
- Existing files and tests inspected; no blind package scaffolding.
- Every relevant subsystem classified as found/partial/missing.
- No existing user changes overwritten.
- M0–M1 implementation plan references real repository paths and real test commands.
- No runtime code changed during reconnaissance unless a critical safety defect is found; if found, stop and report before patching.

Do not begin implementation until this gate is met.

## 5. Phase 1 — M0: configuration, protocol and instrument catalog

Execute the M0 checklist in `docs/agent/OPEN_TASKS.md`, adapted to actual repository structure.

### ATX-010 — Protocol/configuration contract
- Inspect current product protocol and PRD examples.
- Define typed, versioned configuration loading and validation.
- Validate risk values, market/mode enums, paths, numeric ranges, required fields and unsupported combinations.
- Ensure invalid or missing configuration fails closed with actionable errors.
- Freeze a canonical, immutable run manifest containing protocol/config version and hash; never mutate inputs after a run begins.
- Ensure secrets are not stored in or emitted by protocol/config logs.

**Acceptance:** valid fixtures load deterministically; invalid/missing/out-of-range configurations fail closed; manifest hash is stable for identical inputs and changes when meaningful inputs change; no secret leakage.

### ATX-020 — Instrument specification and registry
- Define/reuse a versioned InstrumentSpec with stable identity across venue symbols.
- Represent venue, market/product, symbol, base/quote/account currency, multiplier, tick/step/minimums, calendar/timezone, settlement, supported order types, fees/tax/margin/funding where relevant, source, verification state, validity dates and content hash.
- Unknown or unverified critical contract fields must remain UNKNOWN and block dependent sizing/replay; never fill gaps with guesses.
- Preserve spec revisions and effective dates.

**Acceptance:** duplicate symbols on different venues remain distinct; spec revision history is deterministic; invalid specs are rejected; unsupported/unknown fields are visible and block only dependent operations.

### ATX-030 — Catalog import and coverage
- Support documented CSV/Parquet import for FOREX, CRYPTO and IDX_EQUITY where compatible with actual repository dependencies.
- Make import repeatable/idempotent and record source, retrieval time, snapshot identity and errors.
- Handle pagination fixtures, repeated records, symbol status changes and incomplete source data.
- Report counts separately: discovered, verified, priced/data-ready, replay-eligible and skipped-by-reason.
- Synthetic fixtures must be labelled synthetic and never represented as real market history.

**Acceptance:** repeat import does not duplicate records; venue-specific identity is preserved; partial failures are visible; coverage totals reconcile; no unsupported instrument is silently marked eligible.

### ATX-040 — M0 integration and CLI
- Provide/reuse CLI entry points for protocol validation, catalog import and coverage output.
- Provide reproducible trace/diagnostic output without exposing secrets.
- Add small deterministic fixtures for each market; keep large/licensed datasets out of Git.
- Document setup and exact commands for a clean Linux environment.

**M0 exit gate:** clean environment setup; protocol validation; deterministic CLI trace; catalog identity/versioning; coverage report; no secrets in logs; tests pass. Do not mark M0 complete if any required behavior is merely documented.

## 6. Phase 2 — M1: ledger, risk, sizing and canonical simulation primitives

Begin only after M0 exit gate passes.

### ATX-110 — Ledger and portfolio accounting
- Implement durable SQLite WAL state using existing migration/schema conventions where present.
- Use balanced postings and explicit cash, reserved cash, assets, receivables, payables, fees, settlement and transfers.
- Separate venue/currency balances while preserving one shared portfolio/trial capital pool.
- Make event posting idempotent; define transaction boundaries and recovery behavior.
- Treat JSONL/reports as derived outputs, not a second authority.

**Acceptance:** postings balance; replaying an idempotent event does not double-apply it; cash/assets/liabilities/equity reconcile exactly under documented rounding; transfers are not counted as profit/deposit; recovery and restart tests pass.

### ATX-120 — Risk engine and dynamic sizing/MVC
- Implement/reuse Decimal or integer minor-unit arithmetic with explicit rounding.
- Apply baseline 0.25% current-equity risk, 1% daily cap against start-of-day equity, maximum 2 entries/day and 1 globally open position.
- Enforce separate 3% and 5% drawdown pause trials with identical per-trade risk.
- Keep 1.40% and 2.25% legacy profiles disabled by default.
- Calculate quantity against stop distance, contract multiplier, currency conversion, tick/step/minimum quantity/notional, fees, cash/margin and venue constraints.
- Recompute MVC/feasibility when equity, price, fee, FX or instrument spec changes.
- Fail closed when required conversion/contract/fee data is unknown.
- Produce explicit skip reasons and a latched pause/halt state; no agent can override it.

**Acceptance:** PRD risk examples pass exactly; no rounding-up above risk/cash limits; daily cap and entry/open-position limits hold across venues; pause state persists/restarts correctly; 3% and 5% trials are independently reproducible.

### ATX-130 — Canonical fill, fee and PnL logic
- Establish one canonical implementation shared by replay, labels and reporting.
- Define fill price, spread, slippage, commission, tax, funding and currency conversion without double charging.
- Use consistent planned-risk and target-cost assumptions for net-R labels and reports.
- Represent ambiguity, partial fills, gaps and unavailable pricing explicitly; do not assume favorable fills.

**Acceptance:** hand-calculated fixtures match; fees are booked once; gross/net PnL and net R reconcile with ledger; ambiguous or unsupported execution assumptions are surfaced rather than hidden.

### ATX-140 — Trace and M1 integration
- Add/reuse a trace-signal command that explains accepted/skipped intents, sizing, cost, fill assumptions and risk checks for each supported fixture market.
- Verify the documented regression case including Rp977,950 after a loss and daily remaining Rp1,000, where the PRD defines those assumptions.
- Produce auditable links from signal → sizing/risk decision → fill/cost → ledger postings → report.
- Test restart/replay/idempotency and cross-venue shared-capital constraints.

**M1 exit gate:** exact Rp1m portfolio allocation; balanced ledger; risk examples and skip reasons pass; canonical fill/cost/PnL reconciles; trace CLI works; deterministic replay of fixtures; no safety boundary violations.

## 7. Later milestones — gated, not authorized for early execution

These are sequencing references only. Antigravity must not start them while M0–M1 remain open.

- **M2 — Data and historical replay:** source/license review; adapters; data quality; event_time/received_at/available_at; closed candles; calendars/DST/suspensions; causal replay; fill ambiguity; cost stress; canonical HTML reports. Exit: prefix invariance, no-lookahead, repeatability and ledger reconciliation.
- **M3 — QRE MVP and MetaFilter:** hypothesis/StrategySpec/candidate registries; declarative templates first; mandatory tests; immutable trial registry; Ridge MetaFilter; walk-forward, train-only preprocessing, purge/embargo, protected single-reveal holdout and statistical uncertainty. No arbitrary Python without hardened sandbox.
- **M4 — Prospective shadow and dashboard:** human-approved shadow only; stale-feed halt; read-only local API/dashboard; SQLite read-only; loopback binding; security and outage-isolation tests. Follow `DASHBOARD_BLUEPRINT.md`; no mock data presented as connected runtime.
- **M5 — Bounded workers:** only after serial replay, deterministic repeatability, recovery and ledger reconciliation; immutable manifests, resource caps, idempotent retries, complete partition accounting and serial/parallel equivalence.
- **M6 — Research-agent orchestration:** least-privilege roles, patch-only candidate workspace, structured outputs, prompt/version/cost audit, sandbox and human checkpoints.
- **M7 — Prospective evidence and operational review:** collect 6–12 months where data permits; independent review; explicit INCONCLUSIVE allowed. No automatic live activation.

Each later milestone requires its own task plan, dependency verification and exit-gate review before work begins.

## 8. Testing and verification protocol

For every task:
1. Discover actual repository test commands; do not assume pytest or any tool is configured.
2. Add focused unit tests for boundary conditions and failure paths.
3. Add regression tests for every fixed defect.
4. Add deterministic fixtures with fixed timestamps, seeds and explicit provenance.
5. Run focused tests, then all relevant tests/quality checks.
6. Record exact command, exit code, test count and failures. Never report “pass” if not run.
7. For accounting/risk, use hand-calculated examples and invariants, not only snapshots.
8. For replay, test prefix invariance, repeatability, event ordering and ledger reconciliation.
9. For security, test write denial, least privilege, path constraints, secret redaction and fail-closed behavior as applicable.
10. Keep real-market validation distinct from synthetic-fixture tests.

A failing or unavailable test is a blocker or explicit limitation, not a reason to weaken the acceptance criteria.

## 9. Git and change management

- Work on `main` as previously authorized by the repository owner.
- Before every task, inspect branch, HEAD and working tree. If the repository has uncommitted changes, preserve them and do not overwrite or stage unrelated files.
- No force push, history rewrite, destructive cleanup, branch deletion or unauthorized merge.
- Use small, descriptive commits; do not combine unrelated milestones.
- Never commit secrets, local SQLite databases, licensed market data, large raw experiment artifacts or generated caches.
- Review `git diff --check`, full diff, status and secret scan before commit where tools exist.
- After commit, verify commit SHA and changed-file list.
- If a task requires a new dependency, record rationale, license, version constraint and lockfile change.

## 10. Checkpoint and handover template

At the end of each task, update relevant project state and report:

```text
Task ID:
Milestone:
Status: SPECIFIED / IMPLEMENTED / TESTED / VERIFIED / BLOCKED
Summary:
Files created/changed:
Existing components reused:
Design decisions and assumptions:
Commands executed:
Test results (including counts and exit codes):
Manual/integration verification:
Known limitations and risks:
Safety review:
Commit SHA:
Remaining acceptance criteria:
Next task (single concrete task):
```

Update `docs/agent/PROJECT_STATE.md`, `docs/agent/OPEN_TASKS.md`, `.agent/CURRENT_TASK.md`, `docs/agent/CONTEXT_CHANGELOG.md` and `README.md` as appropriate. Update `DECISIONS.md` only when an actual owner decision is made; agents must not manufacture owner decisions.

## 11. Stop conditions and escalation

Stop implementation and report to Arthur when:
- an active decision conflicts with PRD/blueprint and precedence does not resolve it;
- required venue, contract, fee, calendar, FX or data-rights information is unknown;
- existing user changes or repository state cannot be safely preserved;
- a migration could corrupt or irreversibly alter durable state;
- a security boundary would need to be weakened;
- a test reveals ledger imbalance, lookahead, risk overshoot, non-determinism or unsafe execution;
- a proposed dependency/framework materially changes architecture or maintenance burden;
- an implementation would require credentials, broker access, live orders or LIVE permission.

Never “solve” a blocker by inventing market data, weakening risk, bypassing tests, mutating canonical records, changing locked parameters or enabling LIVE.

## 12. Definition of done for this execution plan

This plan is operationally useful when Antigravity has:
- completed ATX-000 with a repository-specific implementation map;
- executed only M0–M1 in the initial pass;
- met each milestone exit gate with test evidence;
- kept repository status truthful and handover docs synchronized;
- preserved all project safety and capital/risk invariants.

Creating or updating this plan does not mean any implementation milestone is complete.
