# PROJECT_STATE — AI Trading Arthur

**Tanggal Snapshot:** 3 Desember 2026  
**Fase Aktif:** Tahap 0 — Perencanaan Final, Riset Terverifikasi, & Siap Implementasi **M0–M1**  
**Izin Eksekusi Live (`live_allowed`):** `false`  
**Setoran Dana Riil:** `Rp0` (Simulasi & Demo Prospektif Saja)  
**Target Host:** Linux `x86_64`, Python 3.11+, biaya alat tambahan `Rp0`

---

## Ringkasan Keadaan Proyek

Proyek ini adalah inisiatif bersih di repositori **AI Trading Arthur** untuk membangun sistem trading forex otomatis berbasis AI yang berpeluang profitable secara bersih setelah biaya pada modal acuan **Rp1.000.000**.

Seluruh dokumen spesifikasi, riset pendukung, dan desain arsitektur telah selesai dan lulus verifikasi lintas-dokumen:
- **Master Plan:** [`PLAN_AI_TRADING_ARTHUR.md`](../../PLAN_AI_TRADING_ARTHUR.md) (**v2.1** — Edisi Kalibrasi Penuh Modal Rp1.000.000 + Dashboard Visual *Read-Only*)
- **PRD Teknis:** [`PRD_AI_TRADING_ARTHUR.md`](../../PRD_AI_TRADING_ARTHUR.md) (**v1.1** — `FR-01` s.d. `FR-13`, `NFR-01` s.d. `NFR-08`, `PROTOCOL.json` v1.1.0)
- **Riset Swarm Terverifikasi (143 URL unik, 0 error 404):**
  - [`research/01_arsitektur_sistem_ai_trading.md`](../../research/01_arsitektur_sistem_ai_trading.md)
  - [`research/02_metode_alpha_ml_forex.md`](../../research/02_metode_alpha_ml_forex.md)
  - [`research/03_validasi_risiko_dan_eksekusi.md`](../../research/03_validasi_risiko_dan_eksekusi.md)
  - [`research/04_pemetaan_ke_proyek_arthur.md`](../../research/04_pemetaan_ke_proyek_arthur.md)
- **Kode Implementasi (`src/`, `configs/`, `tests/`):** **Belum dibuat** — menunggu konfirmasi akhir atas 3 keputusan terbuka pada `PRD` Bagian 12 untuk memulai Milestone M0–M1.

---

## Parameter Terkunci Saat Ini (`PROTOCOL.json` v1.1.0)

- **Instrumen:** `EURUSD` (primer, `Rp1.400/pip` @ `0,01` lot) & `USDJPY` (kandidat #2, `~Rp933/pip` @ kurs 150).
- **Profil Broker:** **MIFX Ultra Low** (primer: ~0,2–0,3 pip spread + `$0,10` komisi / `0,01` lot *settled*) & **MIFX Standard** (pembanding: ~1,8 pip spread + `$0,02` komisi MT5 *settled*). Kurs tetap acuan: `Rp14.000/USD`, leverage `1:100`, `max_concurrent_positions = 1`.
- **Dual-Track Accounting:**
  - `TRACK_A_ALPHA` (unit kontinu, tanpa distorsi step `0,01` lot, plus seri *net R-multiple* ternormalisasi).
  - `TRACK_B_MIFX_1M` (aturan diskrit `0,01` lot MIFX pada Rp1.000.000, menghitung MVC).
- **Profil Risiko & Kill-Switch Paralel:**
  - `DD-5%` (utama, pause di Rp950.000): `risk = 2,25%` (`Rp22.500`), `daily_loss_cap = 2,50%` (`Rp25.000`), `max_trades_per_day = 2`, Hard SL Cap `14,0 pip` (Ultra Low, **MVC = Rp980.000**) / `13,0 pip` (Standard).
  - `DD-3%` (ketat, pause di Rp970.000): `risk = 1,40%` (`Rp14.000`), `daily_loss_cap = 1,50%` (`Rp15.000`), `max_trades_per_day = 2`, Hard SL Cap `8,0 pip` (`EUR/USD` Ultra Low) / `7,5 pip` (`EUR/USD` Standard) / `12,5 pip` (`USD/JPY`).
- **Strategi Gelombang 1 (`donchian_m30_v1`):** Donchian 20 `M30` (pembanding `H1`) + 4 gate (Compression `ATR_14/ATR_100 <= 0.85`, Cost Gate, Session `07:00–16:00 UTC` + flat wajib `20:30 UTC`, SL Band `7,0..SL_CAP_MAX`), `TP = 2.0R`, AI Meta-Filter **Ridge / Logistic** (`ACCEPT`/`SKIP` saja).
- **Strategi Gelombang 2 (Protokol v2.0 jika Gelombang 1 gagal):** 3 keluarga ber-SL 7–14 pip (`london_compression_v2`, `session_pullback_m30_h4_v2`, `asian_mr_v2`) + Shallow Regularized LightGBM & Ridge. Semua flat sebelum rollover **17:00 ET**.
- **Regulasi Indonesia (BI PADG 26/2025 Pasal 32–33):** EA nasabah wajib dari Penasihat Derivatif PUVA berizin BI dan penyedia wajib memverifikasi kemampuan setor margin minimal **Rp50.000.000** → proyek **wajib tetap di simulasi/demo** hingga seluruh bukti demo & kepatuhan tertulis terpenuhi.

---

## Catatan Terkait Workspace Riset Forex Terdahulu

Terdapat proyek riset forex terdahulu di luar repo ini (`forex-research`) yang status historisnya berakhir `RESEARCH_FAILED_NO_CANDIDATE` (45/45 kandidat H1 polos gagal gate; status **HOLD**; holdout 2022–2025 tetap tertutup). Workspace **AI Trading Arthur** ini merupakan rancangan baru yang bersih dengan protokol, kalibrasi Rp1 juta, dan *future holdout* yang terpisah.
