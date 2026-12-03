# Product Requirements Document (PRD) — AI Trading Arthur

> **Versi Dokumen:** 1.1 *(Edisi Kalibrasi Penuh Modal Rp1.000.000)*  
> **Tanggal:** 3 Desember 2026  
> **Pemilik Produk:** Arthur Reezan  
> **Target Lingkungan:** Linux `x86_64` (Python 3.11+, biaya alat tambahan **Rp0**)  
> **Mode Operasional Diizinkan:** `RESEARCH`, `HISTORICAL_REPLAY`, `PROSPECTIVE_DEMO` (`LIVE_EXECUTION = DISABLED`, `live_allowed = false`)  
> **Dokumen Induk:** [PLAN_AI_TRADING_ARTHUR.md](./PLAN_AI_TRADING_ARTHUR.md) (v2.1)  
> **Basis Riset:** [research/01](./research/01_arsitektur_sistem_ai_trading.md), [research/02](./research/02_metode_alpha_ml_forex.md), [research/03](./research/03_validasi_risiko_dan_eksekusi.md), [research/04](./research/04_pemetaan_ke_proyek_arthur.md)

---

## 1. Tujuan Produk & Pernyataan Masalah

### 1.1 Masalah yang Diselesaikan
Membangun sistem trading forex otomatis berbasis AI yang benar-benar *profitable* pada modal kecil memiliki empat kegagalan klasik:
1. **Ilusi profit dari backtest bocor (*lookahead* & *overfitting*):** Model terlihat untung di data historis tetapi merugi saat dijalankan karena kebocoran data masa depan, *multiple testing* tanpa koreksi, atau meremehkan spread/slippage/swap dan *intrabar path ambiguity*.
2. **Kebuntuan fisik `0,01` lot vs modal Rp1.000.000:** Pada `EUR/USD`, lot minimum MIFX adalah `0,01` lot = **Rp1.400/pip** (kurs tetap Rp14.000/USD). Risiko 0,25% (Rp2.500/trade) hanya menyisakan ~0,29 pip setelah biaya MIFX Ultra Low, sedangkan strategi H4 ber-SL 50–90 pip menimbulkan rugi Rp72.100–Rp128.100 (7,2%–12,8% ekuitas) dalam 1 trade—langsung menembus batas drawdown 3%–5%. Oleh karena itu, v1.1 mengkalibrasi ulang **profil broker primer ke MIFX Ultra Low (~1,2–1,3 pips all-in)**, **anggaran risiko 1,40% (DD-3%) dan 2,25% (DD-5%)**, **Hard SL Cap (7–14 pip)** di timeframe **M30/H1** (serta evaluasi **USD/JPY** ~Rp933/pip), dan tetap menjalankan **Dual-Track Accounting** agar kelayakan strategi terukur baik secara murni maupun pada eksekusi diskrit Rp1.000.000.
3. **Risiko eksekusi, bug proteksi & operasional:** Order ganda (*duplicate order*), data harga basi (*stale data*), *daily loss cap* yang lebih kecil dari 1× kerugian stop-loss normal, putus koneksi, atau selisih posisi dengan broker dapat menghentikan sistem atau menimbulkan kerugian tak terkendali.
4. **Kepatuhan regulasi:** Di Indonesia, pengawasan derivatif PUVA berada di bawah Bank Indonesia (BI) sejak 10 Januari 2025 dan tunduk pada **PADG 26/2025 Pasal 32–33** (persetujuan BI bagi Penasihat Derivatif PUVA penyedia EA dan verifikasi kemampuan margin nasabah minimal **Rp50.000.000**). Proyek tetap di jalur simulasi/demo (`setoran riil = Rp0`, `live_allowed = false`).

### 1.2 Visi Produk
Membangun **mesin riset, validasi statistik, dan eksekusi demo forex otomatis yang deterministik, bebas *lookahead*, sadar biaya mikrostruktur, terkalibrasi penuh untuk modal Rp1.000.000, dan berpagar risiko keras (*hard risk-gated*)**—dengan tujuan menguji secara objektif apakah strategi berbasis aturan + filter AI mampu menghasilkan pertumbuhan ekuitas bersih positif setelah seluruh biaya MIFX.

### 1.3 Non-Goals & Batas Keamanan Mutlak (Hard Guardrails)
Sistem **secara eksplisit DILARANG** melakukan hal berikut dalam cakupan PRD v1.1:
- ❌ **Tidak ada eksekusi akun riil (`live_allowed = false`)** dan tidak ada *auto-promotion* dari demo ke akun riil.
- ❌ **AI dilarang mengubah parameter risiko:** Model AI hanya menghasilkan skor/keputusan `ACCEPT` atau `SKIP`; tidak boleh mengubah ukuran lot, memperlebar `Hard_SL_Cap`, membatalkan kill-switch, atau menonaktifkan validasi.
- ❌ **Tolak metode anti-hype:** Dilarang menggunakan *Reinforcement Learning* (`FinRL`/PPO/DQN) sebagai generator sinyal arah, *Multi-Agent LLM* (`TradingAgents`) di jalur eksekusi/backtest historis, atau *zero-shot TSFM* tanpa bukti OOS ketat.
- ❌ **Tidak ada akses kredensial akun riil / dompet / API live.** Kredensial demo (jika digunakan pada M4) wajib diisolasi lewat environment variable lokal dan tidak pernah masuk ke git atau log.
- ❌ **Tidak ada optimasi terhadap holdout:** Data holdout 12 bulan terakhir hanya boleh dibuka **sekali** setelah seluruh konfigurasi, *trial registry*, dan hash dibekukan.
- ❌ **Tidak ada klaim profit sintetis:** Hasil *mechanics test*, *historical backtest*, *historical replay*, dan *prospective demo* harus diberi label berbeda dan tidak pernah dicampur.

---

## 2. Pengguna & Pemangku Kepentingan

| Peran | Aktor | Kebutuhan Utama |
| :--- | :--- | :--- |
| **Product Owner & Quant Operator** | Arthur Reezan | Menjalankan eksperimen terukur dari CLI lokal, membandingkan hasil Track A vs Track B (Rp1 juta) pada profil MIFX Ultra Low & Standard, menerima alert kill-switch/drift, dan melakukan *manual resume* setelah audit. |
| **Independent Auditor (Agent / Review Gate)** | QA / Auditor Independen | Memverifikasi integritas hash protokol, bukti uji anti-lookahead, kelengkapan `trial_registry.jsonl`, nilai `DSR`/`WFE`/`dual_breach_pct`, serta audit kecocokan jurnal terhadap aturan risiko. |
| **Compliance / Broker Counterparty (Tahap 4)** | Pialang PUVA / BI BICARA 131 | Menerima spesifikasi produk untuk klarifikasi tertulis legalitas EA & persyaratan margin Rp50 juta (PADG 26/2025 Pasal 32–33) sebelum tahap akun riil pernah dipertimbangkan. |

---

## 3. Arsitektur Sistem Tingkat Tinggi

### 3.1 Aliran Data & Komponen Utama

```mermaid
flowchart LR
    D["Data Feed (Dukascopy .bi5 BID/ASK + M1 / M4 mt5linux Bridge)"] --> V["Integrity Validator (UTC, Gap, Crossed Quote, Collar, Holiday vs Stale)"]
    V --> F["Feature & Strategy Plugin Engine (Causal <= bar t, M30/H1/H4 Filter)"]
    F --> AI["AI Meta-Filter (Ridge/LogReg/Shallow LGBM: ACCEPT / SKIP Only)"]
    AI --> R["Dual-Track Risk & Sizing Engine (Track A Kontinu / Track B 0.01 Lot Rp1M + SL Cap)"]
    R --> KS["Kill-Switch & Circuit Breaker (DD 3% / DD 5% / Daily Cap / CUSUM-SPRT)"]
    KS --> EX["Execution Adapter (Backtest M1-Subbar / Replay / MT5 Demo x86_64)"]
    EX --> REC["Position Reconciler (Fail-Closed Broker vs Local Ledger)"]
    REC --> J["Immutable Audit Journal & SQLite WAL (JSONL + SQLite)"]
    J --> REP["Analytics, DSR/WFE, Block Bootstrap, CUSUM/SPRT & Alert Notifier"]
    J --> UI["Read-Only Visual Dashboard (HTML Riset M2-M3 / Web UI 127.0.0.1 M4, SQLite mode=ro)"]
    REP --> UI
```

### 3.2 Prinsip Pemisahan Modul (Clean Architecture)
- **Inti Strategi & Risiko Agnostik-Mode:** Kode evaluasi sinyal, gerbang SL/kompresi, AI *meta-filter*, kalkulasi sizing, dan evaluasi *kill-switch* yang berjalan di `backtest`, `replay`, dan `prospective_demo` **harus 100% kode yang sama** (mencegah *research-to-production skew*).
- **Isolasi AI *Zero-Trust*:** Modul `ai/` tidak memiliki akses ke objek `RiskConfig`, `LotSizer`, `KillSwitch`, maupun kredensial broker.
- **Isolasi Dashboard *Read-Only*:** Komponen `dashboard/` berjalan sebagai proses terpisah yang hanya membaca `SQLite WAL (mode=ro)`, `journal.jsonl`, `trial_registry.jsonl`, dan artefak riset; terisolasi total dari `ExecutionAdapter` dan `KillSwitch` sehingga *crash* pada UI tidak memengaruhi bot atau proteksi posisi, tanpa tombol order maupun akses kredensial broker.
- **Adapter Linux ↔ MT5 (Khusus M4 / Tahap 3):** Pada M0–M3 sistem berjalan 100% native Python Linux tanpa Wine/MT5. Saat memasuki M4 pada host Linux **`x86_64`**, `BrokerExecutionAdapter` memakai antarmuka abstrak:
  - `BacktestFillAdapter` (native Python + cek sub-bar M1, M0–M3).
  - `ReplayAdapter` (memutar ulang bar historis secara kronologis + *fault injection*, M2–M4).
  - `Mt5DemoBridgeAdapter` (skrip resmi MetaQuotes `mt5linux.sh` + bridge **`mt5linux` via RPyC** pada `127.0.0.1` dalam Wine/Docker `x86_64`, dengan **`DWX Connect`** berbasis file `MQL5/Files` sebagai *fallback*; **dilarang** memakai `dwx-zeromq-connector` yang telah diarsipkan atau host ARM).

---

## 4. Spesifikasi Kebutuhan Fungsional (Functional Requirements)

### FR-01 — Protocol Freeze & Integrity Guard
- Sistem membaca spesifikasi eksperimen dari `configs/PROTOCOL.json` (instrumen, timeframe eksekusi & konteks, modal Rp1.000.000, parameter strategi & *SL cap*, grid model terbatas, profil broker Ultra Low & Standard, parameter seleksi `DSR`/`WFE`/Block Bootstrap, dan rentang *holdout*).
- Sebelum eksperimen berjalan, sistem menghitung dan menyimpan **SHA-256** dari `PROTOCOL.json`, `broker_spec_*.json`, seluruh partisi data mentah, dan direktori kode inti (`src/ai_trading/`).
- **Hard Rule:** Eksekusi evaluasi holdout **wajib gagal (abort)** jika hash kode/data/protokol berbeda dari snapshot yang dibekukan saat kandidat terpilih.

### FR-02 — Akuisisi & Validasi Kualitas Data Pasar (Dukascopy `.bi5` BID/ASK + Sub-Bar M1)
- Sumber data riset primer (Rp0): **Dukascopy Historical Feed (`.bi5`)** via `TickVault` atau `dukascopy-python` minimal **8–10 tahun** data **BID dan ASK aktual** untuk **`EUR/USD`** (utama) dan **`USD/JPY`** (kandidat pembanding), disimpan lokal dalam format Parquet ber-hash SHA-256. Sampel demo MT5 MIFX / OANDA Practice dipakai hanya untuk kalibrasi *spread markup*, jam server, dan *cross-check* anomali.
- Menyimpan dan menyelaraskan candle eksekusi (**M30/H1**) beserta **sub-bar M1 BID/ASK** wajib guna mengeksekusi validasi SL/TP intrabar secara akurat.
- Validator otomatis menolak/menandai:
  - Timestamp duplikat atau tidak urut kronologis (wajib UTC);
  - *Crossed quotes* (`Bid > Ask`) atau harga ≤ 0;
  - Pelanggaran amplop OHLC (`Low > min(Open, Close)` atau `High < max(Open, Close)`);
  - Lonjakan harga tidak wajar (*price-collar sanity check* terhadap *corrupt tick/spike*);
  - Bar yang hilang (*missing bars*) pada hari perdagangan aktif, dengan **pembedaan tegas antara akhir pekan / libur resmi pasar vs gangguan *stale feed***.
- **Larangan & Gate Intrabar:** Dilarang melakukan *forward-fill* harga sintetis untuk menutupi gap. Sistem wajib menghitung **`dual_breach_pct`** (persentase transaksi/bar di mana SL dan TP sama-sama tersentuh dalam satu bar). Pada resolusi sub-bar M1, **`dual_breach_pct` wajib `< 2%`**, dan kesimpulan kelulusan OOS tidak boleh berbalik antara mode *SL-first* (pesimistis) vs *TP-first*.
- Output wajib: `data_quality_report.json` dengan status `pass: true/false`, nilai `dual_breach_pct`, dan hash SHA-256 tiap partisi.

### FR-03 — Engine Sinyal Strategi Dasar & Plugin Ramah-Rp1M (Gelombang 1 & Gelombang 2)
- **Aturan Kausalitas:** Seluruh indikator dan sinyal hanya dievaluasi tepat setelah candle eksekusi `t` selesai (*completed bar* UTC), menggunakan data `<= t`. Maksimal **`max_concurrent_positions = 1`** per profil akun.
- **Gelombang 1 (`donchian_m30_v1` — Modifikasi Donchian 20 M30 + Gerbang SL Cap Rp1M; opsi H1 terfilter sebagai pembanding):**
  - Hitung `HH_20(t) = max(High[t-20..t-1])`, `LL_20(t) = min(Low[t-20..t-1])`, `ATR_14(t)` dan `ATR_100(t)` (Wilder).
  - Sinyal arah: `LONG` jika `Close[t] > HH_20(t)`; `SHORT` jika `Close[t] < LL_20(t)`; `NONE` selain itu.
  - **4 Gerbang Wajib sebelum Entry pada `t+1` (jika ada yang gagal → `SKIP`):**
    1. *Compression Gate:* `ATR_14(t) / ATR_100(t) <= 0.85` (menolak breakout yang sudah melebar ekstrem).
    2. *Cost Gate:* `spread_pips(t) <= max_entry_spread_pips` (`0.6` pip Ultra Low; `2.2` pip Standard) dan `spread_pips(t) / ATR_14_pips(t) <= 0.20`.
    3. *Session & Rollover Flat Gate:* Entry hanya diizinkan pukul **`07:00–16:00 UTC`** (London–NY overlap); seluruh posisi **wajib flat pukul `20:30 UTC`** sebelum rollover harian/triple-swap **17:00 ET** (sehingga biaya swap = 0).
    4. *SL-Band Gate Rp1M:* `sl_pips = 1.5 * ATR_14_pips(t)` wajib memenuhi **`7.0 <= sl_pips <= SL_CAP_MAX`** (`14.0` pip DD-5% EURUSD Ultra Low / `13.0` pip Standard; `8.0` pip DD-3% EURUSD Ultra Low / `7.5` pip Standard / `12.5` pip DD-3% USDJPY). Di luar rentang → `SKIP` (`SL_OUT_OF_RP1M_BAND`).
  - Eksekusi entry pada `Ask_open[t+1]` (Long) / `Bid_open[t+1]` (Short), **`SL = sl_pips`**, **`TP = 2.0 * sl_pips`**, dan *Time Exit* maksimal **16 bar M30 (8 jam)** atau flat wajib **`20:30 UTC`**.
- **Arsitektur Plugin Gelombang 2 (3 Keluarga Strategi Ramah-Rp1M, mengeliminasi wacana H4-only di Track B karena SL H4 50–90 pip tidak muat di Rp1 juta):**
  1. **Keluarga A (`london_compression_v2` — London Open Compression-to-Expansion, `M15/M30`):** Menghitung *Asian Box* (`02:00–06:30 UTC`) dengan syarat `7.0 <= box_range_pips <= 22.0` dan `box_range_pips <= 0.65 * ADR_20`. Entry (`07:00–10:30 UTC`, maks 1 trade/hari) saat breakout `± 0.1 * ATR_14(t)`, `sl_pips = min(0.65 * box_range_pips, 1.5 * ATR_14_M30(t))` dalam `[7.0, SL_CAP_MAX]`, `TP = 2.0 * sl_pips`, flat `16:00 UTC` (atau `20:30 UTC`).
  2. **Keluarga B (`session_pullback_m30_h4_v2` — Session Trend Pullback M30 terfilter Tren H4 kausal):** Konteks tren dari bar H4 selesai terakhir (`EMA_20_H4 > EMA_50_H4` & `Close_H4 > EMA_20_H4` untuk Long), entry di M30 (`07:30–15:30 UTC`) saat *pullback* ke `EMA_20_M30 ± 0.25 * ATR_14_M30` + candle konfirmasi + `RSI_14_M30` (`[40, 58]` Long / `[42, 60]` Short), `sl_pips` di `[7.0, SL_CAP_MAX]`, `TP = 2.2 * sl_pips`, *time exit* 12 bar M30 (6 jam) atau flat `20:30 UTC`.
  3. **Keluarga C (`asian_mr_v2` — Asian Mean-Reversion Terkalibrasi, Khusus Profil Ultra Low):** Aktif `00:00–05:00 UTC` saat `ATR_14_M30 / ATR_100_M30 <= 0.80`, `Causal_HMM_HighVol_Prob(t) < 0.35`, `|Close_H4 - EMA_20_H4| < 1.5 * ATR_H4`, `spread_pips <= 0.5`, dan `spread_to_atr <= 0.15`. Sinyal `Z_20(t) <= -2.0` / `>= +2.0` + candle penolakan, `sl_pips = 1.2 * ATR_14_M30(t)` dalam `[7.0, min(11.0, SL_CAP_MAX)]`, `TP = max(EMA_20_M30(t), 1.5 * sl_pips)`, wajib flat **`06:15 UTC`**.

### FR-04 — AI Meta-Filter & Cost-Aware Triple-Barrier Labeling
- **Vektor Fitur Kausal (`<= bar t`):**
  - *Biaya & Volatilitas:* `cost_to_sl_ratio` (`(spread_pips + comm_equiv_pips + slippage_pips) / sl_pips` — hard-reject jika `> 0.22` Ultra Low atau `> 0.30` Standard), `spread_to_atr_ratio`, `atr_14_m30`, `atr_ratio_14_100`, `rolling_atr_pct_100`.
  - *Struktur Harga & Konteks Multi-Timeframe:* `bar_body_to_range`, `adr_used_pct` (rasio rentang hari berjalan terhadap `ADR_20`), `trend_alignment_h4` (`(Close_H4 - EMA_50_H4) / ATR_14_H4`), dan `hmm_low_vol_filtered_prob` (wajib *causal filtered* $P(S_t \mid Y_{1:t})$, dilarang *smoothed*).
  - *Waktu & Sesi:* `hour_sin`, `hour_cos`, `session_code`, `minutes_to_rollover` (jarak ke 17:00 ET).
- **Cost-Aware Triple-Barrier Labeling (Sub-bar M1 BID/ASK):**
  - Memasukkan total friksi round-trip (`c_pips = 1.5` Ultra Low / `2.3` Standard termasuk slippage): `TP_gross_pips = tp_mult * sl_pips + c_pips` agar label positif benar-benar menghasilkan `R_net >= tp_mult` setelah biaya.
  - *Vertical barrier* mengikuti batas waktu sesi (`20:30 UTC` / `06:15 UTC` / `max_hold_bars`).
  - Target model: `net_R = (gross_pnl_idr - all_in_cost_idr) / (sl_pips * pip_val_idr + all_in_cost_idr)`.
- **Model & Keputusan:**
  - Gelombang 1: **Ridge Regression** (pembanding **Logistic Regression Meta-Labeler** dalam grid beku). Gelombang 2: opsi **Shallow Regularized LightGBM** (`max_depth <= 3`) yang di-*blend* dengan Ridge, dilengkapi *sample uniqueness weighting*.
  - Aturan `ACCEPT`: `EV_net = p_hat * avg_R_win - (1 - p_hat) * 1.0 > tau_margin` (`tau_margin >= 0.10R` dari fold train/val).
  - Output terstruktur: `{model_version, predicted_net_r, win_probability, decision: "ACCEPT" | "SKIP", reason_code}`.
  - **Boundary Mutlak:** Modul AI tidak memiliki akses ke `RiskConfig`, `LotSizer`, atau `KillSwitch`.

### FR-05 — Dual-Track Position Sizing, Profil Ganda MIFX & Simulator Biaya Realistis
- Setiap sinyal `ACCEPT` dihitung paralel pada **Track A (`TRACK_A_ALPHA`)** dan **Track B (`TRACK_B_MIFX_1M`)**:
  - **Track A (Unit Kontinu):** Memakai sinyal, `Hard_SL_Cap`, dan tarif biaya proporsional identik (diuji terpisah untuk Ultra Low & Standard), dengan ukuran posisi kontinu (`1,40%` / `2,25%`) ditambah seri pembanding ternormalisasi **`net R-multiple`** (`0,5%–1,0%`) untuk mengukur kemurnian *alpha* bebas distorsi *step-function* `0,01` lot.
  - **Track B (Diskrit `0,01` Lot Rp1.000.000):** Mematuhi spesifikasi MIFX eksak (`min_lot = 0,01`, `lot_step = 0,01`, fixed rate `Rp14.000/USD`, `contract_size = 100.000`, leverage `1:100`).
- **Profil Broker Ganda di `configs/`:**
  1. **`configs/broker_spec_mifx_ultralow.json` (Primer):** Spread tipikal ~0,2–0,3 pip + komisi **`$0,10` per `0,01` lot *settled*** (setara 1,0 pip) → **~1,2–1,3 pips all-in** (~Rp1.680–Rp1.820 per `0,01` lot `EUR/USD`, sebelum slippage).
  2. **`configs/broker_spec_mifx_std.json` (Pembanding):** Spread tipikal ~1,8 pips + komisi MT5 **`$0,02` per `0,01` lot *settled*** (`$0,01` open + `$0,01` close) → **~2,0 pips all-in** (~Rp2.800 per `0,01` lot `EUR/USD`, sebelum slippage).
  3. **Evaluasi Pair:** `EUR/USD` utama (Rp1.400/pip pada `0,01` lot); `USD/JPY` kandidat (~Rp933/pip pada kurs 150) jika verifikasi spread demo memenuhi `spread_to_atr <= 0.20`.
- **Kalibrasi Risk Budget & Hard SL Cap (Minimal Bertahan ≥ 2 SL Beruntun pada Rp1.000.000):**
  - **Profil DD-3% (HWM pause di Rp970.000 / DD Rp30.000):** `risk_per_trade_pct = 0.0140` (**Rp14.000/trade**; 2 SL beruntun = Rp28.000 < Rp30.000 dengan buffer *overshoot* Rp2.000, batas keras 1,50% = Rp15.000). **Hard SL Cap:** `EUR/USD` = **`8,0 pip`** (Ultra Low: `11.200 + 2.450 = Rp13.650 <= Rp14.000`, `raw_lots = 0,01026`) / **`7,5 pip`** (Standard: `10.500 + 3.500 = Rp14.000`, `raw_lots = 0,01000`); `USD/JPY` = **`12,5 pip`** (`~Rp13.295` <= Rp14.000).
  - **Profil DD-5% (HWM pause di Rp950.000 / DD Rp50.000):** `risk_per_trade_pct = 0.0225` (**Rp22.500/trade**, mode *2-loss survival* dengan buffer *slippage overshoot* Rp5.000; batas keras 2,50%). **Hard SL Cap:** `EUR/USD` = **`14,0 pip`** (Ultra Low) / **`13,0 pip`** (Standard). *(Mode opsional 3-loss survival 1,50%–1,67% menurunkan Hard SL Cap ke 8,5–10,0 pip).*
  - Jika `SL_pips > Hard_SL_Cap` sehingga `raw_lots < 0.01`, Track B menolak order dengan reason code **`SL_CAP_EXCEEDED`** (atau `LOT_BELOW_MINIMUM`) dan mencatatnya di jurnal.
- **Cek Margin Leverage 1:100:** `0,01` lot `EUR/USD` memakai margin ~Rp147.000–Rp154.000 (~15% ekuitas Rp1 juta); pada ekuitas Rp950.000, *margin level* masih >600%. Wajib memvalidasi `free_margin >= required_margin` sebelum entry dan menjaga `max_concurrent_positions = 1`.
- **Pemodelan Slippage & Rollover:**
  - **Slippage non-volume berbasis spread + ATR** (menghindari `VolumeShareSlippageModel = 0` di FX OTC), diterapkan asimetris sebagai penalti tambahan saat SL terpicu (market order) dan saat *gap*.
  - **Rollover 17:00 New York Time (ET)** (`21:00 UTC` EDT / `22:00 UTC` EST) beserta **triple-swap Rabu** dimodelkan lengkap jika ada skenario uji *overnight*, sekaligus memverifikasi flat otomatis `20:30 UTC` pada strategi intraday ramah-Rp1M.
- **Metrik Minimum Viable Capital (MVC):** Dihitung per sinyal & bulanan. Pada anggaran 2,25% dan SL 14 pip Ultra Low (total risiko worst-case ~Rp22.050), **MVC = Rp980.000 (< Rp1.000.000)** sehingga Track B eksekutabel secara nyata.

### FR-06 — Walk-Forward Validator, CPCV, DSR/WFE, Stress Test & Holdout Lock
- Menjalankan pembagian kronologis *walk-forward* (train window → purge/embargo ≥ 24–36 bar M30/H1 + 24 jam → OOS test window) dengan melatih ulang model AI hanya pada data train masing-masing fold.
- Membandingkan 3 sistem secara paralel: **Kas (0%)**, **Strategi Dasar (tanpa AI)**, dan **Versi AI**.
- **Anti-Multiple-Testing & Audit Overfitting:**
  - Setiap percobaan dicatat permanen ke `trial_registry.jsonl` (append-only).
  - Menghitung **Deflated Sharpe Ratio (`DSR`)** memakai jumlah percobaan $N$ aktual dari `trial_registry.jsonl` (koreksi *skewness* & *kurtosis*, syarat kelulusan **$p_{\text{DSR}} \ge 0.95$**) serta **Walk-Forward Efficiency (`WFE = OOS / IS >= 50%`)** dengan sampel minimal ≥ 100–200 trade OOS di Track A.
  - Menjalankan audit **Combinatorial Purged Cross-Validation (`CPCV`)** pada set development (menggunakan library *open-source* BSD-3 `skfolio.model_selection.CombinatorialPurgedCV`) sebelum membuka *sealed holdout*.
- **Paket Uji Ketahanan Wajib untuk SL Sempit (7–15 Pip):**
  1. **Stress Test Biaya 2×** (menggandakan spread & slippage — pada SL 8–14 pip friksi 2× naik ke ~3,5 pip Ultra Low / ~5,0 pip Standard);
  2. **Delay +1 Bar Perturbation** (menggeser eksekusi 1 bar lebih lambat pada M30/H1);
  3. **Tail-Gap Check** (menyuntikkan slippage ekstra +3–5 pip pada 1–2% SL terburuk / volatilitas berita makro guna mengukur `overshoot_idr`);
  4. **Sub-Bar M1 Gate** (`dual_breach_pct < 2%` dan status kelulusan tidak berbalik antara *SL-first* vs *TP-first*).
- Mengunci data holdout 12 bulan terakhir hingga perintah eksplisit `evaluate-holdout` dijalankan dengan verifikasi kecocokan hash protokol; mencatat `holdout_revealed = true` permanen setelah dibuka 1×.

### FR-07 — Statistik Seleksi (Rolling Windows & Stationary Block Bootstrap)
- Menghitung kinerja *rolling 6 bulan* dan *rolling 12 bulan* OOS pada Track A dan Track B: median *net return*, periode terburuk, proporsi periode untung, dan *max recovery time*.
- Menjalankan **Stationary Block Bootstrap** (parameter beku: `block_days = 15`, 10.000 iterasi, `random_seed` tetap) untuk menghitung selisih kinerja `AI − Strategi Dasar` beserta interval kepercayaan 95% (CI 95%).
- Keputusan otomatis berbasis aturan (`ELIGIBLE` vs `REJECTED`) dengan daftar gate gagal eksplisit (mis. `CI_INCLUDES_ZERO`, `FAILS_2X_STRESS`, `FAILS_DELAY_1BAR`, `DSR_BELOW_0_95`, `WFE_BELOW_50PCT`, `DUAL_BREACH_ABOVE_2PCT`, `SINGLE_PERIOD_CONCENTRATION`, `MEDIAN_6M_NON_POSITIVE`).

### FR-08 — Dual Drawdown Kill-Switch, Kalibrasi Daily Loss Cap & Margin Guard
- Pada mode replay & demo berjalan, sistem menjalankan **dua instance profil risiko paralel** dengan sinyal identik:
  - **Profile DD-3%:** jeda jika ekuitas turun ≥ 3% dari *high-water mark* (awal: Rp970.000 dari Rp1.000.000).
  - **Profile DD-5%:** jeda jika ekuitas turun ≥ 5% dari *high-water mark* (awal: Rp950.000 dari Rp1.000.000).
- **Perbaikan Bug `daily_loss_cap`:** Nilai lama `1%` (Rp10.000) lebih kecil daripada 1 kali rugi stop-loss `0,01` lot (Rp14.000–Rp22.500) sehingga akan selalu memicu `HALTED_DAILY_CAP` pada kekalahan pertama. Nilai wajib direkalibrasi menjadi **`daily_loss_cap = max(2.5%, 1 × max_loss_per_trade + buffer)`**:
  - **DD-5%:** `daily_loss_cap_pct = 0.025` (**Rp25.000**) + **`max_trades_per_day = 2`**.
  - **DD-3%:** `daily_loss_cap_pct = 0.015` (**Rp15.000**) + **`max_trades_per_day = 2`**.
- Ekuitas dihitung *mark-to-market*: `equity = balance + unrealized_pnl - accrued_swap_commission`.
- Saat ambang tersentuh: ubah state ke `PAUSED_DD_LIMIT`, blokir entry baru, batalkan pending entry, **pertahankan SL keras di sisi server broker** pada posisi terbuka, kirim alert instan + catat `overshoot_idr`. Aktivasi ulang hanya melalui CLI eksplisit (`resume --profile <id> --audit-note "..."`).

### FR-09 — Idempotency & Position Reconciliation (Fail-Closed)
- Setiap sinyal memiliki kunci deterministik: `signal_id = sha256(symbol + timeframe + bar_close_utc + strategy_version + direction)`.
- Sebelum mengirim order ke adapter, sistem mengecek store persisten SQLite (`UNIQUE(signal_id)`): pengiriman ulang kunci yang sama ditolak secara *idempotent*.
- Sebelum setiap order baru dan saat *startup* di mode demo M4, sistem menjalankan `reconcile_positions()` membandingkan posisi terbuka lokal vs posisi terbuka broker. Jika terdapat ketidakcocokan (jumlah, arah, lot, atau SL) → transisi *fail-closed* ke `HALTED_RECON_MISMATCH` dan kirim alert.

### FR-10 — Fault Tolerance, SQLite WAL & Graceful Recovery
- **Stale Data Detection:** Jika timestamp bar terbaru tertinggal melebihi `max_staleness_seconds` pada jam pasar aktif (bukan libur/akhir pekan) → transisi ke `HALTED_STALE_DATA` dan tolak sinyal baru.
- **SQLite WAL & Crash Recovery:** Store lokal wajib mengaktifkan `PRAGMA journal_mode=WAL; PRAGMA synchronous=NORMAL;` untuk pemulihan cepat dan aman dari `kill -9`. Saat startup pasca crash, sistem memulihkan status kill-switch & `peak_equity`, lalu menjalankan rekonsiliasi sebelum kembali ke `ACTIVE`.
- **Log Rotation:** File log operasional dibatasi ukurannya (rotasi harian/ukuran) agar disk Linux tidak penuh selama pemantauan demo jangka panjang.

### FR-11 — Immutable Audit Journal, Deteksi Divergensi CUSUM/SPRT & Pelaporan Bulanan
- Setiap event siklus hidup dicatat ke jurnal *append-only* (`journal.jsonl` + SQLite WAL).
- **Deteksi Divergensi Demo M4 (Wajib untuk SL 7–15 Pip):**
  1. **CUSUM Mikrostruktur:** Memantau selisih `(realized_slippage_pips - sim_slippage_pips)` untuk mendeteksi pergeseran $\delta = +0,3\text{ pip/sisi}$ ($k = 0,15$). Jika ambang terlampaui → transisi otomatis ke **`HALTED_EXECUTION_DRIFT`** dan kirim alert.
  2. **Wald's SPRT Alpha:** Memantau aliran `net_R_multiple` per trade ($H_0: \mu_0 = \text{ekspektansi OOS}$ vs $H_1: \mu_1 \le 0$, $\alpha = 0,05$, $\beta = 0,10$, batas $\ln A \approx 2,89$, $\ln B \approx -2,25$) untuk mendeteksi degradasi strategi lebih dini dalam ~15–40 trade.
- Generator laporan bulanan (`reports/YYYY-MM_report.md` & `.json`) menampilkan: ekuitas awal/akhir Track A & Track B, net return (Rp & %), rincian biaya (spread, komisi, swap, slippage), profit factor, max drawdown, status `CUSUM`/`SPRT`, breakdown skip (`SL_CAP_EXCEEDED`, `LOT_BELOW_MINIMUM`, `SL_OUT_OF_RP1M_BAND`, `AI_NEGATIVE_EV`, `RISK_PAUSED`), serta nilai MVC bulanan.

### FR-12 — Deliverable Wajib Minggu 1 (MVP Traceability CLI)
- Perintah CLI tunggal (`python -m ai_trading trace-signal --bar <timestamp> --broker-profile ultralow|standard`) yang mengambil 1 candle `EUR/USD` M30/H1 dan mencetak/menulis jejak audit lengkap:
  1. Harga OHLC BID/ASK + `HH_20`, `LL_20`, `ATR_14`, `ATR_100`, rasio kompresi, dan *cost gate*,
  2. Status sinyal (`LONG`/`SHORT`/`NONE`) beserta evaluasi 4 gerbang Rp1M,
  3. Skor & keputusan AI (`ACCEPT`/`SKIP`) beserta `cost_to_sl_ratio`,
  4. Kalkulasi sizing Track A (kontinu) dan Track B (MIFX `0,01` lot Rp1 juta, cek margin 1:100, serta `SL_CAP_EXCEEDED` / `LOT_BELOW_MINIMUM`),
  5. Entri jurnal nyata (`journal.jsonl` + SQLite WAL).

### FR-13 — Dashboard Visual Read-Only (Riset M2–M3 & Demo M4, Biaya Rp0)
- **Mode Riset (M2–M3 — HTML Interaktif Mandiri):** Generator (`report_html.py`) menghasilkan file HTML statis mandiri berbasis **Plotly/JS lokal** (Rp0, tanpa server cloud) yang memvisualisasikan:
  1. Kurva ekuitas **Kas (0%) vs Strategi Dasar vs Versi AI** pada **Track A** dan **Track B**,
  2. Kurva *underwater drawdown* profil **DD-3%** vs **DD-5%**,
  3. Plot *candlestick* **M30/H1** beserta *marker* entry, exit, SL, TP, dan penanda alasan *skip* (`SL_CAP_EXCEEDED`, `SL_OUT_OF_RP1M_BAND`, `AI_NEGATIVE_EV`, `LOT_BELOW_MINIMUM`),
  4. Distribusi hasil **Stationary Block Bootstrap** (`AI − Strategi Dasar`, CI 95%),
  5. Panel ringkasan metrik **`DSR`**, **`WFE`**, dan **`dual_breach_pct`**.
- **Mode Demo Berjalan (M4 — Web UI Lokal `127.0.0.1`):** Aplikasi web ringan *read-only* (`app.py`, berbasis **Streamlit** atau **FastAPI + HTML lokal**, hanya mengikat ke `127.0.0.1`) yang menampilkan:
  1. Status *state machine* (`ACTIVE` / `PAUSED_DD_LIMIT` / `HALTED_*`),
  2. Posisi terbuka saat ini & jarak terhadap SL broker,
  3. *High-water mark* (HWM) dan sisa ruang drawdown DD-3% / DD-5%,
  4. Grafik pemantauan drift sekuensial **CUSUM & Wald SPRT**,
  5. Log alert & kejadian rekonsiliasi terbaru (tanpa tombol order, tanpa kontrol *resume* kill-switch, dan tanpa akses kredensial broker).
- **Pelabelan Mode Wajib:** Setiap layar, judul laporan, dan grafik pada dashboard wajib menyematkan *badge* mode eksplisit (`HISTORICAL_BACKTEST`, `HISTORICAL_REPLAY`, atau `PROSPECTIVE_DEMO`) sesuai `NFR-06`.

---

## 5. State Machine Sistem & Kill-Switch

```mermaid
stateDiagram-v2
    [*] --> BOOTSTRAP
    BOOTSTRAP --> RECONCILING : Load SQLite WAL state & verify SHA-256 hashes
    RECONCILING --> ACTIVE : Position match & data fresh
    RECONCILING --> HALTED_RECON_MISMATCH : Position mismatch

    ACTIVE --> PAUSED_DD_LIMIT : Equity <= Peak * (1 - DD_Threshold)
    ACTIVE --> HALTED_STALE_DATA : Feed stale on active market hours
    ACTIVE --> HALTED_DAILY_CAP : Daily loss cap or max_trades_per_day hit
    ACTIVE --> HALTED_EXECUTION_DRIFT : CUSUM slippage drift or SPRT alpha fail
    ACTIVE --> HALTED_RECON_MISMATCH : Pre-order recon mismatch

    HALTED_STALE_DATA --> RECONCILING : Feed restored & fresh
    PAUSED_DD_LIMIT --> MANUAL_REVIEW : Operator alert sent
    HALTED_DAILY_CAP --> MANUAL_REVIEW : Operator alert sent
    HALTED_EXECUTION_DRIFT --> MANUAL_REVIEW : Operator alert sent
    HALTED_RECON_MISMATCH --> MANUAL_REVIEW : Operator alert sent

    MANUAL_REVIEW --> RECONCILING : Explicit CLI resume with audit note
```

---

## 6. Spesifikasi Skema Data Inti

### 6.1 `configs/PROTOCOL.json` (Kontrak Beku v1.1)
```json
{
  "protocol_version": "1.1.0",
  "primary_symbol": "EURUSD",
  "secondary_candidate_symbol": "USDJPY",
  "execution_timeframe": "M30",
  "context_timeframe": "H4",
  "intrabar_check_timeframe": "M1",
  "data_source": "dukascopy_bi5",
  "initial_capital_idr": 1000000,
  "broker_profiles": {
    "primary": "configs/broker_spec_mifx_ultralow.json",
    "comparison": "configs/broker_spec_mifx_std.json"
  },
  "risk_profiles": {
    "dd_3pct": {
      "max_dd_pct": 0.03,
      "risk_per_trade_pct": 0.014,
      "daily_loss_cap_pct": 0.015,
      "max_trades_per_day": 2,
      "hard_sl_cap_pips_eurusd_ultralow": 8.0,
      "hard_sl_cap_pips_eurusd_std": 7.5,
      "hard_sl_cap_pips_usdjpy": 12.5
    },
    "dd_5pct": {
      "max_dd_pct": 0.05,
      "risk_per_trade_pct": 0.0225,
      "daily_loss_cap_pct": 0.025,
      "max_trades_per_day": 2,
      "hard_sl_cap_pips_eurusd_ultralow": 14.0,
      "hard_sl_cap_pips_eurusd_std": 13.0
    }
  },
  "strategy": {
    "name": "donchian_m30_v1",
    "lookback_bars": 20,
    "atr_period": 14,
    "atr_long_period": 100,
    "atr_compression_max": 0.85,
    "sl_atr_mult": 1.5,
    "tp_r_mult": 2.0,
    "min_sl_pips": 7.0,
    "max_hold_bars": 16,
    "entry_window_utc": ["07:00", "16:00"],
    "forced_flat_utc": "20:30",
    "rollover_et": "17:00",
    "max_concurrent_positions": 1
  },
  "ai_filter": {
    "model_family": "ridge_regression",
    "comparison_models": ["logistic_meta_labeler"],
    "features": [
      "cost_to_sl_ratio",
      "spread_to_atr_ratio",
      "atr_14_m30",
      "atr_ratio_14_100",
      "rolling_atr_pct_100",
      "bar_body_to_range",
      "adr_used_pct",
      "trend_alignment_h4",
      "hmm_low_vol_filtered_prob",
      "hour_sin",
      "hour_cos",
      "session_code",
      "minutes_to_rollover"
    ],
    "cost_to_sl_hard_max_ultralow": 0.22,
    "cost_to_sl_hard_max_std": 0.30,
    "tau_margin_r": 0.10,
    "role": "accept_skip_only"
  },
  "validation": {
    "train_months": 24,
    "test_months": 3,
    "purge_bars_m30": 48,
    "embargo_hours": 24,
    "holdout_months": 12,
    "min_oos_trades_track_a": 100,
    "min_dsr_prob": 0.95,
    "min_wfe_pct": 50.0,
    "max_m1_dual_breach_pct": 2.0,
    "stress_multiplier": 2.0,
    "delay_bars": 1,
    "tail_gap_extra_pips": [3.0, 5.0],
    "cpcv_library": "skfolio",
    "bootstrap": {
      "method": "stationary_block",
      "block_days": 15,
      "iterations": 10000,
      "seed": 20261203,
      "ci_level": 0.95
    }
  },
  "demo_monitoring": {
    "cusum_shift_pips": 0.3,
    "cusum_k": 0.15,
    "sprt_alpha": 0.05,
    "sprt_beta": 0.10
  },
  "live_allowed": false
}
```

### 6.2 Skema Entri Jurnal Audit (`journal_events`)
| Field | Tipe | Deskripsi |
| :--- | :--- | :--- |
| `event_id` | UUID | Identitas unik event (*append-only*) |
| `timestamp_utc` | ISO-8601 | Waktu kejadian dalam UTC |
| `run_mode` | Enum | `BACKTEST`, `HISTORICAL_REPLAY`, `PROSPECTIVE_DEMO` |
| `broker_profile` | Enum | `MIFX_ULTRALOW`, `MIFX_STANDARD` |
| `track` | Enum | `TRACK_A_ALPHA`, `TRACK_B_MIFX_1M` |
| `risk_profile` | Enum | `DD_3PCT`, `DD_5PCT`, `UNCONSTRAINED_RESEARCH` |
| `signal_id` | SHA-256 | Kunci idempotency sinyal |
| `protocol_hash` | SHA-256 | Hash `PROTOCOL.json` saat event terjadi |
| `model_version` | String | Versi & hash artefak model AI |
| `event_type` | Enum | `SIGNAL`, `AI_DECISION`, `SIZING`, `ORDER_SKIPPED`, `ORDER_SENT`, `FILL`, `EXIT`, `KILL_SWITCH`, `RECON_CHECK`, `DRIFT_ALERT` |
| `reason_code` | String | Contoh: `BREAKOUT_LONG`, `SL_OUT_OF_RP1M_BAND`, `SL_CAP_EXCEEDED`, `LOT_BELOW_MINIMUM`, `AI_NEGATIVE_EV`, `COST_TO_SL_EXCEEDED`, `SL_HIT`, `TP_HIT`, `FORCED_FLAT_2030_UTC`, `DD_3PCT_BREACHED`, `HALTED_EXECUTION_DRIFT` |
| `requested_price` | Decimal | Harga ekspektasi saat sinyal |
| `filled_price` | Decimal | Harga realisasi aktual (nullable jika skip) |
| `cost_breakdown_idr` | JSON | `{spread_idr, commission_idr, swap_idr, slippage_idr}` |
| `lots` | Decimal | Ukuran posisi final (0 jika skip) |
| `equity_before_idr` | Decimal | Ekuitas sebelum event |
| `equity_after_idr` | Decimal | Ekuitas setelah event |
| `peak_equity_idr` | Decimal | High-water mark saat event |

---

## 7. Kebutuhan Non-Fungsional (NFR)

| ID | Kategori | Kriteria Terukur |
| :--- | :--- | :--- |
| **NFR-01** | **Determinisme & Reproducibility** | Menjalankan ulang backtest pada `PROTOCOL.json` + data + seed yang sama menghasilkan output ekuitas dan trade ledger **bit-for-bit identik**. |
| **NFR-02** | **Zero-Lookahead Verification** | Lulus 100% tes mutasi otomatis: mengubah seluruh harga bar `> t` tidak boleh mengubah sinyal, fitur, HMM filtered prob, atau keputusan AI pada bar `t` (*prefix invariance test*). |
| **NFR-03** | **Akuntansi Eksak** | Seluruh perhitungan uang/lot memakai `Decimal` atau integer rupiah terkontrol (menghindari *floating-point drift*); total PnL ledger trade wajib 100% rekonsiliasi dengan kurva ekuitas. |
| **NFR-04** | **Biaya Infrastruktur Rp0** | Berjalan penuh secara lokal di Linux `x86_64` dengan Python 3.11+ dan paket open-source ringan (`numpy`, `pandas`, `scikit-learn`, `lightgbm`, `skfolio`, `plotly`, `streamlit`/`fastapi`, `pytest`, `TickVault`/`dukascopy-python`) tanpa layanan berbayar. |
| **NFR-05** | **Keamanan & Isolasi Kredensial** | Nol kredensial di kode/repo/log; `.gitignore` wajib memblokir `.env`, kunci API, dan file kredensial broker. |
| **NFR-06** | **Auditabilitas & Pelabelan** | Setiap output laporan maupun layar/grafik dashboard menyertakan stempel/badge mode (`MECHANICS_TEST`, `HISTORICAL_BACKTEST`, `HISTORICAL_REPLAY`, `PROSPECTIVE_DEMO`) agar mustahil disalahartikan sebagai hasil live. |
| **NFR-07** | **Ketahanan Operasional** | Uji *fault injection* (disconnect, stale feed, `kill -9` restart pada SQLite WAL, CUSUM drift) harus pulih tanpa duplikasi order dan tanpa reset *peak equity*. |
| **NFR-08** | **Isolasi Proses & Read-Only UI** | Dashboard visual (`src/ai_trading/dashboard/`) wajib berjalan sebagai proses terpisah yang hanya mengikat `127.0.0.1` (M4), membuka SQLite WAL dengan `mode=ro`, dan secara struktural tidak mengimpor modul `execution/` maupun `risk/kill_switch.py`. |

---

## 8. Strategi Pengujian & Matriks Verifikasi (QA Gate)

Tidak ada fitur yang dianggap selesai sebelum lulus seluruh suite pengujian otomatis (`pytest`):

1. **Unit & Mechanics Suite (`tests/test_mechanics.py`):**
   - Uji *prefix invariance* & *future OHLC mutation* (pembuktian matematis nol *lookahead*, termasuk fitur M30+H4 dan HMM *filtered* only);
   - Uji simetri Long/Short & eksak biaya profil ganda (**MIFX Ultra Low** komisi `$0,10` vs **MIFX Standard** komisi MT5 `$0,02`), slippage berbasis spread+ATR (non-volume), serta rollover **17:00 ET** + triple-swap Rabu;
   - Uji kalkulasi sizing Track A vs Track B (`EUR/USD` Rp1.400/pip & `USD/JPY` ~Rp933/pip), cek margin `1:100`, serta penolakan **`SL_CAP_EXCEEDED`** bila SL melebihi `8,0` pip (DD-3% Ultra Low) / `7,5` pip (DD-3% Standard) / `14,0` pip (DD-5% Ultra Low);
   - Uji *sub-bar M1 intrabar check* & perhitungan `dual_breach_pct`;
   - Uji perhitungan `DSR` dari `trial_registry.jsonl`, `WFE`, dan `Delayed +1 bar`;
   - Uji rekonsiliasi ekuitas vs `sum(trade PnL)` dan penolakan eksekusi holdout bila hash kode/data/protokol berubah.
2. **Fault & Reliability Suite (`tests/test_reliability.py`):**
   - Uji idempotency (kirim `signal_id` sama 3× → maksimal 1 order);
   - Uji `kill -9` & restart mendadak pada SQLite WAL saat posisi terbuka & saat `PAUSED_DD_LIMIT` aktif (status pause & `peak_equity` wajib terjaga);
   - Uji pembedaan jadwal libur/akhir pekan vs *stale feed* → transisi ke `HALTED_STALE_DATA` hanya pada jam pasar aktif;
   - Uji *reconciliation mismatch* → sistem *fail-closed* ke `HALTED_RECON_MISMATCH`;
   - Uji kill-switch DD 3% & 5% termasuk `daily_loss_cap` terkalibrasi (1,5% / 2,5%), `max_trades_per_day = 2`, pencatatan `overshoot_idr`, dan pemicuan **`HALTED_EXECUTION_DRIFT`** oleh detektor CUSUM.

> **Label Wajib:** Lulus suite mekanika & reliabilitas diberi label `MECHANICS_AND_RELIABILITY_VERIFIED_NOT_PROFIT`—bukan bukti profitabilitas strategi.

---

## 9. Matriks Gate Promosi Antar Tahap (Go / No-Go)

| Transisi | Syarat Wajib Lulus (Semua Harus Terpenuhi) | Jika Gagal |
| :--- | :--- | :--- |
| **Tahap 1 → Tahap 2** *(Persiapan → Uji Historis)* | `PROTOCOL.json` (v1.1), `broker_spec_mifx_ultralow.json`, & `broker_spec_mifx_std.json` beku; CLI M1 berhasil menelusuri 1 sinyal end-to-end; 100% `test_mechanics.py` & `test_reliability.py` hijau. | Perbaiki spesifikasi/kode sebelum menyentuh data evaluasi. |
| **Tahap 2 → Tahap 3** *(Uji Historis → Demo Berjalan)* | Di Track A & Track B (minimal profil primer Ultra Low): (1) Median rolling 6 bln & 12 bln OOS > 0, (2) CI 95% Block Bootstrap (AI − Dasar) > 0, (3) `p_DSR >= 0,95` & `WFE >= 50%` (≥ 100 trade OOS Track A), (4) `dual_breach_pct < 2%` di M1 & tahan *Delay +1 bar* + *Stress Biaya 2×* + *Tail-Gap*, (5) Lulus *single-reveal holdout* 12 bln. Seluruh trial tercatat di `trial_registry.jsonl`. | Status `RESEARCH_FAILED_NO_CANDIDATE`. **Dilarang retune holdout.** Lakukan post-mortem & aktifkan plugin Gelombang 2 (Keluarga A/B/C ramah-Rp1M) dengan *future holdout* baru. |
| **Tahap 3 → Tahap 4** *(Demo Berjalan → Tinjauan Riil)* | Minimal 8–12 minggu verifikasi stabilitas (`0` error idempotency/recon, lolos CUSUM/SPRT tanpa *execution drift*) dilanjutkan **6–12 bulan** pencatatan demo prospektif di MT5 MIFX via `mt5linux`; performa demo konsisten dengan OOS; **modal aktual ≥ MVC**; konfirmasi tertulis legalitas pialang/EA/BI (**PADG 26/2025 Pasal 32–33** margin Rp50 juta). | Tetap di mode simulasi (`setoran = Rp0`, `live_allowed = false`). |

---

## 10. Struktur Proyek yang Direkomendasikan

```text
AI TRADING ARTHUR/
├── Rencana_AI_Trading_Arthur.docx          # Dokumen sumber awal (read-only)
├── PLAN_AI_TRADING_ARTHUR.md               # Master Plan v2.1
├── PRD_AI_TRADING_ARTHUR.md                # Dokumen PRD v1.1 ini
├── research/                               # Laporan riset terverifikasi (01..04)
├── configs/
│   ├── PROTOCOL.json                       # Protokol riset beku v1.1 (SHA-256 locked)
│   ├── broker_spec_mifx_ultralow.json      # Spesifikasi MIFX Ultra Low (profil primer)
│   └── broker_spec_mifx_std.json           # Spesifikasi MIFX Standard (komisi MT5 $0.02)
├── src/ai_trading/
│   ├── protocol.py                         # Loader & SHA-256 freeze verifier
│   ├── data/
│   │   ├── loader.py                       # Dukascopy .bi5 loader (BID/ASK + M1)
│   │   └── quality.py                      # Audit gap, collar, holiday vs stale, dual_breach_pct
│   ├── strategy/
│   │   ├── base.py                         # Kontrak plugin strategi kausal + Rp1M SL-band gate
│   │   ├── donchian_m30.py                 # Gelombang 1: Donchian 20 M30 + Compression/Cost/SL Gate
│   │   ├── london_compression.py           # Gelombang 2A: London Open Compression (M15/M30)
│   │   ├── session_pullback.py             # Gelombang 2B: Session Pullback M30 + Filter H4
│   │   └── asian_mr.py                     # Gelombang 2C: Asian Mean-Reversion (Ultra Low)
│   ├── ai/
│   │   ├── features.py                     # Fitur kausal (cost_to_sl_ratio, adr_used_pct, HMM filtered, dll.)
│   │   ├── labeling.py                     # Cost-aware Triple-Barrier Labeling (sub-bar M1)
│   │   └── meta_filter.py                  # Ridge / LogReg / Shallow LGBM ACCEPT-SKIP filter
│   ├── risk/
│   │   ├── sizer.py                        # Dual-Track Sizer (1.40%/2.25%, Hard SL Cap, Margin 1:100, MVC)
│   │   └── kill_switch.py                  # State machine DD 3%/5%, daily_loss_cap 1.5%/2.5%, HWM
│   ├── execution/
│   │   ├── adapters.py                     # Backtest M1-Subbar / Replay / M4 mt5linux RPyC (+ DWX fallback)
│   │   └── reconciler.py                   # Idempotency + fail-closed broker reconciliation
│   ├── validation/
│   │   ├── walk_forward.py                 # Walk-forward + Purging + CPCV (skfolio) + Holdout lock
│   │   └── stats.py                        # DSR, WFE, Stress 2x, Delay+1, Tail-Gap, Block Bootstrap
│   ├── ledger/
│   │   ├── journal.py                      # Append-only JSONL + SQLite WAL store
│   │   └── reports.py                      # Laporan bulanan + detektor CUSUM & Wald SPRT
│   ├── dashboard/
│   │   ├── report_html.py                  # Generator HTML interaktif mandiri Plotly (M2–M3, read-only)
│   │   └── app.py                          # Web dashboard read-only lokal 127.0.0.1 (M4, SQLite mode=ro)
│   └── cli.py                              # CLI (trace-signal, backtest, replay, demo, resume, dashboard)
├── tests/
│   ├── test_mechanics.py                   # Zero-lookahead, profil UltraLow/Std, SL Cap, DSR/WFE, hash lock
│   └── test_reliability.py                 # Idempotency, WAL kill-9 recovery, stale vs holiday, CUSUM/DD
└── artifacts/                              # Output data quality, trial_registry.jsonl, reports
```

---

## 11. Rencana Implementasi Bertahap (Milestones)

| Milestone | Target Waktu | Deliverable Konkret |
| :--- | :--- | :--- |
| **M0 — Freeze & Scaffold** | Hari 1–2 (Minggu 1) | Buat struktur repo, `configs/PROTOCOL.json` (v1.1), `configs/broker_spec_mifx_ultralow.json`, `configs/broker_spec_mifx_std.json`, dan modul `protocol.py` SHA-256 freeze. |
| **M1 — MVP End-to-End Trace** | Hari 3–7 (Minggu 1) | Implementasi `donchian_m30.py` + gerbang Rp1M, `sizer.py` (Dual-Track 1,40%/2,25% + Hard SL Cap + cek margin 1:100 + MVC), `kill_switch.py` (daily cap terkalibrasi), `journal.py` (SQLite WAL), CLI `trace-signal`, dan `test_mechanics.py` + `test_reliability.py` hijau 100%. |
| **M2 — Data Dukascopy & Backtest M1-Subbar** | Minggu 2 | Akuisisi & audit kualitas data historis **Dukascopy `.bi5` 8–10 tahun** (`EUR/USD` + `USD/JPY` BID/ASK + M1); mesin backtest kausal + cek intrabar M1 (`dual_breach_pct < 2%`) + slippage spread/ATR + rollover 17:00 ET + stress test 2× + Delay +1 bar + Tail-Gap; serta **generator HTML interaktif mandiri (`report_html.py`)** untuk kurva ekuitas, *underwater drawdown*, dan plot *candlestick* + *marker/skip*. |
| **M3 — AI Meta-Filter, DSR/CPCV & Evaluasi** | Minggu 3–4 | Implementasi `features.py`, `labeling.py` (Triple-Barrier sadar biaya), `meta_filter.py`, `walk_forward.py` + `DSR` (`trial_registry.jsonl`) + `WFE` + `CPCV` (`skfolio`) + Block Bootstrap; perluasan **HTML dashboard riset** dengan distribusi *Block Bootstrap* & panel `DSR`/`WFE`/`dual_breach_pct`. Eksekusi Gelombang 1 & keputusan Holdout / aktivasi plugin Gelombang 2 (Keluarga A/B/C ramah-Rp1M). |
| **M4 — Prospective Demo & Bridge `x86_64`** | Minggu 5+ (8–12 mgg → 6–12 bln) | *(Hanya jika M3 lulus)* Integrasi `Mt5DemoBridgeAdapter` (`mt5linux` RPyC via Wine pada host Linux `x86_64`, fallback `DWX Connect`) ke akun demo MT5 MIFX, monitoring DD 3% & 5% paralel, detektor **CUSUM & Wald SPRT**, **web dashboard lokal *read-only* (`dashboard/app.py`, `127.0.0.1`)** sebagai proses terpisah, alert Telegram/lokal, dan pelaporan bulanan otomatis. |

---

## 12. Keputusan Terbuka Sebelum Mulai Coding (M0)

Berdasarkan hasil riset lintas modul (`research/01`–`04`) dan kalibrasi penuh modal Rp1.000.000, tiga poin berikut siap disahkan oleh Product Owner (Arthur) sebelum eksekusi M0:
1. **Sumber Data Historis Tahap 2:** Disarankan mengesahkan **Dukascopy `.bi5` (`TickVault` / `dukascopy-python`) 8–10 tahun BID+ASK + sub-bar M1** sebagai dataset primer lokal (Rp0), dikalibrasi dengan profil ganda **MIFX Ultra Low** (primer) dan **MIFX Standard** (pembanding).
2. **Kanal Notifikasi Alert (Tahap 3 / M4):** Disarankan memakai log + alert lokal pada M1–M3, dan **Telegram Bot API** (Rp0, ringan dari Linux) saat memasuki M4 untuk alert instan `PAUSED_DD_LIMIT`, `HALTED_RECON_MISMATCH`, dan `HALTED_EXECUTION_DRIFT`.
3. **Konfirmasi Pencabutan HOLD Workspace Baru:** Mengesahkan dimulainya **M0–M1** secara lokal dengan **`live_allowed = false`** dan **`setoran = Rp0`** di bawah spesifikasi PRD v1.1 dan Plan v2.1.
