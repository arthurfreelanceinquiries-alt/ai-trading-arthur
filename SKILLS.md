# SKILLS.md — AI Trading Arthur

Dokumen ini mendefinisikan skill/workflow yang boleh digunakan coding agents dan research agents. Skill adalah prosedur kerja, bukan izin untuk melewati kontrak produk atau safety boundary. Semua skill tunduk pada [AGENTS.md](AGENTS.md), [PRD](PRD_AI_TRADING_ARTHUR.md), dan [Master Blueprint](MASTER_BLUEPRINT_PLAN.md).

## Skill 01 — Repository Reconnaissance

**Tujuan:** Memahami keadaan repository sebelum mengubah apa pun.

**Input:** Permintaan task, branch/ref, dan konteks PROJECT_STATE.

**Langkah:**
1. Baca AGENTS.md, PRD, Master Blueprint, DECISIONS, PROJECT_STATE, OPEN_TASKS.
2. Periksa tree, status git, package/dependency manifest, entry points, dan tests.
3. Cari implementasi terkait; jangan mengasumsikan nama modul.
4. Buat peta dependensi minimal dan daftar file yang relevan.
5. Bedakan implemented/tested/verified dari specified.

**Output:** Reconnaissance note, risiko, scope, file target, test plan.

**Stop condition:** Konflik keputusan, working tree tak dikenal, secret exposure, atau perubahan berpotensi mengaktifkan trading.

## Skill 02 — Research Hypothesis Design

**Tujuan:** Mengubah ide pasar menjadi hipotesis yang dapat dibantah.

**Wajib berisi:** rationale, instrument universe, timeframe, data requirement, entry/exit logic, expected mechanism, null hypothesis, outcome metric, benchmark, parameter range, known failure modes, and falsifiable acceptance criteria.

**Aturan:** Hipotesis ditulis sebelum hasil trial dilihat. Hindari parameter yang dipilih dari holdout. Semua percobaan didaftarkan termasuk yang gagal. Agent tidak boleh menyatakan alpha terbukti hanya dari in-sample result.

**Output:** HypothesisCard dan draft StrategySpec; status DRAFT sampai divalidasi.

## Skill 03 — Strategy Specification Authoring

**Tujuan:** Menghasilkan StrategySpec yang eksplisit dan dapat divalidasi.

**Schema minimum:**
- strategy_id, version, hypothesis_id, author, created_at.
- markets, venues, instrument filters, timeframe, timezone/calendar.
- required fields/features, indicator definitions and warmup.
- entry/exit/stop/target/time-exit conditions.
- parameter definitions, bounds, defaults and units.
- signal availability rule, TTL, supported direction/product types.
- expected execution assumptions (referensi ke canonical engine, bukan override).
- test cases, known limitations, spec_hash.

**Aturan:** StrategySpec mendeskripsikan signal logic. Ia tidak boleh mendefinisikan ulang fee, slippage, fill, position sizing, portfolio risk, ledger, settlement, atau broker execution. Unknown spec fields memblokir candidate.

**Output:** JSON/YAML spec + schema validation report.

## Skill 04 — Strategy Implementation

**Tujuan:** Mengimplementasikan StrategySpec sebagai strategy module yang mengembalikan SignalIntent.

**Urutan:** Prefer declarative rules/template registry. Arbitrary LLM-generated Python bukan default. Implementasi harus memakai Strategy interface yang ditemukan pada repository; jangan menciptakan interface paralel.

**Batas:** Candidate hanya membaca immutable input/context yang disediakan. Tidak ada filesystem bebas, network, env, DB, broker, risk config, ledger mutation, dynamic imports, subprocess spawn, atau reflection escape. Jalankan dalam sandbox yang dibuktikan.

**Output:** Candidate patch, manifest, unit tests, contract tests, sandbox report.

## Skill 05 — Test & Causal Review

**Wajib diperiksa:**
- Spec/schema dan supported market validation.
- Compile/import, lint/static checks, dependency policy.
- Indicator warmup, boundary conditions, missing values.
- Deterministic fixture tests.
- Prefix invariance: perubahan data setelah timestamp t tidak mengubah sinyal sebelum/sampai t.
- available_at, candle-closed, timezone, DST, multi-timeframe alignment.
- No future label/holdout access.
- Deterministic replay and interface contract.
- Resource exhaustion and sandbox isolation.
- Diff review and reproducibility manifest.

**Output:** PASS/FAIL per gate dengan bukti. Satu mandatory gate gagal => REJECTED_FOR_TEST_FAILURE; jangan lanjutkan backtest.

## Skill 06 — Canonical Backtest Execution

**Tujuan:** Menjalankan trial melalui simulator utama yang kanonis.

**Preconditions:** Candidate test gate PASS, data/spec snapshots verified, immutable run manifest, protocol locked, unique run_id, deterministic seed.

**Aturan:** Tidak ada simulator kedua. Gunakan satu shared portfolio Rp1 juta per trial lintas venue, bukan akun independen per simbol. Trial pembanding memakai ledger terpisah dan identitas baru. Worker parallel hanya setelah serial determinism/reconciliation terbukti.

**Output:** Immutable run artifacts, event/ledger reconciliation, metrics, coverage, skip reasons, manifest and run status.

## Skill 07 — Statistical Validation & Anti-Overfitting

**Urutan:** Chronological split → train-only preprocessing → purge/embargo → walk-forward → cost/latency stress → robustness → uncertainty estimates → independent holdout according to sealed protocol.

**Aturan:**
- Fit scaler, feature selection, calibration, model, threshold, HMM and tuning only inside train folds.
- Trial registry append-only and includes failed/aborted trials.
- Single-reveal holdout; preserve reveal record outside run output.
- DSR/CPCV/WFE only when protocol specifies assumptions and metric definitions.
- Report insufficient sample, undefined metric and uncertainty honestly.
- Report fixed-order cost stress separately from re-sized rerun.
- No repeated holdout probing or post-hoc parameter rescue.

**Output:** ValidationReport and verdict evidence, never a guarantee of future performance.

## Skill 08 — Verdict & Candidate Promotion Review

**States:** DRAFT, BLOCKED, REJECTED_FOR_TEST_FAILURE, INCOMPLETE, REJECTED, INCONCLUSIVE, ELIGIBLE_FOR_SHADOW, SHADOW_APPROVED, LIVE_REVIEW_REQUIRED.

**Aturan:** Automated verdict may recommend next research state only. ELIGIBLE_FOR_SHADOW is not a deployment approval. SHADOW_APPROVED requires human approval and a written prospective protocol. LIVE_REVIEW_REQUIRED is a label for external human/legal/venue review, not a switch. No AI can promote to LIVE.

**Output:** Verdict record, evidence links, limitations, reviewer and human decision metadata.

## Skill 09 — Bounded Experiment Orchestration

**Tujuan:** Schedule independent, immutable trials.

**Aturan:** Serial baseline first. Each job has run_id, manifest hash, attempt ID, resource budget, timeout, idempotency key and artifact location. Retries cannot mutate inputs. Workers never share mutable portfolio/ledger state. Missing partitions or hash mismatch => INCOMPLETE. Worker count is bounded by CPU, RAM, storage and provider quotas.

**Output:** Run matrix, worker telemetry, aggregation verification.

## Skill 10 — Data Source & Instrument Onboarding

**Langkah:** Register source, verify terms/permissions, capture retrieval timestamp and raw snapshot hash, parse fixture, map source fields to canonical schema, verify product identity, calendar, contract, tick/step/minimum/fees/settlement, assess history and survivorship, publish coverage report.

**Aturan:** Unknown values remain UNKNOWN and block dependent replay. Do not silently substitute zero fees, stale prices, synthetic fills, present-day constituents, or guessed contract multipliers.

**Output:** Versioned InstrumentSpec, DataQualityReport, CoverageReport and supported/blocked status.

## Skill 11 — Risk & Ledger Change Review

**Tujuan:** Review any change touching accounting, order lifecycle, sizing, risk, drawdown, daily cap, settlement or recovery.

**Wajib:** Mathematical examples, Decimal/integer rounding policy, invariant tests, property tests where useful, migration/recovery tests, cash/position conservation and reviewer sign-off. Compare replay and shadow behavior.

**Stop condition:** Unexplained reconciliation mismatch, risk overshoot, duplicate fill, unbounded reservation, or mutation authority given to an AI agent.

## Skill 12 — Dashboard & Reporting

**Aturan:** Dashboard is read-only, separate process, localhost-only, database opened read-only, no order/resume/credential controls, no imports from execution or kill-switch modules. Reports show mode badge, timezone, timestamp, data coverage, run/protocol hashes, net costs, drawdown, skip reasons and uncertainty. Visual polish must not hide incomplete evidence.

**Output:** Reproducible HTML/read-only view and screenshot/QA evidence.

## Skill 13 — Release & Handover

**Checklist:** tests, static checks, security scan, diff review, dependency/license check, migration/recovery check, doc updates, status update, known limitations, reproducible commands, commit SHA. Never claim unrun tests passed.

**Output:** concise implementation report and next actionable task.

## Skill invocation template

For each task, state:
- Skill(s) used.
- Inputs and repository state.
- Preconditions checked.
- Actions performed.
- Evidence and tests.
- Limitations / stop reasons.
- Artifacts and next handoff.

Agents may combine skills, but must not skip preconditions or approval boundaries.
