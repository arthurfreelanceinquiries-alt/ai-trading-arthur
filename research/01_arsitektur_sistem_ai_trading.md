# Arsitektur Sistem AI Trading End-to-End: Dari Framework Open-Source hingga Pola Produksi & Infrastruktur

> **Status historis per 3 Desember 2026.** Dokumen ini berasal dari riset forex Plan v2.1/PRD v1.1. Spesifikasi aktif mencakup tiga pasar pada [Plan v3.0](../PLAN_AI_TRADING_ARTHUR.md), [PRD v2.0](../PRD_AI_TRADING_ARTHUR.md) dan [keputusan pengganti](../docs/agent/DECISIONS.md). Angka risiko, pasangan, gate dan klaim verifikasi pada teks berikut merupakan konteks penelitian lama. Sebelum dipakai dalam implementasi, cocokkan isi sumber primer, tanggal serta cakupannya dengan [SOURCES](../docs/agent/SOURCES.md).

Dokumen ini merangkum hasil riset mendalam mengenai bagaimana praktisi *quantitative trading*, perusahaan *quant*, dan proyek *open-source* terkemuka merancang serta mengoperasikan sistem *AI/algorithmic trading* secara *end-to-end*. Seluruh klaim teknis, kapabilitas framework, dan temuan akademik merujuk pada dokumentasi resmi, repositori kode sumber, serta publikasi yang terverifikasi, dengan pemisahan tegas antara **fakta arsitektural yang terbukti** dan **hype/klaim yang masih rapuh**.

---

## 1. Framework Open-Source AI & Algorithmic Trading: Bedah Arsitektur

Tidak ada satu framework pun yang unggul di seluruh spektrum (dari riset vektor ultra-cepat hingga eksekusi *multi-venue* berlatensi rendah). Dalam praktik nyata, tim *quant* membedakan antara **research/alpha engine**, **RL/LLM experimentation framework**, dan **production execution engine**.

### 1.1 Perbandingan Arsitektur Lintas Framework

| Framework | Bahasa Inti | Paradigma Eksekusi | Fokus Utama | Dukungan Live Execution | Kekuatan Utama | Keterbatasan Kritis |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Freqtrade / FreqAI** | Python | *Candle-based event loop* | Bot trading kripto + *self-adaptive ML* | Native (via CCXT) | Ekosistem lengkap siap pakai (Telegram, FreqUI, retraining asinkron) | Terbatas pada aset kripto/CCXT; bukan simulator L2/L3 multi-aset institusional |
| **NautilusTrader** | Rust + Python (PyO3) | *Event-driven* (resolusi nanodetik) | *Research-to-live parity* & eksekusi berkinerja tinggi | Native (adapters modular) | `MessageBus`, `RiskEngine`, `Cache` terpadu di backtest & live | Kurva belajar lebih curam; tidak menyediakan UI monitoring bawaan |
| **QuantConnect / LEAN** | C# + Python | *Event-driven* | Platform *multi-asset* terstandarisasi | Native (berbagai broker/exchange) | Pemisahan 5 modul (`Universe`, `Alpha`, `Portfolio`, `Risk`, `Execution`) | Kompleksitas infrastruktur jika di-self-host penuh |
| **Microsoft Qlib** | Python (+ Cython/C++) | *Vectorized / Cross-sectional simulator* | Riset *alpha factor* & ML/DL finansial | Tidak native (fokus riset & simulasi) | `DataHandlerLP` (`Alpha158`/`Alpha360`), `qrun`, pelacakan IC/ICIR | Bukan *production OMS/execution engine* |
| **FinRL / FinRL-Meta** | Python | *Gym-style MDP loop* | Eksperimen *Deep Reinforcement Learning* (DRL) | Terbatas (skrip demo ke Alpaca/IB) | Integrasi SB3, ElegantRL, RLlib; pipeline DataOps *Train-Test-Trade* | Simulator MDP sering menyederhanakan mikrostruktur pasar; rentan *overfitting* |
| **Jesse** | Python | *Candle-based state machine* | Backtest & live trading kripto tanpa *look-ahead bias* | Native (plugin live-trading) | Manajemen multi-route, optimasi Optuna/Ray, akuntansi spot/futures rapi | Fokus khusus kripto; ekosistem ML tidak sekuat FreqAI/Qlib |
| **VectorBT** | Python + Numba | *Vectorized array/matrix* | *Parameter sweep* & riset kuantitatif super cepat | Tidak ada (butuh *bridge* eksternal) | Evaluasi ribuan variasi strategi paralel dalam hitungan detik | *Live trading gap*; rentan *look-ahead bias* jika indexing salah |
| **TradingAgents** | Python (LangGraph) | *Multi-agent LLM graph* | Riset *decision-making* berbasis agen LLM | Tidak (hanya simulasi/paper riset) | Struktur debat Bull/Bear & pemisahan peran Analis–Trader–Risk | Biaya token & latensi tinggi; sangat rentan *pre-training data leakage* |

---

### 1.2 Bedah Mendalam Tiap Framework

#### A. Freqtrade & FreqAI
* **Sumber Terverifikasi:** [github.com/freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | [freqtrade.io/en/stable/freqai](https://www.freqtrade.io/en/stable/freqai/) | [freqai-developers](https://www.freqtrade.io/en/stable/freqai-developers/) | [freqai-running](https://www.freqtrade.io/en/stable/freqai-running/)
* **Data Ingestion & Feature Pipeline:** Dalam mode *live/dry-run*, FreqAI otomatis menghitung *warmup candles*, mengambil data multi-timeframe (mis. `5m`, `1h`, `4h`) dan multi-pair berkorelasi dari bursa via [CCXT](https://github.com/ccxt/ccxt), lalu melakukan sanitasi `NaN`/`inf`. Feature engineering ditulis di level strategi melalui `feature_engineering_expand_all()`, `feature_engineering_expand_basic()`, dan `set_freqai_labels()` ([freqai-configuration](https://www.freqtrade.io/en/stable/freqai-configuration/)).
* **Arsitektur ML & State:** Berpusat pada 3 komponen inti:
  1. `IFreqaiModel` (persisten): orkestrasi `fit()`, `train()`, `predict()` (mendukung LightGBM, CatBoost, XGBoost, PyTorch, RL).
  2. `FreqaiDataKitchen` (non-persisten per aset/model): preprocessing sekuensial seperti `MinMaxScaler(-1, 1)`, *variance thresholding*, *outlier extraction* (SVM/DBSCAN/Isolation Forest), PCA, dan *exponential decay weighting* agar data terbaru berbobot lebih tinggi.
  3. `FreqaiDataDrawer` (persisten): menyimpan checkpoint model dan riwayat prediksi (`historic_predictions.pkl`) ke disk (`user_data/models/`) untuk ketahanan terhadap crash.
* **ML Inference & Retraining:** Di mode live, retraining berjalan **secara asinkron pada thread/GPU terpisah** (*self-adaptive retraining*) sehingga tidak memblokir loop eksekusi utama. Di backtest, FreqAI mensimulasikan *sliding window* (`train_period_days` vs `backtest_period_days`) untuk mencegah *look-ahead bias*.
* **Portfolio, Risk, Execution & Monitoring:** Prediksi model (termasuk `&*_mean` dan `&*_std` dinamis) disuntikkan ke DataFrame untuk dievaluasi oleh `populate_entry_trend()`. Eksekusi order ditangani via CCXT, dilindungi *stoploss*, ROI table, dan batas posisi. Monitoring tersedia secara *out-of-the-box* melalui **Telegram bot** interaktif ([telegram-usage](https://www.freqtrade.io/en/stable/telegram-usage/)) dan **REST API / FreqUI** ([rest-api](https://www.freqtrade.io/en/stable/rest-api/)).

#### B. NautilusTrader
* **Sumber Terverifikasi:** [github.com/nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | [Architecture Docs](https://nautilustrader.io/docs/latest/concepts/architecture/) | [MessageBus](https://nautilustrader.io/docs/latest/concepts/message_bus/) | [Execution](https://nautilustrader.io/docs/latest/concepts/execution/) | [Portfolio](https://nautilustrader.io/docs/latest/concepts/portfolio/) | [Cache](https://nautilustrader.io/docs/latest/concepts/cache/)
* **Prinsip Inti — *Research-to-Live Parity*:** Inti sistem ditulis dalam **Rust** (runtime asinkron `tokio`, alokasi memori cepat) dengan antarmuka kontrol **Python** via PyO3. `NautilusKernel` yang sama mengorkestrasi `BacktestEngine` maupun `LiveNode`, sehingga kode strategi, mesin status order, dan validasi risiko identik di backtest dan produksi.
* **Data Ingestion & Execution Adapter:** Menggunakan arsitektur **Ports-and-Adapters (Hexagonal)**. *Data Clients* dan *Execution Clients* menormalisasi protokol eksternal (seperti Binance, Interactive Brokers, atau FIX/WebSocket) menjadi *immutable domain events* beresolusi nanodetik, termasuk dukungan tick data dan kedalaman order book L2/L3.
* **Message Bus, Cache & Portfolio:** Semua komponen berkomunikasi lewat `MessageBus` (mendukung *pub/sub*, *point-to-point*, dan *req/res* dengan pesan *immutable* untuk mencegah *race condition*). `Cache` menyediakan akses *in-memory* berlatensi rendah terhadap instrumen, order, dan posisi, dengan opsi persistensi ke **Redis** atau **PostgreSQL**. Modul `Portfolio` menghitung eksposur dan PnL lintas-venue secara *real-time*.
* **Risk Engine:** `RiskEngine` duduk di jalur kritis sebelum command keluar ke adapter eksekusi ([Orders Docs](https://nautilustrader.io/docs/latest/concepts/orders/)). Ia menjalankan pemeriksaan *pre-trade* sinkron terhadap batas ukuran order, notional limit, rate limit order, dan saldo/margin, serta memblokir perintah yang melanggar sebelum menyentuh bursa.
* **Monitoring & ML Inference:** Tidak menyertakan UI dashboard bawaan demi efisiensi engine; metrik dan alert diekspor lewat Python control plane atau backend Redis/PostgreSQL ke Prometheus/Telegram. Model ML dapat dijalankan sebagai *Actor* yang berlangganan event market data dan mempublikasikan sinyal ke `MessageBus`.

#### C. QuantConnect / LEAN
* **Sumber Terverifikasi:** [github.com/QuantConnect/Lean](https://github.com/QuantConnect/Lean) | [github.com/QuantConnect/lean-cli](https://github.com/QuantConnect/lean-cli) | [Algorithm Framework Overview](https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/overview) | [Risk Management](https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/risk-management/key-concepts)
* **Pemisahan Tanggung Jawab 5 Lapisan:** LEAN memaksa arsitektur modular melalui lima antarmuka yang saling terhubung:
  1. `IUniverseSelectionModel` — memilih dan mengelola langganan aset secara dinamis.
  2. `IAlphaModel` — mengolah data `Slice` (termasuk inferensi ML/AI) dan mengeluarkan objek terstandarisasi bernama `Insight` (berisi arah, durasi, magnitudo, dan *confidence*).
  3. `IPortfolioConstructionModel` — mengubah kumpulan `Insight` menjadi `PortfolioTarget` (mis. *Equal Weighting* atau *Mean-Variance Optimization*).
  4. `IRiskManagementModel` — bertindak sebagai lapisan pengaman independen yang mengevaluasi target portofolio dan dapat memangkas atau menutup posisi jika batas risiko terlewati (mis. `MaximumDrawdownPercentPerSecurity`, *trailing stop*).
  5. `IExecutionModel` — menerjemahkan target final menjadi eksekusi order bertahap (seperti VWAP atau *Immediate Execution*) ke model *Brokerage* (untuk live trading) atau simulator fill (untuk backtest).
* **Monitoring:** Tersedia di QuantConnect Cloud dashboard maupun integrasi custom via `NotificationManager` (webhook/email/Telegram) dan logging lokal saat memakai `lean-cli`.

#### D. Microsoft Qlib
* **Sumber Terverifikasi:** [github.com/microsoft/qlib](https://github.com/microsoft/qlib) | [Qlib Docs](https://qlib.readthedocs.io/en/latest/) | [Qlib Workflow](https://qlib.readthedocs.io/en/latest/component/workflow.html)
* **Pipeline Riset Terotomasi (`qrun`):** Digerakkan secara deklaratif melalui file YAML atau Python SDK.
* **Data & Feature Pipeline:** Menyimpan data deret waktu multidimensi dalam format biner khusus berkecepatan tinggi. Mesin ekspresi (`D.features()`) menghitung indikator secara dinamis, sementara `DataHandlerLP` (dengan *preset* terkenal seperti `Alpha158` dan `Alpha360`) menjalankan normalisasi *cross-sectional* (`RobustZScoreNorm`, `CSRankNorm`) dan pemisahan `train/valid/test`.
* **Modeling & Portfolio Simulation:** Mendukung LightGBM, XGBoost, CatBoost, MLP, LSTM, GRU, Transformer, TCN, dan TabNet untuk menghasilkan skor prediksi *alpha*. Skor diteruskan ke *Strategy Layer* (mis. `TopkDropoutStrategy`) dan disimulasikan oleh `SimulatorExecutor` dengan kalender bursa, batas *limit-up/limit-down*, komisi, serta *slippage*.
* **Evaluasi & Tracking:** Menggunakan `qlib.workflow.R` (terinspirasi MLflow) serta laporan standar `SigAnaRecord` (mengukur **Information Coefficient / IC**, Rank IC, ICIR) dan `PortAnaRecord` (Sharpe, *Max Drawdown*, *turnover*). **Catatan Penting:** Qlib dirancang sebagai platform riset dan simulasi portofolio; ia tidak menyediakan adapter eksekusi *live broker* produksi.

#### E. FinRL & FinRL-Meta
* **Sumber Terverifikasi:** [github.com/AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | [github.com/AI4Finance-Foundation/FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta) | [FinRL Docs](https://finrl.readthedocs.io/en/latest/)
* **Arsitektur 3 Lapisan:**
  1. **Data Layer (FinRL-Meta):** Mengikuti paradigma *DataOps* untuk mengambil data dari sumber seperti Yahoo Finance, Alpaca, WRDS, serta melakukan pembersihan dan ekstraksi fitur teknikal.
  2. **Environment Layer:** Membungkus data pasar menjadi *Markov Decision Process (MDP)* berstandar OpenAI Gym (`env_stock_trading`, `env_portfolio_allocation`, `env_cryptocurrency_trading`), lengkap dengan pelacakan *state*, *action space*, *reward function*, dan friksi pasar sederhana.
  3. **Agent Layer:** Memanfaatkan library DRL seperti Stable-Baselines3, ElegantRL, dan RLlib (PPO, SAC, DDPG, TD3, A2C).
* **Keterbatasan Nyata:** Meskipun memiliki skrip koneksi paper/live ke Alpaca atau Interactive Brokers dalam alur *Train-Test-Trade*, lingkungan Gym bawaan umumnya bekerja pada bar harian/menitan dengan asumsi likuiditas sederhana, bukan simulator OMS/execution kelas produksi.

#### F. Jesse
* **Sumber Terverifikasi:** [github.com/jesse-ai/jesse](https://github.com/jesse-ai/jesse) | [Jesse Docs](https://docs.jesse.trade/docs/getting-started/)
* **Arsitektur State Machine Terpadu:** Jesse adalah aplikasi *self-hosted* lengkap (didukung **PostgreSQL**, **Redis**, dan Web UI) yang mengikat pasangan *exchange + symbol + timeframe + strategy* melalui konsep **Route**.
* **Eksekusi & Parity:** Menggunakan *candle-based replay* berurutan (`on_open()`, `on_update()`) untuk menghindari *look-ahead bias*, memodelkan akuntansi spot maupun *perpetual futures* (*funding fees*, *partial fills*, order stop/limit), dan mendukung optimasi hyperparameter terdistribusi memakai **Optuna** dan **Ray**. Live trading dijalankan menggunakan kode strategi yang sama melalui *live-trading plugin*.

#### G. VectorBT
* **Sumber Terverifikasi:** [github.com/polakowo/vectorbt](https://github.com/polakowo/vectorbt) | [vectorbt.dev](https://vectorbt.dev/)
* **Arsitektur Array-Centric:** Alih-alih melakukan loop waktu satu per satu, VectorBT menyusun aset, timeframe, dan kombinasi parameter menjadi **kolom-kolom dalam matriks NumPy 2D**, lalu mengkompilasi kalkulasi portofolio (`vbt.Portfolio.from_signals()`) menjadi kode mesin melalui **Numba** (dan kernel Rust pada edisi Pro).
* **Kelebihan & *Live Trading Gap*:** Sangat unggul untuk *screening* awal ratusan ribu kombinasi parameter dan visualisasi interaktif (Plotly/Jupyter). Namun, VectorBT **tidak memiliki eksekusi live native** dan sulit memodelkan strategi *path-dependent* kompleks (seperti manajemen order parsial dinamis atau *trailing stop* berbasis state eksekusi asinkron) tanpa berpindah ke engine *event-driven*.

#### H. TradingAgents (Pola Multi-Agent LLM)
* **Sumber Terverifikasi:** [github.com/TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | [arXiv:2412.20138](https://arxiv.org/abs/2412.20138)
* **Alur Arsitektur (LangGraph):** Meniru struktur firma trading dengan orkestrasi graf antar-agen:
  1. **Analyst Team:** Agen terpisah untuk data fundamental, sentimen sosial, berita, dan teknikal.
  2. **Research Team (Bull vs Bear Debate):** Agen *bullish* dan *bearish* berdebat menimbang argumen dari tim analis.
  3. **Trader Agent:** Menyintesis hasil debat menjadi usulan aksi trading.
  4. **Risk Management Team & Portfolio/Fund Manager:** Mengevaluasi eksposur dan menyetujui/menolak usulan ke simulator.
* **Peringatan Penting (Fakta vs Hype):** Repositori *TradingAgents* sendiri menegaskan bahwa sistem ini adalah **framework riset dan simulasi**, bukan bot eksekusi produksi. Lebih jauh, literatur akademik terbaru membongkar masalah mendasar pada pola agen LLM semacam ini:
  * **Pre-training Information Leakage ("Profit Mirage"):** Studi *Profit Mirage: Revisiting Information Leakage in LLM-based Financial Agents* ([arXiv:2510.07920](https://arxiv.org/abs/2510.07920)) menunjukkan bahwa performa tinggi di backtest historis banyak agen LLM merosot tajam (sering turun 50% atau lebih) begitu diuji pada data setelah *knowledge cutoff* model atau diuji pada benchmark bebas kebocoran (*FinLeak-Bench*), karena LLM secara implisit menghafal hasil peristiwa dan trajektori harga historis saat *pre-training*.
  * **Beta Masking Alpha & Sensitivitas Seed/Prompt:** Studi *LLM Trading Agents Earn Beta, Not Alpha: A Look-Ahead-Free Benchmark* ([arXiv:2611.19530](https://arxiv.org/abs/2611.19530)) menemukan bahwa mayoritas return agen LLM di benchmark standar berasal dari eksposur faktor pasar (*beta*) dan sangat sensitif terhadap variasi *random seed*, suhu (*temperature*), maupun perubahan kecil pada *prompt*.

---

## 2. Pola Arsitektur Produksi (Production Architectural Patterns)

Tim *quant* profesional dan *engineering team* di industri memisahkan secara keras antara eksperimen, simulasi, dan eksekusi uang nyata.

### 2.1 Pemisahan Lingkungan: Research vs Paper/Shadow vs Live

```
[ 1. RESEARCH SANDBOX ] ──► [ 2. PAPER / SHADOW MODE ] ──► [ 3. LIVE PRODUCTION ]
• Vectorized / Qlib / Jupyter  • Engine event-driven identik   • Engine event-driven sama
• Historical Parquet/DuckDB    • Feed pasar LIVE nyata         • Feed pasar LIVE + Vault keys
• Uji statistik & OOS ketat    • Simulasi fill & slippage      • Reconciliation & Kill Switch
```

1. **Research:** Menggunakan data historis tersimpan (Parquet/HDF5/binary) dan alat cepat (VectorBT, Qlib, Pandas) untuk eksplorasi hipotesis, *feature engineering*, dan validasi awal.
2. **Paper / Shadow Trading:** Menjalankan kode strategi dan engine *event-driven* yang **identik dengan produksi** (seperti `NautilusTrader` atau `LEAN`) di atas aliran data pasar *live* nyata tanpa mengirim order uang sungguhan (atau via akun demo/paper broker). Tujuannya memverifikasi latensi feed, stabilitas koneksi, penanganan *NaN*/data bolong, dan *backtest-to-live divergence*.
3. **Live Production:** Hanya strategi yang lolos *shadow mode* tanpa anomali state atau deviasi eksekusi yang dipromosikan, lengkap dengan pembatasan modal awal (*canary sizing*).

### 2.2 Event-Driven vs Vectorized Engines
* **Vectorized Engine:** Memproses seluruh matriks data historis sekaligus. Unggul secara komputasi untuk ribuan kombinasi parameter, tetapi sangat rentan terhadap *look-ahead bias* (mis. salah `shift(-1)` atau memakai harga *close* bar yang sama untuk sinyal sekaligus eksekusi) dan gagal mereplikasi *path-dependent logic* (seperti *partial fill*, pembatalan order saat spread melebar, atau *margin call*).
* **Event-Driven Engine:** Memproses aliran peristiwa secara kronologis (`MarketDataEvent` $\rightarrow$ `Signal` $\rightarrow$ `OrderCommand` $\rightarrow$ `FillEvent`). Arsitektur ini memberlakukan **time frontier** yang ketat: pada waktu $t$, strategi secara fisik tidak dapat mengakses data $t+1$.
* **Pola Hibrida Industri:** Gunakan *vectorized engine* di tahap *screening* awal untuk membuang ide buruk dengan cepat, lalu wajib memvalidasi kandidat terbaik dan menjalankannya secara *live* di atas *event-driven engine*.

### 2.3 Message Buses & Queues
Untuk memisahkan *market data normalizer*, *strategy/inference engine*, *risk gate*, dan *execution gateway*, sistem produksi menggunakan *message bus*:
* **Ultra-Low Latency (<10 mikrodetik, HFT/Market Making):** **LMAX Disruptor** (*lock-free ring buffer* di memori, [lmax-exchange.github.io/disruptor](https://lmax-exchange.github.io/disruptor/)) atau **Aeron** (messaging berbasis UDP/IPC *zero-copy*, [github.com/aeron-io/aeron](https://github.com/aeron-io/aeron)).
* **Distributed Streaming & Audit Trail (<5 milidetik, Multi-Service Quant):** **Apache Kafka** ([kafka.apache.org/documentation](https://kafka.apache.org/documentation/)) atau Redpanda. **Aturan Krusial:** Topik perintah dan eksekusi *wajib* dipartisi secara deterministik berdasarkan `Symbol` atau `AccountID`—**jangan pernah** memakai partisi acak (*round-robin*) karena akan merusak urutan kausal event untuk satu aset yang sama.
* **Solo / Mid-Frequency Practical Stack:** Redis Streams, ZeroMQ, atau *in-process async message bus* seperti pada NautilusTrader sudah memadai untuk timeframe M15–D1 tanpa beban operasional klaster Kafka.

### 2.4 State Persistence & Event Sourcing
Dalam trading, kehilangan memori state di tengah posisi terbuka adalah bencana:
* **Pola Event Sourcing + CQRS:** Alih-alih menimpa status saldo/posisi di tempat (*in-place update*), setiap transisi dicatat sebagai event *append-only* (`OrderSubmitted`, `OrderAccepted`, `PartialFill`, `OrderCanceled`).
* **Hot State vs Cold State:**
  * *Hot State:* Disimpan di RAM dan di-*flush* berkala atau sinkron ke *embedded KV store* (seperti RocksDB) atau Redis/SQLite WAL agar *cold-start recovery* pasca crash berlangsung dalam hitungan detik.
  * *Cold / Audit State:* Worker asinkron menulis seluruh riwayat event, fitur saat keputusan dibuat, dan *execution reports* ke PostgreSQL / TimescaleDB untuk audit dan analisis pasca-trading. Untuk riset historis lokal, file **Parquet** yang di-query dengan DuckDB menjadi standar hemat biaya.

### 2.5 Idempotency & Reconciliation (Mencegah *Double-Fill* dan *Phantom Position*)
Jaringan dapat terputus tepat setelah order terkirim namun sebelum konfirmasi diterima (*timeout*):
* **Idempotency via `ClientOrderID` (`ClOrdID`):** Setiap perintah order keluar harus membawa ID unik yang deterministik (mis. hash dari `strategy_id + timestamp_bucket + nonce/sequence`). Sistem *Order Management (OMS)* dan database menggunakan constraint `UNIQUE(cl_ord_id)` serta *deduplication cache* agar percobaan ulang (*retry*) tidak pernah menggandakan posisi di pasar.
* **Reconciliation Loop (Jaring Pengaman Terakhir):**
  1. *Startup & Periodic Venue Reconciliation:* Saat bot baru menyala (atau berkala tiap beberapa menit), sistem wajib menarik posisi aktual, saldo, dan daftar *open orders* langsung dari API broker/exchange lalu membandingkannya dengan state lokal.
  2. *Penanganan Diskrepansi:* Selisih kecil biaya/komisi (*soft break*) dicatat sebagai peringatan; **selisih posisi atau order "hantu" (*hard break*) harus langsung memicu Kill Switch / Freeze** dan menghentikan pembukaan posisi baru hingga sinkronisasi pulih.

### 2.6 Isolasi AI/LLM dari Hard Risk Limits dan API Keys (Pola *Zero-Trust*)
Prinsip keamanan dasar dalam arsitektur AI trading modern adalah memperlakukan model ML maupun LLM sebagai **komponen tidak tepercaya (*untrusted reasoning engine*)**, bukan agen berotoritas penuh:

```
[ Berita / Market Data / Fitur ]
               │
               ▼
 ┌───────────────────────────┐
 │   Input Guardrails        │  (Sanitasi teks anti-prompt-injection, cek NaN/stale data)
 └─────────────┬─────────────┘
               │
               ▼
 ┌───────────────────────────┐
 │  ZONA TIDAK TEPERCAYA     │  • TIDAK ada API key broker, secret, atau akses internet bebas
 │  (ML / LLM Inference)     │  • Hanya menghasilkan "Intent" terstruktur (JSON Schema)
 └─────────────┬─────────────┘    mis. {action: "BUY", symbol: "EURUSD", confidence: 0.72}
               │
               ▼
 ┌───────────────────────────┐
 │  DETERMINISTIC RISK GATE  │  • Kode deterministik (Python/Rust/Go), TIDAK bisa diubah AI
 │  (Policy & Hard Limits)   │  • Cek max lot, max leverage, daily drawdown circuit breaker,
 └─────────────┬─────────────┘    fat-finger price band, spread filter, rate/velocity limit
               │  (Intent Tervalidasi & Terskala)
               ▼
 ┌───────────────────────────┐
 │  ZONA TEPERCAYA           │  • Menyimpan API Key di Vault / Env terisolasi (mTLS)
 │  (Execution Gateway)      │  • API key dibatasi: nonaktifkan withdraw, aktifkan IP whitelist
 └─────────────┬─────────────┘  • Catat log audit immutable (input, output AI, keputusan risk, fill)
               │
               ▼
     [ Broker / Exchange ]
```

Mengapa isolasi ini wajib? Jika LLM membaca berita atau unggahan web yang disisipi *prompt injection* tersembunyi, atau jika model ML mengeluarkan angka tak wajar akibat *data drift*, ia **tidak pernah** bisa mengeksekusi transaksi melampaui batas risiko keras atau menyentuh kunci API broker secara langsung.

---

## 3. Setup Hardware/Infrastruktur & Failure Modes Arsitektural

### 3.1 Spektrum Infrastruktur: Dari Rp0 hingga Cloud Institusi

| Tier Infrastruktur | Estimasi Biaya | Spesifikasi Tipikal | Kelebihan | Risiko & Catatan Operasional |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1A: Oracle Cloud Always Free (Ampere A1)** | **Rp0 / bln** | Hingga 4 ARM OCPU, 24 GB RAM, Ubuntu LTS + Static Public IP | Gratis permanen; memiliki Static Public IP (penting untuk *IP whitelisting* API broker); cukup kuat untuk bot + Prometheus | **Wajib Waspada Kebijakan *Idle Reclamation*:** Oracle dapat menghentikan instance gratis jika CPU, network, dan memory (untuk A1) semuanya < 15–20% (persentil ke-95) selama 7 hari berturut-turut ([Oracle Free Tier Docs](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)). Mitigasi: *upgrade* ke Pay-As-You-Go (PAYG) dengan tetap di kuota Always Free (membebaskan dari reklamasi *idle*). |
| **Tier 1B: Solo Local Linux / Mini PC / Laptop Bekas** | **Rp0 sewa** (hanya listrik) | Ubuntu/Debian Server headless (tanpa GUI), 8–32 GB RAM, SSD lokal | RAM besar & CPU lokal leluasa untuk training LightGBM/PyTorch; nol biaya langganan cloud | Risiko mati listrik (butuh UPS & BIOS auto-power-on), putus internet ISP rumahan, serta IP dinamis yang menyulitkan *IP whitelisting* broker. |
| **Tier 2: Budget Linux VPS (Hetzner / Vultr / DigitalOcean / Linode)** | **~$5 – $20 / bln** | 2 vCPU, 4 GB RAM, 30+ GB NVMe SSD, Ubuntu/Debian LTS | Biaya tetap tanpa kejutan *egress fee*; bisa memilih lokasi dekat hub likuiditas seperti Equinix NY4 (AS), LD4 (London/FX), atau TY3 (Tokyo) untuk memangkas latensi ke <5 ms | Potensi *noisy neighbor* pada VPS murah; wajib pasang *swap/OOM protection* dan backup snapshot. |
| **Tier 3: Hyperscaler & Institutional Cloud (AWS / GCP / Bare Metal)** | **$100 – ribuan $/bln** | Dedicated compute, VPC terisolasi, Secrets Manager/HSM, Managed Kafka/TimescaleDB | SLA tinggi, isolasi jaringan ketat, audit kepatuhan | Biaya *data egress* tinggi; hindari instance *burstable* kelas murah (seperti AWS `t2`/`t3`) untuk beban kontinu karena *CPU credit* dapat di-*throttle* di tengah sesi pasar aktif. |

**Praktik Setup Produksi Hemat Biaya (Rp0 / Low-Cost Stack):**
* **OS & Process Supervisor:** Gunakan Linux server tanpa GUI (Ubuntu LTS / Debian Stable) dan kelola proses bot sebagai service **`systemd`** (`Restart=always`, `RestartSec=10`, pembatasan hak akses seperti `ProtectSystem=full` dan `NoNewPrivileges=true`).
* **Kontainerisasi (Docker):** Membantu *environment parity* antara laptop riset dan VPS produksi. Gunakan volume persisten untuk database/checkpoint model, terapkan rotasi log (`max-size: "10m"`, `max-file: "3"`), dan gunakan `--network=host` jika latensi jaringan kritis.
* **Observability Gratis:** Ekspos metrik dari bot (`prometheus_client`), pasang **Prometheus + `node_exporter`** ([prometheus.io](https://prometheus.io/docs/introduction/overview/)), lalu visualisasikan dengan **Grafana Cloud Forever-Free Tier** ([grafana.com/pricing](https://grafana.com/pricing/)) agar RAM VPS tidak habis oleh UI lokal, dipadukan dengan alert instan ke Telegram dan *external dead-man's switch* (mis. Healthchecks.io).

---

### 3.2 Common Architectural Failure Modes (dan Studi Kasus Nyata)

#### 1. Studi Kasus Nyata: Bencana Knight Capital Group (1 Agustus 2012)
* **Sumber Resmi:** [SEC Release No. 34-70694 (PDF)](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf)
* **Apa yang Terjadi:** Dalam waktu **45 menit**, *order router* otomatis (SMARS) mengeksekusi jutaan transaksi keliru yang menyebabkan kerugian **$460 juta** dan menghancurkan perusahaan.
* **Akar Masalah Arsitektural:**
  1. **Dead Code yang Tidak Dihapus:** Kode strategi lama ("Power Peg", dihentikan sejak 2003) masih tersimpan di codebase produksi tanpa pengaman.
  2. **Pemakaian Ulang *Feature/Deployment Flag*:** Flag biner yang dulu mengaktifkan *Power Peg* dipakai ulang untuk fitur baru (RLP).
  3. **Deploy Manual Parsial:** Teknisi lupa memperbarui 1 dari 8 server produksi. Saat order masuk membawa flag tersebut, 7 server menjalankan fitur baru, sedangkan Server #8 memicu *Power Peg* yang kondisi berhentinya sudah rusak.
  4. **Peringatan Diabaikan & Tanpa *Kill Switch*:** 97 email error sebelum pembukaan pasar diabaikan; tidak ada *centralized kill switch* yang langsung menghentikan eksekusi, dan upaya *rollback* manual justru memperluas pemicuan bug ke server lain.
* **Pelajaran Arsitektural:** Hapus *dead code* secara total, jangan pernah mendaur ulang ID/flag konfigurasi, wajibkan *atomic CI/CD deployment* dengan verifikasi versi di semua node, dan sediakan **hard kill switch** yang diuji berkala.

#### 2. Kegagalan Umum Lain pada Sistem AI Trading
* **"Silent Death" (Bot Mati Diam-Diam):** Eksepsi tak tertangani (HTTP 429 rate limit atau putus WebSocket) menghentikan skrip sementara posisi terbuka dibiarkan tanpa pengawasan. *Mitigasi:* Supervisor `systemd`/Docker restart + *external heartbeat monitor* yang mengirim alarm jika bot tidak melapor selama $N$ detik.
* **Orphaned Positions & Reliance on Local Stops:** Mengandalkan skrip Python di VPS untuk mengirim *market order* stop-loss saat harga tersentuh. Jika VPS *reboot* mendadak atau koneksi putus, kerugian tak terkendali. *Mitigasi:* Selalu pasang **hard Stop-Loss/Take-Profit langsung di sisi server broker/exchange** saat posisi dibuka, dan wajib jalankan rekonsiliasi posisi setiap *startup*.
* **Stale Feed & Silent NaN Inference:** WebSocket data membeku tanpa memicu error putus koneksi, sehingga model AI membaca candle yang sama berulang kali atau menghasilkan prediksi `NaN` yang oleh logika buruk diterjemahkan sebagai sinyal. *Mitigasi:* Validasi *timestamp freshness* (tolak inferensi jika usia candle/tick melewati ambang batas) dan tolak output model non-numerik/`NaN` secara eksplisit di *Risk Gate*.
* **Disk Penuh akibat Log Bloat & OOM Kill:** Mencatat payload JSON mentah atau tick data tak terbatas di VPS berdisk 30 GB menghentikan database SQLite/PostgreSQL; atau pemuatan ulang data historis besar memicu Linux *OOM Killer*. *Mitigasi:* Konfigurasi `logrotate`, batasi memori preprocessing per batch, dan simpan data tick terkompresi dalam Parquet dengan kebijakan retensi.
* **Latency Mismatch pada LLM:** Memakai *multi-agent LLM debate* (yang memakan waktu puluhan detik dan ribuan token per sinyal) untuk timeframe eksekusi cepat (M1–M15). Saat keputusan keluar, harga dan spread sudah berubah drastis.

---

## 4. Pemisahan Tegas: Fakta Terverifikasi vs Hype / Klaim Belum Teruji

| Kategori | Fakta Terverifikasi (Konsensus Praktisi & Bukti Empiris) | Hype / Klaim yang Perlu Diwaspadai |
| :--- | :--- | :--- |
| **Peran AI / LLM dalam Arsitektur** | AI/ML efektif sebagai penghasil fitur, skor *alpha* probabilistik, atau *sentiment/event parser* di belakang *Deterministic Risk Gate* dan *OMS* independen. | Klaim bahwa "agen LLM otonom bisa menggantikan seluruh pipeline *risk management* dan eksekusi secara langsung dari prompt ke order API". |
| **Benchmark Multi-Agent LLM** | Framework seperti *TradingAgents* ([arXiv:2412.20138](https://arxiv.org/abs/2412.20138)) bermanfaat untuk riset orkestrasi teks/debat, namun riset independen ([arXiv:2510.07920](https://arxiv.org/abs/2510.07920), [arXiv:2611.19530](https://arxiv.org/abs/2611.19530)) membuktikan profit historisnya sangat terdistorsi oleh *pre-training leakage*, eksposur *beta*, dan ketidakstabilan *seed/prompt*. | Tangkapan layar return backtest tinggi dari bot LLM pada periode historis (mis. 2021–2024) yang sudah ada di dalam data latih model tersebut. |
| **Deep Reinforcement Learning (FinRL)** | DRL di lingkungan Gym mempermudah riset *sequential decision*, tetapi sangat sensitif terhadap spesifikasi fungsi *reward* dan asumsi biaya transaksi; tidak otomatis mengalahkan model tabular/rule-based yang terkalibrasi baik. | Narasi bahwa melatih agen PPO/DQN pada grafik harga mentah otomatis menemukan strategi profitabel stabil di pasar live tanpa rekayasa fitur dan kendali risiko ketat. |
| **Backtest Engine** | *Vectorized backtest* cepat untuk menyaring ribuan ide, namun hanya *event-driven engine* dengan pemodelan biaya/latency dan *research-to-live parity* (seperti NautilusTrader / LEAN) yang dapat diandalkan mendekati perilaku produksi. | Mengklaim strategi siap *live* hanya berdasarkan kurva ekuitas mulus dari skrip Pandas/vectorized sederhana yang mengasumsikan *fill* instan tanpa spread atau slippage. |
| **Infrastruktur Rp0 (Free Tier)** | Setup Rp0 di Linux lokal atau Oracle Cloud Always Free (dengan mitigasi PAYG anti-*idle-reclamation*) sepenuhnya layak secara teknis untuk strategi berfrekuensi rendah–menengah (H1/H4/D1). | Klaim bahwa bot di VPS gratis berjarak jauh dari server broker cocok untuk *high-frequency trading* atau *arbitrage* yang bergantung pada kecepatan sub-milidetik. |

---

## 5. Daftar Pustaka & Sumber Terverifikasi

1. **Freqtrade & FreqAI Documentation & Repository:** [github.com/freqtrade/freqtrade](https://github.com/freqtrade/freqtrade) | [freqtrade.io/en/stable/freqai/](https://www.freqtrade.io/en/stable/freqai/) | [freqai-developers](https://www.freqtrade.io/en/stable/freqai-developers/) | [freqai-configuration](https://www.freqtrade.io/en/stable/freqai-configuration/) | [freqai-running](https://www.freqtrade.io/en/stable/freqai-running/) | [telegram-usage](https://www.freqtrade.io/en/stable/telegram-usage/) | [rest-api](https://www.freqtrade.io/en/stable/rest-api/)
2. **NautilusTrader Repository & Architecture Docs:** [github.com/nautechsystems/nautilus_trader](https://github.com/nautechsystems/nautilus_trader) | [nautilustrader.io/docs/latest/](https://nautilustrader.io/docs/latest/) | [architecture](https://nautilustrader.io/docs/latest/concepts/architecture/) | [message_bus](https://nautilustrader.io/docs/latest/concepts/message_bus/) | [execution](https://nautilustrader.io/docs/latest/concepts/execution/) | [portfolio](https://nautilustrader.io/docs/latest/concepts/portfolio/) | [cache](https://nautilustrader.io/docs/latest/concepts/cache/) | [orders](https://nautilustrader.io/docs/latest/concepts/orders/)
3. **QuantConnect & LEAN Engine:** [github.com/QuantConnect/Lean](https://github.com/QuantConnect/Lean) | [github.com/QuantConnect/lean-cli](https://github.com/QuantConnect/lean-cli) | [Algorithm Framework Overview](https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/overview) | [Risk Management Key Concepts](https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/risk-management/key-concepts)
4. **Microsoft Qlib:** [github.com/microsoft/qlib](https://github.com/microsoft/qlib) | [qlib.readthedocs.io/en/latest/](https://qlib.readthedocs.io/en/latest/) | [Qlib Workflow](https://qlib.readthedocs.io/en/latest/component/workflow.html)
5. **FinRL & FinRL-Meta:** [github.com/AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | [github.com/AI4Finance-Foundation/FinRL-Meta](https://github.com/AI4Finance-Foundation/FinRL-Meta) | [finrl.readthedocs.io/en/latest/](https://finrl.readthedocs.io/en/latest/)
6. **Jesse & VectorBT & CCXT:** [github.com/jesse-ai/jesse](https://github.com/jesse-ai/jesse) | [docs.jesse.trade/docs/getting-started/](https://docs.jesse.trade/docs/getting-started/) | [github.com/polakowo/vectorbt](https://github.com/polakowo/vectorbt) | [vectorbt.dev](https://vectorbt.dev/) | [github.com/ccxt/ccxt](https://github.com/ccxt/ccxt)
7. **TradingAgents & Kritik Akademik Agen LLM Finansial:**
   * Xiao et al., *TradingAgents: Multi-Agents LLM Financial Trading Framework* — [arXiv:2412.20138](https://arxiv.org/abs/2412.20138) | [github.com/TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)
   * *Profit Mirage: Revisiting Information Leakage in LLM-based Financial Agents* — [arXiv:2510.07920](https://arxiv.org/abs/2510.07920)
   * *LLM Trading Agents Earn Beta, Not Alpha: A Look-Ahead-Free Benchmark* — [arXiv:2611.19530](https://arxiv.org/abs/2611.19530)
8. **Messaging, Observability, Infrastruktur & Postmortem Industri:**
   * LMAX Disruptor: [lmax-exchange.github.io/disruptor/](https://lmax-exchange.github.io/disruptor/)
   * Aeron Messaging: [github.com/aeron-io/aeron](https://github.com/aeron-io/aeron)
   * Apache Kafka Documentation: [kafka.apache.org/documentation/](https://kafka.apache.org/documentation/)
   * Oracle Cloud Always Free & Idle Compute Reclamation Policy: [docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
   * Prometheus & Grafana Free Tier: [prometheus.io/docs/introduction/overview/](https://prometheus.io/docs/introduction/overview/) | [grafana.com/pricing/](https://grafana.com/pricing/)
   * SEC Administrative Order — Knight Capital Americas LLC (Release No. 34-70694): [sec.gov/files/litigation/admin/2013/34-70694.pdf](https://www.sec.gov/files/litigation/admin/2013/34-70694.pdf)
