# Graph Report - AI TRADING ARTHUR  (2026-12-03)

> **Graf historis.** Dibangun dari dokumen forex sebelum Plan v3.0 dan PRD v2.0. graph.json, graph.html, manifest dan cost mencerminkan proses lama. Isi dan relasi graf belum diregenerasi terhadap revisi tiga pasar. Gunakan [README](../README.md) dan [keputusan aktif](../docs/agent/DECISIONS.md) sebagai titik masuk pekerjaan.

## Corpus Check
- Corpus is ~31,611 words - fits in a single context window. You may not need a graph.

## Summary
- 195 nodes · 215 edges · 20 communities (19 shown, 1 thin omitted)
- Extraction: 92% EXTRACTED · 8% INFERRED · 0% AMBIGUOUS · INFERRED: 18 edges (avg confidence: 0.91)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Handover Changelog & Locked Decisions
- Open-Source Trading System Architectures
- FX Microstructure & Purged Validation
- Rp1M Capital Calibration & Strategies
- Risk Controls, Divergence & BI PADG Rules
- Zero-Trust AI Isolation & LLM Caveats
- Verified Academic & Regulatory Sources
- Multiple Testing & Overfitting Metrics
- Causal AI Meta-Filter & Bootstrap Gates
- PRD Audit, Dashboard & Protocol Freeze
- Meta-Labeling, Triple-Barrier & FracDiff
- Execution Roadmap & Open Milestones
- Master Plan v2.1 & PRD Guardrails
- FX Liquidity Sessions & Cost Features
- Causal HMM & Volatility Targeting
- Project State & Legacy Forex Hold
- Non-Stationarity & Adaptive Markets
- Time-Series Transformers & Foundation Models
- Tail-Gap Stress & Flash Liquidity Risk
- Walk-Forward Optimization & WFE

## God Nodes (most connected - your core abstractions)
1. `Arsitektur Sistem AI Trading End-to-End` - 12 edges
2. `DECISIONS.md — AI Trading Arthur` - 11 edges
3. `SOURCES.md — Daftar Sumber Terverifikasi (143 URL, 0 error 404)` - 11 edges
4. `M0-M3 Immediate Upgrades (Dual MIFX Profiles, Spread+ATR Slippage, 17:00 ET Swap, dual_breach_pct, DSR/WFE, SQLite WAL)` - 7 edges
5. `CONTEXT_CHANGELOG.md — Handover Evolusi Konteks Antar-AI` - 6 edges
6. `Fase 3 — Swarm Research Independen (research/01–04, 143 URL)` - 6 edges
7. `D-006 — Penolakan Tegas Pendekatan Hype (RL, Multi-Agent LLM, Zero-Shot TSFM)` - 6 edges
8. `D-009 — Anti-Overfitting: trial_registry.jsonl, DSR, WFE, CPCV, Single-Reveal Holdout` - 5 edges
9. `Milestone M2 — Data Dukascopy, Backtest M1-Subbar & Dashboard Riset Awal` - 5 edges
10. `Parameter Terkunci PROTOCOL.json v1.1.0` - 5 edges

## Surprising Connections (you probably didn't know these)
- `M0 Freeze & Scaffold Active Milestone` --references--> `Implementation Milestones M0-M4 & 3 Open Decisions`  [EXTRACTED]
  .agent/CURRENT_TASK.md → PRD_AI_TRADING_ARTHUR.md
- `Cross-Agent Handover & Graphify Token-Saving Index` --references--> `M0 Freeze & Scaffold Active Milestone`  [EXTRACTED]
  README.md → .agent/CURRENT_TASK.md
- `D-006 — Penolakan Tegas Pendekatan Hype (RL, Multi-Agent LLM, Zero-Shot TSFM)` --conceptually_related_to--> `RL Fragility & Surveys (Henderson arXiv:1709.06560, Pippas arXiv:2408.10932, Hoque arXiv:2512.10913)`  [INFERRED]
  docs/agent/DECISIONS.md → docs/agent/SOURCES.md
- `D-009 — Anti-Overfitting: trial_registry.jsonl, DSR, WFE, CPCV, Single-Reveal Holdout` --conceptually_related_to--> `Bailey & López de Prado (2014) — Deflated Sharpe Ratio (DSR)`  [INFERRED]
  docs/agent/DECISIONS.md → docs/agent/SOURCES.md
- `Zero-Trust AI Isolation & Deterministic Risk Gate` --conceptually_related_to--> `NLP/LLM as Structured Sentiment Feature Extractor (FinBERT/FinGPT/Macro Alpha)`  [INFERRED]
  research/01_arsitektur_sistem_ai_trading.md → research/02_metode_alpha_ml_forex.md

## Hyperedges (group relationships)
- **Rp1.000.000 Broker-Aligned Calibration Architecture** — plan_ai_trading_arthur_rp1m_bottleneck_diagnosis, plan_ai_trading_arthur_mifx_account_profiles, plan_ai_trading_arthur_pair_selection, plan_ai_trading_arthur_dual_track, plan_ai_trading_arthur_risk_kill_switch [EXTRACTED 1.00]
- **M0-M1 End-to-End Traceability & Safety Pipeline** — prd_ai_trading_arthur_fr_01, prd_ai_trading_arthur_fr_03, prd_ai_trading_arthur_fr_05, prd_ai_trading_arthur_fr_08, prd_ai_trading_arthur_fr_12, prd_ai_trading_arthur_qa_gate [EXTRACTED 1.00]
- **M4 Prospective Demo Reliability & Drift Guard** — prd_ai_trading_arthur_clean_architecture, prd_ai_trading_arthur_fr_09, prd_ai_trading_arthur_fr_10, prd_ai_trading_arthur_fr_11, prd_ai_trading_arthur_fr_13, prd_ai_trading_arthur_state_machine [EXTRACTED 1.00]
- **Kalibrasi Penuh Modal Rp1.000.000 (Dual-Track, DD-3%/5%, Hard SL Cap, Intraday Flat 17:00 ET)** — docs_agent_context_changelog_fase_4, docs_agent_decisions_d_002, docs_agent_decisions_d_003, docs_agent_decisions_d_004, docs_agent_decisions_d_007, docs_agent_project_state_protocol_v1_1_0 [EXTRACTED 1.00]
- **Rantai Validasi & Anti-Overfitting (Dukascopy M1, Meta-Filter, DSR/WFE/CPCV)** — docs_agent_decisions_d_005, docs_agent_decisions_d_006, docs_agent_decisions_d_008, docs_agent_decisions_d_009, docs_agent_sources_bailey_lopez_de_prado_2014, docs_agent_sources_lopez_de_prado_2018, docs_agent_sources_skfolio_cpcv [EXTRACTED 1.00]
- **Roadmap Implementasi M0–M4 & Gerbang Regulasi BI PADG 26/2025** — docs_agent_open_tasks_gate_m0, docs_agent_open_tasks_milestone_m0, docs_agent_open_tasks_milestone_m1, docs_agent_open_tasks_milestone_m2, docs_agent_open_tasks_milestone_m3, docs_agent_open_tasks_milestone_m4, docs_agent_open_tasks_tahap_4 [EXTRACTED 1.00]
- **Production Trading Safety & Execution Architecture** — research_01_arsitektur_sistem_ai_trading_nautilustrader, research_01_arsitektur_sistem_ai_trading_research_paper_live_separation, research_01_arsitektur_sistem_ai_trading_zero_trust_risk_gate, research_01_arsitektur_sistem_ai_trading_idempotency_reconciliation, research_01_arsitektur_sistem_ai_trading_event_sourcing_cqrs [EXTRACTED 1.00]
- **Recommended FX Alpha & Tabular ML Pipeline** — research_02_metode_alpha_ml_forex_tabular_gbdt_ridge, research_02_metode_alpha_ml_forex_meta_labeling, research_02_metode_alpha_ml_forex_triple_barrier_sample_uniqueness, research_02_metode_alpha_ml_forex_fractional_differentiation, research_02_metode_alpha_ml_forex_hmm_volatility_regimes, research_02_metode_alpha_ml_forex_fx_microstructure_features, research_02_metode_alpha_ml_forex_h4_h1_timeframe_recommendation [EXTRACTED 1.00]
- **Empirical Critique of Autonomous LLM & RL Trading Claims** — research_01_arsitektur_sistem_ai_trading_tradingagents, research_01_arsitektur_sistem_ai_trading_finrl, research_02_metode_alpha_ml_forex_rl_instability, research_02_metode_alpha_ml_forex_llm_nlp_feature_extraction, research_01_arsitektur_sistem_ai_trading_paper_profit_mirage_arxiv2510, research_02_metode_alpha_ml_forex_paper_glasserman_lin_2023 [INFERRED 0.95]
- **Anti-Overfitting & Statistical Validation Stack** — research_03_validasi_risiko_dan_eksekusi_wfo, research_03_validasi_risiko_dan_eksekusi_purged_embargoed_kfold, research_03_validasi_risiko_dan_eksekusi_cpcv, research_03_validasi_risiko_dan_eksekusi_pbo, research_03_validasi_risiko_dan_eksekusi_dsr, research_03_validasi_risiko_dan_eksekusi_white_rc_hansen_spa, research_03_validasi_risiko_dan_eksekusi_sealed_holdout [EXTRACTED 1.00]
- **FX Microstructure Simulation & Fail-Closed Operational Defense** — research_03_validasi_risiko_dan_eksekusi_bid_ask_quotes, research_03_validasi_risiko_dan_eksekusi_intrabar_ambiguity, research_03_validasi_risiko_dan_eksekusi_fx_slippage, research_03_validasi_risiko_dan_eksekusi_triple_swap_rollover, research_03_validasi_risiko_dan_eksekusi_cost_stress_testing, research_03_validasi_risiko_dan_eksekusi_hwm_circuit_breaker, research_03_validasi_risiko_dan_eksekusi_fail_closed_ops, research_03_validasi_risiko_dan_eksekusi_cusum_sprt [EXTRACTED 1.00]
- **Cross-Research Synthesis Mapping into Master Plan v2.0 & PRD v1.0** — research_04_pemetaan_ke_proyek_arthur_doc, plan_ai_trading_arthur_doc, prd_ai_trading_arthur_doc, research_01_arsitektur_sistem_ai_trading_doc, research_02_metode_alpha_ml_forex_doc, research_03_validasi_risiko_dan_eksekusi_doc [EXTRACTED 1.00]

## Communities (20 total, 1 thin omitted)

### Community 0 - "Handover Changelog & Locked Decisions"
Cohesion: 0.07
Nodes (29): CONTEXT_CHANGELOG.md — Handover Evolusi Konteks Antar-AI, Opsional High-Impact Economic Calendar Blackout, Fase 1 — Baseline Awal (Rencana_AI_Trading_Arthur.docx), Fase 2 — Penyempurnaan Pertama (PLAN v2.0 & PRD v1.0), Fase 3 — Swarm Research Independen (research/01–04, 143 URL), Fase 5 — Dashboard Visual Read-Only (FR-13, NFR-08), Zero-Shot TSFM Financial Failure Study (arXiv:2412.09880), DECISIONS.md — AI Trading Arthur (+21 more)

### Community 1 - "Open-Source Trading System Architectures"
Cohesion: 0.09
Nodes (21): Arsitektur Sistem AI Trading End-to-End, Event Sourcing + CQRS (Hot & Cold State), FinRL & FinRL-Meta, Freqtrade / FreqAI, Jesse, Knight Capital Group Postmortem (SEC Release No. 34-70694), Rp0 / Low-Cost Production Infrastructure, Message Bus & Deterministic Partitioning (+13 more)

### Community 2 - "FX Microstructure & Purged Validation"
Cohesion: 0.14
Nodes (15): PRD_AI_TRADING_ARTHUR.md (PRD v1.0), Bid/Ask QuoteBar Execution Modeling, Combinatorial Purged Cross-Validation (CPCV) via skfolio, Fail-Closed Ops: Broker Reconciliation, Stale-Feed Detection, WAL & Idempotent Orders, Non-Volume FX Slippage (Spread- & Volatility-Scaled), Intrabar SL/TP Path Ambiguity & Pessimistic SL-First Protocol, Lopez de Prado (2018) Advances in Financial Machine Learning, Purged & Embargoed K-Fold CV (+7 more)

### Community 3 - "Rp1M Capital Calibration & Strategies"
Cohesion: 0.16
Nodes (14): Dual-Track Accounting (Track A Alpha vs Track B MIFX Rp1M), MIFX Ultra Low & Standard Account Cost Profiles, Rp1M-Friendly Pair Selection (EUR/USD & USD/JPY), Risk Calibration & Kill-Switch v2.1 (DD-3% / DD-5% & Daily Cap Bugfix), Wave 1 Baseline Strategy (Donchian 20 M30 + Rp1M Gates), Wave 2 Strategy Families (London Compression, Pullback M30+H4, Asian MR), Clean Architecture & Mode-Agnostic Execution Adapters, FR-03 Causal Strategy Engine & Wave 1/2 Plugins (+6 more)

### Community 4 - "Risk Controls, Divergence & BI PADG Rules"
Cohesion: 0.17
Nodes (10): PLAN_AI_TRADING_ARTHUR.md (Master Plan v2.0), 01_arsitektur_sistem_ai_trading.md (@quant-arch), 02_metode_alpha_ml_forex.md (@alpha-ml), Paper-to-Live Divergence Monitoring (CUSUM & Wald's SPRT), Grossman & Zhou (1993) Optimal Investment Strategies for Controlling Drawdowns, High-Water Mark (HWM) Drawdown Circuit Breakers (Soft Throttle, Daily Loss Limit, Hard Kill-Switch), Bank Indonesia Derivatif PUVA & PADG No. 26/2025 (Pasal 32-33), 04 Pemetaan Riset Praktis ke Proyek AI Trading Arthur (Linux, Rp0, Modal Kecil & Regulasi) (+2 more)

### Community 5 - "Zero-Trust AI Isolation & LLM Caveats"
Cohesion: 0.15
Nodes (10): Common AI Trading Architectural Failure Modes, Xiao et al. (2024) - TradingAgents (arXiv:2412.20138), TradingAgents (Multi-Agent LLM), Glasserman & Lin (2023) - Assessing Look-Ahead Bias in GPT Sentiment Analysis, Grinsztajn et al. (2022) - Tree-Based Models Outperform Deep Learning on Tabular Data, Gu, Kelly, & Xiu (2020) - Empirical Asset Pricing via Machine Learning, Makridakis et al. (2022) - M5 Accuracy Competition, Zhang (2025) - Interpretable Machine Learning for Macro Alpha (+2 more)

### Community 6 - "Verified Academic & Regulatory Sources"
Cohesion: 0.18
Nodes (11): Arnott, Harvey, & Markowitz — Backtesting Protocol in the Era of ML, Bailey, Borwein, López de Prado, & Zhu (2016/2017) — PBO / CSCV, Bank Indonesia — Pengalihan Pengawasan Derivatif PUVA (10 Jan 2025), CFTC — Forex Fraud & Retail Profitability, SOURCES.md — Daftar Sumber Terverifikasi (143 URL, 0 error 404), ESMA — CFD/FX Retail Loss Disclosure (74%–89%), Gu, Kelly, & Xiu (2020) — Empirical Asset Pricing via ML, Harvey, Liu, & Zhu (2016) — t-stat > 3.0 / Multiple Testing (+3 more)

### Community 7 - "Multiple Testing & Overfitting Metrics"
Cohesion: 0.25
Nodes (8): Bailey & Lopez de Prado (2014) The Deflated Sharpe Ratio, Bailey, Borwein, Lopez de Prado, & Zhu (2016/2017) The Probability of Backtest Overfitting, Riset Validasi Strategi AI, Pemodelan Eksekusi FX, dan Rekayasa Risiko Operasional, Deflated Sharpe Ratio (DSR), Harvey, Liu, & Zhu (2016) ...and the Cross-Section of Expected Returns, Multiple Testing Problem & Selection Bias, Probability of Backtest Overfitting (PBO / CSCV), White's Reality Check & Hansen SPA (Stationary Bootstrap)

### Community 8 - "Causal AI Meta-Filter & Bootstrap Gates"
Cohesion: 0.29
Nodes (7): Cost-Aware AI Meta-Filter (Zero-Trust ACCEPT/SKIP), Arnott, Harvey & Markowitz — Backtesting Protocol in the Era of ML, Anti-Lookahead & Anti-Overfitting Validation Protocol v2.1, FR-02 Dukascopy .bi5 Data Acquisition & Quality Validator, FR-04 AI Meta-Filter & Cost-Aware Triple-Barrier Labeling, FR-06 Walk-Forward, CPCV, DSR/WFE, Stress Tests & Holdout Lock, FR-07 Selection Statistics & Stationary Block Bootstrap

### Community 9 - "PRD Audit, Dashboard & Protocol Freeze"
Cohesion: 0.29
Nodes (7): Backtest-to-Demo Divergence Detectors (CUSUM & Wald SPRT), FR-01 Protocol Freeze & SHA-256 Integrity Guard, FR-11 Immutable Audit Journal, CUSUM/SPRT & Monthly Reports, FR-13 Read-Only Visual Dashboard (HTML M2-M3 & Local Web UI M4), Non-Functional Requirements (NFR-01 to NFR-08), Frozen PROTOCOL.json Contract v1.1.0 & Journal Schema, QA Verification Suites (test_mechanics.py & test_reliability.py)

### Community 10 - "Meta-Labeling, Triple-Barrier & FracDiff"
Cohesion: 0.33
Nodes (6): Fixed-Window Fractional Differentiation (FracDiff), Low SNR & LSTM R2=0.99 Lag/Shift Illusion, Meta-Labeling (Primary Side + Secondary Filter/Sizing), Joubert (2022) - Meta-Labeling: Theory and Framework, López de Prado (2018) - Advances in Financial Machine Learning, Triple-Barrier Labeling & Non-IID Sample Uniqueness

### Community 11 - "Execution Roadmap & Open Milestones"
Cohesion: 0.40
Nodes (4): M0 Freeze & Scaffold Active Milestone, 4-Stage Execution Roadmap (M0-M4 & Stage 4 Compliance Review), Implementation Milestones M0-M4 & 3 Open Decisions, Cross-Agent Handover & Graphify Token-Saving Index

### Community 12 - "Master Plan v2.1 & PRD Guardrails"
Cohesion: 0.50
Nodes (3): Master Plan v2.1 (Rp1.000.000 Calibration), PRD v1.1 — AI Trading Arthur Technical Specification, AI Trading Arthur Repository Overview

### Community 13 - "FX Liquidity Sessions & Cost Features"
Cohesion: 0.50
Nodes (4): Riset Metode Alpha, ML, & Pemodelan Kuantitatif untuk Forex, FX Market Liquidity & Efficiency (BIS 2022/2025), FX Microstructure, Session & Spread-to-ATR Features, Retail CFD/FX Loss Rate (ESMA/FCA 74%-89%)

### Community 14 - "Causal HMM & Volatility Targeting"
Cohesion: 0.50
Nodes (4): Regime Detection (Causal HMM) & Volatility Targeting, Moskowitz, Ooi, & Pedersen (2012) - Time Series Momentum, Nystrup, Madsen, & Lindström (2018) - Dynamic Portfolio Optimization across HMM Regimes, Volatility-Adjusted Targets

### Community 15 - "Project State & Legacy Forex Hold"
Cohesion: 1.00
Nodes (3): PROJECT_STATE.md — AI Trading Arthur, Workspace Riset Terdahulu (forex-research (legacy workspace), HOLD), Snapshot Proyek Tahap 0 (Siap Implementasi M0–M1, live_allowed=false)

### Community 16 - "Non-Stationarity & Adaptive Markets"
Cohesion: 0.67
Nodes (3): Non-Stationarity & Adaptive Markets Hypothesis (AMH), Chaboud et al. (2014) - Rise of the Machines: Algorithmic Trading in FX, Neely, Weller, & Ulrich (2009) - Adaptive Markets Hypothesis in FX

### Community 17 - "Time-Series Transformers & Foundation Models"
Cohesion: 0.67
Nodes (3): Shi et al. (2025) - Kronos Foundation Model for Financial Markets, Zeng et al. (2023) - Are Transformers Effective for Time Series Forecasting?, Time-Series Transformers & Foundation Models (DLinear, PatchTST, TimesFM, Kronos)

### Community 18 - "Tail-Gap Stress & Flash Liquidity Risk"
Cohesion: 0.67
Nodes (3): BIS FX Market Liquidity & Flash Event Reports (2016/2017), Cost Stress-Testing (2x-3x Cost, +1 Bar Delay, 3x-5x ATR Tail-Gap), News Spike Liquidity Vacuum & SNB 2015 Tail-Risk Gap

## Knowledge Gaps
- **78 isolated node(s):** `Rp1M-Friendly Pair Selection (EUR/USD & USD/JPY)`, `Arnott, Harvey & Markowitz — Backtesting Protocol in the Era of ML`, `Backtest-to-Demo Divergence Detectors (CUSUM & Wald SPRT)`, `4-Stage Execution Roadmap (M0-M4 & Stage 4 Compliance Review)`, `Clean Architecture & Mode-Agnostic Execution Adapters` (+73 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 84 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **1 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Arsitektur Sistem AI Trading End-to-End` connect `Open-Source Trading System Architectures` to `Zero-Trust AI Isolation & LLM Caveats`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._
- **What connects `Rp1M-Friendly Pair Selection (EUR/USD & USD/JPY)`, `Arnott, Harvey & Markowitz — Backtesting Protocol in the Era of ML`, `Backtest-to-Demo Divergence Detectors (CUSUM & Wald SPRT)` to the rest of the system?**
  _78 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Handover Changelog & Locked Decisions` be split into smaller, more focused modules?**
  _Cohesion score 0.07195121951219512 - nodes in this community are weakly interconnected._
- **Why does `Bank Indonesia — PADG Nomor 26 Tahun 2025 (Pasal 32–33)` connect `Handover Changelog & Locked Decisions` to `Verified Academic & Regulatory Sources`?**
  _High betweenness centrality (0.027) - this node is a cross-community bridge._
- **Should `Open-Source Trading System Architectures` be split into smaller, more focused modules?**
  _Cohesion score 0.08695652173913043 - nodes in this community are weakly interconnected._
- **Should `FX Microstructure & Purged Validation` be split into smaller, more focused modules?**
  _Cohesion score 0.13725490196078433 - nodes in this community are weakly interconnected._
