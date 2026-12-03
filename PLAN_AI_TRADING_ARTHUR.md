# AI Trading Arthur — Master Plan Riset & Validasi Forex Otomatis (v2.1 — Edisi Kalibrasi Modal Rp1.000.000)

> **Status Proyek:** Tahap 0 — Perencanaan & Pembekuan Protokol (Mode Simulasi / Setoran Riil Rp0)  
> **Pemilik Proyek:** Arthur Reezan  
> **Tanggal Revisi:** 3 Desember 2026  
> **Sumber Dasar:** Penyempurnaan dari v2.0 & `Rencana_AI_Trading_Arthur.docx`, diselaraskan dengan hasil riset `research/01..04`  
> **Dokumen Pendamping:** [PRD_AI_TRADING_ARTHUR.md](./PRD_AI_TRADING_ARTHUR.md) (v1.1) | [04_pemetaan_ke_proyek_arthur.md](./research/04_pemetaan_ke_proyek_arthur.md)

---

## 1. Ringkasan Eksekutif & Tujuan Inti

Proyek **AI Trading Arthur** bertujuan membangun dan memvalidasi sistem trading forex otomatis berbasis AI yang **benar-benar profitable secara bersih setelah seluruh biaya transaksi** pada horizon berjalan **6–12 bulan** (termasuk melewati bulan rugi dan rezim pasar yang berubah), di lingkungan lokal **Linux (x86_64, Python 3.11+)** dengan biaya alat tambahan **Rp0** dan modal virtual acuan **Rp1.000.000**.

Edisi **v2.1 (Kalibrasi Penuh Modal Rp1.000.000)** menyempurnakan v2.0 dengan menyelesaikan dua kebuntuan matematis yang ditemukan selama audit teknis:
1. Pada v2.0, risiko **0,25% (Rp2.500)** dan wacana timeframe **H4 (SL 50–90 pip)** menyebabkan **~100% sinyal ter-skip** atau langsung melanggar kill-switch drawdown 3%–5% dalam 1 transaksi pada lot minimum `0,01` MIFX (Rp1.400/pip).
2. Pada v2.1, **seluruh strategi Gelombang 1 & Gelombang 2**, **profil biaya broker (MIFX Ultra Low sebagai primer & MIFX Standard sebagai pembanding)**, **pemilihan pair (`EUR/USD` utama & `USD/JPY` kandidat)**, **anggaran risiko (1,40% DD-3% / 2,25% DD-5%)**, dan **Hard SL Cap (7–14 pip)** dikalibrasi secara matematis agar sistem **benar-benar dapat mengeksekusi `0,01` lot secara sah pada modal Rp1.000.000**, sambil tetap mempertahankan integritas **Dual-Track Accounting**, uji anti-*lookahead*, *stress test* biaya 2×, dan kepatuhan penuh terhadap regulasi Bank Indonesia.

### Prinsip Dasar (Non-Negotiable)
1. **Dana riil tetap disimpan (Rp0 risiko nyata):** Seluruh fase riset, uji historis, dan demo berjalan memakai modal virtual acuan **Rp1.000.000**. Realitas pasar forex ritel sangat berat—data pialang AS yang dirangkum CFTC menunjukkan sekitar **2 dari 3 trader forex ritel merugi per kuartal** ([CFTC](https://www.cftc.gov/LearnAndProtect/forexfrauds)).
2. **Kejujuran ilmiah di atas narasi profit:** Permintaan mencari sistem profitable memberi izin untuk **riset disiplin**, bukan memoles hasil backtest, membuka *holdout* berulang kali, atau melonggarkan manajemen risiko. Hasil *"tidak ada kandidat yang lolos"* adalah temuan valid yang menyelamatkan modal.
3. **Pisahkan Uji *Edge* AI dari Efek *Step-Function* Lot Broker (Dual-Track Accounting):** Track A mengukur kemurnian *alpha* pada unit kontinu tanpa distorsi pembulatan lot `0,01`, sedangkan Track B menjalankan pembatasan lot diskrit nyata pada Rp1.000.000.
4. **Kepatuhan regulasi sebelum dana riil:** Tidak ada aktivasi akun riil (`live_allowed = false`) sebelum jalur hukum EA di Indonesia dan kecukupan modal terhadap aturan margin BI terverifikasi secara tertulis.

---

## 2. Kerangka Regulasi Indonesia (Batas Jalur Akun Riil)

Untuk penggunaan pribadi melalui pialang berizin di Indonesia:
- **Pengawasan Bank Indonesia (BI):** Sejak **10 Januari 2025**, BI mengawasi transaksi derivatif dengan aset dasar instrumen pasar uang dan pasar valuta asing (PUVA), termasuk cakupan derivatif valas ritel ([Siaran Pers BI](https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_270625.aspx)).
- **Aturan Expert Advisor (EA):** Berdasarkan **Pasal 33 PADG 26/2025** (berlaku efektif 1 Desember 2025), EA/robot trading nasabah harus berasal dari **Penasihat Derivatif PUVA** yang telah memperoleh persetujuan BI ([PADG 26/2025](https://www.bi.go.id/id/publikasi/peraturan/Documents/PADG-262025.pdf#page=18)).
- **Ambang Kemampuan Margin:** Berdasarkan **Pasal 32 ayat (3) PADG 26/2025**, penyedia layanan EA wajib memeriksa kemampuan pengguna menyetor margin minimal **Rp50.000.000**.

### Implikasi Operasional
| Parameter | Kondisi Saat Ini | Syarat Sebelum Mempertimbangkan Akun Riil |
| :--- | :--- | :--- |
| Anggaran modal | Rp1.000.000 (virtual) | Minimal memenuhi syarat regulasi (Rp50 juta bila pasal EA berlaku) & MVC strategi |
| Setoran dana riil | **Rp0** | Tetap Rp0 hingga seluruh Gate Tahap 1–3 lulus |
| Legalitas EA pribadi | Belum terverifikasi | Konfirmasi tertulis dari pialang & penyedia EA mengenai status izin, cakupan kontrak, dan kebolehan skrip Python pribadi; klarifikasi ke **BI BICARA 131** ([Layanan Konsumen BI](https://www.bi.go.id/id/layanan/pengaduan-konsumen/default.aspx)) bila belum jelas |
| Perubahan implementasi | — | Jika kode/platform harus berganti demi kepatuhan, versi final **wajib diuji ulang** dari awal |

---

## 3. Diagnosis Bottleneck & Kalibrasi Penuh Modal Rp1.000.000 (v2.1)

### 3.1 Mengapa Rencana Lama (0,25% Risiko & H4) Gagal Dieksekusi di Rp1 Juta
Audit matematis terhadap spesifikasi **MIFX** ([Lot Minimum](https://support.mifx.com/hc/id/articles/1500010247481-Berapa-Jumlah-Minimum-dan-Maksimal-Lot-Transaksi-di-MIFX), [Value per Pip](https://support.mifx.com/hc/id/articles/1500010248841-Apa-itu-Contract-Size-dan-Bagaimana-Cara-Menghitung-Value-per-Pips), [Kurs Akun](https://support.mifx.com/hc/id/articles/1500010054742-Apa-Saja-Pilihan-Nilai-Tukar-Kurs-yang-Tersedia-di-MIFX)) pada kurs tetap **Rp14.000 / USD** (`0,01` lot `EUR/USD` = `$0,10/pip` = **Rp1.400/pip**) mengungkap dua batas keras:
1. **Kegagalan Anggaran 0,25% (Rp2.500):** Pada `0,01` lot `EUR/USD`, biaya friksi saja sudah memakan **~1,5–2,5 pips** (Rp2.100–Rp3.500 termasuk slippage). Anggaran Rp2.500 hanya menyisakan ≤ **0,29 pip** untuk Stop Loss di Akun Ultra Low (dan negatif di Akun Standard) — **mustahil dieksekusi**.
2. **Kegagalan Timeframe H4 di Track B Rp1 Juta:** Pada timeframe **H4**, jarak SL alami `1,5 × ATR(14)` `EUR/USD` adalah **50–90 pip**. Satu kali SL pada `0,01` lot menimbulkan rugi **Rp72.100–Rp128.100 (7,2%–12,8% ekuitas)**—langsung menembus batas kill-switch **DD-3% (Rp30.000)** maupun **DD-5% (Rp50.000)** dalam **1 transaksi** (MVC H4 ≈ Rp29–58 juta). Oleh karena itu, dalam v2.1 **H4 dihapus dari jalur eksekusi Track B Rp1 juta** (H4 hanya dipakai sebagai *filter tren kausal*, bukan timeframe pemicu SL!).

### 3.2 Audit Tipe Akun MIFX & Pemilihan Pair Ramah-Rp1M
Pemilihan tipe akun menentukan kelayakan strategi ber-SL sempit:
- **MIFX Akun Ultra Low (Profil Primer v2.1):** Deposit min Rp500.000, Fixed Rate Rp14.000/USD, `min_lot = 0,01`, spread `EUR/USD` mulai **0,2–0,3 pips**, komisi **$10 / 1 lot settled** ($0,10 per 0,01 lot = setara **1,0 pip**) → total biaya dasar **~1,2–1,3 pips all-in** (~35–40% lebih murah dari Standard). Dengan estimasi slippage 2×0,25 = 0,5 pip, friksi total konservatif ≈ **1,75 pips (Rp2.450)**.
- **MIFX Akun Standard (Profil Pembanding v2.1):** Deposit min Rp500.000, Fixed Rate Rp14.000/USD, `min_lot = 0,01`, spread mulai **1,8 pips**, komisi $1/lot settled (di **MT5** dibebankan **$0,02 per 0,01 lot settled** karena pembulatan $0,01 open + $0,01 close) → total biaya dasar **~2,0 pips all-in** (+ 0,5 pip slippage = **2,50 pips / Rp3.500**).
- **Pemilihan Pair:**
  - **`EUR/USD` (Prioritas #1):** Spread Ultra Low terketat dan likuiditas tertinggi pada sesi London–New York.
  - **`USD/JPY` (Kandidat #2):** `0,01` lot = `10 JPY/pip`; pada kurs USD/JPY `150` bernilai **~$0,0667/pip ≈ Rp933/pip** (~33% lebih ringan dari `EUR/USD` Rp1.400/pip), sehingga mampu menampung SL hingga **~12,5 pip** bahkan pada Profil DD-3% (setelah verifikasi spread live demo MT5 MIFX memenuhi `spread_to_atr <= 0.20`). Pair ber-*wick* lebar seperti `GBP/USD` **dihindari** pada modal Rp1 juta.

### 3.3 Rekalibrasi Risk Budget, Hard SL Cap & Margin Leverage 1:100

Untuk memastikan sistem tetap bertahan **≥ 2 kekalahan beruntun** sebelum menyentuh batas drawdown HWM pada `0,01` lot dan leverage **1:100**:

| Profil Risiko | Budget Drawdown HWM | Risk Budget per Trade (Mode 2-Loss Survival) | Friksi Konservatif `spread + 2×slip + comm` | Hard SL Cap (`EUR/USD`) | Hard SL Cap (`USD/JPY` @ ~Rp933/pip) | Catatan Survival & Margin 1:100 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Profil Moderat (DD-5%)** *(Operasional Utama Rp1M)* | **5%** = **Rp50.000** (jeda di Rp950.000) | **2,25% ekuitas = Rp22.500** *(menyisakan buffer overshoot Rp5.000; batas keras 2,50%)* | Ultra Low: **1,75 pip** (Rp2.450)<br>Standard: **2,50 pip** (Rp3.500) | **14,0 pip** (Ultra Low)<br>**13,0 pip** (Standard) | **≤ 20,0 pip** (dibatasi `14–16 pip` agar `TP 2R` tercapai intraday) | Bertahan **≥ 2 SL penuh** (Rp45.000 < Rp50.000). *(Mode 3-Loss Survival opsional di 1,50%–1,67% menurunkan SL Cap `EUR/USD` ke 8,5–10,0 pip Ultra Low).* |
| **Profil Konservatif (DD-3%)** *(Uji Ketat)* | **3%** = **Rp30.000** (jeda di Rp970.000) | **1,40% ekuitas = Rp14.000** *(2 loss = Rp28.000 < Rp30.000; buffer overshoot Rp2.000; di bawah daily cap Rp15.000)* | Ultra Low: **1,75 pip** (Rp2.450)<br>Standard: **2,50 pip** (Rp3.500) | **8,0 pip** (Ultra Low: `Rp13.650 ≤ Rp14.000`, `raw_lots = 0,01026`)<br>**7,5 pip** (Standard: `Rp14.000 ≤ Rp14.000`, `raw_lots = 0,01000`) | **12,5 pip** (Ultra Low) | Pada `EUR/USD` DD-3%, friksi memakan ~20%–35% risiko dan **tidak ada ruang untuk 3 loss beruntun**. `USD/JPY` memberi napas SL lebih lega. |

- **Verifikasi Margin Leverage 1:100:** `0,01` lot `EUR/USD` = `1.000 EUR` (~Rp14,7–15,4 juta *notional*) → *used margin* **~Rp147.000–Rp154.000 (~15% ekuitas)**, *free margin* awal **~Rp846.000–Rp853.000**. Bahkan saat menyentuh DD-5% (ekuitas Rp950.000), *margin level* masih **~617%–646%** (aman jauh di atas *margin call*). Syarat mutlak: **`max_concurrent_positions = 1`** tetap dikunci.

### 3.4 Dual-Track Accounting v2.1 & Metrik MVC Baru

| Track | Nama Buku | Mekanisme Ukuran Posisi (v2.1) | Pertanyaan yang Dijawab |
| :--- | :--- | :--- | :--- |
| **Track A** | **Alpha Research Ledger (Unit Kontinu)** | Memakai sinyal, `Hard SL Cap` gate, dan tarif biaya identik (diuji terpisah untuk **Ultra Low** & **Standard**), dengan sizing kontinu terkalibrasi (**1,40% / 2,25%**) plus pencatatan **net R-multiple** pada `0,5%–1,0%` bebas-distorsi *compounding*. | *"Apakah strategi + filter AI memiliki net expectancy positif murni tanpa bias step-function lot?"* |
| **Track B** | **Broker Feasibility Ledger (MIFX Diskrit Rp1 Juta)** | Aturan persis MIFX (`min_lot = 0,01`, `lot_step = 0,01`, kurs tetap Rp14.000/USD, cek margin 1:100). Jika `sl_pips > Hard_SL_Cap` sehingga `raw_lots < 0,01` → **`SKIP`** (`reason = SL_CAP_EXCEEDED` atau `LOT_BELOW_MINIMUM`). | *"Bagaimana performa riil pada modal Rp1 juta (`0,01` lot) dengan profil biaya Ultra Low vs Standard?"* |

> **Perhitungan MVC Setelah Kalibrasi:** Pada anggaran **2,25% (Rp22.500)** dan SL **14,0 pip** di MIFX Ultra Low (total worst-case `14 × Rp1.400 + Rp2.450 = Rp22.050`), **Minimum Viable Capital (MVC) = Rp980.000 (< Rp1.000.000)**—artinya Track B **benar-benar eksekutabel pada modal Rp1 juta**! Pada anggaran konservatif 1,50% untuk SL 14 pip, MVC adalah Rp1.470.000.

---

## 4. Arsitektur Strategi Ramah-Rp1M (Gelombang 1 & Gelombang 2)

> **Prinsip Pengganti Pemotongan SL Paksa:** Kita **dilarang** memangkas SL strategi H1/H4 secara paksa (yang hanya memicu *noise stop-out*). Sebagai gantinya, strategi hanya mengambil setup ber-**SL alami 7,0–14,0 pip** pada periode **kompresi volatilitas / pivot sesi likuid** dengan target asimetris **≥ 2,0R (14–28 pip)** sehingga biaya MIFX Ultra Low (~1,5 pip termasuk slippage riil) hanya memakan **~5%–9% dari target TP**. Seluruh strategi **wajib flat sebelum rollover 17:00 ET (pukul 20:30 UTC)** sehingga **bebas biaya swap & triple-swap Rabu**.

### 4.1 Gelombang 1 — Baseline Eksperimen Terkontrol (Protokol v1.1)

Membandingkan **3 benchmark** pada **`EUR/USD`** (dan pembanding `USD/JPY`) timeframe **`M30`** (dengan perbandingan sekunder `H1` ber-gate ketat):

#### A. Benchmark 0 — Kas (0%)
- Modal disimpan sebagai kas dengan bunga diasumsikan **0%**.

#### B. Benchmark 1 — Strategi Dasar (Donchian 20 + Rp1M Volatility/SL Cap Gate)
Spesifikasi kausal (seluruh indikator dihitung pada penutupan bar `t`, timestamp UTC):
- **Sinyal Breakout:** `HH_20(t) = max(High[t-20..t-1])`, `LL_20(t) = min(Low[t-20..t-1])`.
  - **Long:** `Close[t] > HH_20(t)`
  - **Short:** `Close[t] < LL_20(t)`
- **4 Gate Wajib Lolos Sebelum Entry `t+1`:**
  1. **Compression Gate:** `ATR_14(t) / ATR_100(t) <= 0.85` *(menolak breakout saat volatilitas sudah over-extended)*.
  2. **Cost Gate:** `spread_pips(t) <= 0.6` *(Ultra Low; `<= 2.2` untuk pembanding Standard)* dan `spread_pips(t) / ATR_14_pips(t) <= 0.20`.
  3. **Session Gate:** Entry hanya pukul **`07:00–16:00 UTC`** (London–NY overlap). **Flat wajib pukul `20:30 UTC`**.
  4. **SL Band Gate:** Hitung `sl_pips = 1.5 * ATR_14_pips(t)`. Wajib **`7.0 <= sl_pips <= SL_CAP_MAX`** (`14.0` pip di DD-5% Ultra Low / `13.0` di Standard; `8.0` pip (Ultra Low) / `7.5` pip (Standard) di DD-3% `EUR/USD` atau `12.5` pip di DD-3% `USD/JPY`). Jika di luar rentang → **`SKIP` (`SL_CAP_EXCEEDED` / `SL_OUT_OF_RP1M_BAND`)**.
- **Eksekusi, Sizing & Exit:**
  - Entry pada `Ask_open[t+1]` (Long) / `Bid_open[t+1]` (Short), maksimal **1 posisi terbuka** (`max_concurrent_positions = 1`).
  - `SL = sl_pips`, **`TP = 2.0 * sl_pips`**, Time Exit = **16 bar M30 (8 jam)** atau flat wajib pukul **`20:30 UTC`**.
  - Rumus Sizing (risiko profil `risk_pct` = `0.0225` DD-5% atau `0.0140` DD-3%):
    ```text
    risk_budget_idr       = equity_idr * risk_pct
    stop_cost_per_lot_idr = sl_pips * pip_value_per_lot_idr
    friction_per_lot_idr  = (current_spread_pips + 2 * slippage_pips) * pip_value_per_lot_idr
                            + commission_per_lot_idr
    raw_lots              = risk_budget_idr / (stop_cost_per_lot_idr + friction_per_lot_idr)

    Track A (Research): lots = raw_lots (jika sl_pips dalam [7.0, SL_CAP_MAX])
    Track B (MIFX 1M):  lots = floor(raw_lots / lot_step) * lot_step
                        jika lots < min_lot -> SKIP (reason = SL_CAP_EXCEEDED / LOT_BELOW_MINIMUM)
    ```

#### C. Benchmark 2 — Versi AI (Cost-Aware Meta-Filter)
- **Peran AI (Zero-Trust):** AI **hanya** memprediksi probabilitas keberhasilan & ekspektansi hasil bersih calon transaksi (`ACCEPT` atau `SKIP`), dan **dilarang keras** mengakses `RiskConfig`, `LotSizer`, atau `KillSwitch`.
- **Target & Pelabelan Sadar Biaya (Triple-Barrier Sub-Bar M1):**
  - Hitung total biaya round-trip `c_pips` (~`1.5` pip Ultra Low / ~`2.3` pip Standard inkl. slippage).
  - Evaluasi pada **M1 BID/ASK aktual** dengan `TP_gross_pips = tp_mult * sl_pips + c_pips` (agar label `1` benar-benar menghasilkan `R_net >= tp_mult` setelah biaya) dan `SL` dievaluasi pada `Bid` (Long) / `Ask` (Short) dengan buffer slippage konservatif; *Vertical Barrier* = `max_hold_bars` atau cutoff sesi.
  - Target regresi: `net_R = (gross_pnl_idr - all_in_cost_idr) / (sl_pips * pip_val_idr + all_in_cost_idr)`.
- **Model v1.1:** **Ridge Regression** & **Regularized Logistic Meta-Labeler** (Gelombang 1) → dapat ditingkatkan di Gelombang 2 ke **Shallow Regularized LightGBM** (`max_depth <= 3`) yang di-*blend* dengan Ridge, kalibrasi probabilitas internal OOS, dan audit stabilitas **SHAP** (tetap **menolak RL/PPO, Multi-Agent LLM, dan Zero-Shot Foundation Models**).
- **Fitur Kausal Khusus SL Sempit (hanya informasi ≤ bar `t`):**
  1. `cost_to_sl_ratio = (spread_pips + comm_equiv_pips + slippage_pips) / sl_pips` *(ditolak keras jika `> 0.22` di Ultra Low atau `> 0.30` di Standard)*.
  2. `spread_to_atr_ratio`, `atr_14_m30`, `atr_ratio_14_100`, dan `rolling_atr_pct_100`.
  3. `bar_body_to_range = |Close - Open| / max(High - Low, eps)` & `adr_used_pct` *(rasio gerak hari ini vs ADR 20 hari — menolak breakout jika ADR sudah jenuh >85%)*.
  4. `trend_alignment_h4 = (Close_H4 - EMA_50_H4) / ATR_14_H4` & `hmm_low_vol_filtered_prob` *(hanya filtered probability $P(S_t \mid Y_{1:t})$, dilarang smoothed)*.
  5. `hour_sin`, `hour_cos`, `session_code`, dan `minutes_to_rollover` (jarak ke 17:00 ET).
- **Aturan Keputusan:** `ACCEPT` jika `EV_net = p_hat * avg_R_win - (1 - p_hat) * 1.0 > tau_margin` (`tau_margin >= 0.10R` ditetapkan hanya di train/val).

---

### 4.2 Gelombang 2 — 3 Keluarga Strategi Ramah-Rp1M (Protokol v2.0, Semua Flat < 17:00 ET)

Jika Gelombang 1 belum menghasilkan median rolling 6 & 12 bulan positif setelah stress biaya 2×, kita **tidak** me-retune holdout lama, melainkan membekukan **Protokol v2.0** baru (dengan *future holdout* baru) berisi **3 keluarga strategi ber-SL 7–14 pip**:

1. **Keluarga A — London Open Compression-to-Expansion (`M15/M30`, `EUR/USD` & `USD/JPY`):**
   - Hitung *Asian Box* (`02:00–06:30 UTC`): `box_high`, `box_low`, `box_range_pips`.
   - Syarat masuk: `7.0 <= box_range_pips <= 22.0` dan `box_range_pips <= 0.65 * ADR_20`.
   - Sinyal (`07:00–10:30 UTC`, maks 1 trade/hari): Long saat `Close[t] > box_high + 0.1 * ATR_14(t)`; Short saat `Close[t] < box_low - 0.1 * ATR_14(t)`.
   - SL & TP: `sl_pips = min(0.65 * box_range_pips, 1.5 * ATR_14_M30(t))`, wajib `7.0 <= sl_pips <= SL_CAP_MAX`; `TP = 2.0 * sl_pips`; flat wajib pukul **`16:00 UTC`** (atau `20:30 UTC`).
2. **Keluarga B — Session Trend Pullback M30 terfilter Tren H4 (`M30` + `H4` Kausal):**
   - Filter H4 (bar H4 selesai terakhir): Long hanya jika `EMA_20_H4 > EMA_50_H4` & `Close_H4 > EMA_20_H4` (sebaliknya Short).
   - Setup M30 (`07:30–15:30 UTC`): Pullback ke zona `EMA_20_M30 ± 0.25 * ATR_14_M30` diikuti candle konfirmasi searah (`Close[t] > Open[t]` & `Close[t] > High[t-1]` untuk Long) dengan `RSI_14_M30 ∈ [40, 58]` (Long) / `[42, 60]` (Short).
   - SL & TP: `sl_pips = max(7.0, 1.2 * ATR_14_M30(t))` atau pivot lokal `t-2..t + 2 pip` buffer, wajib `<= SL_CAP_MAX`; `TP = 2.2 * sl_pips`; Time Exit = **12 bar M30 (6 jam)** atau flat **`20:30 UTC`**.
3. **Keluarga C — Asian Mean-Reversion Terkalibrasi (`M15/M30`, Khusus Profil Ultra Low):**
   - Regime Gate (`00:00–05:00 UTC`): `ATR_14_M30 / ATR_100_M30 <= 0.80`, `Causal_HMM_HighVol_Prob(t) < 0.35`, dan `|Close_H4 - EMA_20_H4| < 1.5 * ATR_H4`.
   - Sinyal: `Z_20(t) <= -2.0` + rejection `Close[t] > Open[t]` (Long); `Z_20(t) >= +2.0` + `Close[t] < Open[t]` (Short).
   - Cost Gate Ekstra Ketat: `spread_pips <= 0.5` & `spread_to_atr <= 0.15` *(tidak layak dijalankan di Akun Standard ~2,0 pip)*.
   - SL & TP: `sl_pips = 1.2 * ATR_14_M30(t)` dalam `[7.0, min(11.0, SL_CAP_MAX)]`; `TP = max(EMA_20_M30(t), 1.5 * sl_pips)`; wajib flat pukul **`06:15 UTC`** (sebelum pembukaan London).

---

## 5. Protokol Pengujian Anti-Lookahead & Anti-Overfitting (v2.1)

Mengacu pada protokol backtest **Arnott, Harvey, dan Markowitz** ([SSRN-id3275654](https://people.duke.edu/~charvey/Research/Published_Papers/SSRN-id3275654.pdf)) serta standar validasi kuantitatif riset `03`:

### 5.1 Data Historis & Kualitas Data (Dukascopy + Kalibrasi MIFX)
- **Sumber Primer & Cakupan:** **8–10 tahun** (minimal 5 tahun) data **BID & ASK** aktual dari **Dukascopy `.bi5`** (diunduh di Linux via `TickVault` atau `dukascopy-python`, Rp0) lengkap dengan sub-bar **M1 BID/ASK** (atau tick) dan **hash SHA-256** per partisi. Kalibrasi *spread markup*, komisi, dan jadwal jam server menggunakan sampel akun demo **MT5 MIFX** ([Panduan Demo MT5 MIFX](https://support.mifx.com/hc/id/articles/22061847852695-Bagaimana-Menambahkan-Akun-Demo-MT5)).
- **Kebersihan Data Wajib:** Hapus duplikasi, normalisasi ke **UTC**, cek *crossed quotes* (`Bid > Ask`), cek amplop OHLC, tandai *missing bars* dengan **pembedaan eksplisit akhir pekan/libur pasar vs *stale feed***, dan terapkan *price-collar sanity check*. **Dilarang** melakukan *forward-fill* harga sintetis.

### 5.2 Kebijakan Intrabar (`dual_breach_pct < 2%`) & Pemodelan Biaya Realistis
- **Wajib Sub-Bar M1/Tick untuk SL Sempit (7–14 Pip):** Karena candle M30/H1 sering menembus SL dan TP sekaligus, simulator **wajib** mengevaluasi SL/TP menggunakan sub-bar **M1 BID/ASK** (atau tick Dukascopy bila M1 masih ambigu; kompatibel dengan prinsip real-tick [MT5 Strategy Tester](https://www.metatrader5.com/en/terminal/help/algotrading/testing)).
- **Hard Gate `dual_breach_pct`:** Persentase trade yang masih ambigu (*dual-breach* SL & TP) di resolusi M1 wajib **`< 2%`**, dan kesimpulan kelulusan (median rolling OOS > 0) **tidak boleh berbalik** antara asumsi pesimistis (*SL-first*) vs optimistis (*TP-first*).
- **Pemodelan Biaya Non-Volume & Rollover 17:00 ET:**
  - **Spread & Komisi:** Beli di `Ask`, jual di `Bid`, ditambah komisi eksplisit per tipe akun (`$0,10` per `0,01` lot settled di Ultra Low; `$0,02` MT5 di Standard).
  - **Slippage Non-Volume:** Hindari model slippage berbasis volume (bernilai 0 di FX OTC). Gunakan model berbasis **`spread + ATR`** dengan penalti asimetris pada SL (*market order* terkena slippage & gap, merujuk [Penjelasan Slippage MIFX](https://support.mifx.com/hc/id/articles/28730592702359-Apa-Itu-Slippage-dalam-Trading-Forex)).
  - **Rollover 17:00 ET & Triple-Swap Rabu:** Pergantian hari FX dihitung tepat pada **17:00 New York Time (ET)** (`21:00 UTC` saat EDT / `22:00 UTC` saat EST), termasuk *triple swap* Rabu. Terapkan **Rollover Flat/No-Entry Window (`16:45–18:15 ET`)** untuk strategi intraday agar spread spike rollover (sering 3–8+ pip) tidak memicu SL sempit.
- **Stress Test Berlapis (Wajib Lulus Semua):**
  1. **Stress Biaya 2× Spread & Slippage:** Pada SL 8–14 pip, biaya 2× naik menjadi **~3,5 pip / Rp4.900 (Ultra Low)** atau **~5,0 pip / Rp7.000 (Standard)** (25%–62% jarak SL). Strategi yang hancur pada 2× biaya **ditolak**.
  2. **Delay +1 Bar Perturbation:** Menggeser eksekusi +1 bar di M30/H1 untuk membuktikan *edge* tidak bergantung pada *micro-timing* rapuh.
  3. **Tail-Gap Check:** Menyuntikkan tambahan slippage **+3 hingga +5 pip** pada 1%–2% SL terburuk / rilis berita besar (NFP/FOMC) untuk mengaudit frekuensi `overshoot_idr` menembus DD-3%/5%.

### 5.3 Walk-Forward, Purging, DSR, WFE & Holdout Terkunci
1. **Protocol Freeze:** Bekukan spesifikasi ke `PROTOCOL.json` + **SHA-256** kode, data, dan protokol sebelum evaluasi.
2. **Walk-Forward + Purging/Embargo + CPCV:** Latih pada 24 bulan, uji pada 3 bulan, dengan purge/embargo (minimal horizon trade maksimal + 24 jam) serta opsi audit distribusi jalur melalui **CPCV** (`skfolio`, BSD-3) di set *development*.
3. **All-Trial Registry & Koreksi *Multiple Testing*:** Catat seluruh percobaan di `trial_registry.jsonl`, lalu hitung **Deflated Sharpe Ratio (DSR)** (wajib $p_{\text{DSR}} \ge 0,95$) dan **Walk-Forward Efficiency (WFE = OOS / IS $\ge 50\%$)** dengan jumlah sampel minimal **$\ge 100–200$ trade OOS** di Track A.
4. **Single-Reveal Holdout (12 Bulan Terakhir):** Hanya dibuka **1 kali** setelah seluruh gate OOS & statistik lolos. Dilarang tuning ulang jika gagal.

---

## 6. Manajemen Risiko & Dua Skenario Batas Kerugian (Kill-Switch v2.1)

Pada replay & demo berjalan, sistem menjalankan **dua profil batas drawdown paralel** mulai pada modal virtual **Rp1.000.000**:

| Profil | Ambang Jeda HWM | Penurunan Awal | Ekuitas Jeda | Risk Budget / Trade | Hard SL Cap (`EUR/USD`) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Profil Konservatif (DD-3%)** | **3%** dari *peak equity* | Rp30.000 | **Rp970.000** | **1,40%** (Rp14.000) | **8,0 pip** Ultra Low / **7,5 pip** Standard *(atau 12,5 pip `USD/JPY`)* |
| **Profil Moderat (DD-5%)** *(Utama)* | **5%** dari *peak equity* | Rp50.000 | **Rp950.000** | **2,25%** (Rp22.500) | **14,0 pip** Ultra Low / **13,0 pip** Standard |

### Perbaikan Hard Safety Caps & Aturan Kill-Switch
- **Perbaikan Bug `daily_loss_cap`:** Nilai lama 1% (Rp10.000) keliru karena langsung memicu `HALTED_DAILY_CAP` pada setiap kekalahan pertama (Rp14.000–Rp22.500). Dalam v2.1 ditetapkan **`daily_loss_cap = max(2,5%, 1 × max_loss_per_trade + buffer)`** (DD-5%: **2,5% / Rp25.000**; DD-3%: **1,5% / Rp15.000**) disertai **`max_trades_per_day = 2`**.
- **Tindakan Otomatis Saat Ambang HWM Tersentuh:** Hentikan entry baru (`PAUSED_DD_LIMIT`), batalkan pending order, **pertahankan SL pada posisi terbuka (SL wajib selalu melekat di server broker, bukan hanya di memori Python)**, kirim notifikasi darurat, catat `overshoot_idr`, dan **wajib *manual resume*** lewat CLI dengan catatan audit.
- **Stale Data Halt:** Hentikan sinyal baru bila feed terlambat melampaui toleransi di luar jam akhir pekan/libur pasar.

---

## 7. Kriteria Bukti, Keandalan Operasional & Deteksi Divergensi (`CUSUM / SPRT`)

### 7.1 Go / No-Go Gate (Track A & Track B)
Syarat promosi tetap ketat:
- Median rolling 6 bulan dan 12 bulan OOS **positif** di Track A maupun Track B (profil primer Ultra Low);
- **Stationary Block Bootstrap** (10.000 iterasi, panjang blok tetap mis. 15 hari, seed deterministik) atas selisih harian `AI − Dasar` memiliki CI 95% **> 0**;
- Lulus **`DSR` ($p \ge 0,95$)**, **`WFE >= 50%`**, **`dual_breach_pct < 2%`** (tidak berbalik di *SL-first*), **stress biaya 2×**, **Delay +1 bar**, dan **Single-Reveal Holdout 12 bulan**.

### 7.2 Pengujian Keandalan & Eksekusi Demo Linux ↔ MT5 (Tahap 3 / M4)
- **Tahap 1–2 (M0–M3):** Berjalan 100% di **Python native Linux** (tanpa Wine/MT5). Simpan state di **SQLite WAL** (`PRAGMA journal_mode=WAL`) + JSONL *append-only*, uji *fault injection* (stale feed, disconnect, `kill -9` restart), rekonsiliasi posisi *fail-closed* (`HALTED_RECON_MISMATCH`), dan idempotency (`signal_id` unik).
- **Tahap 3 (M4 — Demo Berjalan):** Gunakan **Wine + `mt5linux` (RPyC)** melalui `mt5linux.sh` pada **Linux x86_64** (bukan ARM; siapkan **`DWX Connect`** sebagai fallback; **tolak `dwx-zeromq-connector`** yang sudah diarsipkan) di bawah **`systemd`** (`Restart=always`).
- **Deteksi Dini *Backtest-to-Demo Divergence* (`CUSUM` & `SPRT`):** Karena pada SL 7–14 pip *drift* slippage +0,3–0,5 pip/sisi langsung menggerus *edge*, jalankan dua detektor sekuensial paralel selama 8–12 minggu awal demo:
  - **CUSUM Mikrostruktur:** Mengawasi `(realized_slippage_pips - sim_slippage_pips)` dengan pergeseran target $\delta = +0,3\text{ pip/sisi}$ ($k = 0,15$), memicu `HALTED_EXECUTION_DRIFT` jika terlampaui.
  - **Wald's SPRT Alpha:** Menguji `net_R_multiple` per trade ($H_0: \mu_0 = \text{ekspektansi OOS}$ vs $H_1: \mu_1 \le 0$, $\alpha = 0,05$, $\beta = 0,10$, batas $\ln A \approx 2,89$, $\ln B \approx -2,25$) untuk mendeteksi degradasi alpha dalam ~15–40 trade.

### 7.3 Dashboard Visual *Read-Only* (Rp0, Terisolasi Total dari Eksekusi)
Untuk memudahkan inspeksi visual tanpa mengorbankan keselamatan sistem, dashboard dibangun dengan aturan berikut:
- **Prinsip Isolasi Mutlak:** Dashboard bersifat **100% *read-only*** (hanya membaca `journal.jsonl`, database SQLite WAL dengan koneksi `mode=ro`, `trial_registry.jsonl`, dan artefak hasil backtest), berjalan sebagai **proses terpisah** dari engine trading sehingga *crash* pada UI tidak memengaruhi order atau proteksi posisi. Dashboard **tidak memiliki** tombol *live-order*, kontrol *resume*, maupun akses ke kredensial broker, dan wajib menampilkan stempel mode (`HISTORICAL_BACKTEST`, `HISTORICAL_REPLAY`, `PROSPECTIVE_DEMO`).
- **Tahap Riset (M2–M3) — Generator HTML Interaktif Mandiri (Rp0, tanpa server cloud):** Menghasilkan berkas HTML statis/interaktif lokal (`Plotly`/JS lokal) berisi: (1) perbandingan kurva ekuitas **Kas vs Dasar vs AI** (Track A & Track B), (2) grafik *underwater drawdown* (**DD-3% vs DD-5%**), (3) plot candlestick M30/H1 beserta marker entry/exit/SL/TP & alasan *skip* (`SL_CAP_EXCEEDED`, `AI_NEGATIVE_EV`), (4) distribusi *Stationary Block Bootstrap*, serta (5) panel ringkasan **`DSR`**, **`WFE`**, dan **`dual_breach_pct`**.
- **Tahap Demo Berjalan (M4) — Web Dashboard Lokal Ringan (`127.0.0.1`):** Aplikasi lokal *read-only* (**Streamlit** atau **FastAPI + HTML**) untuk memantau status *state machine* (`ACTIVE` / `PAUSED_DD_LIMIT` / `HALTED_*`), posisi aktif, pergerakan *high-water mark*, serta kurva detektor dini **CUSUM & Wald SPRT**.

---

## 8. Roadmap Eksekusi 4 Tahap & Gate Keputusan

| Tahap | Horizon | Pekerjaan Utama | Syarat Kelulusan (Exit Gate) |
| :--- | :--- | :--- | :--- |
| **Tahap 1 — Persiapan & MVP End-to-End (M0–M1)** | **Minggu 1** | Setup repo Python/Linux (Rp0), bekukan `PROTOCOL.json` + profil `broker_spec_mifx_ultralow.json` & `broker_spec_mifx_std.json`, bangun `sizer.py` Dual-Track v2.1 (1,40% / 2,25%, Hard SL Cap), `kill_switch.py` (bugfix `daily_loss_cap`), `journal.py` (SQLite WAL). | **Deliverable Minggu 1:** 1 sinyal M30/H1 tertelusuri end-to-end dengan jurnal menampilkan eksekusi nyata `0,01` lot di Track B (jika SL dalam band 7–14 pip) atau alasan skip `SL_CAP_EXCEEDED`, serta 100% unit test lulus. |
| **Tahap 2 — Uji Historis & Validasi AI (M2–M3)** | **Minggu 2–4** | Akuisisi **Dukascopy `.bi5`** 8–10 tahun BID+ASK + sub-bar M1 (`TickVault`/`dukascopy-python`), jalankan backtest kausal (`dual_breach_pct < 2%`, rollover 17:00 ET), Walk-Forward + Purging + `DSR`/`WFE` + Block Bootstrap + Stress 2× + Delay +1 bar + Tail-Gap, hasilkan **dashboard HTML riset *read-only* mandiri**, lalu buka holdout 12 bln **1×**. | Kandidat lolos seluruh gate statistik & ekonomi di Track A **dan** Track B Rp1 juta (terutama profil Ultra Low), disertai laporan HTML interaktif riset (ekuitas, drawdown, candlestick + marker skip, bootstrap, DSR/WFE/`dual_breach_pct`). Jika 0 kandidat lolos → berhenti jujur atau susun Protokol v2.0 (3 keluarga strategi Gelombang 2 ramah-Rp1M). |
| **Tahap 3 — Demo Berjalan / Prospective Paper (M4)** | **8–12 Minggu Awal → Lanjut 6–12 Bulan** | Pasang MT5 demo MIFX via Wine (`mt5linux` x86_64) + shadow ledger paralel (DD 3% & 5%), jalankan uji gangguan, pantau `CUSUM` & `SPRT`, operasikan **web dashboard lokal *read-only* (`127.0.0.1`)**, dan laporkan kinerja bulanan otomatis. | Sistem stabil (0 error idempotency/rekonsiliasi); dashboard *read-only* terisolasi penuh memantau state/HWM/`CUSUM`/`SPRT`; tidak ada alarm `CUSUM/SPRT` kronis; catatan prospektif terkumpul **6–12 bulan** sejalan dengan ekspektasi OOS. *(Replay historis tidak dihitung sebagai demo prospektif).* |
| **Tahap 4 — Keputusan Akun Riil** | **Setelah Tahap 3 Lulus** | **Setoran saat ini Rp0.** Review bukti demo, kecukupan MVC (≤ Rp980rb pada DD-5% Ultra Low, namun perhatikan batas regulasi), serta izin tertulis pialang/BI (**PADG 26/2025 Pasal 32–33** Rp50 juta). | Hanya dibahas bila **ketiga syarat terpenuhi serentak**: (1) bukti demo 6–12 bln positif & teruji biaya, (2) ukuran lot sesuai anggaran risiko modal aktual, dan (3) jalur hukum EA terverifikasi tertulis. Hasil demo tidak menjamin hasil riil ([NFA Rule 2-29](https://www.nfa.futures.org/rulebooksql/rules.aspx?RuleID=RULE+2-29&Section=4)). |

---

## 9. Daftar Referensi Utama

1. CFTC — *Forex Fraud & Retail Profitability Data*: https://www.cftc.gov/LearnAndProtect/forexfrauds
2. Bank Indonesia — *Pengalihan Pengawasan Derivatif PUVA ke BI*: https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_270625.aspx
3. Bank Indonesia — *PADG 26/2025, Pasal 32–33*: https://www.bi.go.id/id/publikasi/peraturan/Documents/PADG-262025.pdf#page=18
4. Bank Indonesia — *BI BICARA 131 (Layanan Pengaduan & Informasi Konsumen)*: https://www.bi.go.id/id/layanan/pengaduan-konsumen/default.aspx
5. MIFX — *Panduan Akun Demo MT5*: https://support.mifx.com/hc/id/articles/22061847852695-Bagaimana-Menambahkan-Akun-Demo-MT5
6. MIFX — *Lot Minimum & Maksimum*: https://support.mifx.com/hc/id/articles/1500010247481-Berapa-Jumlah-Minimum-dan-Maksimal-Lot-Transaksi-di-MIFX
7. MIFX — *Contract Size & Value per Pip*: https://support.mifx.com/hc/id/articles/1500010248841-Apa-itu-Contract-Size-dan-Bagaimana-Cara-Menghitung-Value-per-Pips
8. MIFX — *Pilihan Kurs Akun*: https://support.mifx.com/hc/id/articles/1500010054742-Apa-Saja-Pilihan-Nilai-Tukar-Kurs-yang-Tersedia-di-MIFX
9. MIFX — *Penjelasan Slippage*: https://support.mifx.com/hc/id/articles/28730592702359-Apa-Itu-Slippage-dalam-Trading-Forex
10. Arnott, R., Harvey, C. R., & Markowitz, H. — *A Backtesting Protocol in the Era of Machine Learning*: https://people.duke.edu/~charvey/Research/Published_Papers/SSRN-id3275654.pdf
11. MetaTrader 5 — *Strategy Tester Documentation*: https://www.metatrader5.com/en/terminal/help/algotrading/testing
12. NFA — *Rule 2-29 Section 4 (Limitations of Simulated Results)*: https://www.nfa.futures.org/rulebooksql/rules.aspx?RuleID=RULE+2-29&Section=4
