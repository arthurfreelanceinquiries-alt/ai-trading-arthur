# Quant Research Engine Integration — AI Trading Arthur

Status: proposed architecture / implementation specification  
Date: 14 December 2026  
Parent specifications: [Master Plan v3.0](../../PLAN_AI_TRADING_ARTHUR.md), [PRD v2.0](../../PRD_AI_TRADING_ARTHUR.md)

## 1. Purpose

Integrate the research workflow demonstrated in the supplied reference video into AI Trading Arthur. This is an extension of the existing product, not a second trading application.

The capability turns a research hypothesis into a versioned, testable strategy candidate, validates it against the project's existing market, accounting, risk and causal-data rules, and produces an auditable research verdict.

This document does not claim that the engine exists. As of this document's date, the repository is still at documentation/specification stage: no runtime engine, validated market dataset, product tests or empirical strategy results have been delivered.

## 2. Non-negotiable compatibility with the existing project

The integration MUST preserve the active Plan v3.0 and PRD v2.0 decisions:

- One combined portfolio trial with initial capital of Rp1,000,000 across venues.
- Market scope remains discovered forex instruments, crypto and all IDX equities, subject to verified instrument specifications and data availability.
- Initial risk profile remains 0.25% equity per trade, 1% daily loss cap, at most two entries per day and one open position globally.
- The 3% and 5% drawdown pause scenarios remain separate comparable trials using the same per-trade risk.
- Historical 1.40% and 2.25% risk profiles remain disabled comparisons.
- Initial implementation remains crypto spot and cash equities, with forex products admitted only when their contract, pricing and venue mechanics are represented correctly.
- Initial modes remain RESEARCH, HISTORICAL_REPLAY and PROSPECTIVE_SHADOW. Broker demo requires a separately verified adapter. LIVE remains disabled by default.
- SQLite WAL is the durable state authority. JSONL and reports are derived artifacts, not competing sources of truth.
- All results must be reproducible from code commit, protocol/config hash, data snapshot, instrument-spec snapshot, dependencies and random seed.
- The existing causal-data, fee, fill, ledger, MVC, settlement, recovery and risk requirements remain authoritative.

## 3. Integrated architecture

The new workflow is a research subsystem inside AI Trading Arthur:

1. Research Intake — captures a human-authored hypothesis, market scope, timeframe, rationale and falsifiable expectation.
2. Strategy Specification — converts the hypothesis into a typed, versioned StrategySpec. The spec declares indicators, entry/exit rules, supported markets, parameters and required data.
3. Strategy Builder — produces a strategy implementation conforming to the existing Strategy interface. Prefer constrained templates or a declarative representation first; generated Python is an optional implementation path, not an unrestricted agent workspace.
4. Test & Review Gate — runs schema validation, static checks, unit tests, causal/prefix-invariance tests, deterministic fixtures and contract tests. A failed gate prevents backtesting.
5. Research Orchestrator — schedules immutable experiments and parallelizes only independent trials after deterministic single-run execution is established.
6. Backtest Workers — execute the same canonical simulator, fill model, fee model, allocator, risk engine and ledger used by baseline replay. Workers must not implement their own alternate trading/accounting logic.
7. Validation Pipeline — performs chronological walk-forward evaluation, train-only preprocessing, purge/embargo where required, cost stress, robustness and uncertainty analysis. Sealed holdout remains single-reveal.
8. Verdict & Registry — stores every successful and failed experiment, artifacts, metrics, limitations and status. A candidate can be eligible for further shadow research without being approved for live use.
9. Research Dashboard — a separate read-only view of runs, worker status, test results, equity curves, costs, drawdown, coverage, skip reasons and verdict evidence.

## 4. Agent roles and authority boundaries

Agents may assist with research and code creation, but they are not trusted execution authorities.

| Role | Allowed responsibility | Prohibited authority |
| --- | --- | --- |
| Research Analyst | Form hypotheses, summarize evidence, propose experiments | Cannot change risk limits or approve deployment |
| Strategy Spec Author | Draft typed StrategySpec and parameter rationale | Cannot edit global protocol or execution configuration |
| Strategy Developer | Generate/update strategy module within an isolated candidate workspace | Cannot access credentials, network, live execution or risk internals |
| Test & Code Reviewer | Inspect candidate diff, run static checks and tests, report findings | Cannot waive failed mandatory gates |
| Research Orchestrator | Queue immutable experiments and collect results | Cannot alter experiment inputs after run start |
| Approval Authority | Human review of candidate evidence and explicit promotion decision | No implicit approval from an AI verdict |

The existing AI MetaFilter remains a separate model component: it predicts realized net R and accepts/skips signals. It must not be conflated with the LLM-based research agents that draft or implement candidate strategies. Neither may mutate RiskConfig, LotSizer, kill switches, credentials or LIVE mode.

## 5. Strategy implementation contract

A candidate implementation must satisfy the project's canonical Strategy interface and return typed signal intents only. It may consume only data/features available at the decision timestamp.

Candidate code must not:
- place orders or call broker/exchange APIs;
- read credentials, environment secrets or arbitrary local files;
- change risk, sizing, fees, fill assumptions, calendars or accounting;
- fetch external data during a backtest;
- inspect future bars, future labels, holdout data or other trial outputs;
- write to the durable ledger or mutate global application state.

The orchestrator supplies immutable market data, instrument specifications, feature snapshots and a run context. The canonical engine remains responsible for allocation, sizing, risk checks, fills, costs, ledger postings and PnL.

Generated code is untrusted. Execute it in a restricted subprocess/container with resource limits, no network, read-only input mounts and a narrowly scoped output directory. A strategy that cannot be safely isolated is not eligible for automated execution.

## 6. Test and review gates

Required gates, in order:

- StrategySpec schema and supported-market validation.
- Import/compile and static analysis.
- Unit tests for indicator and signal behavior, including boundary cases.
- Deterministic fixture tests for each supported market adapter.
- Prefix-invariance / lookahead tests: changing data after decision time must not change prior decisions.
- Candle-closed and available_at checks, including multi-timeframe alignment.
- Strategy interface contract tests and deterministic replay.
- Resource/time limits and sandbox escape checks.
- Reviewer report with changed files, assumptions, unsupported cases and test evidence.

A failed mandatory gate sets the candidate to REJECTED_FOR_TEST_FAILURE and blocks backtesting. Test success means only that the tested properties passed; it is not evidence of profitability.

## 7. Backtest farm and reproducibility

Parallel execution is introduced only after a serial run is deterministic and ledger reconciliation passes.

- Each job receives an immutable run manifest and unique run_id.
- Workers process independent instrument/time-window/parameter trials; no worker may share mutable portfolio or ledger state with another trial.
- A portfolio-level trial across markets must preserve one shared Rp1,000,000 capital pool and venue cash/settlement constraints. It must not be naively split into independent per-symbol accounts.
- Worker count is configurable and bounded by CPU, memory and I/O limits.
- Retries are idempotent and produce explicit attempt records; partial outputs are not verdicts.
- Aggregation validates that all expected partitions completed and that their data/config hashes match.
- Worker failure, missing partitions or inconsistent hashes produce INCOMPLETE, never PASS.

## 8. Validation and verdict semantics

Reuse the active PRD validation protocol. Do not invent a second set of metrics or gates.

Every candidate report must include:
- data coverage and exclusions by market/instrument;
- train/test windows, sample size and number of trades;
- gross and net PnL, fee/spread/slippage attribution and net R;
- drawdown, recovery, concentration, skip reasons and minimum viable capital;
- fixed-order and resized cost-stress results;
- uncertainty intervals and limitations;
- code, protocol, dependency and data snapshot identities;
- all prior trials relevant to multiple-testing interpretation.

Verdict states:

- DRAFT — hypothesis/specification is incomplete.
- BLOCKED — unsupported instrument/data/contract or unresolved dependency.
- REJECTED_FOR_TEST_FAILURE — a mandatory code or causal test failed.
- INCOMPLETE — worker, data, run or validation evidence is incomplete.
- REJECTED — completed evidence fails the defined research criteria.
- INCONCLUSIVE — evidence is insufficient, unstable or uncertain.
- ELIGIBLE_FOR_SHADOW — research criteria pass; candidate may enter prospective shadow evaluation.
- SHADOW_APPROVED — human-approved for a defined shadow protocol.
- LIVE_REVIEW_REQUIRED — a separate human, venue, product, regulatory and operational review is required.

No research verdict automatically enables broker demo or LIVE. LIVE remains disabled unless a later explicit project decision defines the exact account, venue, product, capital allocation and risk profile.

## 9. Phased implementation

This extends, rather than replaces, M0–M4 in the Master Plan:

### M0–M1: Canonical foundations (existing priority)
Build the Python package, protocol loader, three-market catalog, combined ledger, risk/MVC engine, canonical fill/fee/PnL functions and CLI trace. Add unit and regression tests. Do not build an agent swarm or backtest farm before these contracts exist.

### M2: Canonical replay and reporting
Build validated data adapters, causal event replay, calendar handling, coverage reporting, deterministic single-process backtests and HTML/read-only reports. Prove reproducibility and ledger reconciliation.

### M3: Strategy research workflow
Add StrategySpec, candidate registry, constrained strategy templates, isolated code generation where justified, test/review gates, baseline strategy trials, Ridge MetaFilter and walk-forward validation. Preserve the sealed holdout rules.

### M4: Prospective shadow and dashboard
Add shadow feed orchestration, read-only dashboard, run monitoring and recovery tests. A candidate may enter shadow only after human approval and a documented protocol.

### M5: Bounded parallel research
After serial determinism and recovery are proven, add a bounded worker queue for independent experiments, resource quotas, retry semantics and verified aggregation. This phase does not enable live trading.

## 10. Acceptance criteria

The integration is complete only when:

- Existing M0–M4 requirements remain satisfied and their tests pass.
- A hypothesis can be represented as a versioned StrategySpec.
- A candidate strategy can be generated or implemented inside the restricted strategy boundary.
- Mandatory tests and review evidence are attached to the candidate.
- A deterministic serial run can be reproduced from its manifest.
- Parallel workers produce the same aggregate result as the equivalent serial experiment within documented numerical tolerances.
- Shared-capital multi-market trials conserve cash, positions, fees and settlement balances.
- Walk-forward and cost-stress results are reproducible and all trials, including failures, are registered.
- The dashboard is read-only and displays mode, timestamps, provenance and verdict evidence.
- No AI agent or research verdict can alter risk controls, credentials or LIVE mode.
- No claim of profitability is made without verified out-of-sample and prospective evidence.

## 11. Immediate next work

1. Implement existing M0–M1 foundations as written in OPEN_TASKS.md.
2. Add the StrategySpec and candidate-registry schemas without introducing code generation yet.
3. Add serial deterministic replay and prefix-invariance tests in M2.
4. Implement constrained strategy templates and isolated candidate execution in M3.
5. Add parallel workers only as M5, after serial/ledger equivalence tests pass.

