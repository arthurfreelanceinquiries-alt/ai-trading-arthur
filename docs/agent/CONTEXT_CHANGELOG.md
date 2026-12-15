# CONTEXT_CHANGELOG — AI Trading Arthur

## Revisi aktif, 3 Desember 2026

Arthur meminta cakupan seluruh forex dan mengizinkan kripto serta saham Indonesia, kemudian memberi izin penyempurnaan repo langsung ke main. Review commit awal 9a55b4d menemukan cakupan dua pasangan, risiko meningkat, MVC statis, daily cap bertentangan, target label berbeda dan asumsi biaya minimum.

Revisi yang berlaku adalah Plan v3.0 dan PRD v2.0. Dokumentasi mencakup:
- Katalog tiga pasar dan laporan ketersediaan data.
- Modal Rp1 juta gabungan dengan lokasi kas, reserve, settlement dan transfer.
- Risiko dasar 0,25%, daily cap 1%, dua DD dengan risiko identik, profil lama sebagai tambahan nonaktif.
- MVC per sinyal yang dihitung ulang setelah loss.
- Formula net R konsisten untuk simulasi, label dan laporan, dengan spread dibukukan melalui fill.
- Daily cap yang diperiksa sebelum menerima risiko baru.
- UNKNOWN order, rekonsiliasi history, database kritis FULL dan JSONL turunan.
- Validasi statistik dengan asumsi serta status INCONCLUSIVE.
- Pekerjaan M0–M1 yang tidak bergantung keputusan notifikasi/bridge M4.

Parameter strategi dan risiko adalah rancangan eksperimen. Implementasi engine, feed seluruh instrumen, tes produk, hasil historis dan hasil prospektif masih belum ada. Pada revisi ini hanya dokumentasi dan contoh perhitungannya yang diperiksa.

Keputusan D-012–D-025 menggantikan bagian yang bertentangan pada D-001–D-011. Word awal, riset forex dan graf tetap menjadi bahan historis, masing-masing diberi penanda status.

## Riwayat sebelum revisi tiga pasar

Teks berikut merupakan catatan historis fase perencanaan sebelumnya. Parameter dan gate aktif berada pada dokumen versi baru.

Dokumen ini mencatat **apa saja yang berubah dari satu fase/AI ke fase berikutnya** sejak dokumen awal `Rencana_AI_Trading_Arthur.docx`, sehingga AI penerus langsung memahami *mengapa* angka, strategi, dan arsitektur saat ini berbentuk demikian tanpa mengulang kesalahan atau kebingungan lama.

---

## Timeline Perubahan Konteks (3 Desember 2026)

### Fase 1 — Baseline Awal (`Rencana_AI_Trading_Arthur.docx`)
- **Konteks Awal:** Modal acuan Rp1.000.000, setoran riil Rp0, Python Linux, akun demo MT5 MIFX Standard (`0,01` lot = `Rp1.400/pip`), strategi Donchian 20 H1 (`SL = 1,5 × ATR_14`, max 12 candle) + regresi AI sederhana (`ACCEPT`/`SKIP`), risiko `0,25%` (`Rp2.500`), drawdown pause 3% (Rp970rb) & 5% (Rp950rb), patuh BI PADG 26/2025 Pasal 32–33.
- **Celah yang Ditemukan:** Pada risiko `0,25%` (`Rp2.500`), hampir **100% sinyal ter-skip** karena `0,01` lot EUR/USD dengan SL 20 pip berisiko `Rp28.000` (belum termasuk spread/komisi). Jika semua ter-skip, sistem tidak bisa menilai apakah AI punya alpha atau tidak.

### Fase 2 — Penyempurnaan Pertama (`PLAN` v2.0 & `PRD` v1.0)
- **Apa yang Ditambahkan:**
  - Memperkenalkan **Dual-Track Parallel Accounting** (Track A unit kontinu vs Track B diskrit MIFX `0,01` lot) + metrik **Minimum Viable Capital (MVC)**.
  - Memformulasikan aturan matematis bebas *lookahead* (`Close[t] > HH_20`, entry `Open[t+1]` di Ask/Bid), kebijakan cek SL intrabar sub-bar M1/worst-case, serta jalur cadangan Gelombang 2 (waktu itu masih menyertakan `H4/D1` dan `LightGBM`).
  - Menyusun 12 *Functional Requirements* (`FR-01`–`FR-12`), `PROTOCOL.json` v1.0, state machine kill-switch, dan QA suite.

### Fase 3 — Swarm Research Independen (`research/01`–`04`, Diverifikasi `verifier` 143 URL)
- **Temuan Penting yang Mengubah Desain:**
  1. **Tarif MIFX:** Audit menemukan **MIFX Ultra Low** (`~1,2–1,3 pip` all-in; `$0,10` per `0,01` lot *settled*) ~35–40% lebih hemat dibanding **MIFX Standard** (`~2,0 pip` all-in; `$0,02` MT5 *settled*).
  2. **Metode AI Terbukti vs Hype:** **Meta-Labeling + Triple-Barrier + GBDT/Ridge + Causal Filtered HMM** terbukti paling tangguh di FX. **RL (`FinRL/PPO`), Multi-Agent LLM (`TradingAgents`), dan Zero-Shot TSFM (`TimesFM`) ditolak** karena *seed instability*, *pre-training leakage* ("Profit Mirage"), dan kegagalan *zero-shot*.
  3. **Validasi & Eksekusi Linux:** Wajib memakai **Dukascopy `.bi5` + sub-bar M1** (`dual_breach_pct < 2%`), koreksi *multiple testing* dengan **DSR** (`trial_registry.jsonl`) + **WFE** + **CPCV (`skfolio` BSD-3)**, slippage non-volume `spread+ATR`, rollover tepat **17:00 ET**, SQLite **WAL**, **CUSUM/SPRT** untuk demo M4, dan `mt5linux` RPyC khusus host **`x86_64`** (menolak `dwx-zeromq-connector` yang sudah diarsipkan).

### Fase 4 — Penyesuaian Total untuk Modal Rp1.000.000 (`PLAN` v2.1 & `PRD` v1.1)
- **Mengapa Berubah Lagi:** User meminta *"sesuaikan semua strategi dengan modal 1 juta rupiah"*. Audit matematis menemukan 3 konflik fatal pada rancangan v2.0/v1.0:
  1. `0,25%` (`Rp2.500`) masih membuat Track B ter-skip 100% — bahkan biaya masuk MIFX Standard saja `~Rp2.800`.
  2. Wacana **H4/D1 di Gelombang 2** (SL 50–90 pip = rugi `Rp72.100–Rp128.100` pada `0,01` lot) **mustahil di Rp1 juta** karena satu kali kalah langsung menembus kill-switch DD 3% (Rp30.000) maupun DD 5% (Rp50.000).
  3. **Bug `daily_loss_cap = 1%` (`Rp10.000`):** Akan langsung memicu `HALTED_DAILY_CAP` pada setiap kekalahan pertama.
- **Perubahan Terkunci pada v2.1 / v1.1:**
  - **Profil DD-5% (Utama):** Risiko dinaikkan terukur ke **`2,25%` (`Rp22.500`)**, `daily_loss_cap = 2,50%` (`Rp25.000`), `max_trades_per_day = 2`, Hard SL Cap **`14,0 pip` Ultra Low** (`MVC = Rp980.000 < Rp1 juta`) / **`13,0 pip` Standard** (bertahan ≥ 2 SL beruntun).
  - **Profil DD-3% (Ketat):** Awalnya diusulkan `1,35%` (`Rp13.500`), namun **`verifier` menangkap bug pembulatan**: pada SL `8,0 pip` Ultra Low (`11.200 + 2.450 = Rp13.650 > Rp13.500`), `raw_lots` turun ke `0,00989` (`floor = 0,00`, order ter-skip diam-diam!). Maka **`DD-3%` dikunci ke `1,40%` (`Rp14.000`)**, `daily_loss_cap = 1,50%` (`Rp15.000`), Hard SL Cap **`8,0 pip` Ultra Low** (`raw_lots = 0,01026`), **`7,5 pip` Standard** (`raw_lots = 0,01000`), atau **`12,5 pip` `USD/JPY`** (`~Rp933/pip`).
  - **Gelombang 1 (`donchian_m30_v1`):** Berpindah ke timeframe primer **`M30`** (pembanding `H1`) dengan **4 gerbang Rp1M** (`ATR_14/ATR_100 <= 0.85`, cost gate, sesi `07:00–16:00 UTC` + flat `20:30 UTC`, SL band `7,0..SL_CAP_MAX`) dan **`TP = 2.0R`**.
  - **Gelombang 2 (`Protokol v2.0`):** Mengganti H4 di Track B dengan **3 keluarga intraday ber-SL alami 7–14 pip** (`london_compression_v2`, `session_pullback_m30_h4_v2`, `asian_mr_v2` khusus Ultra Low), semuanya **wajib flat sebelum rollover 17:00 ET**.

### Fase 5 — Penambahan Dashboard Visual *Read-Only* (`FR-13`, `NFR-08`)
- **Apa yang Ditambahkan:** User menyetujui penambahan modul `src/ai_trading/dashboard/` berbiaya **Rp0** yang **100% *read-only*** dan terisolasi sebagai proses terpisah:
  - `report_html.py` (M2–M3): generator HTML interaktif Plotly mandiri (ekuitas, *underwater drawdown*, *candlestick* + *marker* skip, *Block Bootstrap*, `DSR`/`WFE`/`dual_breach_pct`).
  - `app.py` (M4): web lokal `127.0.0.1` membaca SQLite WAL (`mode=ro`) untuk memantau status, HWM, posisi aktif, **CUSUM/SPRT**, dan alert—tanpa tombol order/resume/kredensial.

---

## Poin Belum Diputuskan (Siap Dikonfirmasi Sebelum M0–M1)
1. Konfirmasi 3 Keputusan Terbuka pada `PRD` Bagian 12 (sumber Dukascopy `.bi5`, kanal alert M4 Telegram vs lokal, izin mulai coding M0–M1 lokal).
2. Opsional penambahan modul *High-Impact Economic Calendar Blackout* (jeda 15–30 menit sekitar berita tier-1).

---

## Revisi 15 Desember 2026 — Integrated Quant Research Engine

Arthur menyetujui integrasi workflow riset strategi dari referensi video ke dalam AI Trading Arthur. Ini bukan aplikasi kedua dan tidak mengubah parameter baseline D-012–D-025.

Dokumentasi yang ditambahkan/diperbarui:
- PRD v3.0 addendum: FR-14–FR-23 untuk hypothesis registry, StrategySpec, candidate builder, mandatory gates, immutable trials, canonical backtest, validation, verdict, bounded workers dan read-only research dashboard.
- Master Plan v4.0 extension dan MASTER_BLUEPRINT_PLAN.md: arsitektur end-to-end, control/research/simulation/operations/safety planes, UI, M0–M7 dan exit gates.
- AGENTS.md: operating contract, authority boundaries, safety, workflow dan reporting.
- SKILLS.md: 13 skills dari repository reconnaissance sampai release/handover.
- README, PROJECT_STATE, OPEN_TASKS dan .agent/CURRENT_TASK diperbarui untuk handoff implementasi.

Perubahan ini adalah dokumentasi saja. Tidak ada engine, sandbox, worker, agent orchestration, dashboard, adapter, data historis, test produk, atau hasil strategi yang dinyatakan selesai. Prioritas implementasi tetap reconnaissance lalu M0–M1; arbitrary generated Python dan parallel workers ditunda sampai prasyarat keamanan/determinisme terpenuhi.

## Revisi 15 Desember 2026 — Dashboard Blueprint v1.0

Arthur menyetujui pembuatan spesifikasi dashboard terpisah sebelum implementasi UI. Dokumen `DASHBOARD_BLUEPRINT.md` menetapkan:
- Information architecture dan 11 halaman (Overview, Research Pipeline, Hypotheses, Candidates, Backtests, Performance, Validation, Coverage, Portfolio/Ledger, System Health, Audit Log).
- Detail komponen, status/empty/degraded states, provenance, timezone, currency dan aturan responsive/accessibility.
- Kontrak API read-only provisional, batas proses terpisah, SQLite WAL read-only dan loopback binding.
- Security/reliability gates serta delivery bertahap: static canonical reports M2, research views M3, functional local cockpit M4.
- Non-goals eksplisit: tidak ada order, risk/config mutation, credentials, LIVE activation, public hosting atau angka demo yang menyamar sebagai data nyata.

Blueprint ini adalah artefak desain saja. Dashboard runtime, API, endpoint, database schema, dan tes keamanan belum diimplementasikan atau diverifikasi. Prioritas coding tetap reconnaissance dan M0–M1; dashboard runtime tidak boleh dibangun terhadap kontrak data yang belum stabil.

## Revisi 15 Desember 2026 — Antigravity Execution Plan v1.0

Atas persetujuan Arthur, dibuat `ANTIGRAVITY_EXECUTION_PLAN.md` sebagai handoff eksekusi khusus Antigravity. Dokumen ini:
- Menetapkan ATX-000 sebagai reconnaissance wajib sebelum scaffolding atau perubahan runtime.
- Memecah M0 menjadi konfigurasi/protocol, InstrumentSpec/catalog/coverage dan CLI integration dengan acceptance criteria.
- Memecah M1 menjadi ledger/accounting, risk/MVC, canonical fill/cost/PnL dan trace integration.
- Menentukan evidence labels, testing protocol, Git workflow, checkpoint/handover template dan stop conditions.
- Menahan M2–M7 sampai dependency dan exit gates milestone sebelumnya terpenuhi.

Pembaruan ini hanya menambah instruksi dan handover dokumentasi. Tidak ada implementasi runtime atau milestone yang dinyatakan selesai.
