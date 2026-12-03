# DECISIONS — AI Trading Arthur

Daftar keputusan arsitektural, matematis, dan operasional yang sudah disepakati dan diverifikasi. **AI penerus dilarang mengubah keputusan di bawah secara diam-diam**—setiap perubahan wajib dicatat sebagai revisi protokol baru (`PROTOCOL.json`) dan entri baru di dokumen ini serta `CONTEXT_CHANGELOG.md`.

---

## D-001 — Mode Simulasi & Zero Real-Money Risk (`live_allowed = false`)
- **Keputusan:** Seluruh fase M0–M4 berjalan dengan **setoran dana riil = Rp0** dan `live_allowed = false`. Tidak ada *auto-promotion* ke akun live.
- **Alasan:** Regulasi Indonesia (**BI PADG 26/2025 Pasal 32–33**) mensyaratkan EA dari Penasihat Derivatif PUVA berizin BI dan pemeriksaan kemampuan margin minimal **Rp50.000.000**, serta bukti empiris ritel menunjukkan risiko kerugian tinggi bila strategi belum teruji di OOS & demo prospektif 6–12 bulan.

## D-002 — Dual-Track Accounting (`TRACK_A_ALPHA` & `TRACK_B_MIFX_1M`)
- **Keputusan:** Setiap sinyal dievaluasi paralel pada **Track A** (unit kontinu bebas pembulatan lot minimum) dan **Track B** (diskrit `0,01` lot MIFX pada Rp1.000.000).
- **Alasan:** Memisahkan pengujian kemurnian *alpha* AI (Track A) dari distorsi *step-function* lot minimum `0,01` pada modal kecil (Track B), sekaligus menghitung **Minimum Viable Capital (MVC)** secara transparan.

## D-003 — Kalibrasi Penuh Modal Rp1.000.000 (Mengganti Risiko `0,25%` & `H4`)
- **Keputusan:**
  - Mengganti risiko awal `0,25%` (`Rp2.500`, yang menyebabkan 100% trade `0,01` lot ter-skip) menjadi **`2,25%` (`Rp22.500`)** untuk profil **DD-5%** dan **`1,40%` (`Rp14.000`)** untuk profil **DD-3%**.
  - Mengunci **Hard SL Cap** (`14,0 pip` Ultra Low / `13,0 pip` Standard di DD-5%; `8,0 pip` Ultra Low / `7,5 pip` Standard di DD-3% `EUR/USD`; `12,5 pip` `USD/JPY` di DD-3%) agar minimal bertahan **≥ 2 SL beruntun** di bawah batas drawdown HWM dan `raw_lots >= 0,01` (terverifikasi: `8,0 pip` Ultra Low = `Rp13.650 <= Rp14.000`, `raw_lots = 0,01026`).
  - Memperbaiki bug **`daily_loss_cap`** dari `1%` (`Rp10.000`) ke **`1,50%` (DD-3%)** dan **`2,50%` (DD-5%)** + `max_trades_per_day = 2` agar sistem tidak berhenti di setiap kekalahan pertama.
  - **Mengeluarkan `H4-only` dari Track B Rp1 Juta** karena SL H4 (50–90 pip) setara kerugian 7,2%–12,8% dalam 1 trade.
- **Konsekuensi:** Strategi harus memakai setup ber-SL alami `7,0–14,0 pip` dengan target asimetris `>= 2,0R` (`M30`/`M15` pada sesi likuid), bukan memotong SL H1/H4 secara paksa.

## D-004 — Pemilihan Profil Akun Broker (`MIFX Ultra Low` Primer) & Pair (`EUR/USD`, `USD/JPY`)
- **Keputusan:** Menggunakan **MIFX Akun Ultra Low** (`~1,2–1,3 pip` all-in; `$0,10` per `0,01` lot *settled*) sebagai profil biaya primer, dan **MIFX Akun Standard** (`~2,0 pip` all-in; `$0,02` MT5 *settled*) sebagai profil pembanding. `EUR/USD` (`Rp1.400/pip`) utama, `USD/JPY` (`~Rp933/pip` @ kurs 150) sebagai kandidat #2.
- **Alasan:** Biaya Ultra Low ~35–40% lebih hemat dibanding Standard—krusial saat SL hanya 7–14 pip.

## D-005 — Peran AI Ketat sebagai *Zero-Trust Meta-Filter*
- **Keputusan:** AI (**Ridge/Logistic** pada Gelombang 1; **Shallow Regularized LightGBM max_depth ≤ 3 + Ridge** pada Gelombang 2) hanya memprediksi *net expectancy* setelah biaya dan memutuskan **`ACCEPT`** atau **`SKIP`**.
- **Konsekuensi:** Modul `ai/` dilarang mengakses `RiskConfig`, `LotSizer`, `KillSwitch`, atau kredensial eksekusi.

## D-006 — Penolakan Tegas Pendekatan Hype (RL, Multi-Agent LLM, Zero-Shot TSFM)
- **Keputusan:** Tidak menggunakan **Deep RL (`FinRL/PPO`)**, **Multi-Agent LLM (`TradingAgents`)**, atau **Zero-Shot Foundation Models (`TimesFM/Kronos`)** untuk pembangkitan sinyal atau eksekusi FX.
- **Alasan:** Bukti riset (`01` & `02`) menunjukkan RL rentan *seed instability* & *trajectory memorization*, agen LLM rentan *pre-training data leakage* ("Profit Mirage", `arXiv:2510.07920`) dan hanya memanen *beta* (`arXiv:2611.19530`), serta *zero-shot* TSFM gagal pada data finansial (`arXiv:2412.09880`).

## D-007 — Flat Wajib Sebelum Rollover 17:00 ET (`20:30 UTC`)
- **Keputusan:** Seluruh strategi intraday Gelombang 1 dan 2 **wajib flat sebelum pukul `20:30 UTC`** (sebelum rollover harian/triple-swap Rabu pukul **17:00 New York Time / ET**).
- **Alasan:** Menghilangkan biaya swap/triple-swap dan menghindari pelebaran spread rollover (sering 3–8+ pip) yang dapat memicu SL sempit `7–14 pip`.

## D-008 — Data Primer Dukascopy `.bi5` + Cek Intrabar M1 (`dual_breach_pct < 2%`)
- **Keputusan:** Tahap riset (M0–M3) menggunakan data historis **Dukascopy `.bi5`** 8–10 tahun **BID & ASK aktual** (`TickVault` / `dukascopy-python`) lengkap dengan sub-bar **M1**, serta mengkalibrasi *spread markup* dari demo MT5 MIFX.
- **Konsekuensi:** Validasi SL sempit 7–14 pip wajib memakai sub-bar M1 (`dual_breach_pct < 2%`), model slippage non-volume berbasis `spread + ATR`, stress biaya **2×**, **Delay +1 bar**, dan **Tail-Gap Check**.

## D-009 — Anti-Overfitting: `trial_registry.jsonl`, `DSR`, `WFE`, `CPCV`, & Single-Reveal Holdout
- **Keputusan:** Seluruh percobaan (termasuk yang gagal) dicatat *append-only* ke `trial_registry.jsonl`. Kelulusan OOS mensyaratkan **$p_{\text{DSR}} \ge 0.95$**, **`WFE >= 50%`**, audit **CPCV (`skfolio` BSD-3)**, CI 95% **Stationary Block Bootstrap** (`AI − Dasar > 0`), dan **1× pembukaan *sealed holdout* 12 bulan** yang dilindungi verifikasi hash SHA-256.

## D-010 — Jalur Eksekusi Linux ↔ MT5 (`M4` saja) & Deteksi Divergensi (`CUSUM/SPRT`)
- **Keputusan:** M0–M3 berjalan 100% di Python native Linux tanpa Wine/MT5. Saat M4 pada host **Linux `x86_64`** (bukan ARM/Oracle Ampere), gunakan `mt5linux.sh` + **`mt5linux` (RPyC)** (fallback **`DWX Connect`**; tolak **`dwx-zeromq-connector`** yang sudah diarsipkan) di bawah `systemd`, SQLite **WAL**, hard SL di server broker, serta detektor sekuensial **CUSUM Mikrostruktur** & **Wald's SPRT**.

## D-011 — Dashboard Visual *Read-Only* Terisolasi (`FR-13`, `NFR-08`)
- **Keputusan:** Visualisasi dibangun sebagai proses terpisah **100% *read-only*** (HTML Plotly mandiri pada M2–M3; web lokal `127.0.0.1` dengan SQLite `mode=ro` pada M4), dilarang mengimpor `execution/` atau `risk/kill_switch.py`, dan wajib menampilkan *badge* mode (`NFR-06`).
