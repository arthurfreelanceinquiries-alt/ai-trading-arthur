# AI Trading Arthur — Master Blueprint Plan v4.0

**Status:** Architecture and execution blueprint  
**Date:** 15 December 2026  
**Owner:** Arthur Reezan  
**Parent product spec:** [PRD_AI_TRADING_ARTHUR.md](PRD_AI_TRADING_ARTHUR.md)  
**Agent operating contract:** [AGENTS.md](AGENTS.md), [SKILLS.md](SKILLS.md)  
**Repository status:** Documentation/specification stage; runtime implementation and empirical results must be verified independently.

---

## 1. Executive vision

AI Trading Arthur is a local-first, cost-aware, zero-lookahead multi-market research and validation system. It discovers instruments and data, evaluates deterministic strategies, measures execution and capital feasibility, trains a constrained AI MetaFilter, and conducts prospective shadow research.

The Quant Research Engine shown in the reference video becomes an integrated research subsystem. It turns a hypothesis into a versioned StrategySpec, candidate implementation, test evidence, deterministic experiment, validation report, and auditable verdict. It does not become a second trading system and does not bypass the canonical portfolio, risk, execution simulation, or ledger.

**Product outcome:** a trustworthy answer to “is this strategy sufficiently specified, testable, robust, and feasible under the project's actual capital/venue constraints?” The answer may be REJECTED or INCONCLUSIVE. A profitable backtest is not the product outcome by itself.

## 2. Non-negotiable product baseline

The active baseline remains the decisions D-012–D-025 and PRD v2.0:
- Rp1,000,000 combined portfolio capital per trial.
- 0.25% risk per trade, 1% daily cap, max two entries/day, max one open position at baseline.
- Separate 3% and 5% drawdown pause trials with equal per-trade risk.
- Historical 1.40% and 2.25% risk profiles disabled by default.
- Instrument discovery across forex, crypto and all IDX equities, with coverage reported honestly.
- Initial replay focus on crypto spot and cash equities; other products only with verified contract/data/cost mechanics.
- RESEARCH, HISTORICAL_REPLAY, PROSPECTIVE_SHADOW; broker demo only with verified isolated adapter; LIVE disabled.
- SQLite WAL is durable authority; JSONL/reports are derived.
- Dashboard is read-only and localhost-bound.
- Canonical fee/fill/risk/allocator/ledger/PnL logic is shared by replay and shadow.

No plan revision silently changes these values. Any change requires a dated decision entry and a new protocol/config version.

## 3. Product architecture

```mermaid
flowchart TD
  A[Research Intake] --> B[Hypothesis Registry]
  B --> C[StrategySpec Authoring]
  C --> D[Spec Validator]
  D -->|valid| E[Candidate Builder]
  D -->|invalid| X[BLOCKED]
  E --> F[Isolated Test and Review Gate]
  F -->|pass| G[Experiment Registry]
  F -->|fail| Y[REJECTED FOR TEST FAILURE]
  G --> H[Research Orchestrator]
  H --> I[Canonical Simulator]
  I --> J[Ledger and Metrics]
  J --> K[Walk Forward and Robustness]
  K --> L[Verdict Service]
  L --> M[Human Shadow Approval]
  M --> N[Prospective Shadow]
  N --> O[Read-only Dashboard]
  P[Instrument and Data Registry] --> I
  Q[Canonical Risk and Cost Model] --> I
```

### 3.1 Core planes

1. **Control plane:** protocol, configuration, user approval, mode, candidate and trial registries.
2. **Research plane:** hypothesis, StrategySpec, candidate code/template, test/review and statistical validation.
3. **Simulation plane:** canonical data replay, allocator, risk, fill/cost, ledger and reporting.
4. **Operations plane:** ingestion jobs, bounded workers, recovery, logs, dashboard and backups.
5. **Safety plane:** sandbox, permissions, kill/pause states, sealed holdout, audit trail and live-disabled policy.

### 3.2 Authority boundaries

- LLM Researcher: proposes hypotheses, never decides account risk.
- Spec Author: creates StrategySpec, cannot alter global protocol.
- Strategy Builder: creates candidate module in isolated workspace, cannot call broker or mutate ledger.
- Reviewer: reports test findings, cannot waive mandatory failures.
- Orchestrator: schedules immutable jobs, cannot edit inputs after start.
- MetaFilter: predicts net R and ACCEPT/SKIP only.
- RiskEngine: sole owner of sizing, risk budget, limits and skip reasons.
- Ledger: sole durable financial state authority.
- Human owner: approves shadow protocol and any later operational review.
- No AI role can activate LIVE or edit credentials.

## 4. End-to-end research lifecycle

### Stage A — Research intake
Capture hypothesis ID, market rationale, source/evidence, expected mechanism, falsifiable statement, instrument universe, timeframe, data requirements, benchmark, null hypothesis, parameter ranges and known failure modes. Register before looking at evaluation results.

### Stage B — StrategySpec
Use declarative schema first. Define indicators and warmup, signal timing, entry/exit conditions, stop/target/time exit, supported product types, parameters and test vectors. The spec only emits signal intents; execution assumptions refer to the canonical engine and cannot override it.

### Stage C — Candidate build
Prefer deterministic templates or a constrained DSL. If generated Python is later justified, run only inside a hardened sandbox. The candidate receives immutable feature snapshots and emits typed SignalIntent values. No network, secrets, host filesystem, broker API, risk configuration or ledger writes.

### Stage D — Test/review gates
Schema, compile/static analysis, unit tests, fixtures, interface contract, available_at/candle close, prefix invariance, deterministic replay, resource and sandbox checks. Any mandatory failure blocks backtest.

### Stage E — Immutable experiment
Freeze protocol, candidate hash, code commit, data snapshot, instrument-spec snapshot, dependency lock, seed, date windows and run parameters. Record all trials, including failures and cancellations. Each run is reproducible and cannot mutate after start.

### Stage F — Canonical simulation
All workers call the same canonical simulator. One portfolio trial has one shared Rp1m capital pool across venues. Independent experiments may run in parallel; one portfolio cannot be split into independent per-symbol accounts. Serial run is the reference implementation.

### Stage G — Validation
Chronological train/validation/test, train-only preprocessing, purge/embargo for overlapping labels, walk-forward, fixed-order and re-sized cost stress, latency/gap/fill stress, concentration and uncertainty. Holdout is single-reveal and protected from candidate agents.

### Stage H — Verdict
Return a state with evidence, limitations, and next step. Automated verdict can permit shadow review only; it cannot authorize broker demo or live.

### Stage I — Prospective shadow
Run a human-approved, version-locked strategy against live market data without sending orders. Record signal, expected execution, canonical hypothetical fills, data freshness and divergence. Shadow does not guarantee future fills or profit.

## 5. Data and instrument foundation

InstrumentSpec must include stable ID, asset/product class, venue, symbol, base/quote/account currency, contract multiplier, tick/step/minimums, calendar/timezone, settlement, supported order types, fees/tax/margin/funding where relevant, source, verification, validity dates and hash.

Data events preserve event_time, received_at, available_at, source, instrument/spec version and raw partition hash. Validate gaps, duplicates, invalid OHLC, crossed quotes, tick sizes, stale feeds, session boundaries, DST, delisting, corporate actions and survivorship. Unknown contract/fee/currency data blocks dependent replay.

Coverage reports count discovered, verified, priced, replay-eligible and skipped instruments with reasons. Do not claim “all instruments tested” when only catalogued or partially downloaded.

## 6. Canonical portfolio, risk and accounting

All trials start with one shared Rp1m portfolio, with venue cash, reserved cash, receivables/payables, positions, margin, fees and transfers recorded separately. Internal transfer is not profit or deposit. Settlement and currency conversion are explicit.

Risk baseline: 0.25% per trade, 1% daily cap, 2 entries/day, 1 global open position; separate DD 3% and DD 5% trials. Quantity floors to venue step and must satisfy risk, cash/margin, minimum quantity/notional, tick rounding and fee rules. MVC is recomputed after equity, price, fee, FX or spec changes.

Use Decimal/integer minor units with documented rounding. Ledger postings must conserve cash/assets/liabilities. Fill, cost and net-R logic are one shared implementation. Spread/slippage embedded in fill must not be charged twice.

## 7. AI strategy research

Keep two separate AI concepts:
- **Research agents (LLM):** help author hypotheses/specs, create constrained candidates, review code, explain results.
- **MetaFilter (predictive ML):** Ridge baseline predicts realized net R and ACCEPT/SKIP; Logistic is a separately registered comparison with complete outcome definition. Fit only within training folds.

Do not introduce RL, LLM trade-decision autonomy, or zero-shot time-series models as core dependencies without a new evidence-backed decision. The agent workflow does not imply autonomous trading.

## 8. Backtest farm architecture

Begin with deterministic single-process replay. Add workers only after serial repeatability, ledger reconciliation, recovery, and serial/parallel equivalence tests pass.

Worker contract:
- immutable run manifest, run_id, attempt_id, idempotency key;
- explicit partition ownership and data/config hashes;
- bounded CPU, RAM, disk, wall time and concurrency;
- no shared mutable portfolio/ledger state;
- isolated worker output;
- deterministic retry and failure accounting;
- aggregation verifies expected partitions and hashes;
- partial or missing partitions => INCOMPLETE;
- aggregate results compared with equivalent serial run within documented tolerances.

Use local process workers before introducing distributed infrastructure. Avoid Redis/Celery or a cluster until measured throughput justifies it.

## 9. Dashboard & UX blueprint

The dashboard is a local, read-only research cockpit, not an order terminal.

Views:
1. **Overview:** mode, engine state, data freshness, active jobs, latest verdicts, portfolio trial identity.
2. **Research Pipeline:** hypothesis → spec → code → tests → run → validation → verdict.
3. **Candidate Detail:** version, diff, spec, supported instruments, test gate report, limitations.
4. **Backtest Monitor:** worker queue, progress, retries, resource usage, run hashes and completeness.
5. **Performance:** equity, underwater drawdown, net/gross PnL, fees, exposure, rolling windows, benchmarks.
6. **Validation:** walk-forward folds, OOS metrics, bootstrap CI, DSR/CPCV/WFE when defined, stress results.
7. **Coverage:** discovered/verified/data-ready/replay-eligible by market and reason.
8. **Ledger Audit:** read-only cash/asset/fee reconciliation and event trace.
9. **Verdict Board:** state, evidence, unresolved risks and human decision metadata.

UI rules: dark, high-density professional research workstation; clear status labels; avoid green “PASS” without evidence detail. Show timezone and updated_at. No place-order, resume-risk, credential, mode-switch-to-live, or destructive controls. Any future administrative action must be outside this read-only service and separately specified.

## 10. Technical direction

- Runtime: Python 3.11+ on Linux.
- Persistence: SQLite WAL for core state; append-only event/trial history; exports are derived.
- Data: adapters and local snapshots; CSV/Parquet import supported.
- Strategy: declarative StrategySpec/templates first.
- Execution simulation: canonical deterministic event-driven simulator.
- ML: Ridge baseline and strictly time-split training pipeline.
- Reports: standalone HTML/Plotly; local read-only dashboard in later milestone.
- Parallelism: bounded local process workers after equivalence proof.
- Packaging: pinned/locked dependencies and reproducible environment.
- Sandbox: isolated subprocess/container, no network, limited mounts/resources.
- No new infrastructure service without measured need.

Technology choices beyond the existing PRD remain provisional until dependency/license/maintenance review. This blueprint does not mandate a framework not already validated in the repository.

## 11. Milestone roadmap

### M0 — Repository and deterministic foundation
**Deliver:** package skeleton, configuration/protocol loader, schema/version validation, logging, CLI entry point, test harness, catalog import skeleton and data fixtures.
**Exit gate:** clean environment setup; protocol validation; reproducible CLI trace; no secrets in logs.

### M1 — Instrument catalog, ledger and risk
**Deliver:** instrument registry, venue cash allocation, ledger, Decimal math, risk/MVC, baseline allocator, canonical fill/cost/PnL functions, kill/pause states.
**Exit gate:** Rp1m allocation exact; cash/asset conservation; risk examples and skip reasons pass; drawdown comparison reproducible.

### M2 — Data ingestion and historical replay
**Deliver:** source adapters, data quality, calendars, causal event replay, canonical simulator, coverage report, baseline Donchian, deterministic HTML report.
**Exit gate:** prefix invariance, no-lookahead, replay repeatability, ledger reconciliation, ambiguity and cost stress visible.

### M3 — AI MetaFilter and Quant Research MVP
**Deliver:** Ridge MetaFilter; hypothesis and StrategySpec registry; constrained templates; candidate tests/review; immutable trial registry; walk-forward and statistical reporting.
**Exit gate:** candidate cannot bypass risk/ledger; trial can be reproduced; holdout access is protected; AI-vs-baseline comparison valid.

### M4 — Prospective shadow and read-only dashboard
**Deliver:** shadow feed, signal journal, hypothetical execution, divergence monitor after calibration, local read-only dashboard, recovery/monitoring.
**Exit gate:** no order transmission; stale data halts entries; restart and event recovery verified; dashboard cannot mutate trading state.

### M5 — Bounded parallel backtest farm
**Deliver:** local process queue, resource budgets, retry records, deterministic partitioning, verified aggregation.
**Exit gate:** serial/parallel equivalence; incomplete worker cannot produce PASS; no shared mutable ledger; kill/restart safe.

### M6 — Research agent orchestration
**Deliver:** role-limited research agents, approval checkpoints, patch-based candidate workspace, audit log, prompt/version tracking, cost budget.
**Exit gate:** agents cannot access secrets/network/trading execution; outputs are schema-validated; human approval required for shadow; no agent changes protocol/risk.

### M7 — Long-horizon evidence & operational review
**Deliver:** 6–12 month prospective shadow evidence where data availability permits, venue-specific cost calibration, independent strategy review, regulatory/operational checklist.
**Exit gate:** evidence package complete or explicit INCONCLUSIVE; no automatic live activation. Any real-money path requires a separate explicit owner decision and independent checks.

Timeline estimates are planning assumptions only; milestone exit gates—not calendar estimates—determine completion.

## 12. Cross-cutting quality gates

- Causality: available_at, closed candle, prefix invariance, no future labels.
- Accounting: conservation, idempotency, reconciliation, settlement and currency.
- Risk: all limits, reservations, rounding, overshoot and pause latch.
- Reproducibility: hashes, seed, dependency lock, immutable manifest.
- Statistics: multiple testing, uncertainty, OOS, single-reveal holdout.
- Security: sandbox, least privilege, no secrets, no network from candidates.
- Reliability: crash/restart, worker failure, idempotent retry, backup/restore.
- UX: read-only, freshness, provenance, uncertainty and incomplete states.
- Operations: logs, metrics, resource limits and documented recovery.

## 13. Definition of Done for the whole product

Product is research-ready when M0–M4 pass their gates and shadow can run safely. Parallel and autonomous research capabilities are later extensions, not prerequisites for basic correctness. A candidate is shadow-eligible only with complete evidence and human approval. “Live ready” is not an automatic project state; it requires a separate decision and venue-specific review.

## 14. Open decisions and explicit non-goals

Open:
- Verified historical data source and usage rights by market.
- Exact venue/instrument specification and cost calibration.
- Source/coverage for full IDX historical intraday universe.
- Alert channel and broker demo bridge for M4.
- Container sandbox technology and operational limits before arbitrary code execution.
- Resource limits and worker count based on actual Linux host capacity.

Non-goals:
- Autonomous live trading by LLM.
- Unrestricted code execution.
- Guarantee of positive returns.
- Dashboard order placement.
- Arbitrary distributed cluster before local worker need is measured.
- Expanding to options/derivatives without verified product contracts and risk models.

## 15. Handover protocol

Every milestone handoff updates PROJECT_STATE, OPEN_TASKS, DECISIONS (when a decision is made), CONTEXT_CHANGELOG and README. Handover reports list implemented files, commands/tests, output evidence, unresolved risks and next milestone. Do not mark completion based on documentation alone.
