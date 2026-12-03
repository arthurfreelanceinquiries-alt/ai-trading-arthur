# Riset Metode Alpha, Machine Learning, & Pemodelan Kuantitatif untuk Forex dan Pasar Likuid

> **Status historis per 3 Desember 2026.** Dokumen ini berasal dari riset forex Plan v2.1/PRD v1.1. Spesifikasi aktif mencakup tiga pasar pada [Plan v3.0](../PLAN_AI_TRADING_ARTHUR.md), [PRD v2.0](../PRD_AI_TRADING_ARTHUR.md) dan [keputusan pengganti](../docs/agent/DECISIONS.md). Angka risiko, pasangan, gate dan klaim verifikasi pada teks berikut merupakan konteks penelitian lama. Sebelum dipakai dalam implementasi, cocokkan isi sumber primer, tanggal serta cakupannya dengan [SOURCES](../docs/agent/SOURCES.md).

> **Dokumen Riset #02 — Tim Riset Sistem AI Trading**
> **Cakupan:** Kegagalan sistem AI/ML ritel & akademik, paradigma pemodelan yang terbukti di praktik kuantitatif, serta *feature engineering* dan formulasi target khusus pasar *Foreign Exchange* (FX).
> **Prinsip Epistemik:** Setiap klaim ilmiah, metode, dan temuan empiris dalam dokumen ini merujuk pada sumber terverifikasi (*peer-reviewed journals*, *working papers*, dokumentasi regulator, dan riset praktisi institusional), serta memisahkan secara tegas antara **konsensus riset/praktisi** dengan **hype pemasaran/YouTube**.

---

## Ringkasan Eksekutif

Pasar *Foreign Exchange* (FX) merupakan pasar keuangan paling likuid dan salah satu yang paling efisien di dunia, dengan perputaran harian melampaui **$7,5 triliun** pada survei *Bank for International Settlements* (BIS) 2022 ([BIS RPFX22](https://www.bis.org/statistics/rpfx22.htm)) dan meningkat ke kisaran **$9,5–$9,6 triliun** per hari pada rilis Survei Triennial 2025 ([BIS RPFX25](https://www.bis.org/statistics/rpfx25.htm)). Di lingkungan seperti ini, *alpha* bersifat tipis, sementara *noise* sangat dominan.

Temuan utama dari sintesis literatur akademik dan pengalaman praktisi institusional (*Man AHL*, *Hudson & Thames*, riset *Quantopian*, serta *Advances in Financial Machine Learning* oleh Marcos López de Prado) mengerucut pada lima kesimpulan inti:

1. **Mayoritas bot AI ritel gagal bukan karena kurang canggihnya algoritma, melainkan karena pelanggaran asumsi statistik dasar dan friksi biaya transaksi.** Non-stasioneritas makro, rasio *signal-to-noise* (SNR) yang ekstrem rendah, *backtest overfitting* akibat *multiple testing*, serta *spread drag* pada *timeframe* rendah (M15/H1) menghancurkan keunggulan tipis (*edge*) sebelum sempat terwujud secara *live*.
2. **Tabular GBDT (LightGBM/XGBoost/CatBoost) dan model linear ter-regularisasi (Ridge) tetap menjadi tulang punggung pemodelan sinyal keuangan yang paling tangguh.** Pada data tabular berderau, *gradient boosted trees* dan arsitektur sederhana ber-regularisasi ketat secara konsisten mengungguli jaringan saraf yang terlalu dalam (*deep neural networks*) dalam hal ketahanan *out-of-sample* ([Gu, Kelly, & Xiu, 2020](https://doi.org/10.1093/rfs/hhaa009); [Grinsztajn et al., 2022](https://arxiv.org/abs/2207.08815)).
3. **Meta-Labeling + Triple-Barrier Labeling memisahkan keputusan arah (*side*) dari keputusan ukuran & penyaringan (*sizing/filtering*).** Meminta satu model ML memprediksi arah sekaligus besaran *return* hampir selalu menghasilkan *precision* rendah; pemisahan ke *primary model* + *secondary meta-model* menekan *false positives* dan memungkinkan *bet sizing* probabilistik ([López de Prado, 2018](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3031282); [Hudson & Thames](https://hudsonthames.org/does-meta-labeling-add-to-signal-efficacy-triple-barrier-method/)).
4. **Reinforcement Learning (FinRL/PPO) dan Time-Series Foundation Models (TimesFM/Kronos) belum menjadi "mesin alpha otonom" di FX ritel.** RL sangat rentan terhadap sensitivitas *random seed* ([Henderson et al., 2018](https://arxiv.org/abs/1709.06560)) dan *trajectory memorization* di simulator; sementara *foundation models* umum mengalami degradasi pada *zero-shot* finansial hingga membutuhkan *continual pre-training* khusus domain ([arXiv:2412.09880](https://arxiv.org/abs/2412.09880); [Kronos, arXiv:2508.02739](https://arxiv.org/abs/2508.02739)).
5. **Di FX dengan modal terbatas dan *spread* ritel, *feature engineering* yang sadar mikrostruktur dan pemilihan *timeframe* H4/D1 (atau H1 selektif) jauh lebih menentukan profitabilitas dibanding mengganti model dari XGBoost ke Transformer.**

### Pemisahan Tegas: Konsensus Praktisi/Akademik vs Hype YouTube/Marketing

| Aspek | Klaim Hype YouTube / Marketing Bot Ritel | Konsensus Peer-Reviewed & Praktisi Quant Nyata |
| :--- | :--- | :--- |
| **Akurasi Prediksi** | "Bot AI LSTM akurasi 90%–99% ($R^2 = 0.99$) memprediksi harga penutupan candle berikutnya." | $R^2 \approx 0.99$ pada level harga mentah adalah **ilusi *lag/shift*** ($P_t \approx P_{t-1}$). Pada *returns*, akurasi arah nyata yang *profitable* setelah biaya umumnya hanya **51%–55%** atau *RankIC* beberapa persen. |
| **Arsitektur Model** | "Deep Learning / Transformer / ChatGPT / PPO RL otomatis mengalahkan semua indikator klasik tanpa *feature engineering*." | Data tabular berderau dikuasai **LightGBM/XGBoost/Ridge** ([Grinsztajn et al., 2022](https://arxiv.org/abs/2207.08815); [M5 Results](https://doi.org/10.1016/j.ijforecast.2021.11.013)). Transformer rumit sering kalah dari model linear sederhana ([Zeng et al., 2023](https://arxiv.org/abs/2205.13504)). |
| **Hasil Backtest** | "Backtest Sharpe 4.0+ dengan ratusan kombinasi parameter pasti cuan di akun *live*." | Studi terhadap **888 algoritma Quantopian** menunjukkan *in-sample* Sharpe nyaris tidak memprediksi performa *out-of-sample* ($R^2 < 0.025$) akibat *overfitting* ([Wiecki et al., 2016](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2745220)). |
| **Timeframe FX** | "Scalping M1/M5/M15 AI dengan ribuan trade per bulan mempercepat *compounding*." | Pada M15, *spread + slippage* menelan porsi besar dari rata-rata gerak (ATR). *Swing/intraday* lebih tinggi (**H1 selektif, H4, D1**) menekan *spread drag* ke tingkat minor. |
| **LLM Trading** | "Berikan chart/berita ke LLM agar langsung memutuskan Buy/Sell secara otomatis." | Evaluasi historis LLM mentah rentan **look-ahead bias & *distraction effect*** ([Glasserman & Lin, 2023](https://arxiv.org/abs/2309.17322)). Praktisi hanya memakai NLP/LLM sebagai **ekstraktor fitur sentimen makro terstruktur**, bukan eksekutor langsung. |

---

## 1. Mengapa Sebagian Besar Bot AI Trading Ritel & Akademik Gagal

Secara empiris, tingkat kegagalan pelaku ritel di pasar CFD/FX ber-leverage sangat tinggi. Kajian regulator Uni Eropa melalui *European Securities and Markets Authority* (ESMA) terhadap data berbagai otoritas nasional menemukan bahwa **74% hingga 89% akun investor ritel mengalami kerugian** saat memperdagangkan CFD/FX, sehingga mewajibkan peringatan risiko standar di seluruh broker teregulasi ([ESMA FAQ ESMA71-98-125](https://www.esma.europa.eu/sites/default/files/library/esma71-98-125_faq_esmas_product_intervention_measures.pdf); [FCA Statement](https://www.fca.org.uk/news/statements/fca-statement-esma-temporary-product-intervention-retail-cfd-binary-options)).

Di sisi riset kuantitatif, kegagalan bot ML dan *academic trading papers* berakar pada lima mekanisme struktural yang saling memperkuat.

### 1.1 Non-Stationarity dan *Adaptive Markets*

Berbeda dari *computer vision* atau pengenalan suara di mana distribusi fitur bersifat stabil (*independent and identically distributed* / *i.i.d.*), deret waktu keuangan bersifat **non-stasioner**. Mean, varians, autokorelasi, dan struktur kovarians antar pasangan mata uang terus bergeser seiring perubahan siklus suku bunga bank sentral (Fed, ECB, BoJ), guncangan geopolitik, dan rezim likuiditas global.

Selain perubahan rezim makro, pasar FX juga beradaptasi terhadap strategi yang pernah berhasil:
* **Adaptive Markets Hypothesis (AMH):** Penelitian empiris oleh [Neely, Weller, & Ulrich (2009)](https://doi.org/10.1017/S0022109009090103) ([St. Louis Fed Working Paper PDF](https://research.stlouisfed.org/wp/2006/2006-046.pdf)) membuktikan bahwa profitabilitas aturan teknikal sederhana di pasar FX terus menyusut dari dekade 1970-an hingga era modern karena pelaku pasar beradaptasi dan mengeksploitasi inefisiensi tersebut sampai hilang.
* **Elektronifikasi & Persaingan Algoritmik:** [Chaboud, Chiquoine, Hjalmarsson, & Vega (2014)](https://www.federalreserve.gov/pubs/ifdp/2009/980/ifdp980.pdf) (*The Journal of Finance*) mendokumentasikan bagaimana masuknya *algorithmic trading* dan *Principal Trading Firms* (PTF) di pasar FX spot antarbank mempercepat penemuan harga (*price discovery*) dan memangkas peluang arbitrase segitiga maupun reaksi lambat hingga skala milidetik.

Akibatnya, model ML yang dilatih pada satu rezim historis (misalnya era suku bunga nol dan volatilitas rendah) hampir pasti mengalami *alpha decay* atau *regime breakdown* saat kondisi pasar bergeser.

### 1.2 Rasio *Signal-to-Noise* (SNR) Sangat Rendah & Ilusi "LSTM $R^2 = 0.99$"

Deret waktu harga FX mendekati *random walk* dengan komponen derau (*order flow* acak, kebutuhan lindung nilai korporasi, *stop-hunting* likuiditas jangka sangat pendek) yang jauh lebih besar dibanding sinyal prediktif ekonominya.

Seperti ditekankan oleh [Marcos López de Prado (2018)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3031282) dalam *"The 10 Reasons Most Machine Learning Funds Fail"* (*Journal of Portfolio Management*, Vol. 44, No. 6), algoritma ML modern adalah *universal function approximators* yang akan selalu menemukan "pola" di data pelatihan—bahkan ketika data tersebut murni *white noise*.

Di kalangan tutorial ritel/YouTube, muncul jebakan klasik berupa **Ilusi Lag/Shift pada LSTM atau Neural Network**:
* Model dilatih memprediksi **level harga** ($P_t$) alih-alih **return** ($r_t = \ln(P_t/P_{t-1})$) atau label arah.
* Karena harga penutupan candle berikutnya sangat berkorelasi dengan harga saat ini ($P_t \approx P_{t-1}$), jaringan saraf cukup mempelajari fungsi identitas tergeser (*naive lag-1 shift*: $\hat{P}_t \approx P_{t-1}$).
* Hasil grafiknya terlihat "nyaris menempel sempurna" dengan kurva harga aktual dan menghasilkan **$R^2 \approx 0.99$** serta RMSE kecil. Namun secara ekonomis, model itu **tidak memiliki daya prediksi arah sama sekali** karena garis prediksinya hanya tertinggal satu langkah di belakang harga nyata; saat diubah menjadi sinyal *trading* dengan *spread*, ekuitas langsung turun.

### 1.3 *Backtest Overfitting*, *Multiple Testing Bias*, & Krisis Replikabilitas

Kegagalan ketiga muncul dari cara peneliti mengevaluasi strategi secara berulang pada dataset historis yang sama:
* **Factor Zoo & Ambang Statistik Lebih Ketat:** [Harvey, Liu, & Zhu (2016)](https://doi.org/10.1093/rfs/hhv059) (*Review of Financial Studies*) menunjukkan bahwa akibat eksplorasi ribuan faktor dan *data mining*, standar uji signifikansi konvensional ($t\text{-stat} > 2.0$) tidak lagi memadai dan menghasilkan ratusan penemuan palsu (*false discoveries*); mereka merekomendasikan ambang $t\text{-stat} > 3.0$ untuk penemuan baru.
* **Probability of Backtest Overfitting (PBO) & Deflated Sharpe Ratio (DSR):** [Bailey, Borwein, López de Prado, & Zhu (2014/2017)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253) memformalkan PBO menggunakan *Combinatorially Symmetric Cross-Validation* (CSCV), membuktikan bahwa semakin banyak variasi parameter yang diuji untuk memilih "strategi terbaik" *in-sample*, semakin besar probabilitas strategi tersebut berkinerja negatif *out-of-sample*. Sebagai koreksi, [Bailey & López de Prado (2014)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551) merumuskan **Deflated Sharpe Ratio (DSR)** yang mendiskon Sharpe Ratio terhadap jumlah percobaan (*trials*), *skewness*, dan *kurtosis*.
* **Bukti Empiris 888 Algoritma Quantopian:** Dalam salah satu studi empiris terbesar atas kode *live* komunitas quant, [Wiecki, Campbell, Lent, & Stauth (2016)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2745220) menguji 888 algoritma dan menemukan bahwa Sharpe Ratio *in-sample* hanya menjelaskan kurang dari 2,5% variasi performa *out-of-sample* ($R^2 < 0.025$), dan semakin sering peneliti melakukan iterasi backtest, semakin besar penyimpangan negatifnya saat *out-of-sample*.
* **Kesalahan Struktural Pipeline ML Finansial:** López de Prado merangkum kebocoran halus yang sering lolos dari audit standar, termasuk *cross-validation leakage* (memakai K-Fold standar tanpa *purging* dan *embargo* pada label yang saling tumpang-tindih), *integer differentiation* yang menghapus memori tren jangka panjang, serta ketiadaan pembobotan sampel non-IID.

### 1.4 *Transaction Cost Drag* di Timeframe FX Rendah (M15/H1)

Pasar FX mengenakan biaya transaksi di setiap transaksi melalui *bid-ask spread*, komisi (pada akun ECN/Raw), *slippage* eksekusi, dan *swap/rollover* untuk posisi menginap.

Masalah utama di ML trading bukan hanya biaya itu sendiri, melainkan **ketidaksesuaian fungsi objektif (*loss function mismatch*)**:
* Sebagian besar model klasifikasi dilatih meminimalkan *Binary Cross-Entropy* atau MSE pada arah candle berikutnya—metrik yang menganggap profit +1 pip sama berharganya dengan +20 pip dan mengabaikan biaya masuk/keluar.
* Pada *timeframe* M15, pergerakan rata-rata (*Average True Range* / ATR) pasangan mayor seperti EUR/USD sering hanya beberapa pip hingga belasan pip tergantung sesi. Jika biaya efektif (*spread + slippage* bolak-balik) sebesar 1,2–1,8 pip sementara target rata-rata hanya 6–10 pip, maka biaya transaksi langsung menyedot **12% hingga 30% dari *gross edge*** di setiap transaksi.
* Pada H1 dengan target yang terlalu sempit atau frekuensi transaksi tinggi di luar jam likuiditas puncak (sesi Asia akhir / *rollover*), erosi biaya serupa dengan cepat membalikkan ekspektasi positif tipis menjadi negatif secara konsisten.

### 1.5 Instabilitas *Reinforcement Learning* (RL)

Banyak proyek AI trading di GitHub mempopulerkan *Deep Reinforcement Learning* (seperti PPO, A2C, DQN) dengan asumsi agen dapat belajar *policy* optimal langsung dari kurva ekuitas. Dalam praktik nyata, RL memiliki tingkat kegagalan tinggi karena empat faktor:
1. **Sensitivitas Reproduktif Ekstrem:** [Henderson et al. (2018)](https://arxiv.org/abs/1709.06560) (*"Deep Reinforcement Learning that Matters"*, AAAI) membuktikan bahwa kinerja algoritma RL seperti PPO dan DDPG sangat sensitif terhadap perubahan *random seed*, skala *reward*, dan implementasi *hyperparameter* minor—bahkan pada lingkungan deterministik seperti fisika simulasi, apalagi pada pasar keuangan yang stokastik.
2. **Memorisasi Lintasan (*Trajectory Memorization*):** Berbeda dari *supervised learning* yang mengestimasi distribusi bersyarat pada sampel terpisah, agen RL berinteraksi dengan urutan state historis secara sekuensial dan sangat mudah menghafal lintasan spesifik grafik historis (*overfitting* terhadap satu realisasi sejarah pasar).
3. **Simulation-to-Reality Gap:** Lingkungan simulator gaya OpenAI Gym mengasumsikan likuiditas tak terbatas pada harga OHLC historis, pelebaran *spread* saat berita sering dimodelkan terlalu sederhana, dan posisi eksekusi tidak berdampak pada pasar. Agen RL secara alami akan mengeksploitasi celah simulator tersebut.
4. **Kesenjangan Kinerja Empiris:** Survei sistematis terbaru oleh [Pippas, Ludvig, & Turkay (2024)](https://arxiv.org/abs/2408.10932) (*ACM Computing Surveys* / arXiv:2408.10932, meninjau >160 publikasi) dan [Hoque et al. (2025)](https://arxiv.org/abs/2512.10913) menegaskan bahwa mayoritas studi RL keuangan masih tertahan pada ketidakstabilan non-stasioneritas, variasi *reward* yang tinggi, dan lemahnya replikabilitas di kondisi pasar riil dengan biaya realistis.

---

## 2. Paradigma ML/AI Praktis yang Digunakan untuk Profit: Bukti vs Hype

Tabel berikut merangkum posisi masing-masing paradigma berdasarkan literatur *peer-reviewed*, hasil kompetisi kuantitatif, dan praktik tim quant profesional.

| Paradigma | Tingkat Kematangan di Produksi FX/Liquid | Fungsi Paling Efektif | Kelemahan / Risiko Utama | Verdict Praktisi |
| :--- | :--- | :--- | :--- | :--- |
| **Ridge / Linear Regularized** | **Sangat Tinggi** (fondasi & *benchmark* utama) | *Baseline*, *cross-sectional scoring*, *blending/stacking* | Tidak menangkap interaksi non-linear kompleks tanpa *feature engineering* | **Wajib ada** sebagai pembanding & penstabil ensemble |
| **Tabular GBDT (LightGBM / XGBoost / CatBoost)** | **Sangat Tinggi** (standar industri untuk sinyal terstruktur) | Klasifikasi *meta-label*, prediksi *return* ter-normalisasi, seleksi fitur non-linear | Rentan *overfitting* jika `max_depth` terlalu dalam & tidak ada regularisasi / *purged CV*; lemah ekstrapolasi | **Pilihan utama** untuk data OHLCV + fitur makro/teknikal |
| **Meta-Labeling (López de Prado)** | **Tinggi** (banyak dipakai di sistem *hybrid* rule+ML) | Menyaring *false positive* dari sinyal primer & menentukan *bet size* | Butuh sinyal baru (*orthogonal features*) di tahap sekunder agar memberi *lift* nyata | **Sangat direkomendasikan** untuk strategi FX sistematis |
| **Regime Detection (HMM / Volatility Regimes)** | **Tinggi** (terutama untuk *risk & allocation overlay*) | *Position sizing* dinamis, *volatility targeting*, pengalih strategi (*trend* vs *mean-reversion*) | Rawan *look-ahead bias* bila memakai *smoothed probabilities*; lambat saat transisi mendadak | **Sangat berguna** sebagai modul kontrol risiko & rezim |
| **Reinforcement Learning (FinRL / PPO)** | **Rendah–Sedang** (tinggi di *optimal execution*, rendah di *alpha* arah ritel) | *Optimal execution* (meminimalkan *market impact*), *dynamic portfolio rebalancing* | Varians *seed* tinggi, *trajectory memorization*, sensitif terhadap *reward shaping* | **Hindari** untuk *directional alpha* FX ritel; gunakan *supervised* |
| **Time-Series Transformers & Foundation Models (PatchTST / TimesFM / Kronos)** | **Eksperimental / Riset Awal** | Ekstraksi representasi deret waktu multi-skala, prediksi volatilitas, riset *continual pre-training* | Model umum (*zero-shot*) buruk di data keuangan; risiko *data contamination* & biaya inferensi | **Belum terbukti** mengungguli GBDT ter-regularisasi di FX ritel |
| **LLM & Multi-Agent Sentiment (FinBERT / FinGPT / TradingAgents)** | **Sedang** (khusus *NLP feature extraction*) | Ekstraksi sentimen berita makro/bank sentral menjadi fitur numerik terstruktur | *Look-ahead bias* pada backtest historis, latensi, biaya API, non-determinisme | **Pakai sebagai generator fitur** (NLP → skor), bukan *order router* langsung |

### 2.1 Meta-Labeling (Marcos López de Prado)

Diperkenalkan dalam Bab 3.6 buku *Advances in Financial Machine Learning* (Wiley, 2018) dan dibedah secara matematis oleh peneliti *Hudson & Thames* ([Meta-Labeling: A Toy Example](https://hudsonthames.org/meta-labeling-a-toy-example/); [Does Meta-Labeling Add to Signal Efficacy?](https://hudsonthames.org/does-meta-labeling-add-to-signal-efficacy-triple-barrier-method/)), **Meta-Labeling** memisahkan masalah perdagangan menjadi dua tahap:
1. **Primary Model (Penentu Arah / *Side*):** Dapat berupa aturan kuantitatif sederhana (misalnya *trend breakout*, *carry/momentum*, atau *mean-reversion* berbasis Z-score) yang memiliki *recall* tinggi tetapi *precision* rendah (banyak sinyal palsu).
2. **Secondary Model / Meta-Model (Penyaring & *Bet Sizing*):** Model ML biner (umumnya Random Forest, LightGBM, atau Logistic Regression) yang memprediksi **apakah sinyal dari *primary model* akan menyentuh target profit sebelum *stop-loss*** (`1` = berhasil, `0` = gagal), lalu mengeluarkan probabilitas terkalibrasi $\hat{p} \in [0, 1]$ untuk *position sizing*.

**Bukti Empiris:**
Serangkaian riset *peer-reviewed* di *The Journal of Financial Data Science*—antara lain [Joubert (2022)](https://doi.org/10.3905/jfds.2022.1.098) (*"Meta-Labeling: Theory and Framework"*), Meyer, Joubert, & Alfeus (2022), Meyer, Barziy, & Joubert (2023) tentang kalibrasi probabilitas untuk *sizing*, serta Thumm, Barucca, & Joubert (2023) tentang *Ensemble Meta-Labeling*—menunjukkan bahwa meta-labeling secara konsisten menekan *false positives*, menurunkan *maximum drawdown*, dan meningkatkan Sharpe Ratio dibanding mengeksekusi *primary model* secara membabi buta.

**Batasan Kritis (Praktisi):**
Diskusi praktisi seperti di komunitas QuantConnect mengingatkan bahwa jika *meta-model* hanya diberi fitur yang identik dengan *primary model* tanpa konteks tambahan (misalnya rezim volatilitas, *spread-to-ATR*, sesi likuiditas, atau sentimen makro), peningkatan kinerja akan minimal. Keunggulan meta-labeling muncul ketika *meta-model* mempelajari **kondisi lingkungan kapan strategi primer bekerja vs gagal**.

### 2.2 Tabular GBDT (LightGBM/XGBoost/CatBoost) & Ridge/Linear Models

Salah satu realitas paling konsisten dalam ML modern adalah dominasi model berbasis pohon keputusan (*Gradient Boosted Decision Trees* / GBDT) dan model linear ter-regularisasi pada data tabular berderau:
* **Bukti Empiris Lintas Domain Tabular:** [Grinsztajn, Oyallon, & Varoquaux (NeurIPS 2022)](https://arxiv.org/abs/2207.08815) (*"Why do tree-based models still outperform deep learning on tabular data?"*) serta [Shwartz-Ziv & Armon (2022)](https://arxiv.org/abs/2106.03253) (*"Tabular Data: Deep Learning is Not All You Need"*) membuktikan secara sistematis bahwa GBDT tetap lebih unggul daripada arsitektur *deep learning* pada data tabular berukuran kecil hingga menengah, terutama ketika terdapat fitur non-informatif (*noise*) dan pola pemisahan non-halus (*irregular target functions*).
* **Bukti Empiris di Aset Keuangan & Kompetisi:**
  * [Gu, Kelly, & Xiu (2020)](https://doi.org/10.1093/rfs/hhaa009) (*Review of Financial Studies*, *"Empirical Asset Pricing via Machine Learning"*) menguji beragam algoritma pada data keuangan historis berskala besar dan menyimpulkan bahwa **tree-based models (GBRT/Random Forest) serta neural network dangkal ber-regularisasi** memberikan performa *out-of-sample* tertinggi, sedangkan jaringan yang terlalu dalam justru mengalami *overfitting* dan memburuk.
  * Pada kompetisi peramalan deret waktu terbesar **M5 Forecasting Competition**, solusi berbasis **LightGBM** dengan *cross-learning* mendominasi peringkat teratas mengalahkan arsitektur *deep learning* murni ([Makridakis et al., 2022](https://doi.org/10.1016/j.ijforecast.2021.11.013)).
  * Pada kompetisi sinyal pasar finansial ber-SNR ekstrem rendah seperti **Kaggle Jane Street** dan **Numerai**, praktisi terus menggabungkan **LightGBM/XGBoost** dengan **Ridge/Linear Regression** (sebagai *regularizer* dan *blending baseline*) serta MLP/Autoencoder ber-regularisasi ekstrem untuk *multi-task denoising*.
* **Perspektif Praktisi Hedge Fund:** Publikasi teknis *Man AHL* / *Man Institute* ([The Rise of Machine Learning](https://www.man.com/insights/the-rise-of-machine-learning); [Man Insights](https://www.man.com/insights)) menekankan bahwa dalam *systematic investing*, nilai utama ML bukan berasal dari kompleksitas arsitektur, melainkan dari kombinasi fitur ekonomi yang terukur, *linear/Bayesian/tree baselines* yang stabil, pengendalian *overfitting*, dan disiplin manajemen risiko.

**Mengapa GBDT + Ridge cocok untuk FX:**
* **Ridge ($L_2$):** Hampir mustahil mengalami *overfitting* liar pada jumlah fitur moderat, sangat cepat dilatih ulang dalam skema *walk-forward*, dan berfungsi sebagai jangkar (*anchor*) untuk mendeteksi apakah sinyal fitur memang ada sebelum beralih ke model non-linear.
* **LightGBM / XGBoost / CatBoost:** Menangani interaksi non-linear antar fitur (misalnya momentum $\times$ rezim volatilitas $\times$ sesi pasar) secara alami, tahan terhadap skala fitur yang berbeda, dan mudah dibatasi kompleksitasnya (`max_depth` 3–5, `min_child_samples` tinggi, *L1/L2 regularization*, serta *early stopping*).

### 2.3 Regime Detection (Hidden Markov Models & Volatility Regimes)

Pasar FX secara jelas berganti-ganti antara fase konsolidasi tenang (*low-volatility / range-bound*) dan fase gejolak makro (*high-volatility / trending or crisis*). **Hidden Markov Model (HMM)** memodelkan pasar sebagai rantai Markov ber-state tersembunyi (biasanya 2 atau 3 *regime*) yang menentukan parameter distribusi observasi (seperti *log-return* dan volatilitas terealisasi).

**Bukti Empiris:**
* [Nystrup, Madsen, & Lindström (2018)](https://doi.org/10.1080/14697688.2017.1342857) (*Quantitative Finance*, Vol. 18, No. 1) mendemonstrasikan bagaimana *dynamic portfolio optimization* berbasis deteksi rezim HMM mampu beradaptasi terhadap perubahan rezim pasar dan memperbaiki *risk-adjusted return* dibanding alokasi statis.
* **Volatility Regimes & Time-Series Momentum:** [Moskowitz, Ooi, & Pedersen (2012)](https://doi.org/10.1016/j.jfineco.2011.11.003) (*Journal of Financial Economics*, [SSRN 2089463](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2089463)) menunjukkan di berbagai kelas aset likuid termasuk *currency forwards* (FX) bahwa menskalakan ukuran posisi berbanding terbalik dengan volatilitas terealisasi (*volatility targeting*) secara konsisten menghasilkan Sharpe Ratio lebih baik dan memitigasi risiko ekor (*tail risk*) saat rezim volatilitas tinggi.

**Aturan Kritis Anti-Leakage pada HMM:**
Dalam *backtesting* dan *live trading*, dilarang keras memakai *smoothed state probabilities* (yang dihitung menggunakan keseluruhan jendela masa depan). Sistem wajib hanya menggunakan **filtered probabilities** ($P(S_t \mid Y_{1:t})$) yang dihitung secara kausal hingga bar $t$, serta membatasi jumlah state (2–3 state) agar tidak memecah noise menjadi "rezim semu".

### 2.4 Reinforcement Learning (FinRL/PPO): Realitas Pro & Kontra vs Supervised Learning

Kerangka seperti **FinRL** ([Liu et al., 2020](https://arxiv.org/abs/2011.09607)) dan **FinRL-Meta** ([Liu et al., 2021](https://arxiv.org/abs/2112.06753)) mempopulerkan formulasi trading sebagai *Markov Decision Process* (MDP) dengan algoritma seperti PPO, SAC, dan TD3.

Perbandingan objektif RL vs Supervised Learning di FX:
* **Keunggulan Teoretis RL:** Dapat memasukkan biaya transaksi, posisi *inventory* saat ini, dan metrik risiko (misalnya *differential Sharpe ratio*) langsung ke fungsi *reward* sehingga optimasi terjadi secara sekuensial *end-to-end*.
* **Mengapa Supervised Learning Menang untuk Prediksi Arah FX:**
  1. Meminimalkan *loss* terawasi (*log-loss* atau *Huber loss* pada *triple-barrier* / *volatility-adjusted return*) jauh lebih stabil dan deterministik dibanding gradien kebijakan (*policy gradient*) PPO di lingkungan ber-SNR rendah.
  2. Pada perdagangan satu atau beberapa pasangan FX dengan batas risiko keras (*stop-loss* & *fractional sizing* deterministik), tugas model ML cukup memprediksi probabilitas keberhasilan sinyal—kemudian lapisan *risk/sizing* deterministik mengambil keputusan eksposur secara transparan.
* **Di mana RL benar-benar terpakai di institusi:** Riset dan survei ([Pippas et al., 2024](https://arxiv.org/abs/2408.10932); [Hoque et al., 2025](https://arxiv.org/abs/2512.10913)) menunjukkan RL lebih relevan untuk **optimal order execution** (memecah order institusional besar agar *slippage/market impact* minimal) atau **rebalancing multi-aset** dengan kendala biaya transaksi—bukan sebagai *directional scalper* ritel pada OHLCV FX.

### 2.5 Time-Series Transformers & Foundation Models (PatchTST, TimesFM, Kronos): Bukti vs Hype

Munculnya model fondasi deret waktu (*Time-Series Foundation Models* / TSFMs) memicu gelombang klaim bahwa model *zero-shot* berskala besar dapat langsung meramal pasar keuangan. Literatur akademik terbaru memberikan gambaran yang jauh lebih bernuansa:

1. **Skeptisisme terhadap Transformer Deret Waktu Umum:** [Zeng, Chen, Zhang, & Xu (AAAI 2023)](https://arxiv.org/abs/2205.13504) (*"Are Transformers Effective for Time Series Forecasting?"*) mengguncang komunitas ML dengan membuktikan bahwa model linear sederhana (**DLinear**) mampu menyamai atau mengalahkan berbagai arsitektur Transformer deret waktu rumit pada mayoritas *benchmark* standar.
2. **PatchTST:** [Nie et al. (ICLR 2023)](https://arxiv.org/abs/2211.14730) (*"A Time Series is Worth 64 Words"*) memperbaiki performa Transformer dengan membagi deret waktu menjadi *sub-series patches* dan mempertahankan *channel independence*. Di keuangan, *patching* membantu merangkum pola lokal, namun tetap bukan pengganti instan fitur makro/mikrostruktur bila diuji pada *net returns* setelah biaya.
3. **TimesFM pada Data Keuangan (Zero-Shot Gagal, Butuh Fine-Tuning):** **TimesFM** dari Google Research ([Das et al., ICML 2024](https://arxiv.org/abs/2310.10688)) sangat kuat pada data energi, trafik, dan cuaca. Namun studi khusus *"Financial Fine-Tuning a Large Time Series Model"* ([arXiv:2412.09880](https://arxiv.org/abs/2412.09880)) mendokumentasikan bahwa penggunaan *zero-shot* TimesFM langsung pada instrumen keuangan menghasilkan kinerja buruk ($R^2$ negatif/lemah); dibutuhkan *continual pre-training* pada ratusan juta titik data keuangan agar hasilnya membaik pada simulasi trading.
4. **Kronos (arXiv:2508.02739):** Diperkenalkan oleh Shi et al. (2025, Universitas Tsinghua, [arXiv:2508.02739](https://arxiv.org/abs/2508.02739)), **Kronos** adalah *foundation model* khusus pasar keuangan yang mendiskretisasi data *candlestick* (OHLCV / K-line) melalui tokenizer khusus dan dilatih secara *autoregressive* pada lebih dari **12 miliar K-line dari 45+ bursa global**. Secara benchmark, Kronos mengungguli TSFM umum dalam *RankIC* dan prediksi volatilitas.

**Evaluasi Realistis (Bukti vs Hype):**
Kronos adalah terobosan riset yang valid untuk representasi K-line, **namun belum otomatis menjadi strategi FX ritel yang siap pakai**. Model fondasi berukuran besar membawa tantangan beban komputasi (GPU/VRAM), kesulitan mengintegrasikan aturan mikrostruktur broker spesifik (*spread* variabel, *swap*, jadwal berita makro lokal), serta perlunya validasi ketat terhadap *transaction costs* dan *regime shifts* sebelum dipercaya memegang modal riil.

### 2.6 LLM & Multi-Agent News/Sentiment Fusion (FinBERT, FinGPT, TradingAgents, Macro Alpha)

Ekstraksi sinyal dari teks berita, pidato bank sentral (FOMC, ECB, BoJ), dan rilis makroekonomi merupakan area di mana NLP/LLM memberi nilai tambah nyata yang tidak tersedia pada grafik harga murni:
* **FinBERT ([Araci, 2019](https://arxiv.org/abs/1908.10063)) & FinGPT ([Yang, Liu, & Wang, 2023](https://arxiv.org/abs/2306.06031)):** Model bahasa domain keuangan jauh lebih akurat dalam menangkap nuansa *hawkish/dovish* atau sentimen pasar dibanding model NLP umum.
* **Daya Prediksi LLM pada Berita:** [Lopez-Lira & Tang (2023)](https://arxiv.org/abs/2304.07619) menunjukkan korelasi positif antara skor sentimen berita berbasis LLM dengan pergerakan jangka pendek pasar saham.
* **Penerapan di FX & Makro (*Macro Alpha*):** Studi *"Interpretable Machine Learning for Macro Alpha: A News Sentiment Case Study"* ([Zhang, 2025, arXiv:2505.16136](https://arxiv.org/abs/2505.16136)) membangun indeks sentimen makro dari basis data berita global (GDELT) menggunakan **FinBERT**, lalu menggabungkannya dengan **XGBoost** dan analisis **SHAP** untuk memprediksi *return* pada pasar mata uang (FX) dan obligasi pemerintah (*Treasury futures*). Pendekatan *NLP-as-feature-extractor → Tabular GBDT* ini sangat selaras dengan praktik quant modern.
* **Multi-Agent Debate (*TradingAgents*):** [Xiao et al. (2024, arXiv:2412.20138)](https://arxiv.org/abs/2412.20138) merancang kerangka *multi-agent* (Analis Teknikal, Analis Berita/Makro, Peneliti *Bull vs Bear*, Trader, dan *Risk Manager*) untuk meniru komite investasi institusional.

**Bahaya Kritis yang Sering Disembunyikan Hype LLM:**
1. **Look-Ahead Bias & Memorization:** [Glasserman & Lin (2023, arXiv:2309.17322)](https://arxiv.org/abs/2309.17322) membuktikan bahwa saat *frontier LLM* (seperti GPT) diuji *backtest* pada berita historis dari periode pra-pelatihannya, model bisa "mengingat" kejadian pasar yang sudah terjadi (*look-ahead bias*) atau bias reputasi entitas (*distraction effect*). Karena itu, hasil *backtest* LLM pada data historis sebelum tanggal *knowledge cutoff* tidak dapat dipercaya mentah-mentah tanpa anonimisasi ketat atau pengujian murni *forward/live*.
2. **Latensi, Biaya API, & Non-Determinisme:** *Multi-agent debate* seperti *TradingAgents* memakan puluhan panggilan LLM per keputusan (lambat dan mahal untuk *timeframe* pendek), serta menghasilkan keluaran yang sulit direproduksi 100% dalam audit *backtest*.

---

## 3. Feature Engineering & Target Formulation di Pasar FX

Dalam ML kuantitatif, kualitas formulasi target dan *feature engineering* hampir selalu menentukan nasib model jauh melebihi pilihan algoritma antara XGBoost, LightGBM, atau CatBoost.

### 3.1 Triple-Barrier Labeling & Pembobotan Sampel Non-IID

Penggunaan target *fixed-time horizon* ("apakah harga naik 4 jam lagi?") gagal menangkap dinamika risiko nyata: sebuah posisi bisa menyentuh *stop-loss* terlebih dahulu di jam ke-2 lalu berbalik naik di jam ke-4, sehingga label positifnya menyesatkan.

**Triple-Barrier Method** ([López de Prado, 2018](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3031282)) menetapkan tiga pembatas sejak waktu entri $t_0$:
1. **Upper Barrier (Take Profit):** Harga menyentuh $+k_{\text{tp}} \cdot \sigma_{t_0}$ terlebih dahulu $\rightarrow$ label `+1` (atau `1` untuk *meta-labeling*).
2. **Lower Barrier (Stop Loss):** Harga menyentuh $-k_{\text{sl}} \cdot \sigma_{t_0}$ terlebih dahulu $\rightarrow$ label `-1` (atau `0` untuk *meta-labeling*).
3. **Vertical Barrier (Time-Out):** Jika hingga batas waktu maksimum $T_{\max}$ (misal $N$ bar) kedua batas horizontal belum tersentuh $\rightarrow$ ditutup berdasarkan tanda *return* saat kedaluwarsa atau diberi label `0` (*timeout*).

**Poin Teknis Penting di FX:**
* Nilai $\sigma_{t_0}$ harus dihitung secara kausal (misalnya EWMA volatilitas atau ATR pada $t_0$), bukan standar deviasi keseluruhan dataset.
* Karena jendela label antar bar yang berdekatan saling tumpang-tindih di waktu yang sama (*concurrency*), observasi tidak lagi *i.i.d.*. López de Prado menyarankan menghitung **sample uniqueness** (*average uniqueness* $u_i$) untuk membobot ulang sampel saat pelatihan dan membatasi jumlah sampel berlebih agar pohon keputusan tidak *overfit* pada satu peristiwa volatil tunggal.

### 3.2 Volatility-Adjusted Targets (Target Ter-skala Volatilitas)

Target harga atau *return* mentah (dalam pip atau persen tetap) bermasalah karena gerak 30 pip di EUR/USD saat rezim volatilitas tinggi (misal suku bunga agresif / krisis) ekuivalen dengan gerak 8–10 pip di rezim sepi.

Untuk menstabilkan distribusi target lintas rezim:
* Untuk klasifikasi: gunakan batas *triple-barrier* yang proporsional terhadap ATR atau EWMA $\sigma_t$, serta perhitungkan *cost buffer* ($c$, yaitu *spread + slippage*) pada batas TP/SL agar label positif benar-benar mencerminkan profit bersih setelah biaya.
* Untuk regresi: gunakan *volatility-standardized forward return*:
  $$y_t = \frac{r_{t \to t+h}}{\sigma_t}$$
  di mana $\sigma_t$ adalah estimasi volatilitas kausal sebelum $t$. Pendekatan ini menormalisasi *heteroskedasticity* di pasar FX dan sejalan dengan temuan *volatility scaling* dalam [Moskowitz, Ooi, & Pedersen (2012)](https://doi.org/10.1016/j.jfineco.2011.11.003).

### 3.3 Fractional Differentiation (FracDiff) untuk Fitur Berbasis Harga

Harga FX mentah bersifat non-stasioner (memiliki *unit root*), sehingga pohon keputusan maupun regresi linear tidak mampu menggeneralisasi level harga absolut (misalnya EUR/USD di 1.05 vs 1.20). Sebaliknya, *integer differencing* standar ($d = 1$, yaitu *log-return* 1-bar) membuat data stasioner namun menghapus seluruh memori tren dan level *support/resistance* jangka menengah.

**Fixed-Window Fractional Differentiation (FracDiff)** ([López de Prado, 2018](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3031282)) mencari orde diferensiasi pecahan minimum $d^* \in (0, 1)$ (biasanya sekitar $0.2 - 0.5$ pada data H4/D1) yang baru saja lolos uji stasioneritas (*Augmented Dickey-Fuller* / ADF test, $p < 0.05$). Dengan demikian, fitur tetap **stasioner** secara statistik sekaligus mempertahankan **korelasi memori maksimal** dengan struktur tren harga historis.

### 3.4 Fitur Mikrostruktur, Sesi, Likuiditas, & Spread-to-ATR

Pasar FX beroperasi 24 jam selama 5 hari kerja, tetapi likuiditas dan karakter pergerakan harganya sangat bergantung pada sesi geografis:
* **Struktur Likuiditas Global:** Berdasarkan [BIS Triennial Central Bank Survey 2025](https://www.bis.org/statistics/rpfx25.htm), perdagangan FX global terkonsentrasi secara masif di **London** dan **New York**; jendela *overlap* London–New York menjadi puncak likuiditas, *spread* terketat, dan reaksi arus modal institusional serta rilis data makro AS/Zona Euro. Sebaliknya, sesi transisi penutupan New York menuju pembukaan Sydney/Asia (*rollover window*, sekitar 21:00–23:00 UTC) memiliki likuiditas dangkal dan pelebaran *spread* ekstrem.
* **Fitur Kunci Khusus FX yang Bernilai Tinggi untuk Model ML:**
  1. **Spread-to-ATR Ratio (`spread / ATR`):** Mengukur rasio biaya masuk langsung terhadap ruang gerak pasar saat ini. Ketika rasio ini melonjak (misal di atas persentil ke-80 atau saat *rollover*), *meta-model* atau filter keras harus menolak entry karena *expected net edge* negatif.
  2. **Session & Cyclical Time Encoding:** *Sin/Cos encoding* jam UTC dan penanda sesi (`is_london`, `is_ny`, `is_london_ny_overlap`, `is_rollover_window`) untuk membedakan perilaku *breakout* di London vs *mean-reversion* di sesi Asia.
  3. **Volatility Regime & Estimators:** Rasio volatilitas jangka pendek terhadap jangka panjang ($\text{ATR}_{\text{fast}} / \text{ATR}_{\text{slow}}$), persentil volatilitas bergulir (*rolling percentile rank*), serta estimator rentang *high-low* (Parkinson / Garman-Klass) yang lebih efisien menangkap volatilitas intrabar dibanding *close-to-close return*.
  4. **Cross-Pair & Macro Context Features:** Kekuatan relatif indeks USD (atau *cross-rates* seperti EUR/GBP, USD/JPY sebagai konfirmasi apakah gerak EUR/USD didorong oleh USD atau EUR), jarak waktu (*hours to/since*) rilis kalender makro berdampak tinggi (NFP, CPI, keputusan suku bunga), serta probabilitas *filtered regime* dari HMM.

### 3.5 Pemilihan Timeframe di FX: M15/H1 vs H4/D1

Tabel berikut merangkum *trade-off* kuantitatif pemilihan *timeframe* untuk sistem ML FX dengan biaya ritel standar:

| Dimensi Evaluasi | M15 (Intraday Cepat) | H1 (Intraday Menengah) | H4 / D1 (Swing / Makro-Intraday) |
| :--- | :--- | :--- | :--- |
| **Jumlah Sampel ($N$) per 5 Tahun** | Sangat besar (~120.000+ bar) | Besar (~30.000+ bar) | Sedang–Kecil (~7.500 bar di H4; ~1.300 bar di D1) |
| **Rasio *Signal-to-Noise* (SNR)** | **Sangat Rendah** (didominasi derau mikrostuktur & *stop run*) | **Sedang-Rendah** (membaik saat sesi London/NY) | **Lebih Tinggi** (mencerminkan arus makro & tren terstruktur) |
| **Dampak *Spread Drag* Ritel** | **Mematikan** (1,2–2 pip bisa memakan 15%–30%+ dari target TP) | **Signifikan** (harus pilih *setup* selektif dengan *hold* multi-jam) | **Kecil/Terkendali** (1,5 pip pada target 60–150 pip hanya ~1%–2,5%) |
| **Perilaku *FracDiff* ($d^*$)** | Mendekati $1$ (seri mirip *random walk*, memori rendah) | Menengah | $d^*$ lebih rendah (memori struktural lebih terjaga) |
| **Sensitivitas Latensi & Slippage** | Sangat tinggi (butuh eksekusi cepat & spread ECN tipis) | Sedang | Rendah (eksekusi berbasis penutupan bar H4/D1 jauh lebih toleran) |
| **Tantangan Utama** | *Overfitting* derau & kehabisan modal karena biaya transaksi | Pencampuran pola antar sesi jika tidak difilter sesi | Ukuran sampel $N$ terbatas (risiko *overfitting* di D1 jika fitur terlalu banyak; perlu regularisasi ketat / *cross-pair pooling*) |

**Rekomendasi Praktis untuk Sistem AI FX Berbasis Python:**
1. **Prioritaskan H4 sebagai titik keseimbangan utama (*sweet spot*) dan H1 secara selektif (hanya sesi London–NY + filter *spread-to-ATR*).** Pada H4, derau mikrostruktur jauh lebih tenang, biaya spread ritel standar tidak langsung membunuh ekspektasi positif, dan *execution timing* jauh lebih tahan terhadap latensi jaringan atau jembatan eksekusi.
2. **Untuk mengatasi jumlah sampel ($N$) yang lebih kecil di H4/D1:** Jangan melatih model kompleks berparameter ribuan per satu pasangan mata uang secara terpisah. Gunakan **model ter-regularisasi ketat** (Ridge + LightGBM dangkal dengan fitur inti terbatas, misalnya 10–25 fitur bernilai ekonomi jelas) atau terapkan **cross-pair pooling** (melatih satu model bersama lintas beberapa *major pairs* dengan fitur ter-normalisasi volatilitas seperti Z-score dan `return / ATR`, mirip prinsip *cross-learning* di M5).
3. **Hindari M15 (apalagi M1/M5) kecuali memiliki akses biaya institusional/ECN ultra-tipis dan infrastruktur *low-latency*.** Pada kondisi *spread* standar ritel, M15 hampir selalu menjadi perangkap biaya transaksi.

---

## Daftar Pustaka & Sumber Terverifikasi

1. **Araci, D. T. (2019).** *FinBERT: Financial Sentiment Analysis with Pre-trained Language Models*. arXiv:1908.10063. [https://arxiv.org/abs/1908.10063](https://arxiv.org/abs/1908.10063)
2. **Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2014/2017).** *The Probability of Backtest Overfitting*. Journal of Computational Finance, 20(4), 39–69. SSRN 2326253. [https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2326253)
3. **Bailey, D. H., & López de Prado, M. (2014).** *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting, and Non-Normality*. SSRN 2460551. [https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2460551)
4. **Bank for International Settlements (BIS).** *Triennial Central Bank Survey of Foreign Exchange and OTC Derivatives Markets*: Rilis 2022 ([https://www.bis.org/statistics/rpfx22.htm](https://www.bis.org/statistics/rpfx22.htm)), Rilis 2025 ([https://www.bis.org/statistics/rpfx25.htm](https://www.bis.org/statistics/rpfx25.htm)).
5. **Chaboud, A. P., Chiquoine, B., Hjalmarsson, E., & Vega, C. (2014).** *Rise of the Machines: Algorithmic Trading in the Foreign Exchange Market*. The Journal of Finance, 69(5), 2045–2084. Federal Reserve Working Paper: [https://www.federalreserve.gov/pubs/ifdp/2009/980/ifdp980.pdf](https://www.federalreserve.gov/pubs/ifdp/2009/980/ifdp980.pdf)
6. **Das, A., Kong, W., Sen, R., & Zhou, Y. (2024).** *A decoder-only foundation model for time-series forecasting (TimesFM)*. arXiv:2310.10688. [https://arxiv.org/abs/2310.10688](https://arxiv.org/abs/2310.10688)
7. **ESMA & FCA (Regulatory Retail CFD/FX Loss Disclosures).** ESMA Product Intervention FAQ ([https://www.esma.europa.eu/sites/default/files/library/esma71-98-125_faq_esmas_product_intervention_measures.pdf](https://www.esma.europa.eu/sites/default/files/library/esma71-98-125_faq_esmas_product_intervention_measures.pdf)); FCA Statement ([https://www.fca.org.uk/news/statements/fca-statement-esma-temporary-product-intervention-retail-cfd-binary-options](https://www.fca.org.uk/news/statements/fca-statement-esma-temporary-product-intervention-retail-cfd-binary-options)).
8. **Financial Fine-Tuning a Large Time Series Model (2024).** arXiv:2412.09880. [https://arxiv.org/abs/2412.09880](https://arxiv.org/abs/2412.09880)
9. **Glasserman, P., & Lin, C. (2023).** *Assessing Look-Ahead Bias in Stock Return Predictions Generated By GPT Sentiment Analysis*. arXiv:2309.17322. [https://arxiv.org/abs/2309.17322](https://arxiv.org/abs/2309.17322)
10. **Grinsztajn, L., Oyallon, E., & Varoquaux, G. (2022).** *Why do tree-based models still outperform deep learning on tabular data?* NeurIPS 2022. arXiv:2207.08815. [https://arxiv.org/abs/2207.08815](https://arxiv.org/abs/2207.08815)
11. **Gu, S., Kelly, B., & Xiu, D. (2020).** *Empirical Asset Pricing via Machine Learning*. The Review of Financial Studies. DOI: [https://doi.org/10.1093/rfs/hhaa009](https://doi.org/10.1093/rfs/hhaa009)
12. **Harvey, C. R., Liu, Y., & Zhu, H. (2016).** *...and the Cross-Section of Expected Returns*. The Review of Financial Studies, 29(1), 5–68. DOI: [https://doi.org/10.1093/rfs/hhv059](https://doi.org/10.1093/rfs/hhv059)
13. **Henderson, P., Islam, R., Bachman, P., Pineau, J., Precup, D., & Meger, D. (2018).** *Deep Reinforcement Learning that Matters*. AAAI. arXiv:1709.06560. [https://arxiv.org/abs/1709.06560](https://arxiv.org/abs/1709.06560)
14. **Hoque, et al. (2025).** *Reinforcement Learning in Financial Decision Making: A Systematic Review of Performance, Challenges, and Implementation Strategies*. arXiv:2512.10913. [https://arxiv.org/abs/2512.10913](https://arxiv.org/abs/2512.10913)
15. **Hudson & Thames (Meta-Labeling Research & Guides).** [Meta-Labeling: A Toy Example](https://hudsonthames.org/meta-labeling-a-toy-example/); [Does Meta-Labeling Add to Signal Efficacy?](https://hudsonthames.org/does-meta-labeling-add-to-signal-efficacy-triple-barrier-method/)
16. **Liu, X.-Y., Yang, H., Chen, Q., Zhang, R., Yang, L., Xiao, B., & Wang, C. D. (2020/2021).** *FinRL: A Deep Reinforcement Learning Library for Automated Stock Trading in Quantitative Finance* ([https://arxiv.org/abs/2011.09607](https://arxiv.org/abs/2011.09607)); *FinRL-Meta* ([https://arxiv.org/abs/2112.06753](https://arxiv.org/abs/2112.06753)).
17. **López de Prado, M. (2018).** *Advances in Financial Machine Learning* (Wiley); *The 10 Reasons Most Machine Learning Funds Fail*, The Journal of Portfolio Management, 44(6), 120–133 (early draft SSRN 3031282: [https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3031282](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3031282)).
18. **Lopez-Lira, A., & Tang, Y. (2023).** *Can ChatGPT Forecast Stock Price Movements? Return Predictability and Large Language Models*. arXiv:2304.07619. [https://arxiv.org/abs/2304.07619](https://arxiv.org/abs/2304.07619)
19. **Makridakis, S., Spiliotis, E., & Assimakopoulos, V. (2022).** *M5 accuracy competition: Results, findings, and conclusions*. International Journal of Forecasting. DOI: [https://doi.org/10.1016/j.ijforecast.2021.11.013](https://doi.org/10.1016/j.ijforecast.2021.11.013)
20. **Man Group / Man Institute (Practitioner Research).** [The Rise of Machine Learning](https://www.man.com/insights/the-rise-of-machine-learning); [Man Insights](https://www.man.com/insights); [Oxford-Man Institute](https://oxford-man.ox.ac.uk/).
21. **Moskowitz, T. J., Ooi, Y. H., & Pedersen, L. H. (2012).** *Time Series Momentum*. Journal of Financial Economics, 104(2), 228–250. DOI: [https://doi.org/10.1016/j.jfineco.2011.11.003](https://doi.org/10.1016/j.jfineco.2011.11.003) / [SSRN 2089463](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2089463).
22. **Neely, C. J., Weller, P. A., & Ulrich, J. M. (2009).** *The Adaptive Markets Hypothesis: Evidence from the Foreign Exchange Market*. Journal of Financial and Quantitative Analysis. DOI: [https://doi.org/10.1017/S0022109009090103](https://doi.org/10.1017/S0022109009090103) / [St. Louis Fed PDF](https://research.stlouisfed.org/wp/2006/2006-046.pdf).
23. **Nie, Y., Nguyen, N. H., Sinthong, P., & Kalagnanam, J. (2023).** *A Time Series is Worth 64 Words: Long-term Forecasting with Transformers (PatchTST)*. ICLR 2023. arXiv:2211.14730. [https://arxiv.org/abs/2211.14730](https://arxiv.org/abs/2211.14730)
24. **Nystrup, P., Madsen, H., & Lindström, E. (2018).** *Dynamic portfolio optimization across hidden market regimes*. Quantitative Finance, 18(1), 83–95. DOI: [https://doi.org/10.1080/14697688.2017.1342857](https://doi.org/10.1080/14697688.2017.1342857).
25. **Pippas, N., Ludvig, E. A., & Turkay, C. (2024).** *The Evolution of Reinforcement Learning in Quantitative Finance: A Survey*. ACM Computing Surveys / arXiv:2408.10932. [https://arxiv.org/abs/2408.10932](https://arxiv.org/abs/2408.10932)
26. **Shi, Y., Fu, Z., Chen, S., Zhao, B., Xu, W., Zhang, C., & Li, J. (2025).** *Kronos: A Foundation Model for the Language of Financial Markets*. arXiv:2508.02739. [https://arxiv.org/abs/2508.02739](https://arxiv.org/abs/2508.02739)
27. **Shwartz-Ziv, R., & Armon, A. (2022).** *Tabular Data: Deep Learning is Not All You Need*. arXiv:2106.03253. [https://arxiv.org/abs/2106.03253](https://arxiv.org/abs/2106.03253)
28. **Wiecki, T., Campbell, A., Lent, J., & Stauth, J. (2016).** *All that Glitters Is Not Gold: Comparing Backtest and Out-of-Sample Performance on a Large Cohort of Trading Algorithms*. SSRN 2745220. [https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2745220](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2745220)
29. **Xiao, Y., et al. (2024).** *TradingAgents: Multi-Agents LLM Financial Trading Framework*. arXiv:2412.20138. [https://arxiv.org/abs/2412.20138](https://arxiv.org/abs/2412.20138)
30. **Yang, H., Liu, X.-Y., & Wang, C. D. (2023).** *FinGPT: Open-Source Financial Large Language Models*. arXiv:2306.06031. [https://arxiv.org/abs/2306.06031](https://arxiv.org/abs/2306.06031)
31. **Zeng, A., Chen, M., Zhang, L., & Xu, Q. (2023).** *Are Transformers Effective for Time Series Forecasting?* AAAI 2023. arXiv:2205.13504. [https://arxiv.org/abs/2205.13504](https://arxiv.org/abs/2205.13504)
32. **Zhang, Y. (2025).** *Interpretable Machine Learning for Macro Alpha: A News Sentiment Case Study*. arXiv:2505.16136. [https://arxiv.org/abs/2505.16136](https://arxiv.org/abs/2505.16136)
