# Riset Validasi Strategi AI, Pemodelan Eksekusi FX, dan Rekayasa Risiko Operasional

> **Status historis per 3 Desember 2026.** Dokumen ini berasal dari riset forex Plan v2.1/PRD v1.1. Spesifikasi aktif mencakup tiga pasar pada [Plan v3.0](../PLAN_AI_TRADING_ARTHUR.md), [PRD v2.0](../PRD_AI_TRADING_ARTHUR.md) dan [keputusan pengganti](../docs/agent/DECISIONS.md). Angka risiko, pasangan, gate dan klaim verifikasi pada teks berikut merupakan konteks penelitian lama. Sebelum dipakai dalam implementasi, cocokkan isi sumber primer, tanggal serta cakupannya dengan [SOURCES](../docs/agent/SOURCES.md).

Dokumen ini merangkum standar praktik industri *quantitative trading* dan rekayasa sistem *algorithmic trading* dalam tiga pilar utama: **(1) protokol validasi *backtest* modern dan mitigasi *overfitting***, **(2) pemodelan eksekusi dan biaya realistis di pasar Foreign Exchange (FX)**, serta **(3) manajemen risiko modal dan rekayasa keandalan operasional (*operational engineering*)**. Seluruh prinsip di bawah disarikan dari literatur akademik terverifikasi, dokumentasi *framework* produksi (*QuantConnect LEAN*, *NautilusTrader*, *skfolio*, *Freqtrade*), dokumen regulasi/industri (*SEC*, *FIA*, *BIS*), serta praktik manajer portofolio sistematis.

---

## Ringkasan Eksekutif

Dalam *algorithmic trading* berbasis *machine learning* (ML) maupun aturan sistematis, **keberhasilan *backtest* bukan bukti adanya *alpha***—melainkan sering kali artefak dari *selection bias*, *data leakage*, dan asumsi eksekusi yang terlalu optimistis. Tim *quant* yang serius memisahkan riset dari produksi menggunakan empat garis pertahanan:

1. **Validasi Statistik Anti-Overfitting:** Mengganti *in-sample optimization* tunggal atau *K-fold* standar dengan *Walk-Forward Optimization* (WFO), *Purged & Embargoed K-Fold*, *Combinatorial Purged Cross-Validation* (CPCV), serta audit statistik ganda melalui *Probability of Backtest Overfitting* (PBO), *Deflated Sharpe Ratio* (DSR), dan uji *bootstrap* non-parametrik (*White's Reality Check* / *Hansen SPA*) di atas *strict out-of-sample* (*holdout*) yang benar-benar tersegel.
2. **Simulasi Mikrostruktur FX Realistis:** Menghindari *mid-price backtesting* dengan menggunakan kuotasi *Bid/Ask* historis, memodelkan *intrabar SL/TP path ambiguity* secara pesimistis atau memakai resolusi sub-bar, memasukkan *slippage* berbasis *spread*/volatilitas (bukan volume semu), menghitung *swap/triple-swap rollover* Rabu pukul 17:00 waktu New York, dan melakukan *stress-test* biaya 2x–3x beserta skenario *liquidity gap* berita makro.
3. **Alokasi Modal Konservatif & Proteksi *Drawdown*:** Menghindari *Full Kelly* karena tingginya *estimation risk* pada parameter probabilitas dan *payoff*; mengadopsi *Fractional Kelly* (mis. *Half-Kelly* atau lebih rendah) maupun *volatility targeting* yang dipadukan dengan *High-Water Mark* (HWM) *drawdown circuit breaker*.
4. **Rekayasa Operasional (*Fail-Closed*):** Menjalankan *pre-trade risk checks*, *kill-switch* berlapis, deteksi *stale feed*, *write-ahead logging* (WAL) / *idempotency* untuk *crash recovery*, rekonsiliasi posisi berkala dengan broker, serta pemantauan *paper-to-live divergence* secara sekuensial (*CUSUM* dan *SPRT*).

---

## Bagian 1: Protokol Validasi Backtest Modern & Anti-Overfitting

Dalam data deret waktu finansial (*financial time series*), asumsi standar *machine learning* bahwa observasi bersifat *independent and identically distributed* (i.i.d.) tidak berlaku. Adanya autokorelasi, *volatility clustering*, rezim makro yang berubah (*non-stationarity*), dan label multi-periode menyebabkan kebocoran informasi (*data leakage*) dan *overfitting* masif bila peneliti memakai *K-fold cross-validation* konvensional.

### 1.1 Mengapa Uji Statistik Konvensional Gagal (*Multiple Testing Problem*)

Ketika peneliti menguji ratusan hingga jutaan kombinasi parameter, fitur, atau arsitektur model di dataset historis yang sama, model terbaik hampir pasti tampak mengesankan hanya karena keberuntungan statistik (*selection bias* / *data snooping*).

* **Temuan Harvey, Liu, & Zhu (2016):** Dalam makalah *"...and the Cross-Section of Expected Returns"* (*The Review of Financial Studies*, Vol. 29, Issue 1; NBER Working Paper w20592; [DOI: 10.1093/rfs/hhv059](https://doi.org/10.1093/rfs/hhv059)), para penulis mendokumentasikan sedikitnya 316 faktor lintas-seksi yang dipublikasikan dalam literatur keuangan dan menunjukkan bahwa ambang batas klasik $t\text{-statistic} > 2.0$ ($p < 0.05$) tidak lagi valid di tengah maraknya *data mining*. Mereka menyimpulkan bahwa faktor atau sinyal baru harus melewati ambang $t\text{-statistic} > 3.0$ (atau lebih tinggi dengan penyesuaian *multiple testing*) untuk meminimalkan *false discoveries*.
* **Implikasi untuk AI Trading:** Jika sebuah *pipeline* ML mencoba 500 konfigurasi *hyperparameter* dan *feature set* lalu hanya menampilkan kurva ekuitas terbaik, nilai Sharpe dan $t\text{-statistic}$ mentah tidak bermakna tanpa koreksi jumlah percobaan (*number of trials*).

### 1.2 Perbandingan Protokol Validasi Utama

| Metode | Mekanisme Inti | Keunggulan | Kelemahan / Batasan | Referensi Utama |
| :--- | :--- | :--- | :--- | :--- |
| **Walk-Forward Optimization (WFO)** | Menggeser jendela *In-Sample* (IS) dan *Out-of-Sample* (OOS) secara kronologis (*rolling* atau *anchored*), lalu merangkai seluruh segmen OOS menjadi satu kurva historis. | Mensimulasikan alur *re-training* berkala di dunia nyata; menjaga kausalitas waktu secara ketat. | Hanya menghasilkan **satu** jalur historis OOS (*single path*), sehingga tetap rentan terhadap *selection bias* jika peneliti berulang kali memodifikasi arsitektur berdasarkan hasil OOS gabungan. | Robert Pardo, *The Evaluation and Optimization of Trading Strategies* (Wiley, 2008) |
| **Purged & Embargoed K-Fold** | Membagi data menjadi $K$ lipatan berurutan; menghapus (*purging*) sampel latih yang rentang waktunya tumpang tindih dengan label di set uji, serta memberi jeda (*embargo*) setelah set uji. | Mencegah *data leakage* akibat label yang membentang multi-bar (mis. *triple-barrier labeling*) dan fitur *lagged* yang berautokorelasi. | Tetap hanya memvalidasi model pada satu set partisi $K$-lipatan; belum mengkuantifikasi distribusi jalur *backtest* secara penuh. | Marcos López de Prado, *Advances in Financial Machine Learning* (Wiley, 2018, ISBN 978-1-119-48208-6) |
| **Combinatorial Purged Cross-Validation (CPCV)** | Membagi data menjadi $S$ blok dan menguji seluruh kombinasi $\binom{S}{k}$ blok uji (dengan *purging* dan *embargoing*), lalu merekonstruksi $\phi$ jalur *backtest* OOS yang lengkap. | Menghasilkan **distribusi** *Sharpe ratio* dan *drawdown* OOS (bukan satu titik estimasi), sehingga mengurangi varians evaluasi dan mengungkap ketahanan rezim. | Biaya komputasi meningkat kombinatorial terhadap $S$ dan $k$; berpotensi membocorkan pola jangka sangat panjang jika *embargo* terlalu pendek. | López de Prado (2018); implementasi *open-source* (BSD-3) di [`skfolio.model_selection.CombinatorialPurgedCV`](https://skfolio.org/generated/skfolio.model_selection.CombinatorialPurgedCV.html) serta pustaka berlisensi komersial [`mlfinlab`](https://github.com/hudson-and-thames/mlfinlab) |
| **Probability of Backtest Overfitting (PBO) / CSCV** | Menggunakan *Combinatorially Symmetric Cross-Validation* (CSCV) atas matriks hasil $N$ varian strategi pada $S$ blok untuk mengukur proporsi partisi di mana pemenang IS jatuh di bawah median OOS. | Non-parametrik, *model-free*, dan secara langsung mengukur risiko *selection bias* saat memilih strategi terbaik dari $N$ kandidat. | Membutuhkan seluruh riwayat percobaan ($N$ varian) dicatat tanpa penyaringan awal agar skor PBO tidak bias. | Bailey, Borwein, López de Prado, & Zhu (2016/2017), *Journal of Computational Finance*, [DOI: 10.21314/JCF.2016.322](https://doi.org/10.21314/JCF.2016.322) / [SSRN 2326253](https://ssrn.com/abstract=2326253) / [PDF](http://www.davidhbailey.com/dhbpapers/backtest-prob.pdf) |
| **Deflated Sharpe Ratio (DSR)** | Perluasan *Probabilistic Sharpe Ratio* (PSR) yang menaikkan standar nol (*benchmark hurdle*) sesuai estimasi jumlah percobaan independen ($N$), panjang sampel, serta *skewness* dan *kurtosis* return. | Menghukum simultan efek *multiple testing* dan *fat tails* / *negative skewness* yang sering menyamarkan risiko strategi *mean-reversion* atau *martingale*. | Bergantung pada estimasi akurat jumlah percobaan efektif ($N$) dan varians Sharpe di antara kandidat strategi. | Bailey & López de Prado (2014), *Journal of Portfolio Management*, Vol. 40, No. 5, [SSRN 2460551](https://ssrn.com/abstract=2460551) |
| **White's Reality Check & Hansen SPA** | Uji hipotesis gabungan menggunakan *stationary bootstrap* atas $L$ model kandidat terhadap *benchmark* untuk menguji apakah performa model terbaik bisa muncul murni dari keberuntungan. | Menjaga struktur ketergantungan deret waktu (*autocorrelation* & *volatility clustering*) melalui resampling blok acak (*stationary bootstrap*). | *White's Reality Check* terlalu konservatif dan sensitif terhadap hadirnya model-model buruk (*irrelevant alternatives*); diperbaiki oleh *studentized test* & distribusi nol adaptif pada *Hansen SPA*. | White (2000), *Econometrica*, [DOI: 10.1111/1468-0262.00152](https://doi.org/10.1111/1468-0262.00152); Hansen (2005), *JBES*, [DOI: 10.1198/073500105000000063](https://doi.org/10.1198/073500105000000063); Politis & Romano (1994), *JASA*, [DOI: 10.1080/01621459.1994.10476870](https://doi.org/10.1080/01621459.1994.10476870) |

### 1.3 Detail Mekanisme Kunci

1. **Walk-Forward Efficiency (WFE):**
   Dalam kerangka Robert Pardo, kualitas *Walk-Forward Analysis* dievaluasi bukan dari hasil *in-sample*, melainkan dari *Combined OOS Record* serta metrik **Walk-Forward Efficiency**:
   $$\text{WFE (\%)} = \left(\frac{\text{Metrik Performa OOS}}{\text{Metrik Performa IS}}\right) \times 100$$
   Secara konvensi praktisi (Pardo), WFE di atas **50%** menjadi patokan minimum bahwa sebagian besar struktur *edge* bertahan di luar sampel, sedangkan WFE rendah atau negatif menandakan *curve-fitting*.

2. **Purging dan Embargoing untuk Data Finansial:**
   * **Purging:** Jika label sampel latih $i$ memiliki interval evaluasi $[t_{i,0}, t_{i,1}]$ (mis. dari entry hingga batas *take-profit*, *stop-loss*, atau batas waktu horizontal pada *triple-barrier method*) dan tumpang tindih dengan interval $[t_{j,0}, t_{j,1}]$ pada set uji, sampel latih $i$ wajib dihapus.
   * **Embargoing:** Setelah blok uji berakhir, sejumlah observasi latih tepat sesudahnya (mis. proporsi kecil dari panjang sampel total, seperti $1\%$ atau beberapa horizon fitur) dibuang agar autokorelasi pada fitur *rolling* (EMA, ATR, volatilitas historis) tidak membocorkan informasi rezim uji ke pelatihan.
   * Pada sisi *tooling* terbuka, `skfolio` (lisensi BSD-3) menyediakan implementasi siap pakai melalui [`CombinatorialPurgedCV`](https://skfolio.org/generated/skfolio.model_selection.CombinatorialPurgedCV.html), sedangkan `Freqtrade` menyediakan utilitas [`freqtrade lookahead-analysis`](https://www.freqtrade.io/en/stable/lookahead-analysis/) untuk mendeteksi *indicator lookahead bug* secara otomatis melalui pemotongan dan pengulangan *backtest*.

3. **Disiplin Strict OOS / Sealed Holdout:**
   Praktik paling krusial yang sering dilanggar peneliti ML adalah **"memakai OOS berulang kali sebagai set validasi"** (*OOS leakage*). Jika sebuah periode tahun 2024–2025 dipakai untuk menyaring 20 iterasi fitur dan *hyperparameter*, periode tersebut telah berubah menjadi *in-sample* terselubung. Disiplin standar tim *quant* membagi data menjadi tiga lapis terpisah:
   * **Development / CV Set (IS + Purged CPCV):** Eksplorasi fitur, *hyperparameter tuning*, dan seleksi kandidat model; seluruh percobaan dicatat untuk menghitung PBO dan DSR.
   * **Walk-Forward / Model Selection OOS:** Verifikasi stabilitas *re-training* berkala dan sensitivitas parameter sebelum kandidat dibekukan.
   * **Sealed Holdout Set (*True OOS*):** Dikeluarkan dari brankas **hanya sekali** di akhir riset (*one-shot evaluation*). Jika kandidat gagal pada *sealed holdout*, kandidat ditolak atau seluruh iterasi baru wajib menunggu data *forward* baru (*paper trading*)—bukan di-tuning ulang agar lolos di *holdout* yang sama.

---

## Bagian 2: Pemodelan Eksekusi & Biaya Realistis di Pasar FX

Pasar FX *spot* bersifat *over-the-counter* (OTC), terdesentralisasi, tidak memiliki *central limit order book* tunggal maupun volume bursa terpusat yang seragam, dan memiliki konvensi penyelesaian (*settlement*) antarbank khusus. Mengabaikan detail mikrostruktur ini adalah penyebab utama strategi yang tampak tajam di *backtest* hancur saat *live*.

### 2.1 Kesalahan *Mid-Price* vs Kuotasi *Bid/Ask*

* **Masalah:** Banyak dataset historis gratis hanya menyediakan satu deret harga (*mid-price* atau *bid-only*). Pada kenyataannya, order *buy* dieksekusi di **Ask** dan order *sell* dieksekusi di **Bid**, sementara posisi *long* ditutup pada **Bid** dan posisi *short* ditutup pada **Ask**. Mengabaikan hal ini menciptakan bias positif sistematis sebesar minimal $1\times$ *spread* di setiap transaksi *round-trip*, dan mengaburkan pelebaran *spread* (*spread widening*) pada sesi Asia yang tipis atau saat rilis berita.
* **Praktik Engine Produksi:** Dokumentasi *Trade Fills* pada [QuantConnect LEAN](https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/trade-fills/key-concepts) menegaskan penggunaan `QuoteBar` (yang menyimpan OHLC terpisah untuk sisi *Bid* dan *Ask*) agar setiap eksekusi otomatis mengambil sisi kuotasi yang sesuai.

### 2.2 *Intrabar SL/TP Path Ambiguity*

* **Masalah:** Jika sistem melakukan *backtest* pada *candle* H1 atau D1, setiap bar hanya merangkum 4 titik (`Open`, `High`, `Low`, `Close`). Bila satu *candle* menembus level *Stop-Loss* (SL) sekaligus *Take-Profit* (TP), data OHLC tidak memberi tahu mana yang tersentuh lebih dulu. Simulator yang naif sering mengevaluasi TP sebelum SL (optimistis), sehingga menggelembungkan *win rate* secara artifisial.
* **Penanganan pada Platform Riset:**
  * **NautilusTrader:** Dalam mode `bar_execution=True`, bar dikonversi menjadi pembaruan buku order Level 1 sintetis secara berurutan, dan konvensi *timestamp* mewajibkan `ts_init` mencerminkan waktu *close* bar untuk mencegah *look-ahead bias*. Pada L1, perilaku `FillModel` dikendalikan lewat `prob_fill_on_limit` dan `prob_slippage` ([dokumentasi NautilusTrader](https://nautilustrader.io/docs/latest/concepts/live)).
  * **Freqtrade:** Menyediakan argumen `--timeframe-detail` (mis. menjalankan strategi H1 tetapi mengevaluasi SL/TP dan *trailing stop* menggunakan data historis 1m secara berurutan di dalam bar).
  * **Backtrader & VectorBT:** Membutuhkan kewaspadaan khusus pada urutan evaluasi *bracket orders* (`buy_bracket`, [dokumentasi Backtrader](https://www.backtrader.com/docu/order-creation-execution/bracket/bracket/)) atau *stop signals* ([dokumentasi VectorBT PRO](https://vectorbt.pro/tutorials/stop-signals/)).
* **Protokol Standar:** (1) Selalu evaluasi SL/TP pada data sub-bar (M1 atau *tick*) jika memungkinkan; (2) jika terpaksa menggunakan bar agregat, terapkan aturan **pesimistis** (anggap SL tersentuh lebih dulu bila kedua batas berada dalam rentang bar); dan (3) audit berapa persen transaksi yang mengalami *dual-breach* dalam satu bar—jika profitabilitas berbalik drastis antara skenario optimistis dan pesimistis, *edge* strategi tersebut hanyalah artefak resolusi bar.

### 2.3 Pemodelan *Slippage* di FX (Mengapa Model Berbasis Volume Gagal)

Dokumentasi resmi [QuantConnect Slippage Models](https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/slippage/key-concepts) mencatat jebakan teknis yang sangat penting bagi aset FX: model *slippage* berbasis volume seperti `VolumeShareSlippageModel` **mengevaluasi *slippage* menjadi nol** pada *feed* FX karena FX *spot* tidak melaporkan volume bursa terpusat (atau hanya memiliki *tick count*).

Oleh karena itu, pemodelan *slippage* FX yang realistis harus memakai pendekatan non-volume:
* **Fixed / Constant Penalty:** Menambahkan penalti tetap (mis. dalam *basis points* atau *pip* per sisi) pada setiap eksekusi *market/stop order*.
* **Spread- & Volatility-Scaled Slippage:** Memodelkan *slippage* sebagai fungsi dari lebar *spread* aktual dan volatilitas jangka pendek (mis. proporsi dari `Ask - Bid` atau rasio ATR), ditambah penalti asimetris khusus untuk *stop-loss order* (yang selalu menjadi *market order* saat terpicu, berbeda dari *limit take-profit* yang tidak mengalami *negative price slippage* kecuali gagal terisi).

### 2.4 *Swap* / *Triple-Swap Rollover* (Aturan T+2 & Pukul 17:00 New York)

Dalam pasar FX *spot*, penyelesaian transaksi standar antarbank adalah **T+2** (*Trade date + 2 business days*). Konvensi ini berdampak langsung pada posisi yang ditahan melewati batas hari perdagangan (*rollover*):
* **Cutoff Harian:** Berdasarkan dokumentasi resmi broker besar seperti [Pepperstone](https://www.pepperstone.com/en-au/trading-costs/forex-swaps), [OANDA](https://www.oanda.com/us-en/trading/financing-costs/), dan [Dukascopy](https://www.dukascopy.com/swiss/english/home/forex/overnight_policy/), pergantian hari perdagangan terjadi pada pukul **5:00 PM New York time** (21:00 atau 22:00 UTC tergantung *Daylight Saving Time*).
* **Triple-Swap Rabu Malam:** Posisi yang masih terbuka melewati pukul 17:00 ET pada hari **Rabu** mengalami pergeseran tanggal nilai (*value date*) melompati akhir pekan ke hari Senin, sehingga dikenakan (atau dikreditkan) **biaya *swap* 3 hari sekaligus**.
* **Keterbatasan Simulator:** QuantConnect secara eksplisit mencatat bahwa *backtest* bawaan tidak otomatis menghitung arus kas *swap* harian FX kecuali data suku bunga/swap historis disuntikkan secara manual, sedangkan pada akun *live* (mis. OANDA/FXCM) biaya pembiayaan dibebankan langsung oleh broker. Strategi *swing* H4/D1 atau *carry* yang mengabaikan *triple-swap* Rabu berisiko mengalami degradasi *return* bersih yang signifikan.

### 2.5 *News Spike Gaps* & Krisis Likuiditas Ekstrem

*Backtest* biasa mengasumsikan likuiditas selalu tersedia di setiap tingkat harga. Realitas mikrostruktur FX menunjukkan bahwa pada rilis makro berimpak tinggi (NFP, FOMC, keputusan suku bunga) maupun kejutan kebijakan bank sentral, *liquidity providers* (LP) menarik kuotasi secara serentak sehingga terjadi **gap likuiditas** (*liquidity vacuum*).
* **Bukti Historis — Kejutan SNB 15 Januari 2015:** Ketika Bank Nasional Swiss (*Swiss National Bank*) mendadak mencabut batas bawah 1.20 EUR/CHF, EUR/CHF melonjak turun sekitar 30% menuju kisaran ~0.85 dalam hitungan menit. Order *stop-loss* di sekitar 1.1990 mengalami *slippage* ratusan hingga ribuan *pips*. Akibat gap tersebut, broker ritel besar seperti FXCM menanggung saldo negatif klien sekitar $225 juta dan harus diselamatkan melalui pinjaman darurat $300 juta dari Leucadia National Corporation, sementara Alpari UK jatuh pailit.
* **Analisis Struktural BIS:** Publikasi *Bank for International Settlements* — *"Downsized FX markets: causes and implications"* (*BIS Quarterly Review*, Desember 2016, [HTML](https://www.bis.org/publ/qtrpdf/r_qt1612h.htm) / [PDF](https://www.bis.org/publ/qtrpdf/r_qt1612h.pdf)) dan laporan *"The sterling 'flash event' of 7 October 2016"* (*Markets Committee Papers* No. 09, Januari 2017, [HTML](http://www.bis.org/publ/mktc09.htm) / [PDF](http://www.bis.org/publ/mktc09.pdf)) menegaskan bahwa pasar FX elektronik modern sangat bergantung pada *algorithmic market makers* yang segera menarik likuiditas saat terjadi guncangan ekor (*tail-risk shock*). Akibatnya, kedalaman likuiditas yang tampak tebal pada kondisi normal bersifat rapuh (*illusory liquidity*) ketika pasar stres.

### 2.6 Protokol *Cost Stress-Testing*

Sebelum sebuah strategi dianggap layak menuju *paper trading*, tim *quant* melakukan uji ketahanan biaya berlapis:
1. **Cost Multiplier Test (1.5x, 2.0x, 3.0x):** Mengalikan total *spread + komisi + slippage* historis sebesar $2\times$ hingga $3\times$. Strategi yang sehat pada H1/H4/D1 harus tetap memiliki *expectancy* positif pada skenario $2\times$ biaya dasar.
2. **Entry/Exit Delay Perturbation:** Menggeser eksekusi sinyal sebesar $+1$ bar atau menambah jeda latensi eksekusi untuk menguji apakah *alpha* masih bertahan atau sepenuhnya bergantung pada *micro-timing* yang rapuh.
3. **Tail-Gap Simulation:** Menyuntikkan skenario *stop-loss gap* (mis. $3\times$–$5\times$ ATR pada 1% transaksi terburuk atau sekitar rilis berita besar) untuk memverifikasi ketahanan ekuitas agar akun tidak mengalami *margin call* atau *negative balance*.

---

## Bagian 3: Manajemen Risiko & Rekayasa Operasional

Sebagus apa pun model prediksi ML, kegagalan produksi di dunia nyata lebih sering dipicu oleh *over-leverage* dan cacat rekayasa perangkat lunak daripada kesalahan fitur prediksi.

### 3.1 *Position Sizing*: *Kelly* vs *Fractional Kelly* vs *Fixed-Fractional Risk*

1. **Full Kelly Criterion:**
   Dirumuskan oleh John L. Kelly Jr. (1956) dan diaplikasikan ke pasar finansial oleh Edward O. Thorp (*"The Kelly Criterion in Blackjack, Sports Betting, and the Stock Market"*, dalam *The Kelly Capital Growth Investment Criterion: Theory and Practice*, ed. MacLean, Thorp, & Ziemba, World Scientific), alokasi Kelly memaksimalkan laju pertumbuhan geometrik jangka panjang ($\mathbb{E}[\ln W]$). Untuk distribusi *return* dengan ekspektasi kelebihan $\mu$ dan varians $\sigma^2$, fraksi optimal kontinu mendekati $f^* = \mu / \sigma^2$.
   * **Mengapa *Full Kelly* Berbahaya:** *Full Kelly* mengasumsikan estimasi $\mu$, $\sigma^2$, dan probabilitas menang diketahui secara presisi tanpa kesalahan (*zero estimation error*). Dalam ML finansial di mana *signal-to-noise ratio* sangat rendah dan parameter bergeser seiring rezim, *over-betting* di atas titik Kelly justru menurunkan laju pertumbuhan jangka panjang dan memicu *drawdown* ekstrem (secara teoritis *Full Kelly* dapat dengan mudah mengalami *drawdown* puluhan persen dalam jangka menengah).

2. **Fractional Kelly (*Half-Kelly* / *Quarter-Kelly*):**
   Konsensus Thorp, Ziemba, MacLean, dan praktisi sistematis seperti Robert Carver ([blog *This Blog is Systematic*](https://qoppac.blogspot.com/2018/06/kelly-versus-classical-portfolio-theory.html); [risiko & *vol targeting*](https://qoppac.blogspot.com/2020/03/how-much-risk-should-we-take.html)) adalah memakai **Fractional Kelly**—lazimnya $\frac{1}{2} f^*$ (*Half-Kelly*) atau $\frac{1}{4} f^*$. Pada *Half-Kelly*, secara matematis aproksimasi kuadratik mengurangi varians/volatilitas portofolio hingga separuhnya (mengurangi kedalaman *drawdown* secara drastis) dengan pengorbanan hanya sekitar 25% dari laju pertumbuhan logaritmik maksimal teoretis.

3. **Fixed-Fractional Risk vs *Volatility Targeting*:**
   * *Fixed-Fractional Risk* klasik (mis. merisikokan 1% ekuitas per transaksi berdasarkan jarak *stop-loss*) mudah diimplementasikan, transparan, dan melindungi akun dari risiko kebangkrutan bila jarak SL terukur dengan benar. Namun versi naif tanpa normalisasi volatilitas dapat menumpuk eksposur berlebih jika banyak pasangan berkorelasi membuka sinyal bersamaan saat rezim volatilitas tinggi.
   * *Volatility Targeting* (dipopulerkan oleh Robert Carver dalam *Systematic Trading* dan [artikel *Vol targeting: A CA(g)R race*](https://qoppac.blogspot.com/2022/06/vol-targeting-cagr-race.html)) menskalakan ukuran posisi berbanding terbalik dengan volatilitas terukur instrumen (mis. EWMA/ATR) sehingga kontribusi risiko harian konstan lintas rezim, serta tetap menjaga *cap* risiko absolut per transaksi dan per portofolio.

### 3.2 *Drawdown Circuit Breakers* & *High-Water Mark (HWM) Kill-Switches*

Landasan teoritis pengendalian *drawdown* sistematis dipaparkan oleh Grossman & Zhou (1993) dalam *"Optimal Investment Strategies for Controlling Drawdowns"* (*Mathematical Finance*, [DOI: 10.1111/j.1467-9965.1993.tb00044.x](https://doi.org/10.1111/j.1467-9965.1993.tb00044.x)), yang menunjukkan bahwa pembatasan *drawdown* maksimum relatif terhadap *running maximum* (*High-Water Mark*, HWM) menuntut pengurangan eksposur risiko secara proporsional terhadap jarak menuju lantai ekuitas minimum.

Dalam rekayasa produksi (seperti model bawaan [`MaximumDrawdownPercentPerSecurity` dan `MaximumDrawdownPercentPortfolio`](https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/risk-management/supported-models) pada QuantConnect, serta standar pengendalian risiko pada [FIA *Best Practices for Automated Trading Risk Controls and System Safeguards*](https://www.fia.org/fia/articles/fia-releases-best-practices-automated-trading-risk-controls-and-system-safeguards), Juli 2024), proteksi dibangun dalam hirarki bertingkat:
* **Soft Throttle (De-risking):** Saat *drawdown* dari HWM melewati ambang awal (mis. 50% dari anggaran *drawdown* maksimal), ukuran posisi otomatis dipotong (mis. menjadi $0.5\times$) agar sistem tidak terus bertrading penuh di rezim yang tidak cocok.
* **Daily / Intraday Loss Limit:** Membekukan pembukaan posisi baru (*cooldown*) untuk sisa hari apabila rugi harian mencapai batas (mis. 2%–3% ekuitas) untuk memblokir *runaway loop* akibat *bug* perangkat lunak.
* **Hard Kill-Switch (HWM Breached):** Jika *drawdown* dari HWM menembus batas keras (mis. 10%–15% tergantung mandat risiko), sistem membatalkan seluruh *pending orders*, menutup eksposur aktif sesuai kebijakan risiko, menghentikan eksekusi order baru (*fail-closed*), dan mewajibkan audit manusia sebelum diaktifkan kembali.

### 3.3 Kegagalan Operasional Klasik: Pelajaran *Knight Capital* (2012) & Standar FIA

Insiden **Knight Capital Americas LLC** pada 1 Agustus 2012 menjadi studi kasus paling terkenal mengapa *risk engine* dan tata kelola *deployment* wajib terpisah dari logika sinyal:
* **Kronologi ([SEC Release No. 34-70694](https://www.sec.gov/litigation/admin/2013/34-70694.pdf), 16 Oktober 2013):** Saat men-*deploy* pembaruan kode *router* SMARS ke 8 server, seorang teknisi lupa memperbarui 1 server sehingga kode lawas bernama *"Power Peg"* yang sudah tidak terpakai tetap aktif. Ketika *flag* baru memicu fungsi lawas tersebut tanpa batas penghenti saat order induk terpenuhi, sistem mengirim lebih dari **4 juta order** (~397 juta saham) di 154 saham hanya dalam **45 menit**, menimbulkan kerugian **lebih dari $460 juta** dan memaksa perusahaan diselamatkan serta didenda **$12 juta** oleh SEC atas pelanggaran Rule 15c3-5 (*Market Access Rule*).
* **Pelajaran Arsitektur ([FIA Electronic Trading Guidance](https://www.fia.org/articles/electronic-trading)):**
  1. **Pre-Trade Risk Gate Independen:** Batas ukuran order maksimum, batas laju order per menit (*rate limiter* / *order throttle*), *price collar*, dan batas eksposur total harus berada di lapisan *risk engine* deterministik di luar jangkauan model AI/ML.
  2. **Deployment Otomatis & Penghapusan *Dead Code*:** Tidak boleh ada *manual server copy* atau *legacy flag* tersembunyi di jalur produksi.

### 3.4 Rekonsiliasi, *Stale-Feed Detection*, dan *Crash Recovery*

Untuk beroperasi tanpa pengawasan manusia 24 jam selama 5 hari pasar FX, sistem eksekusi harus menangani ketidaksinkronan jaringan dan proses yang mati mendadak:

1. **Execution & State Reconciliation:**
   Sebagaimana dijelaskan pada dokumentasi resmi [NautilusTrader Execution Reconciliation](https://nautilustrader.io/docs/latest/concepts/execution/reconciliation), mesin *backtest* tidak membutuhkan rekonsiliasi karena mengontrol seluruh siklus order secara deterministik, sedangkan sistem *live* wajib menyinkronkan *internal state cache* dengan laporan otoritatif dari broker/venue pada saat *startup* dan secara periodik saat *runtime*:
   * Laporan posisi terbuka atau *explicit flat* dari broker diperlakukan sebagai sumber kebenaran (*authoritative truth*); data yang hilang atau `null` **tidak boleh** diasumsikan sebagai posisi datar (*flat*).
   * Jika terjadi selisih posisi/order saat *startup* di luar batas toleransi (mis. order *filled* ketika bot sedang *down*), sistem harus menyintesis *missing order events* (`generate_missing_orders`) atau memilih **fail-closed** (menolak memulai strategi secara otomatis hingga selisih diselesaikan).

2. **Stale-Feed Detection:**
   Ketika koneksi *feed* harga membeku diam-diam (*silent freeze*), *timestamp* bar terakhir tidak bertambah atau kuotasi berulang tanpa pembaruan (*heartbeat timeout*). Sistem produksi menerapkan:
   * **Max-Age Threshold:** Memeriksa selisih `now_utc - last_tick_timestamp` sesuai sesi pasar aktif (sambil membedakan antara tutup pasar akhir pekan/libur dan *feed* macet di sesi aktif).
   * **Sanity Filter:** Menolak kuotasi dengan *spread* negatif, lonjakan harga tidak wajar di luar *price collar*, atau perubahan bar kosong, lalu memblokir sinyal masuk (*trading halt*) hingga *feed* sehat kembali.

3. **Crash Recovery & Idempotency:**
   * **State Persistence / WAL:** Mencatat setiap transisi status order, *client_order_id*, dan posisi ke penyimpanan persisten (*Write-Ahead Log* / SQLite WAL / database transaksional) sebelum mengirim atau memproses order.
   * **Idempotent Order Keys:** Setiap niat order diberi `client_order_id` deterministik berbasis sinyal dan *timestamp* bar agar saat proses *restart* dan melakukan *replay*, bot tidak mengirim order duplikat ke broker untuk sinyal bar yang sama.

### 3.5 Pemantauan *Paper-to-Live Divergence* (*CUSUM* & *SPRT*)

Meskipun strategi telah lolos *backtest* dan *paper trading*, kinerja *live* dapat menyimpang akibat *latency*, perubahan *slippage* aktual, penolakan order (*rejections*), atau *alpha decay*. Daripada menunggu berbulan-bulan hingga modal terkuras, tim *quant* memisahkan pemantauan ke dalam dua aliran metrik—**aliran mikrostruktur** (*realized slippage*, *fill ratio*, latensi) dan **aliran alpha** (selisih *return* live vs *paper* pada sinyal identik)—lalu menerapkan uji sekuensial *Statistical Process Control*:

* **CUSUM (Cumulative Sum Control Chart):** Mengakumulasi deviasi persisten dari nilai target $\mu_0$ (mis. selisih *slippage* atau *tracking error* harian $X_t$) dengan parameter kelonggaran $k$:
  $$S_t^+ = \max\left(0, S_{t-1}^+ + (X_t - \mu_0 - k)\right), \quad S_t^- = \min\left(0, S_{t-1}^- + (X_t - \mu_0 + k)\right)$$
  Ketika $S_t^+$ atau $|S_t^-|$ melewati batas kontrol $h$, alarm berbunyi karena pergeseran performa kecil namun konsisten telah melampaui fluktuasi acak.
* **Wald's Sequential Probability Ratio Test (SPRT):** Menguji secara berkelanjutan dua hipotesis—$H_0$ (strategi *live* mengikuti distribusi OOS/*paper* $f_0$) melawan $H_1$ (strategi mengalami degradasi distribusi $f_1$)—melalui pembaruan *log-likelihood ratio*:
  $$\Lambda_t = \Lambda_{t-1} + \ln\left(\frac{f_1(X_t)}{f_0(X_t)}\right)$$
  Begitu $\Lambda_t$ menembus batas atas $\ln A$ (ditentukan dari tingkat kesalahan Tipe I $\alpha$ dan Tipe II $\beta$), sistem segera memicu penghentian (*halt* / *de-risk*) dengan jumlah sampel minimum tanpa harus menunggu akhir kuartal.

---

## Ringkasan Daftar Periksa (*Engineering Gate Checklist*)

| Fase | Kriteria Wajib Lolos (*Pass Gate*) | Tujuan Utama |
| :--- | :--- | :--- |
| **1. Riset & Validasi ML** | Menggunakan *Purged & Embargoed CV* / CPCV; seluruh *trials* dicatat; PBO rendah & DSR lolos ambang signifikansi; *Walk-Forward Efficiency* OOS konsisten; *Sealed Holdout* diuji hanya 1 kali. | Mencegah *data leakage*, *selection bias*, dan *backtest overfitting*. |
| **2. Simulasi Eksekusi FX** | Menggunakan data *Bid/Ask* (bukan *mid-price*); evaluasi SL/TP sub-bar atau asumsi pesimistis *SL-first*; *slippage* berbasis *spread*/volatilitas; memperhitungkan *triple-swap* Rabu 17:00 ET; tetap positif pada uji biaya $2\times$. | Memastikan *edge* tidak habis oleh friksi mikrostruktur OTC FX. |
| **3. Manajemen Risiko** | Ukuran posisi memakai *Fractional Kelly* / *Volatility Targeting* dengan batas risiko per transaksi; HWM *soft throttle* dan *hard kill-switch* aktif di luar modul AI. | Menghindari *risk of ruin* akibat *estimation error* dan *tail events*. |
| **4. Produksi & Operasional** | *Pre-trade risk gate* deterministik, *idempotent order ID*, penyimpanan status persisten (WAL), deteksi *stale feed*, rekonsiliasi broker saat *startup* & periodik (*fail-closed*), serta pemantauan *CUSUM/SPRT* untuk *paper-vs-live divergence*. | Menjamin keselamatan modal dari kegagalan infrastruktur dan *alpha decay* dini. |

---

## Daftar Pustaka & Sumber Terverifikasi

1. Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2016/2017). *The Probability of Backtest Overfitting*. Journal of Computational Finance. DOI: [10.21314/JCF.2016.322](https://doi.org/10.21314/JCF.2016.322) | [SSRN 2326253](https://ssrn.com/abstract=2326253) | [PDF (davidhbailey.com)](http://www.davidhbailey.com/dhbpapers/backtest-prob.pdf)
2. Bailey, D. H., & López de Prado, M. (2014). *The Deflated Sharpe Ratio: Correcting for Selection Bias, Backtest Overfitting and Non-Normality*. The Journal of Portfolio Management, 40(5), 94–107. [SSRN 2460551](https://ssrn.com/abstract=2460551)
3. López de Prado, M. (2018). *Advances in Financial Machine Learning*. Wiley (ISBN 978-1-119-48208-6). Implementasi *open-source* (BSD-3): [`skfolio.model_selection.CombinatorialPurgedCV`](https://skfolio.org/generated/skfolio.model_selection.CombinatorialPurgedCV.html); implementasi berlisensi komersial/berbayar: [MlFinLab (Hudson & Thames)](https://github.com/hudson-and-thames/mlfinlab).
4. Harvey, C. R., Liu, Y., & Zhu, H. (2016). *...and the Cross-Section of Expected Returns*. The Review of Financial Studies, 29(1), 5–68 (NBER Working Paper w20592). DOI: [10.1093/rfs/hhv059](https://doi.org/10.1093/rfs/hhv059)
5. White, H. (2000). *A Reality Check for Data Snooping*. Econometrica, 68(5), 1097–1126. DOI: [10.1111/1468-0262.00152](https://doi.org/10.1111/1468-0262.00152) | [JSTOR](https://www.jstor.org/stable/2999434)
6. Hansen, P. R. (2005). *A Test for Superior Predictive Ability*. Journal of Business & Economic Statistics, 23(4), 365–380. DOI: [10.1198/073500105000000063](https://doi.org/10.1198/073500105000000063) | [RePEc](https://ideas.repec.org/a/bes/jnlbes/v23y2005p365-380.html)
7. Politis, D. N., & Romano, J. P. (1994). *The Stationary Bootstrap*. Journal of the American Statistical Association. DOI: [10.1080/01621459.1994.10476870](https://doi.org/10.1080/01621459.1994.10476870)
8. Pardo, R. (2008). *The Evaluation and Optimization of Trading Strategies* (2nd ed.). Wiley.
9. QuantConnect Documentation (v2) — Reality Modeling & Risk Management:
   * [Brokerage Models](https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/brokerages/key-concepts)
   * [Trade Fills](https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/trade-fills/key-concepts)
   * [Slippage Models](https://www.quantconnect.com/docs/v2/writing-algorithms/reality-modeling/slippage/key-concepts)
   * [Risk Management Supported Models](https://www.quantconnect.com/docs/v2/writing-algorithms/algorithm-framework/risk-management/supported-models)
10. NautilusTrader Documentation:
    * [Live Trading Concepts](https://nautilustrader.io/docs/latest/concepts/live)
    * [Execution Reconciliation](https://nautilustrader.io/docs/latest/concepts/execution/reconciliation)
11. Freqtrade, Backtrader, & VectorBT Documentation:
    * [Freqtrade Lookahead Analysis](https://www.freqtrade.io/en/stable/lookahead-analysis/)
    * [Backtrader Bracket Orders](https://www.backtrader.com/docu/order-creation-execution/bracket/bracket/)
    * [VectorBT](https://vectorbt.dev/) & [VectorBT PRO Stop Signals](https://vectorbt.pro/tutorials/stop-signals/)
12. Broker FX Rollover & Triple-Swap Policies:
    * [Pepperstone Forex Swaps](https://www.pepperstone.com/en-au/trading-costs/forex-swaps)
    * [OANDA Financing Costs](https://www.oanda.com/us-en/trading/financing-costs/)
    * [Dukascopy Overnight Policy](https://www.dukascopy.com/swiss/english/home/forex/overnight_policy/) & [Dukascopy Wiki](https://wiki.dukascopy.com/)
13. Bank for International Settlements (BIS) — FX Liquidity & Flash Events:
    * Moore, M., Schrimpf, A., & Sushko, V. (2016). *Downsized FX markets: causes and implications*. BIS Quarterly Review, December 2016. [HTML](https://www.bis.org/publ/qtrpdf/r_qt1612h.htm) | [PDF](https://www.bis.org/publ/qtrpdf/r_qt1612h.pdf)
    * BIS Markets Committee (2017). *The sterling 'flash event' of 7 October 2016*. Markets Committee Papers No. 09. [HTML](http://www.bis.org/publ/mktc09.htm) | [PDF](http://www.bis.org/publ/mktc09.pdf)
14. Kelly Criterion, Systematic Risk & Drawdown Control:
    * Thorp, E. O., dalam MacLean, L. C., Thorp, E. O., & Ziemba, W. T. (Eds.). *The Kelly Capital Growth Investment Criterion: Theory and Practice*. World Scientific.
    * Carver, R. *Systematic Trading* & Blog *This Blog is Systematic*: [Kelly vs Classical Portfolio Theory](https://qoppac.blogspot.com/2018/06/kelly-versus-classical-portfolio-theory.html), [How much risk should we take?](https://qoppac.blogspot.com/2020/03/how-much-risk-should-we-take.html), [Vol targeting: A CA(g)R race](https://qoppac.blogspot.com/2022/06/vol-targeting-cagr-race.html).
    * Grossman, S. J., & Zhou, Z. (1993). *Optimal Investment Strategies for Controlling Drawdowns*. Mathematical Finance. DOI: [10.1111/j.1467-9965.1993.tb00044.x](https://doi.org/10.1111/j.1467-9965.1993.tb00044.x) | [Wiley Online Library](https://onlinelibrary.wiley.com/doi/abs/10.1111/j.1467-9965.1993.tb00044.x)
15. Operational Controls & Enforcement:
    * U.S. SEC (2013). *In the Matter of Knight Capital Americas LLC*, Release No. 34-70694. [PDF (sec.gov)](https://www.sec.gov/litigation/admin/2013/34-70694.pdf)
    * Futures Industry Association (FIA) (2024). *Best Practices for Automated Trading Risk Controls and System Safeguards*. [FIA Announcement](https://www.fia.org/fia/articles/fia-releases-best-practices-automated-trading-risk-controls-and-system-safeguards) | [FIA Electronic Trading Guidance](https://www.fia.org/articles/electronic-trading)
