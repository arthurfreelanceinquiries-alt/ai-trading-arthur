# 04 — Pemetaan Riset Praktis ke Proyek AI Trading Arthur (Linux, Rp0, Modal Kecil & Regulasi)

> **Status historis per 3 Desember 2026.** Dokumen ini berasal dari riset forex Plan v2.1/PRD v1.1. Spesifikasi aktif mencakup tiga pasar pada [Plan v3.0](../PLAN_AI_TRADING_ARTHUR.md), [PRD v2.0](../PRD_AI_TRADING_ARTHUR.md) dan [keputusan pengganti](../docs/agent/DECISIONS.md). Angka risiko, pasangan, gate dan klaim verifikasi pada teks berikut merupakan konteks penelitian lama. Sebelum dipakai dalam implementasi, cocokkan isi sumber primer, tanggal serta cakupannya dengan [SOURCES](../docs/agent/SOURCES.md).

> **Dokumen Riset #04 — Pemetaan Lokal & Rekomendasi Aksi**  
> **Target Proyek:** [PLAN_AI_TRADING_ARTHUR.md](../PLAN_AI_TRADING_ARTHUR.md) (Master Plan v2.0) & [PRD_AI_TRADING_ARTHUR.md](../PRD_AI_TRADING_ARTHUR.md) (PRD v1.0)  
> **Masukan Lintas Riset:** [01_arsitektur_sistem_ai_trading.md](./01_arsitektur_sistem_ai_trading.md) (`@quant-arch`), [02_metode_alpha_ml_forex.md](./02_metode_alpha_ml_forex.md) (`@alpha-ml`), dan [03_validasi_risiko_dan_eksekusi.md](./03_validasi_risiko_dan_eksekusi.md) (`@validation-ops`)  
> **Kendala Inti Proyek:** Host Linux (Python 3.11+, arsitektur x86_64 untuk kompatibilitas MT5/Wine), anggaran alat tambahan **Rp0**, modal acuan virtual **Rp1.000.000** (`setoran riil = Rp0`), spesifikasi broker acuan **MIFX Standard** (`min_lot = 0,01` = Rp1.400/pip pada kurs tetap Rp14.000/USD), dan kepatuhan regulasi Indonesia (**BI PADG 26/2025**).

---

## Ringkasan Eksekutif

Hasil sintesis dari tiga pilar riset (`01` arsitektur sistem, `02` metode alpha/ML forex, `03` validasi & rekayasa risiko) serta audit teknis khusus kendala Linux–MIFX–regulasi Indonesia menunjukkan bahwa **fondasi Master Plan v2.0 dan PRD v1.0 Arthur sudah berada di jalur yang sangat tepat dan jauh lebih disiplin daripada mayoritas bot trading ritel**. Keputusan untuk memisahkan *alpha research* vs kendala lot (**Dual-Track Ledger**), mengisolasi AI pada peran *meta-filter* (`ACCEPT`/`SKIP` saja), mewajibkan *zero-lookahead mutation test*, *purging/embargo*, *single-reveal holdout*, dan *hard kill-switch* selaras penuh dengan praktik institusional.

Namun, terdapat **6 temuan praktis kritis** yang perlu segera dipetakan ke rencana eksekusi agar proyek tidak tersandung celah teknis atau matematis:
1. **Jangan sentuh Wine/MT5 pada Minggu 1–4 (M0–M3):** Jalankan riset dan validasi murni di Python native Linux memakai data historis **Dukascopy `.bi5`** (8–10 tahun BID/ASK aktual via `TickVault` atau `dukascopy-python`) yang dikalibrasikan dengan profil biaya MIFX. Baru pada Tahap 3 (**M4**) pasang MT5 demo via skrip resmi MetaQuotes `mt5linux.sh` + bridge `mt5linux` (RPyC) pada host **x86_64** (bukan ARM, dan **hindari** `dwx-zeromq-connector` yang sudah diarsipkan).
2. **Audit biaya MIFX mengungkap perbedaan tajam antar tipe akun:** Pada **MIFX Akun Standard**, spread mulai 1,8 pips + komisi MT5 `$0,02` per `0,01` lot *settled* menghasilkan total biaya teoretis minimum **~2,0 pips all-in**, sedangkan **MIFX Akun Ultra Low** (spread mulai 0,2–0,3 pips + komisi `$0,10` per `0,01` lot *settled*) menghasilkan total **~1,2–1,3 pips all-in** (~35–40% lebih murah). Keduanya wajib dimodelkan di `configs/` sejak M1/M2.
3. **Jika Gelombang 1 (Donchian 20 H1) gagal, H4 + *Cross-Pair Pooling* adalah jalur Gelombang 2 terkuat—namun MVC tetap mendekati Rp50 juta:** Memindah sinyal ke **H4** memangkas *spread drag* dari ~8–16% SL (di H1) menjadi ~2–6% SL (di H4), tetapi pelebaran SL ke ~60–100 pip menaikkan **Minimum Viable Capital (MVC)** untuk `0,01` lot risiko 0,25% menjadi ~Rp35–58 juta—yang secara kebetulan berimpitan dengan ambang regulasi **Rp50.000.000** pada **Pasal 32 ayat (3) PADG 26/2025**.
4. **Lengkapi protokol validasi M2/M3 dengan `DSR`, `WFE`, *Sub-bar Dual-Breach Audit*, dan *Rollover 17:00 ET*:** Tambahkan *Deflated Sharpe Ratio* (memanfaatkan `trial_registry.jsonl`), audit persentase bar dengan *dual breach* SL/TP, dan konvensi *triple-swap* Rabu pukul **17:00 waktu New York** (21:00/22:00 UTC sesuai DST).
5. **Tambahkan *CUSUM / SPRT* pada M4 untuk deteksi dini *backtest-to-demo divergence*:** Jangan menunggu 6–12 bulan hanya dengan laporan bulanan statis; gunakan kontrol sekuensial untuk mendeteksi pergeseran *slippage* atau degradasi *alpha* dalam hitungan minggu.
6. **Tolak tegas RL (`FinRL/PPO`), *Multi-Agent LLM* (`TradingAgents`), dan *Zero-Shot Foundation Models* (`TimesFM`) untuk eksekusi:** Literatur terverifikasi membuktikan ketiganya rentan *seed instability*, *pre-training data leakage*, atau gagal pada *zero-shot* finansial tanpa infrastruktur GPU besar.

---

## 1. Jalur Teknis Praktis di Linux (Biaya Rp0): Bridge MT5 & Feed Data BID/ASK Gratis

Berdasarkan [PRD v1.0 Bagian 3.2](../PRD_AI_TRADING_ARTHUR.md#L61-L67), seluruh kode riset dan eksekusi berjalan di **Linux** sementara eksekusi demo Tahap 3 (**M4**) menargetkan **MetaTrader 5 (MT5) MIFX** ([Panduan Akun Demo MT5 MIFX](https://support.mifx.com/hc/id/articles/22061847852695-Bagaimana-Menambahkan-Akun-Demo-MT5)). Karena paket Python resmi `MetaTrader5` dari MetaQuotes adalah *Windows-only CPython wheel* yang terikat DLL Windows, ia tidak dapat di-`import` langsung di Python Linux native ([mt5linux GitHub](https://github.com/lucas-campagna/mt5linux)).

### 1.1 Evaluasi Opsi Bridge Linux ↔ MetaTrader 5

| Opsi Bridge | Arsitektur & Mekanisme | Latensi & Jejak Resource | Reliabilitas & Failure Modes | Biaya & Rekomendasi untuk Arthur |
| :--- | :--- | :--- | :--- | :--- |
| **1. Wine + `mt5linux` (RPyC)** | MT5 + Python Windows + server `mt5server.exe` dijalankan di dalam Wine prefix (`~/.mt5`) atau kontainer Docker **x86_64** + `Xvfb`; Python Linux terhubung via **RPyC** pada `127.0.0.1:18812` ([mt5linux](https://github.com/lucas-campagna/mt5linux), [PyPI](https://pypi.org/project/mt5linux/)). | Overhead TCP loopback + serialisasi RPyC (beberapa hingga puluhan ms; lambat hanya jika mengirim array tick besar berulang). Konsumsi RAM Wine + `Xvfb` sekitar **600 MB – 1,5 GB** per terminal. | Rentan terhadap: (a) error runtime **WebView2** di Wine (membuat login/panel terminal macet), (b) race condition startup `Xvfb` sebelum Wine siap, (c) file `.lock` tertinggal setelah crash, (d) mismatch versi `rpyc` antara Linux client dan server Wine, dan (e) *auto-update* MT5 memunculkan dialog tersembunyi. **Hanya berjalan native di CPU x86_64** (bukan ARM). | **Rp0 — Pilihan Primer untuk M4.** Sangat memadai untuk H1/H4 (tidak butuh sub-ms), kompatibel hampir 1:1 dengan API `MetaTrader5`, tanpa menulis logika trading di MQL5. |
| **2. Wine + DWX Connect (File-Based MQL5 EA)** | EA `dwx_server_mt5.mq5` dijalankan pada chart MT5 di dalam Wine; komunikasi Python ↔ MT5 dilakukan lewat baca/tulis file di `MQL5/Files` ([darwinex/dwxconnect](https://github.com/darwinex/dwxconnect)). | Latensi puluhan ms karena polling I/O file lokal; bebas ketergantungan library eksternal seperti ZeroMQ. | Mudah diinspeksi di Linux karena `MQL5/Files` langsung terlihat di filesystem host (`~/.mt5/drive_c/...`), namun tetap mewarisi beban Wine/`Xvfb`, *single-threaded loop* MQL5, serta memerlukan penanganan baca/tulis file yang aman dari korupsi parsial. | **Rp0 — Rencana Cadangan (Fallback) M4.** Pakai bila `mt5linux` RPyC mengalami masalah kompatibilitas versi Wine/Python di mesin Arthur. |
| **3. Wine + ZeroMQ (`dwx-zeromq-connector`)** | EA MQL5 membuka soket **ZeroMQ** (`REQ-REP` / `PUB-SUB`) ke client `pyzmq` Linux ([darwinex/dwx-zeromq-connector](https://github.com/darwinex/dwx-zeromq-connector)). | Transport soket cepat (<1 ms), tetapi tetap dibatasi antrean single-thread MQL5 + parsing JSON (~2–15+ ms). | **Berisiko tinggi:** Repositori Darwinex sudah **diarsipkan (archived/deprecated)**, kode bawaan berorientasi MT4, soket `REQ-REP` rawan *deadlock / Resource Timeout* saat EA sibuk/restart, dan sensitif terhadap dependensi runtime VC++ di Wine. | **Rp0 — HINDARI.** Bertentangan dengan target keandalan NFR-07. |
| **4. Native Broker API (OANDA v20 / cTrader Open API)** | Koneksi langsung Python Linux ke **OANDA v20 REST/Stream** ([oandapyV20](https://pypi.org/project/oandapyV20/), [OANDA Account EP](https://developer.oanda.com/rest-live-v20/account-ep/)) atau **cTrader Open API** Protobuf/TCP ([OpenApiPy](https://github.com/spotware/OpenApiPy), [ctrader-api-client](https://pypi.org/project/ctrader-api-client/)). | Latensi rendah & stabil secara native di Linux (<100 MB RAM, tanpa Wine/`Xvfb`). | Reliabilitas daemon jauh lebih tinggi daripada Wine. **Keterbatasan regulasi:** Pialang berizin Indonesia seperti MIFX beroperasi memakai MT5/platform sendiri, tidak membuka OANDA v20 atau cTrader Open API. | **Rp0 (Akun Demo).** Bagus sebagai *feed pembanding* independen di riset, tetapi tidak menggantikan `Mt5DemoBridgeAdapter` untuk simulasi demo MIFX. |

**Pedoman Instalasi & Ketahanan Bridge Saat Masuk M4 (Tahap 3):**
- Gunakan skrip resmi MetaQuotes `mt5linux.sh` ([Dokumentasi Resmi Linux MT5](https://www.metatrader5.com/en/terminal/help/start_advanced/install_linux)) dalam satu Wine prefix terisolasi (atau 1 kontainer Docker x86_64 = 1 akun demo dengan `mem_limit`).
- Matikan chart tambahan, objek grafis, dan simbol Market Watch yang tidak dipakai (`EURUSD` saja pada Gelombang 1) guna menekan kebocoran memori Wine.
- Jalankan proses adapter di bawah **`systemd`** (`Restart=always`, `RestartSec=10`), tambahkan pembersihan file `.lock` Wine saat startup bila diperlukan, dan pastikan **hard Stop-Loss dikirim langsung ke server broker** dalam perintah order (bukan disimpan lokal di Python).

---

### 1.2 Sumber Data Historis BID/ASK & Demo Feed Gratis (Rp0)

Untuk memenuhi **FR-02** (minimal 5 tahun, ideal **8–10 tahun** data **BID dan ASK** aktual + sub-bar M1/tick untuk cek intrabar tanpa *lookahead*):

| Sumber Data | Kedalaman & Format BID/ASK | Alat Python/CLI Linux (Rp0) | Kekuatan & Jebakan Kalibrasi terhadap MIFX |
| :--- | :--- | :--- | :--- |
| **Dukascopy Bank Historical Feed (`.bi5`)** | Tick-by-tick **BID & ASK** aktual + volume hingga **15+ tahun** ke belakang (gratis tanpa API key). | **`TickVault`** ([GitHub](https://github.com/keyhankamyar/TickVault) — mendukung *resume*, deteksi gap otomatis, dekode NumPy/Pandas cepat), **`dukascopy-python`** ([PyPI](https://pypi.org/project/dukascopy-python/), [GitHub](https://github.com/eghosa-osayande/dukascopy)), atau **`dukascopy-node`** ([GitHub](https://github.com/Leo4815162342/dukascopy-node)). | **Kekuatan:** Menyediakan tick BID & ASK institusional murni sehingga kita bisa membentuk candle H1 `Bid`/`Ask` terpisah sekaligus menyimpan sub-bar **M1 BID+ASK** untuk validasi SL intrabar yang jujur. **Jebakan:** Spread ECN Dukascopy (~0,0–0,2 pip pada EUR/USD) jauh lebih sempit daripada MIFX Standard; **wajib** menambahkan *spread markup*, komisi, dan slippage sesuai profil MIFX pada simulator. |
| **Riwayat Demo MT5 MIFX** | Data bar/tick aktual server MIFX ([Panduan Demo MT5 MIFX](https://support.mifx.com/hc/id/articles/22061847852695-Bagaimana-Menambahkan-Akun-Demo-MT5)). | Ekspor langsung dari terminal MT5 atau via `mt5linux` (`copy_ticks_range` / `copy_rates_range`). | **Kekuatan:** Jam server, profil *spread widening*, dan jadwal rollover cocok 100% dengan target demo. **Jebakan:** Banyak server MT5 pialang ritel hanya menyimpan arsip *real ticks* beberapa minggu/bulan terakhir; untuk rentang tahunan, Strategy Tester/riwayat bar sering mengandalkan bar M1/H1 tanpa riwayat ASK penuh ([MT5 Strategy Tester Docs](https://www.metatrader5.com/en/terminal/help/algotrading/testing)). |
| **OANDA v20 Practice API** | Candle M1/H1 **BID, ASK, dan MID** via REST API (~5.000 bar per permintaan, butuh paginasi). | **`oandapyV20`** ([PyPI](https://pypi.org/project/oandapyV20/), [GitHub](https://github.com/hootnot/oanda-api-v20)) memakai akun Practice gratis. | Sangat baik sebagai **pembanding silang (*cross-check*)** untuk mendeteksi anomali/outlier pada dataset Dukascopy, tanpa perlu bergantung pada Wine di tahap riset. |

**Rekomendasi untuk Keputusan Terbuka PRD #1:** Gunakan **Dukascopy (via `TickVault` / `dukascopy-python`)** sebagai dataset primer 8–10 tahun yang dibekukan ke file Parquet lokal ber-hash **SHA-256**, dan gunakan sampel **demo MT5 MIFX** (atau spesifikasi resmi MIFX) khusus untuk mengkalibrasi *spread markup*, jam server, dan biaya komisi/swap.

---

## 2. Realitas Modal Kecil, Audit Biaya MIFX & Regulasi Indonesia

### 2.1 Audit Mendalam Spesifikasi MIFX & Dampaknya pada H1 vs H4/D1

Berdasarkan pusat bantuan resmi MIFX ([Support Center MIFX](https://support.mifx.com/hc/id/), [Lot Minimum](https://support.mifx.com/hc/id/articles/1500010247481-Berapa-Jumlah-Minimum-dan-Maksimal-Lot-Transaksi-di-MIFX), [Value per Pip](https://support.mifx.com/hc/id/articles/1500010248841-Apa-itu-Contract-Size-dan-Bagaimana-Cara-Menghitung-Value-per-Pips), [Kurs Akun](https://support.mifx.com/hc/id/articles/1500010054742-Apa-Saja-Pilihan-Nilai-Tukar-Kurs-yang-Tersedia-di-MIFX)), perbandingan tiga tipe akun MIFX yang relevan bagi modal kecil adalah sebagai berikut:

| Tipe Akun MIFX | Deposit Minimum | Lot Minimum & Nilai/Pip (EUR/USD) | Spread Target (EUR/USD) | Komisi Resmi | Estimasi Biaya All-In (0,01 Lot, Sebelum Slippage & Swap) | Implikasi untuk Sistem AI Arthur |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Akun Standard** *(Acuan Plan v2.0)* | Rp500.000 (Fixed Rate Rp14.000) | **0,01 lot** (Rp1.400/pip) | Mulai **1,8 pips** | $1 / 1 lot *settled* ($0,01 per 0,01 lot; khusus di **MT5** tercatat **$0,02 per settled** karena pembulatan $0,01 saat open & $0,01 saat close) | **~2,0 pips** (~Rp2.800 per 0,01 lot) | Sangat berat bagi H1: pada SL 20 pip (Rp28.000), biaya awal saja sudah ~10% dari jarak SL (+ slippage 2× bisa mencapai 13–15%). |
| **Akun Ultra Low** | Rp500.000 (Fixed Rate Rp14.000) | **0,01 lot** (Rp1.400/pip) | Mulai **0,2–0,3 pips** | $10 / 1 lot *settled* ($0,10 per 0,01 lot = setara 1,0 pip) | **~1,2–1,3 pips** (~Rp1.680–Rp1.820 per 0,01 lot) | **~35–40% lebih hemat** daripada Akun Standard; wajib diuji sebagai profil pembanding di `configs/`. |
| **Akun Mikro Multilateral** | Rp1.000.000 (Floating Rate USD) | 1 lot mikro (setara **0,01 lot standar**) | Mulai **0,6 pips** | Mulai $20 / 1 lot *settled* ($0,20 per 0,01 lot standar = setara 2,0 pips) | **~2,6 pips** | Lebih mahal untuk frekuensi tinggi dibanding Ultra Low maupun Standard, namun berada di mekanisme bursa multilateral. |

**Analisis Strategi Modal Kecil & Timeframe:**
- **Mengapa Akun Cent / Unit Fraksional Global Tidak Langsung Jadi Solusi:** Secara teknis di ekosistem global, akun *Cent* (1 USD = 100 USC; 0,01 cent lot = $0,001/pip; modal praktis H4/D1 sekitar $50–$100) atau API unit fraksional seperti **OANDA v20** (`minimumTradeSize = 1` unit pada EUR/USD, [OANDA Instrument Definitions](https://developer.oanda.com/rest-live-v20/instrument-df/)) menghilangkan batas lot 0,01. Namun pialang luar negeri tidak berizin di Indonesia. Oleh karena itu, **Dual-Track Accounting (Track A Kontinu vs Track B MIFX Diskrit Rp1 Juta)** di Plan v2.0 sudah merupakan arsitektur riset paling jujur.
- **Paradoks Timeframe H4/D1 vs MVC:**
  - Di **H1**, risiko utama adalah *transaction cost drag* (biaya 2–2,5 pips memakan 8–16% dari jarak SL `1,5×ATR`).
  - Memindah ke **H4/D1** (sesuai rekomendasi `02` dan Gelombang 2 Plan v2.0) memangkas porsi biaya ke **~2–6%** dari SL, **tetapi** karena SL H4 EUR/USD melebar ke ~50–90 pip (Rp70.000–Rp126.000 pada `0,01` lot), **MVC pada risiko 0,25%** justru naik dari ~Rp14,8 juta (H1) menjadi **~Rp29–52 juta (H4)**. Artinya, batas matematis kelayakan lot `0,01` di H4 hampir berhimpit langsung dengan ambang regulasi Rp50 juta!

---

### 2.2 Realitas Regulasi Indonesia: Transisi Bappebti → Bank Indonesia (PUVA) & PADG 26/2025

1. **Peralihan Kewenangan (UU P2SK & PP No. 49/2024):**  
   Sejak **10 Januari 2025**, pengawasan derivatif keuangan dengan aset dasar instrumen pasar uang dan pasar valuta asing (**Derivatif PUVA**, mencakup forex derivatif ritel) resmi beralih dari **Bappebti ke Bank Indonesia (BI)**, sementara derivatif efek dan aset kripto beralih ke **OJK** ([Siaran Pers BI](https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_270625.aspx)).
2. **Ketentuan PADG No. 26 Tahun 2025 (Berlaku Efektif 1 Desember 2025):**  
   BI menerbitkan **PADG 26/2025** dengan kerangka pengaturan *Product, Pricing, Participant, Infrastructure* (3P+I). Untuk aspek *Expert Advisor* (EA) / sistem otomasi ([PADG 26/2025 Pasal 32–33](https://www.bi.go.id/id/publikasi/peraturan/Documents/PADG-262025.pdf#page=18)):
   - **Pasal 33:** EA yang digunakan dalam layanan pialang berizin wajib berasal dari **Penasihat Derivatif PUVA** yang memperoleh persetujuan BI.
   - **Pasal 32 ayat (3):** Penyedia layanan EA wajib memverifikasi kemampuan nasabah menyetor margin paling sedikit **Rp50.000.000**.
3. **Batas Tindakan untuk Proyek Arthur:**  
   Selama proyek berjalan pada mode `RESEARCH`, `HISTORICAL_REPLAY`, dan `PROSPECTIVE_DEMO` (`live_allowed = false`, setoran `Rp0`), tidak ada transaksi dana riil maupun komersialisasi EA. Namun sebelum **Tahap 4 (Akun Riil)** pernah dibahas, **dua hal wajib terjadi serentak**: (a) modal riil ≥ MVC sekaligus memenuhi ketentuan margin yang berlaku, dan (b) konfirmasi tertulis dari pialang berizin BI serta klarifikasi ke **BI BICARA 131** ([Layanan Konsumen BI](https://www.bi.go.id/id/layanan/pengaduan-konsumen/default.aspx)) apakah skrip Python pribadi yang berjalan di komputer nasabah sendiri (bukan EA berbayar/komersial dari pihak ketiga) tunduk pada pasal Penasihat Derivatif PUVA atau memerlukan jalur kepatuhan khusus.

---

## 3. Sintesis Lintas Riset (`01`, `02`, `03`): Peta Upgrade Konkret ke Plan v2.0 & PRD v1.0

Tabel di bawah memetakan seluruh temuan dari `01`, `02`, `03`, dan `04` ke dalam tiga kategori keputusan eksekusi: **Adopsi Segera (M0–M3)**, **Cadangan Terstruktur (Gelombang 2 / M4)**, dan **Wajib Dihindari**.

### 3.1 Upgrade Segera untuk M0–M3 (Gelombang 1 — Tanpa Mengubah Tujuan Inti atau Menambah Biaya)

| Target Modul / Dokumen | Celah / Keterbatasan di Plan v2.0 & PRD v1.0 | Upgrade Konkret (Berbasis Riset `01`–`04`) | Dampak & Prioritas |
| :--- | :--- | :--- | :--- |
| **`configs/broker_spec_*.json`** *(M0/M1)* | Baru mencantumkan profil tunggal `broker_spec_mifx_std.json` tanpa membedakan pembulatan komisi MT5 & opsi akun Ultra Low. | Kunci komisi MT5 Standard di **$0,02 per 0,01 lot settled** ($0,01 open + $0,01 close) dan tambahkan profil pembanding `broker_spec_mifx_ultralow.json` (spread ~0,3 pip + komisi $0,10 per 0,01 lot settled). | **Tinggi (M0/M1).** Mengukur sejak awal apakah strategi H1 mati murni karena tarif Akun Standard. |
| **`src/ai_trading/risk/sizer.py` & `execution/adapters.py`** *(M1–M2)* | Rumus `slippage_buffer_pips` & `swap_buffer` belum merinci model non-volume dan konvensi DST New York. | 1. Gunakan **slippage berbasis spread + ATR** (hindari model berbasis volume yang bernilai 0 di FX OTC, merujuk `03` Bagian 2.3).<br>2. Terapkan asimetri slippage: kenakan penalti slippage & gap pada **SL (market order)**, bukan asumsi optimis.<br>3. Kunci waktu rollover harian & *triple-swap* Rabu pada **17:00 New York Time (ET)** (21:00 UTC saat EDT / 22:00 UTC saat EST, merujuk `03` Bagian 2.4). | **Tinggi (M1/M2).** Mencegah estimasi biaya *overnight* dan eksekusi yang meleset saat masuk fase replay/demo. |
| **`src/ai_trading/data/loader.py` & `quality.py`** *(M2)* | Belum menetapkan sumber data primer secara eksplisit dan belum mewajibkan laporan *dual-breach* intrabar. | 1. Pilih **Dukascopy `.bi5`** (`TickVault` / `dukascopy-python`) 8–10 tahun BID+ASK sebagai sumber riset primer + sub-bar **M1** untuk cek SL.<br>2. Tambahkan metrik **`dual_breach_pct`** di laporan M2 (persentase bar di mana batas SL dan batas exit/TP tersentuh dalam candle H1 yang sama) untuk menguji ketahanan hasil antara mode M1-subbar vs *SL-first* (`03` Bagian 2.2).<br>3. Tambahkan *price-collar sanity check* terhadap lonjakan korup dan pembedaan jadwal libur/akhir pekan vs *stale feed* (`03` Bagian 3.4). | **Tinggi (M2).** Menjamin integritas historis dan transparansi keakuratan simulasi bar. |
| **`src/ai_trading/validation/stats.py` & `walk_forward.py`** *(M3)* | Mengandalkan *Walk-Forward* + *Stationary Block Bootstrap* saja; belum memanfaatkan `trial_registry.jsonl` untuk mengoreksi *multiple testing*. | 1. Hitung **Deflated Sharpe Ratio (DSR)** dan **Walk-Forward Efficiency (WFE = OOS / IS)** dengan membaca jumlah percobaan $N$ otomatis dari `trial_registry.jsonl` (`03` Bagian 1.2–1.3).<br>2. Tambahkan uji ketahanan **Delay +1 Bar Perturbation** dan **Tail-Gap Simulation** (injeksi gap 3×–5× ATR pada 1% transaksi terburuk, `03` Bagian 2.6).<br>3. Pertimbangkan audit **CPCV** (`skfolio.model_selection.CombinatorialPurgedCV`) pada set development sebelum membuka *sealed holdout* 12 bulan (`03` Bagian 1.2). | **Tinggi (M3).** Menutup celah *multiple-testing bias* sesuai standar Harvey–Liu–Zhu (2016) & Bailey–López de Prado (2014). |
| **`src/ai_trading/ledger/journal.py`** *(M1)* | Memakai JSONL + SQLite, namun belum mewajibkan mode WAL dan aturan retensi log. | Aktifkan `PRAGMA journal_mode=WAL; PRAGMA synchronous=NORMAL;` di SQLite (`01` Bagian 2.4, `03` Bagian 3.4) untuk pemulihan crash cepat, serta terapkan rotasi log agar disk Linux tidak penuh saat demo berjalan lama (`01` Bagian 3.2). | **Sedang (M1).** Meningkatkan keandalan saat uji *kill -9 restart* (`test_reliability.py`). |

---

### 3.2 Upgrade untuk Gelombang 2 (Protokol v2.0) & Tahap 3 Demo Berjalan (M4)

Jika Gelombang 1 (`Donchian 20 H1` + 3 kelompok fitur dasar) menghasilkan `RESEARCH_FAILED_NO_CANDIDATE`, lakukan pergeseran terencana berikut saat membekukan **Protokol v2.0** (dengan *future holdout* baru):

1. **Migrasi Timeframe ke H4 + *Cross-Pair Pooling* (`02` Bagian 3.5 & `04` Bagian 2.1):**
   - Uji **H4** sebagai *sweet spot* utama (dan D1 sebagai pembanding) karena beban spread+komisi MIFX turun ke ~2–6% dari SL.
   - Untuk mencegah sampel H4 terlalu sedikit (~7.500 bar / 5 tahun per pair) dan menghindari *overfitting*, latih **satu model bersama (*cross-pair pooling*)** pada 3–4 *major pairs* likuid (`EUR/USD, GBP/USD, USD/JPY, AUD/USD`) dengan fitur ternormalisasi volatilitas (`return / ATR`, Z-score).
2. **Peningkatan Pipeline Fitur & Model Meta-Labeling (`02` Bagian 2–3):**
   - Terapkan **Triple-Barrier Labeling** sadar biaya (memasukkan *cost buffer* pada batas target) + **sample uniqueness weighting** bila sinyal berdekatan tumpang tindih;
   - Tambahkan fitur stasioner bermemori: **Fixed-Window Fractional Differentiation (`FracDiff`)**, estimator volatilitas rentang (**Parkinson / Garman-Klass**), *rolling volatility percentile*, dan **Causal Filtered HMM (2–3 state)** (*hanya filtered probabilities* $P(S_t \mid Y_{1:t})$, **dilarang keras** *smoothed probabilities*);
   - Naikkan kandidat model ke **Shallow Regularized LightGBM** (`max_depth ≤ 3`, `min_child_samples` tinggi) yang di-*blend* dengan **Ridge**, disertai kalibrasi probabilitas (Platt/Isotonic internal OOS) dan audit stabilitas fitur **SHAP** lintas fold walk-forward.
3. **Observability & Deteksi Divergensi Dini di M4 (`01` Bagian 3.1, `03` Bagian 3.5):**
   - Pasang **CUSUM & Wald's SPRT** di `ledger/reports.py` untuk mengawasi dua aliran metrik selama *prospective demo* 8–12 minggu: (a) **aliran mikrostruktur** (*realized slippage* MIFX demo vs asumsi backtest), dan (b) **aliran alpha** (selisih *return* demo vs ekspektasi OOS).
   - Jalankan MT5 Wine + `mt5linux` RPyC (atau fallback `DWX Connect`) di bawah **`systemd`** (`Restart=always`) dengan notifikasi alert instan + *heartbeat check*.
   - **Soft De-Risking sebelum Hard Kill-Switch (`03` Bagian 3.2):** Pada profil DD-5%, pertimbangkan *soft throttle* (memotong risiko menjadi 0,125% per posisi saat drawdown melewati 2,5% HWM) sebelum mencapai batas jeda keras 5%. *(Catatan: pertahankan profil DD-3% tanpa throttle atau sesuai protokol beku agar perbandingan paralel tetap bersih).*

---

### 3.3 Daftar "Wajib Dihindari" (Anti-Hype & Anti-Kegagalan Operasional)

| Pendekatan / Alat | Alasan Penolakan (Berdasarkan Bukti di `01`, `02`, `03`, `04`) |
| :--- | :--- |
| **Deep Reinforcement Learning (`FinRL` / PPO / DQN) untuk sinyal arah FX** | Sangat tidak stabil terhadap *random seed* (Henderson et al., 2018), mudah menghafal lintasan simulator (*trajectory memorization*), dan kalah stabil dibanding *supervised meta-labeling* berbiaya sadar (`02` Bagian 1.5 & 2.4). |
| **Multi-Agent LLM (`TradingAgents`) dalam eksekusi atau backtest historis** | Studi independen (`arXiv:2510.07920`, `arXiv:2611.19530`) membuktikan profit historis agen LLM terdistorsi berat oleh *pre-training data leakage* ("Profit Mirage"), dominasi eksposur *beta*, dan ketidakstabilan *prompt/seed*; latensi dan biaya token juga melanggar target Rp0 (`01` Bagian 1.2H, `02` Bagian 2.6). |
| **Zero-Shot Time-Series Foundation Models (`TimesFM` / `Kronos`) sebagai jalan pintas** | *Zero-shot* TSFM gagal pada data finansial tanpa *continual pre-training* berskala GPU (`arXiv:2412.09880`), sementara `Kronos` masih tahap riset dan belum memecahkan aturan biaya/mikrostruktur broker (`02` Bagian 2.5). |
| **Bridge `dwx-zeromq-connector` untuk MT5** | Repositori sudah diarsipkan oleh Darwinex, berfokus pada MT4, dan soket `REQ-REP` rentan *deadlock* (`04` Bagian 1.1). |
| **Timeframe M1 / M5 / M15 pada akun ritel MIFX** | Biaya all-in ~1,2–2,0 pips + slippage memakan 12%–30%+ dari target per transaksi (*cost drag* mematikan, `02` Bagian 1.4 & 3.5). |
| **Oracle Cloud Always Free ARM (Ampere A1) untuk MT5 Wine** | Selain ada kebijakan *idle reclamation* 7 hari (<15–20% utilisasi pada Ampere A1, `01` Bagian 3.1), MT5 + Wine membutuhkan arsitektur **x86_64 (AMD64)** sehingga tidak berjalan native di ARM (`04` Bagian 1.1). |
| **Stop-Loss hanya di memori skrip Python** | Jika proses Python mati atau koneksi ke Wine/MT5 terputus, posisi dibiarkan tanpa proteksi (*orphaned risk*, `01` Bagian 3.2). SL wajib melekat pada order di server broker. |

---

## 4. Rekomendasi Jawaban atas 3 Keputusan Terbuka PRD v1.0 (Bagian 12)

Untuk mempercepat dimulainya Milestone **M0–M1** tanpa hambatan:
1. **Sumber Data Historis Tahap 2:** Tetapkan **Dukascopy (`TickVault` / `dukascopy-python`) 8–10 tahun BID+ASK** sebagai dataset riset primer lokal (gratis Rp0, mendukung cek sub-bar M1), lalu kalibrasikan profil spread/komisi/swap memakai spesifikasi & sampel terbaru **demo MT5 MIFX** (uji paralel profil **Standard** dan **Ultra Low**).
2. **Kanal Notifikasi Alert (Tahap 3):** Gunakan **log + desktop/CLI alert lokal pada M1–M3**, lalu aktifkan **Telegram Bot API (gratis Rp0, *outbound HTTPS* ringan dari Linux)** atau jalur notifikasi eksisting Arthur saat memasuki **M4 (Demo Berjalan)** agar alert kill-switch DD 3%/5%, `HALTED_RECON_MISMATCH`, dan `HALTED_STALE_DATA` diterima seketika.
3. **Pencabutan HOLD Workspace Baru:** Direkomendasikan menyetujui dimulainya **M0–M1** secara lokal dengan `live_allowed = false` dan `setoran = Rp0`, sekaligus menambahkan item upgrade M0–M3 pada Bagian 3.1 di atas ke dalam `configs/PROTOCOL.json` dan `configs/broker_spec_*.json` sebelum satu baris kode validasi dijalankan.

---

## 5. Daftar Pustaka & Sumber Terverifikasi

1. **MetaQuotes Software Corp.** *MetaTrader 5 for Linux Installation Guide (`mt5linux.sh`)*: [metatrader5.com/en/terminal/help/start_advanced/install_linux](https://www.metatrader5.com/en/terminal/help/start_advanced/install_linux) | *Strategy Tester*: [metatrader5.com/en/terminal/help/algotrading/testing](https://www.metatrader5.com/en/terminal/help/algotrading/testing)
2. **Campagna, L.** *`mt5linux` (RPyC Bridge for MetaTrader 5 on Linux)*: [github.com/lucas-campagna/mt5linux](https://github.com/lucas-campagna/mt5linux) | [pypi.org/project/mt5linux/](https://pypi.org/project/mt5linux/)
3. **Darwinex Labs.** *DWX Connect (File-Based MT4/MT5 Bridge)*: [github.com/darwinex/dwxconnect](https://github.com/darwinex/dwxconnect) | *DWX ZeroMQ Connector (Archived)*: [github.com/darwinex/dwx-zeromq-connector](https://github.com/darwinex/dwx-zeromq-connector)
4. **Dukascopy Data Tools (Open-Source, Rp0):**
   - *TickVault*: [github.com/keyhankamyar/TickVault](https://github.com/keyhankamyar/TickVault)
   - *dukascopy-python*: [pypi.org/project/dukascopy-python/](https://pypi.org/project/dukascopy-python/) | [github.com/eghosa-osayande/dukascopy](https://github.com/eghosa-osayande/dukascopy)
   - *dukascopy-node*: [github.com/Leo4815162342/dukascopy-node](https://github.com/Leo4815162342/dukascopy-node)
5. **Broker API Alternatif (Linux Native & Fractional Sizing):**
   - *OANDA v20 REST API & Python Wrapper*: [developer.oanda.com/rest-live-v20/instrument-df/](https://developer.oanda.com/rest-live-v20/instrument-df/) | [developer.oanda.com/rest-live-v20/account-ep/](https://developer.oanda.com/rest-live-v20/account-ep/) | [pypi.org/project/oandapyV20/](https://pypi.org/project/oandapyV20/) | [github.com/hootnot/oanda-api-v20](https://github.com/hootnot/oanda-api-v20)
   - *cTrader Open API*: [github.com/spotware/OpenApiPy](https://github.com/spotware/OpenApiPy) | [pypi.org/project/ctrader-open-api/](https://pypi.org/project/ctrader-open-api/) | [pypi.org/project/ctrader-api-client/](https://pypi.org/project/ctrader-api-client/)
6. **PT Monex Investindo Futures (MIFX) — Pusat Bantuan Resmi:**
   - Portal Utama: [support.mifx.com/hc/id/](https://support.mifx.com/hc/id/)
   - Lot Minimum & Maksimum: [support.mifx.com/.../1500010247481](https://support.mifx.com/hc/id/articles/1500010247481-Berapa-Jumlah-Minimum-dan-Maksimal-Lot-Transaksi-di-MIFX)
   - Contract Size & Value per Pip: [support.mifx.com/.../1500010248841](https://support.mifx.com/hc/id/articles/1500010248841-Apa-itu-Contract-Size-dan-Bagaimana-Cara-Menghitung-Value-per-Pips)
   - Pilihan Kurs Akun: [support.mifx.com/.../1500010054742](https://support.mifx.com/hc/id/articles/1500010054742-Apa-Saja-Pilihan-Nilai-Tukar-Kurs-yang-Tersedia-di-MIFX)
   - Panduan Demo MT5: [support.mifx.com/.../22061847852695](https://support.mifx.com/hc/id/articles/22061847852695-Bagaimana-Menambahkan-Akun-Demo-MT5)
   - Penjelasan Slippage: [support.mifx.com/.../28730592702359](https://support.mifx.com/hc/id/articles/28730592702359-Apa-Itu-Slippage-dalam-Trading-Forex)
7. **Regulasi Indonesia (Bank Indonesia — Derivatif PUVA):**
   - Siaran Pers BI Pengalihan Pengawasan PUVA (10 Januari 2025): [bi.go.id/.../sp_270625.aspx](https://www.bi.go.id/id/publikasi/ruang-media/news-release/Pages/sp_270625.aspx)
   - PADG Nomor 26 Tahun 2025 (Pasal 32–33): [bi.go.id/.../PADG-262025.pdf#page=18](https://www.bi.go.id/id/publikasi/peraturan/Documents/PADG-262025.pdf#page=18)
   - Layanan Konsumen BI BICARA 131: [bi.go.id/id/layanan/pengaduan-konsumen/default.aspx](https://www.bi.go.id/id/layanan/pengaduan-konsumen/default.aspx)
8. **Dokumen Riset Internal Swarm:**
   - [01_arsitektur_sistem_ai_trading.md](./01_arsitektur_sistem_ai_trading.md) (`@quant-arch`)
   - [02_metode_alpha_ml_forex.md](./02_metode_alpha_ml_forex.md) (`@alpha-ml`)
   - [03_validasi_risiko_dan_eksekusi.md](./03_validasi_risiko_dan_eksekusi.md) (`@validation-ops`)
