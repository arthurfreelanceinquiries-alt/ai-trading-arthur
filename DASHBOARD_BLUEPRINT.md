# AI Trading Arthur — Dashboard Blueprint v1.0

**Status:** UX, information architecture and integration contract  
**Date:** 15 December 2026  
**Owner:** Arthur Reezan  
**Parent:** [Master Blueprint v4.0](MASTER_BLUEPRINT_PLAN.md) · [PRD v3.0](PRD_AI_TRADING_ARTHUR.md)

> This document specifies the dashboard. It does not claim that a dashboard, API, engine, database schema, or market-data feed has been implemented. Runtime technology choices remain subject to repository reconnaissance and dependency review.

---

## 1. Product role

The dashboard is the local research and operations cockpit for AI Trading Arthur. It makes the state and evidence of the system inspectable: what data is available, what research is running, what has passed or failed, how the simulated portfolio behaves, and why a candidate received its verdict.

It is **not** a broker terminal, autonomous trading interface, or second source of financial truth.

### Product principles

1. **Read-only by construction:** no order placement, cancel, resume, risk editing, credential editing, mode switching, or LIVE activation.
2. **Evidence before decoration:** every metric links to its run, data snapshot, protocol, and timestamp.
3. **Uncertainty is visible:** INCOMPLETE, INCONCLUSIVE, stale, unsupported, and ambiguous states are first-class—not hidden behind green success indicators.
4. **One canonical engine:** dashboard reads canonical registries, reports, and ledger; it never calculates an alternative PnL/risk result.
5. **Local-first and private:** bind to `127.0.0.1` by default; no public exposure or telemetry by default.
6. **Progressive delivery:** useful static reports first; live local monitoring only after stable data contracts and shadow readiness.

## 2. User and primary workflows

Single-user owner workflow:

- **Morning review:** inspect engine mode/health, market-data freshness, portfolio trial, risk state, active jobs, and recent verdicts.
- **Research review:** follow a hypothesis through spec, candidate, tests, immutable run, validation, and verdict.
- **Backtest review:** inspect run progress, completeness, provenance, metrics, stress cases, and failure reasons.
- **Portfolio audit:** reconcile cash, positions, fees, transfers, equity, and event history without modifying them.
- **Coverage review:** determine which instruments are discovered, verified, priced, and actually replay-eligible.

The interface must always identify the selected `run_id`, `trial_id`, `protocol_hash`, `data_snapshot_id`, market/venue scope, and reporting timezone where relevant.

## 3. Information architecture

Primary navigation:

1. Overview
2. Research Pipeline
3. Hypotheses
4. Candidates
5. Backtests
6. Performance
7. Validation
8. Market Coverage
9. Portfolio & Ledger
10. System Health
11. Audit Log

Global header:
- Product name and local-only indicator.
- Current environment/mode: RESEARCH, HISTORICAL_REPLAY, or PROSPECTIVE_SHADOW.
- Engine state and data freshness.
- Selected portfolio/trial context.
- Last successful refresh and displayed timezone (Asia/Jakarta for portfolio day boundaries).

No global action menu is provided in v1.

## 4. Page specifications

### 4.1 Overview — Command Center

**Purpose:** answer “is the system healthy, what is happening, and what needs attention?”

Components:
- Status strip: mode, engine state, database/read status, feed freshness, last update.
- Portfolio snapshot: initial capital, current equity, net PnL, drawdown from HWM, available/reserved cash; clearly label simulated/shadow context.
- Risk summary: active risk profile, daily remaining, DD threshold/trial, entries today, open-position count, latched pause/halt reason.
- Research activity: queued/running/completed/failed jobs and latest run completeness.
- Recent candidate verdicts with evidence state.
- Alerts/attention list: stale feed, reconciliation mismatch, incomplete run, unsupported contract, missing source, or failed worker.

Empty state must explain that no runtime data is connected yet; do not show fabricated sample balances as live values.

### 4.2 Research Pipeline

**Purpose:** trace each hypothesis to its final evidence.

Show stages:
`Hypothesis → StrategySpec → Candidate → Mandatory Tests → Immutable Trial → Canonical Replay → Validation → Verdict → Shadow Review`.

Each stage displays status, artifact ID/version, timestamps, owner/agent attribution, and blockers. Selecting a stage opens its source artifact. A blocked stage must show the exact unmet gate; a failed test cannot be manually hidden or visually overridden.

### 4.3 Hypotheses

List hypothesis ID, falsifiable statement, rationale/source, market/universe, timeframe, expected mechanism, null hypothesis, data requirements, parameter search plan, known failure modes, creation time, and lifecycle state.

Detail view includes immutable revisions and links to derived StrategySpecs and candidates. Clearly distinguish source evidence from agent-generated rationale.

### 4.4 Candidates

Candidate list:
- candidate ID and version;
- strategy family and supported product types;
- source commit/artifact hash;
- StrategySpec version;
- mandatory test status;
- latest run and verdict;
- known limitations.

Candidate detail:
- readable StrategySpec and parameters;
- code/artifact provenance and diff between versions;
- supported/unsupported instruments;
- test results (schema, static, unit, contract, fixture, prefix-invariance, determinism, sandbox);
- resource/sandbox limits and reviewer findings.

The dashboard is not a code editor and does not merge candidate patches.

### 4.5 Backtests

Table filters: status, market, strategy, date range, protocol version, and candidate. Show run ID, created/started/finished times, trial identity, progress, worker/partition counts, completeness, commit/data/spec hashes, and terminal reason.

Run detail:
- immutable manifest and configuration;
- event/log timeline;
- partition and retry history;
- expected vs received partition counts;
- resource telemetry (only when workers actually expose it);
- links to metrics, validation, and artifacts.

A partial run is INCOMPLETE. Never render missing worker partitions as zero trades or a passing result.

### 4.6 Performance

All performance values come from canonical reports/ledger snapshots. Display:
- equity curve and underwater drawdown;
- gross and net PnL, fees/tax/funding/transfer costs;
- daily and cumulative returns;
- trade count, win rate, expectancy, profit factor and net R where defined;
- exposure, turnover, concentration and contribution by market/instrument;
- rolling 6/12-month views only when the data window supports them;
- benchmark comparisons with exposure and cash assumptions.

Every chart must expose its date range, timezone, currency, sample size, run ID, and data completeness. Do not infer missing values or silently interpolate gaps. Use explicit labels for hypothetical/continuous diagnostics versus executable venue-sized results.

### 4.7 Validation & Verdicts

Display:
- walk-forward folds and chronological boundaries;
- train/validation/test sample counts;
- purge/embargo settings and train-only preprocessing provenance;
- OOS metrics and confidence intervals;
- bootstrap method, block assumptions, iteration count and seed;
- DSR/CPCV/WFE only when defined, otherwise show NOT RUN or NOT DEFINED with reason;
- fixed-order and re-sized cost stress, latency/gap/fill ambiguity;
- concentration and sample adequacy;
- verdict: DRAFT, BLOCKED, REJECTED_FOR_TEST_FAILURE, INCOMPLETE, REJECTED, INCONCLUSIVE, or ELIGIBLE_FOR_SHADOW.

Verdict detail must state what the verdict does and does not authorize. ELIGIBLE_FOR_SHADOW is not deployment approval. Human approval is external to this read-only dashboard.

### 4.8 Market Coverage

Per market, venue, source, and snapshot:
- discovered instruments;
- verified specifications;
- instruments with usable prices;
- replay-eligible instruments;
- skipped instruments grouped by reason;
- date range, bar/event counts, last retrieval time, source rights/status, and ingestion errors.

Provide instrument detail with stable ID, venue symbol, product type, spec version/validity, verification state, data quality, and replay eligibility. Do not label a market “fully covered” merely because its catalog was imported.

### 4.9 Portfolio & Ledger

Read-only audit views:
- venue/currency cash: available, reserved, receivables, payables, margin;
- positions and valuation timestamp/staleness;
- transfers in flight and settlement state;
- fees and ledger postings;
- equity/HWM/daily baseline and risk reservations;
- event sequence and reconciliation status.

Provide drill-down from an aggregate to underlying ledger events. Show balancing/reconciliation errors prominently. No manual journal adjustment or resume control.

### 4.10 System Health

Show process/service heartbeat, database read availability, last backup metadata, ingestion status, queue health, resource usage, and recent exceptions—only where a real source exposes those fields. Distinguish “not instrumented” from “healthy”.

### 4.11 Audit Log

Append-only view of protocol/config changes, candidate/run creation, agent actions, human approvals recorded by the backend, data-source updates, verdict transitions, and recovery/reconciliation events. Include actor, timestamp, object ID, before/after hashes where available, and trace correlation ID. Secrets and sensitive credential material must never be displayed.

## 5. Shared UI states and visual language

Visual direction: dark, high-density professional research workstation; restrained accent colors; legible tables and charts; avoid decorative trading-terminal noise.

Status semantics:
- **Healthy/complete:** evidence-backed and timestamped.
- **Warning:** stale/partial/degraded but inspectable.
- **Blocked/halted:** action is prevented by a defined gate or safety state.
- **Failed/rejected:** a test or process actually failed.
- **Unknown/not instrumented:** no reliable evidence exists.

Never use color alone; pair color with text/icon and reason. Do not use green PASS for a research result without its sample, scope, and evidence link. All times carry timezone. Currency is explicit (IDR or source currency). Numeric formatting must preserve precision needed for audit.

Responsive behavior:
- Desktop-first; dense tables and multi-panel analysis are primary.
- Tablet: collapse secondary panels and preserve filters/context.
- Mobile: read-only summary and drill-down; wide tables become stacked summaries or horizontally scrollable tables.
- Keyboard focus, visible focus state, semantic headings, sufficient contrast, and chart/table textual alternatives are required.

## 6. Read-only integration architecture

Conceptual boundary:

```text
Browser UI
   │ HTTP read requests / optional WebSocket events
   ▼
Local Dashboard API (separate process, 127.0.0.1)
   │ read-only repository/query layer
   ▼
SQLite WAL (read-only connection) + immutable report/artifact files
   ▲
Canonical engine / registries / reporter write the authoritative state
```

Rules:
- API uses a read-only SQLite connection (for example SQLite URI `mode=ro`) and does not import mutation services.
- Dashboard process has no broker credentials, order adapter, RiskEngine mutation API, ledger write path, or LIVE-mode permission.
- Do not share writable ORM sessions or database handles with the engine.
- Query only through explicit read models/views; avoid expensive unbounded scans on the UI request path.
- Reports and large artifacts are opened by stable artifact IDs/paths constrained to an approved output root; reject path traversal.
- Bind to loopback only. No remote bind, public tunnel, or permissive CORS by default.
- WebSocket/SSE is optional; polling is acceptable for the first functional release. Streaming must remain read-only.
- If the database is busy/unavailable, return a clear degraded state; never fall back to fabricated or stale-as-current values.

### 6.1 Provisional API resource contract

These are logical resources, not implemented routes. Final route names and schemas must be reconciled with actual database tables during M4.

| Resource | Read purpose | Example fields |
| --- | --- | --- |
| `/api/v1/overview` | Command Center snapshot | mode, engine_state, portfolio_id, equity, hwm, risk_state, freshness, updated_at |
| `/api/v1/health` | API/DB/process health | status, checks, last_success_at, degraded_reasons |
| `/api/v1/research/hypotheses` | Hypothesis registry | hypothesis_id, revision, statement, status, created_at |
| `/api/v1/research/candidates` | Candidate registry | candidate_id, version, spec_hash, test_state, latest_verdict |
| `/api/v1/runs` | Run list and filters | run_id, trial_id, status, progress, completeness, manifest_hash |
| `/api/v1/runs/{run_id}` | Run detail | manifest, timestamps, partitions, artifacts, failure_reason |
| `/api/v1/runs/{run_id}/metrics` | Canonical metrics | equity, drawdown, net_pnl, fees, trade_stats, sample_count |
| `/api/v1/runs/{run_id}/validation` | Validation evidence | folds, CI, stress, adequacy, verdict |
| `/api/v1/coverage` | Market coverage | market, venue, counts, skipped_by_reason, snapshot_at |
| `/api/v1/portfolio/{trial_id}` | Portfolio read model | cash, positions, equity, risk_state, valuation_at |
| `/api/v1/ledger/events` | Ledger audit | sequence, event_type, amount, currency, venue, reference |
| `/api/v1/audit` | Audit history | actor, action, object_id, timestamp, hashes |

Every response should include schema/API version and `generated_at`; time-series responses include timezone and range. Pagination, bounded date ranges, filtering, and stable sorting are mandatory for potentially large collections. Error responses identify unavailable resources without leaking stack traces or secrets.

## 7. Data contracts and freshness

- API read models are projections of canonical records, not independent calculations.
- Every metric is traceable to a `run_id`, `trial_id`, ledger sequence/snapshot, and source snapshot where applicable.
- Freshness is field-specific: market feed, catalog, ledger, run status, and dashboard refresh each have separate timestamps.
- Distinguish no data, delayed data, stale data, unsupported data, and API failure.
- Store timestamps in UTC; render portfolio-day boundaries in Asia/Jakarta and show timezone labels.
- A chart may not combine incompatible currencies, venues, trial IDs, or protocol versions without an explicit normalization method.

## 8. Security, privacy and reliability gates

Mandatory:
- loopback binding verified by test;
- SQLite read-only mode verified (write attempt fails);
- dashboard has no broker credential access;
- API route inventory contains only read methods in v1;
- no hidden mutation endpoints or client-side controls implying write capability;
- artifact path traversal and oversized query protections tested;
- secrets redacted from logs and error responses;
- stale/degraded states are visible;
- dashboard/API failure does not stop engine exits or core risk controls;
- database busy/restart/recovery behavior tested;
- browser/API cannot activate LIVE or alter mode/risk/ledger.

Do not expose dashboard on LAN by changing host binding as a convenience. Any future remote access requires a separate threat model and explicit design decision.

## 9. Delivery roadmap and dependencies

| Phase | Milestone | Dashboard deliverable | Dependency / exit gate |
| --- | --- | --- | --- |
| D0 | Now, design | This blueprint, page map, status semantics, provisional API contract | Align with PRD/Master Blueprint |
| D1 | M0–M1 | No live dashboard required; define read-model ownership and stable IDs while engine schemas emerge | Repository reconnaissance; ledger/catalog contracts |
| D2 | M2 | Standalone HTML/Plotly reports for coverage, replay, equity, drawdown, skip reasons | Deterministic replay and canonical report outputs |
| D3 | M3 | Research pipeline, candidate and validation report views from immutable artifacts | QRE registries, test gates, validation schema |
| D4 | M4 | Local API + read-only dashboard, overview, runs, performance, coverage, ledger, health | Shadow data path; read-only and localhost security tests |
| D5 | M5–M6 | Worker telemetry and agent audit views | Bounded workers and role-limited agent audit records |
| D6 | M7 | Long-horizon evidence and operational review views | Prospective shadow data and independent review |

Do not delay M0–M1 engine foundations to build a live dashboard against unstable schemas. Do not create mock endpoints that are mistaken for real integrations. A static design prototype may use clearly labelled synthetic data, but it must never appear as connected runtime data.

## 10. Implementation task breakdown

1. Reconnaissance: inspect existing UI/report/API packages, dependency locks, database schema, CLI and runtime entry points before adding scaffolding.
2. Define read models: identify canonical source tables/events and stable IDs; document query/index requirements.
3. Add static report views in M2 using canonical report artifacts.
4. Define API schema/version, pagination, filtering, error and freshness contracts.
5. Implement separate local API process and read-only DB access in M4.
6. Implement page shells and route navigation; connect only to real API resources.
7. Add charts/tables with provenance, timezone, currency, sample count and completeness.
8. Add security and reliability tests before exposing the local service.
9. Verify that dashboard outage cannot affect engine, exit protection, ledger, or risk state.
10. Update PROJECT_STATE, OPEN_TASKS, CURRENT_TASK, CONTEXT_CHANGELOG and README with evidence and exact implemented scope.

### Definition of Done

Dashboard v1 is complete only when:
- all displayed data comes from canonical read models/artifacts;
- key pages show real run/trial/provenance context;
- stale, incomplete, unsupported and degraded states are correctly represented;
- localhost-only and read-only properties are verified by automated tests;
- no credential/order/risk/mode mutation path exists;
- dashboard/API failure is isolated from engine operation;
- docs and handover reflect actual tested implementation.

A rendered UI or successful API response alone does not satisfy this definition.

## 11. Explicit non-goals

- Order placement, cancel/replace, broker connection or account management.
- Editing risk, capital allocation, protocol, credentials, kill switch or execution mode.
- Activating LIVE or approving shadow automatically.
- Independent PnL, risk, fill, or ledger calculations.
- Public hosting, remote access, mobile trading, or multi-user permissions in v1.
- Real-time worker/agent telemetry before those systems exist.
- Fabricated demo metrics presented as project results.

---

## 12. Handover note

This blueprint is a design artifact only. At creation time, the project status remains documentation/specification stage unless code and tests prove otherwise. Implementation priority remains M0–M1 reconnaissance and deterministic foundations; dashboard runtime work follows the dependencies above, with static canonical reports in M2 and the functional read-only cockpit in M4.
