# AI Trading Arthur

> **Status:** Tahap 0 — Perencanaan Terkalibrasi Modal Rp1.000.000 & Siap Masuk M0–M1 (`live_allowed = false`, `setoran riil = Rp0`)  
> **Target Lingkungan:** Linux `x86_64` + Python 3.11+ (biaya infrastruktur/alat tambahan **Rp0**)  
> **Fokus Utama:** Menguji secara objektif apakah strategi FX sistematis + **AI Meta-Filter** (`ACCEPT`/`SKIP`) mampu tumbuh bersih setelah seluruh biaya transaksi pada modal acuan virtual **Rp1.000.000**.

---

## Ringkasan Proyek

Proyek ini membangun sistem riset, validasi statistik anti-*overfitting*, dan simulasi/demo trading forex otomatis yang **deterministik, bebas *lookahead*, sadar biaya broker Indonesia (MIFX), dan berpagar risiko keras**.

Berbeda dari bot trading AI ritel pada umumnya (yang sering terjebak *RL instability*, ilusi `LSTM R² = 0.99`, atau *pre-training data leakage* pada agen LLM), sistem ini mengadopsi arsitektur praktisi kuantitatif modern:
- **Hybrid Rule-Based + AI Meta-Filter:** Aturan teknikal kausal menentukan arah & batas risiko (`donchian_m30_v1` pada Gelombang 1; 3 keluarga intraday ramah-Rp1M pada Gelombang 2), sedangkan AI (**Ridge / Logistic** di Gelombang 1; **Shallow LightGBM + Ridge** di Gelombang 2) hanya memprediksi *net expectancy* setelah biaya untuk memutuskan **`ACCEPT`** atau **`SKIP`**. AI terisolasi penuh (*Zero-Trust*) dari `RiskConfig`, `LotSizer`, dan `KillSwitch`.
- **Kalibrasi Penuh Modal Rp1.000.000 (`0,01` Lot MIFX):**
  - Mengatasi kegagalan awal anggaran `0,25%` (`Rp2.500`) yang selalu ter-skip 100% pada `0,01` lot (`Rp1.400/pip` `EUR/USD`).
  - Memprioritaskan profil **MIFX Ultra Low** (~1,2–1,3 pip dasar) dibanding Standard (~2,0 pip dasar), memakai **`EUR/USD`** + kandidat **`USD/JPY`** (~Rp933/pip), serta mengkalibrasi risiko ke **`2,25%` (`Rp22.500`, Hard SL Cap `14,0 pip`, MVC `Rp980.000`)** untuk profil **DD-5%** dan **`1,40%` (`Rp14.000`, Hard SL Cap `8,0 pip` `EUR/USD` / `12,5 pip` `USD/JPY`)** untuk profil **DD-3%**.
  - Seluruh posisi **wajib flat pukul `20:30 UTC`** sebelum rollover **17:00 ET** → **0 biaya swap & 0 *triple-swap* Rabu**.
- **Protokol Validasi Ketat:** **Dual-Track Accounting** (Track A unit kontinu vs Track B diskrit `0,01` lot Rp1M), data **Dukascopy `.bi5`** 8–10 tahun BID+ASK + cek sub-bar **M1** (`dual_breach_pct < 2%`), **Purging/Embargo**, **Deflated Sharpe Ratio (`DSR >= 0.95`)**, **Walk-Forward Efficiency (`WFE >= 50%`)**, **CPCV (`skfolio`)**, **Stationary Block Bootstrap**, **Stress Test 2×**, **Delay +1 bar**, **Tail-Gap Check**, dan **Single-Reveal Holdout 12 bulan**.
- **Dashboard Visual *Read-Only* (`FR-13`, Rp0):** Generator HTML interaktif mandiri (`Plotly`/JS) pada M2–M3 dan web lokal `127.0.0.1` (`mode=ro` SQLite WAL) pada M4 yang terisolasi total dari engine eksekusi.
- **Kepatuhan Regulasi Indonesia:** Mengacu pada **BI PADG 26/2025 Pasal 32–33** (syarat EA PUVA berizin BI dan verifikasi kemampuan margin minimal **Rp50.000.000**), proyek saat ini dijalankan **murni untuk riset & simulasi demo (`setoran riil = Rp0`, `live_allowed = false`)**.

---

## Peta Dokumen

| File | Peran |
| :--- | :--- |
| [`Rencana_AI_Trading_Arthur.docx`](./Rencana_AI_Trading_Arthur.docx) | Dokumen spesifikasi awal (referensi historis *read-only*) |
| [`PLAN_AI_TRADING_ARTHUR.md`](./PLAN_AI_TRADING_ARTHUR.md) | **Master Plan v2.1** — Arsitektur strategi, kalibrasi Rp1 juta, regulasi BI, validasi, & roadmap 4 tahap |
| [`PRD_AI_TRADING_ARTHUR.md`](./PRD_AI_TRADING_ARTHUR.md) | **PRD v1.1** — Spesifikasi teknis lengkap (`FR-01` s.d. `FR-13`, `NFR-01` s.d. `NFR-08`, skema `PROTOCOL.json`, QA Gate, & Milestone M0–M4) |
| [`research/01_arsitektur_sistem_ai_trading.md`](./research/01_arsitektur_sistem_ai_trading.md) | Riset framework open-source (FreqAI, Nautilus, LEAN, Qlib, FinRL, Jesse, VectorBT, TradingAgents), pola produksi & infrastruktur Rp0 |
| [`research/02_metode_alpha_ml_forex.md`](./research/02_metode_alpha_ml_forex.md) | Riset metode ML/AI FX (Meta-Labeling, GBDT/Ridge, HMM, RL vs Supervised, TSFM, LLM leakage) |
| [`research/03_validasi_risiko_dan_eksekusi.md`](./research/03_validasi_risiko_dan_eksekusi.md) | Riset CPCV, PBO, DSR, WFE, mikrostruktur FX Bid/Ask, rollover 17:00 ET, Fractional Kelly, & CUSUM/SPRT |
| [`research/04_pemetaan_ke_proyek_arthur.md`](./research/04_pemetaan_ke_proyek_arthur.md) | Pemetaan teknis Linux ↔ MT5 (`mt5linux`/`DWX Connect`), tarif MIFX, PADG 26/2025, & sintesis aksi |

---

## Handover AI & Hemat Kuota (`graphify-out/`)

Repo ini dilengkapi folder handover standar lintas-agen dan *knowledge graph* terindeks agar AI penerus tidak perlu membaca ulang seluruh 150+ KB dokumen setiap sesi baru:

1. **Baca file handover ringkas terlebih dahulu:**
   - [`.agent/CURRENT_TASK.md`](./.agent/CURRENT_TASK.md) — Status tugas aktif saat ini
   - [`docs/agent/PROJECT_STATE.md`](./docs/agent/PROJECT_STATE.md) — Snapshot keadaan proyek & batas izin
   - [`docs/agent/CONTEXT_CHANGELOG.md`](./docs/agent/CONTEXT_CHANGELOG.md) — **Riwayat evolusi konteks antar-AI** (apa saja yang berubah dari `.docx` awal hingga v2.1/v1.1)
   - [`docs/agent/DECISIONS.md`](./docs/agent/DECISIONS.md) — Daftar keputusan terkunci (`D-001` s.d. `D-011`) beserta alasannya
   - [`docs/agent/OPEN_TASKS.md`](./docs/agent/OPEN_TASKS.md) — Checklist Milestone M0–M4 & keputusan terbuka
   - [`docs/agent/SOURCES.md`](./docs/agent/SOURCES.md) — Indeks sumber terverifikasi
2. **Query *Knowledge Graph* (`graphify-out/`) untuk hemat token:**
   - Lihat [`graphify-out/GRAPH_REPORT.md`](./graphify-out/GRAPH_REPORT.md) untuk peta *god nodes* dan komunitas konsep.
   - Jalankan pencarian graf beranggaran token rendah sebelum membuka file panjang:
     ```bash
     graphify query "<pertanyaan>" --budget 1500
     ```
   - Buka [`graphify-out/graph.html`](./graphify-out/graph.html) di browser untuk menjelajahi hubungan antar konsep secara visual.
