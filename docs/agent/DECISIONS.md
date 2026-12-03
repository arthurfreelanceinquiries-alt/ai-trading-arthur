# DECISIONS — AI Trading Arthur

Tanggal revisi 3 Desember 2026. Keputusan aktif di bawah menggantikan bagian yang bertentangan pada D-001–D-011. Dasarnya adalah arahan Arthur untuk seluruh forex, kripto dan saham Indonesia, modal Rp1 juta, serta izin menyempurnakan repositori langsung ke main.

## Keputusan aktif

### D-012 — Cakupan tiga pasar

Katalog meliputi seluruh pasangan forex yang ditemukan dari sumber terdaftar, kripto dan seluruh saham BEI. Pasangan dan venue tidak dikunci ke EURUSD/USDJPY atau MIFX. Setiap instrumen memiliki spesifikasi serta status ketersediaan data. Menggantikan batas D-004 dan asumsi cakupan pada D-003/D-008.

### D-013 — Satu modal gabungan dan lokasi kas

Modal per trial portofolio Rp1.000.000. Alokasi awal venue harus berjumlah tepat modal itu. Kas, reserved, settlement, margin dan transfer dicatat per venue. Trial pembanding mempunyai ledger terpisah dan dilabeli. Dana yang sama tidak dapat dipakai dua kali.

### D-014 — Risiko dasar kembali 0,25%

Risiko rencana dasar 0,25% ekuitas per transaksi. Daily cap 1%, maksimum dua entry per hari serta satu posisi global merupakan asumsi awal eksperimen. Profil 1,40% dan 2,25% historis nonaktif secara default. Menggantikan D-003 sebagai default. Banyak skip adalah keluaran kelayakan yang harus dilaporkan.

### D-015 — Perbandingan drawdown yang sebanding

Trial DD 3% dan 5% memakai sinyal dan risiko per transaksi yang sama. Profil risiko tambahan menjadi trial terpisah. Ini memungkinkan dampak ambang jeda diukur tanpa sekaligus mengganti ukuran risiko.

### D-016 — Risiko dan MVC dinamis

Sebelum entry, anggaran dibatasi per-trade, sisa harian dan sisa DD serta dana venue. MVC diperbarui setelah fill, biaya, kurs dan perubahan ekuitas. Contoh Rp980.000 pada spesifikasi lama merupakan risk_only_mvc untuk satu sinyal. Setelah loss Rp22.050, saldo Rp977.950 gagal untuk sinyal identik pada risiko 2,25%.

### D-017 — Satu definisi biaya, net R dan label

Harga executable sudah mencerminkan spread dan slippage yang dimasukkan pada fill. Biaya eksplisit dibukukan sekali. Target net kR memakai seluruh planned risk dan biaya target. Label AI memakai exit yang sama dengan strategi serta mencakup time exit. Menggantikan rumus label pada PRD v1.1/Plan v2.1.

### D-018 — Ledger utama dan order ambigu

SQLite WAL dengan synchronous=FULL dipakai untuk state kritis. JSONL diturunkan dari database. Intent serta reserve disimpan sebelum send. UNKNOWN memblokir retry hingga rekonsiliasi order, posisi dan riwayat fill. Tidak ada klaim exactly-once tanpa dukungan venue. Memperinci D-010.

### D-019 — Strategi, kalender dan ukuran per produk

Baseline H1 forex/kripto, D1 saham ketika data intraday belum ada, Donchian20, ATR14, stop 1,5 ATR, target net 2R dan time exit 12 candle aktif. Semuanya merupakan hipotesis awal. Kripto spot dan saham tunai menjadi jalur awal. Kontrak lain mendapat status adapter tersendiri. Cutoff forex tidak diterapkan ke saham/kripto. Menggantikan kewajiban M30, SL band dan cutoff universal D-003/D-007.

### D-020 — AI sesudah mekanika dapat diperiksa

Ridge memprediksi net R dan menerima/melewatkan sinyal. Logistic menjadi trial dengan definisi seluruh outcome. AI tidak mengubah risiko atau mode riil. HMM/LightGBM dan detektor sekuensial memerlukan kebutuhan serta estimator yang dijelaskan sebelum ditambahkan. Mempertahankan tujuan isolasi D-005 dengan spesifikasi yang bisa diuji.

### D-021 — Bukti statistik dan status tidak pasti

Trial registry, pemisahan waktu, purge, holdout terpisah dan biaya menjadi inti. DSR/CPCV merupakan audit tambahan yang diaktifkan per protokol. WFE undefined dilaporkan. Parameter sampel dan bootstrap menjadi asumsi eksperimen, dengan sensitivity report. Menggantikan kewajiban gate universal pada D-009.

### D-022 — Biaya venue harus mempunyai bukti aktual

Tarif promosi adalah indikasi awal. Profil terkalibrasi memerlukan distribusi quote, rounding fee, tanggal, ukuran dan akun yang sesuai. Stress fixed-order dibedakan dari rerun sizing. Ketahanan tidak disimpulkan dari hilangnya seluruh transaksi di bawah biaya lebih tinggi.

### D-023 — Mode penelitian dan akses riil per pasar

Setoran selama tahap penelitian Rp0. LIVE nonaktif pada profil awal. Penggunaan EA forex dalam cakupan PADG ditinjau sesuai pasalnya, termasuk cakupan skrip pribadi yang masih perlu klarifikasi. Jalur kripto dan saham mempunyai pemeriksaan venue/produk/akses tersendiri. Menggantikan generalisasi aturan forex ke seluruh proyek pada D-001.

### D-024 — Status sumber dan graf historis

Riset 01–04, Word awal dan graphify-out merupakan riwayat spesifikasi forex. Tautan yang terbuka belum membuktikan semua klaim isinya. Dokumen aktif adalah README, Plan v3.0, PRD v2.0 dan handover ini. Graf tidak wajib dibaca sebelum bekerja dan belum merepresentasikan revisi ini.

### D-025 — Ketergantungan tahap implementasi

M0–M1 membangun katalog, akuntansi dan trace tiga pasar dengan fixture serta impor lokal. Notifikasi M4, pilihan bridge dan feed seluruh instrumen diselesaikan pada tahap yang membutuhkannya. Izin Arthur pada turn ini mencakup penyempurnaan repo dan pembaruan main. Tidak ada produk trading atau hasil tes engine yang diklaim selesai dalam revisi dokumentasi ini.

## Riwayat keputusan D-001–D-011

Teks berikut disimpan sebagai riwayat Plan v2.1/PRD v1.1. Jika bertentangan dengan keputusan aktif di atas, gunakan keputusan penggantinya.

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
