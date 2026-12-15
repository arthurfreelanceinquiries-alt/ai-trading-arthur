# Product Requirements Document — AI Trading Arthur v3.0 (v2.0 baseline + QRE addendum)

Tanggal 3 Desember 2026. Pemilik Arthur Reezan. Dokumen induk [Master Plan v3.0](PLAN_AI_TRADING_ARTHUR.md). Runtime target Linux, Python 3.11+. Modal gabungan Rp1.000.000.

Status spesifikasi siap dipakai membangun M0–M1. Engine, dataset, tes dan hasil empiris belum tersedia. Implementasi harus melaporkan status setiap kemampuan yang benar-benar sudah berjalan.

## 1. Tujuan dan batas produk

Sistem mengumpulkan katalog serta data forex, kripto dan seluruh saham Indonesia, menguji strategi dasar dan filter AI, serta melaporkan kelayakan satu modal Rp1 juta selama 6–12 bulan.

Mode awal adalah RESEARCH, HISTORICAL_REPLAY dan PROSPECTIVE_SHADOW. PROSPECTIVE_BROKER_DEMO memerlukan adapter dan pemeriksaan jenis akun. Mode LIVE tetap nonaktif pada konfigurasi awal. Izin mengedit repo atau main adalah izin pengembangan repositori.

Kripto spot dan saham tunai menjadi baseline. Produk forex yang dapat direpresentasikan dengan adapter harga dan kontrak masuk replay awal. Produk forward, swap, futures, opsi serta derivatif kripto dicatat dalam katalog dan mendapat status UNSUPPORTED_CONTRACT sampai dukungannya tersedia.

## 2. Komponen dan kontrak

Urutan pemrosesan adalah katalog, validasi data, strategi, filter AI opsional, allocator, pemeriksaan risiko, pencadangan intent, adapter fill, ledger dan laporan. Pengelolaan exit serta proteksi berjalan independen dari penerimaan entry.

| Komponen | Masukan | Keluaran dan tanggung jawab |
| --- | --- | --- |
| InstrumentCatalog | Snapshot venue, BEI, daftar bursa atau CSV | Identitas, spesifikasi bertanggal, status dan cakupan |
| DataAdapter | Instrument ID dan rentang waktu | Event harga, asal data, kalender serta metadata kualitas |
| Strategy | Candle selesai dan fitur kausal | SignalIntent dengan entry setelah waktu keputusan |
| MetaFilter | Fitur yang tersedia pada waktu sinyal | predicted_net_r, ACCEPT/SKIP dan versi model |
| Allocator | Kandidat, kas per venue dan cadangan | Urutan deterministik serta rencana pendanaan |
| RiskEngine | Intent, spesifikasi, ledger dan profil | Quantity, estimasi rugi, batas tersisa, MVC dan alasan skip |
| ExecutionAdapter | Intent yang dicadangkan | Fill/partial/reject/unknown beserta ID venue |
| Ledger | Event terurut | Kas, aset, biaya, margin, ekuitas dan state persisten |
| Reporter | Snapshot ledger dan artefak riset | Cakupan, hasil bersih, risiko dan status bukti |
| Dashboard | Artefak atau koneksi baca database | Tampilan lokal dengan mode dan waktu pembaruan |

Gunakan antarmuka adapter kecil yang diuji. Kalender, nilai pip dan lot menjadi properti instrumen. Mesin risiko dan akuntansi yang sama dipakai di replay dan shadow. Model tidak memiliki akses mutasi ke konfigurasi risiko, kredensial atau pengaktifan LIVE.

## 3. Kebutuhan fungsional

### FR-01 — Konfigurasi, versi dan integritas

Setiap run menyimpan run_id, protocol_hash, code_commit, data_snapshot_id, spec_snapshot_id, seed dan dependency lock hash. Konfigurasi dibekukan per trial setelah divalidasi. Revisi konfigurasi membuat trial baru dan dicatat alasannya.

Hash mendeteksi perubahan isi. Catatan pembukaan holdout disimpan pada database kontrol terpisah dari folder hasil dan tidak dihapus saat run diulang. Pemulihan backup atau clone baru harus membawa riwayat reveal dan trial. Pembukaan yang statusnya tidak jelas menghentikan evaluasi holdout.

### FR-02 — Katalog tiga pasar

Katalog mendukung seluruh instrumen yang berhasil diidentifikasi dari sumber yang didaftarkan. Tidak ada whitelist pasangan tetap sebagai batas proyek.

InstrumentSpec minimal memuat instrument_id stabil, asset_class, product_type, venue_id, venue_symbol, base_asset, quote_asset, currency_of_account, contract_multiplier, price_tick, quantity_step, minimum_quantity, minimum_notional, trading_calendar_id, timezone, settlement_rule, supported_order_types, status, valid_from, valid_to, source_url, retrieved_at dan verification_status.

Tambahkan expiry, margin_rule, stop_out_rule, funding_rule, conversion_rule dan corporate_action_rule bila produk memerlukannya. Nilai yang belum diketahui berstatus UNKNOWN dan memblokir replay yang bergantung padanya.

Identitas kripto memakai venue serta asset ID/contract address bila tersedia. Ticker yang sama tidak otomatis berarti aset sama. Tokenisasi saham tetap product_type milik venue kripto. Mapping field API harus diuji terhadap respons, karena istilah base_currency dari penyedia bisa berbeda dari konvensi internal.

CoverageReport menghitung discovered, spec_verified, price_available, replay_eligible dan skipped_by_reason per pasar/sumber/tanggal. Simpan hitungan bar, rentang tanggal, kegagalan request dan timestamp katalog terakhir. Pagination, rate limit, retry terbatas dan checkpoint download wajib ditangani.

### FR-03 — Data, waktu dan kualitas

Simpan event_time_utc, received_at_utc, available_at_utc, source_id, instrument_id, spec_version, bid/ask atau trade price, volume/depth bila tersedia, serta hash partisi mentah. Harga baru dapat dipakai setelah available_at.

Validasi urutan, duplikasi, harga nonpositif, crossed quote, tick size, amplop OHLC dan gap. Akhir pekan, sesi bursa, maintenance dan suspensi berbeda dari feed basi. Harga lama yang dipakai menilai aset diberi stale flag dan valuation_age, sementara entry diblokir.

Agregasi candle memakai interval eksplisit dan candle tertutup. Fitur multi-timeframe mengambil candle yang benar-benar selesai. Harga yang hilang tidak dijadikan fill sintetis.

Saham dan kripto menyimpan riwayat listing/delisting. Aksi korporasi mengubah jumlah aset atau arus kas secara konsisten. Harga disesuaikan untuk fitur dan harga mentah untuk eksekusi dipisahkan dengan faktor yang tercatat. Hak, dividen dan kurs yang belum diketahui pada waktu keputusan tidak dipakai sebagai fitur.

Jika historis seluruh saham atau semua pasangan belum tersedia, keluaran menunjukkan kekurangannya. Parser CSV/Parquet serta fixture sintetis mendukung pembangunan mekanika tanpa klaim cakupan data nyata.

### FR-04 — Strategi dan kandidat bersamaan

Baseline Donchian memakai HH20=max(High[t-20:t-1]) dan LL20=min(Low[t-20:t-1]). Long ketika Close[t]>HH20. Short ketika Close[t]<LL20 hanya jika kontrak mendukungnya. Kebijakan harga indikator bid atau midpoint dicatat per adapter.

ATR14 Wilder dihitung sampai candle t selesai. Stop awal 1,5 ATR, target net 2R dan time exit 12 candle aktif adalah parameter baseline. Timeframe H1 pada forex/kripto dan D1 pada saham menjadi asumsi awal yang dapat dibuat trial terpisah.

Entry terjadi pada event executable pertama setelah signal.available_at, termasuk latensi adapter. Sinyal yang jatuh pada pasar tutup menunggu event yang diperbolehkan atau kedaluwarsa sesuai ttl pada spesifikasi strategi. Ukuran dihitung ulang dengan harga yang tersedia sebelum order dikirim.

Saham tunai dan kripto spot membatasi penjualan pada jumlah yang dimiliki. Maksimum baseline satu posisi global. Sinyal bersamaan diurutkan menurut besarnya breakout/ATR, lalu instrument_id. Filter AI menerima/melewatkan urutan yang sama. Eksperimen ranking AI mempunyai trial_id tersendiri.

### FR-05 — Ledger gabungan dan kas venue

Satu trial mempunyai satu portofolio awal Rp1.000.000. Jumlah alokasi kas awal semua venue harus tepat Rp1 juta. Trial pembanding terpisah boleh mengulang modal awal, dengan hasil masing-masing berlabel.

Ledger minimal mencatat available_cash, reserved_cash, receivables, payables, positions, reserved_margin, accrued_costs dan transfers_in_flight per currency/venue. Posting berpasangan menjaga konservasi uang/aset. Reservasi mengurangi kas tersedia dan tidak sekaligus mengurangi ekuitas.

Ekuitas dihitung dari kas, piutang, kewajiban dan nilai likuidasi posisi sesuai kontrak. Saham/spot dinilai pada harga jual yang dapat didukung model. Forex margin memakai cash collateral ditambah unrealized PnL, dengan margin hanya sebagai cadangan. Biaya yang sudah diposting pada cash tidak dikurangkan kembali.

Mulai setiap hari valuasi dengan snapshot Eday dan terus perbarui H=max(H,E) sebelum mengevaluasi penurunan. Perpindahan internal venue tidak dianggap keuntungan, kerugian atau setoran portofolio. Setoran/penarikan eksternal tidak dilakukan dalam baseline. Jika diuji kemudian, arus eksternal serta metode return yang menyesuaikannya harus didaftarkan.

Dana penyelesaian saham reguler mengikuti T+2 hari bursa pada profil awal. Buying power sebelum settlement hanya boleh dipakai bila model akun secara eksplisit mengizinkannya dan mencatat kewajibannya. Default tidak memberi kredit. Transfer membukukan sumber, waktu debet, waktu kredit, biaya dan kurs.

Konversi rupiah memakai quote yang tersedia saat valuasi. Stablecoin ditandai dengan harga dan risiko konversi tersendiri. Kurs yang hilang memblokir klaim nilai rupiah yang presisi dan entry terkait.

Nilai pip dan kerugian proyeksi memakai kurs saat keputusan serta cadangan perubahan kurs yang tercatat. Actual PnL memakai kurs aktual yang relevan menurut kontrak. Uji stress kurs untuk posisi yang quote currency-nya berbeda dari mata uang akun.

### FR-06 — Risiko, pembulatan dan MVC

Profil dasar memakai risk_per_trade_pct=0.0025, daily_loss_cap_pct=0.01, max_entries_per_day=2 dan max_open_positions=1. Dua profil drawdown 0.03 dan 0.05 memakai aturan dasar yang sama.

Profil lama 0.014 dan 0.0225 menjadi skenario tambahan nonaktif. Tidak ada peningkatan risiko otomatis untuk memenuhi minimum lot.

Untuk entry baru, gunakan E sebagai ekuitas terkini, H sebagai puncak, D sebagai batas drawdown dan Eday sebagai ekuitas awal hari.

- Per-trade budget = E × risk_per_trade_pct.
- Daily remaining = max(0, Eday × daily_loss_cap_pct - max(0, Eday - E)).
- Drawdown remaining = max(0, E - H × (1-D)).
- Available new risk = minimum ketiganya, setelah memperhitungkan cadangan incremental order/posisi lain yang belum tercermin dalam kerugian mark-to-market.

Jika sudah ada posisi atau intent aktif, baseline menolak entry baru. RiskEngine tetap menghitung batas untuk pengembangan multi-posisi kemudian. Risiko tambahan posisi terbuka dihitung dari mark sekarang ke estimasi exit terburuk dan biaya mendatang agar rugi yang sudah masuk E tidak dihitung dua kali.

Pilih ukuran terbesar pada quantity_step yang memenuhi semua batas dan kas/margin venue. Bulatkan harga stop menjauh dari entry secara konservatif terhadap price_tick, lalu hitung ulang risiko. Periksa minimum_quantity dan minimum_notional, batas fee rounding, serta pembelian total atau kebutuhan margin. Gunakan Decimal/integer uang dan aturan pembulatan eksplisit.

MVC per sinyal minimal memenuhi loss_at_min_size/risk_pct dan kebutuhan kas atau margin pada venue. Tambahkan pemeriksaan daily/DD headroom, dana dipesan dan spesifikasi margin. MVC headline dari syarat risiko saja diberi label risk_only_mvc. Perbarui setelah perubahan ekuitas, harga, kurs, fee atau lot.

Diagnostik continuous opsional menjalankan ledger terpisah dengan ukuran hipotetis yang mengabaikan minimum/step venue. Risiko serta sinyal dasarnya sama. Minimum fee tetap berlaku kecuali trial secara eksplisit menyatakan biaya proporsional hipotetis. Laporan continuous diberi NON_EXECUTABLE_DIAGNOSTIC dan tidak digabung ke hasil executable atau bukti kelayakan modal.

Harga fill yang berbeda memicu pemeriksaan ulang. Jika fill sudah terjadi dan anggaran dilampaui, proteksi exit tetap berjalan, entry baru dijeda dan kejadian dicatat. Simulator tidak menghapus fill yang telah terjadi untuk memperbaiki hasil.

Kas dan margin yang tidak cukup memberi reason terpisah dari LOT_BELOW_MINIMUM atau RISK_BUDGET_EXCEEDED. Produk dengan profil biaya belum lengkap memberi SPEC_UNVERIFIED dan tidak memakai biaya nol secara diam-diam.

### FR-07 — Eksekusi, sesi dan keluar posisi

Semua fill berasal dari bid/ask, trade atau order book sesuai kemampuan dataset. Catat fill_model dan tingkat keyakinannya. Candle yang menyentuh limit tidak menjamin fill. Partial fill, quantity tersisa, reject dan cancel menjadi event tersendiri.

Urutan stop/target memakai tick jika tersedia. Pada OHLC ambigu, jalankan SL-first dan TP-first, laporkan jumlahnya serta sensitivitas hasil. Jika keputusan kelayakan berubah, status AMBIGUOUS_FILL_MODEL sampai data lebih rinci tersedia. Batas 2% dari versi lama menjadi diagnostik yang dapat dicatat per trial.

Setiap produk memakai kalender dan jam venue. Strategi intraday forex yang ingin menghindari swap memiliki jadwal keluar sebelum cutoff venue berbasis timezone dengan DST. Kegagalan exit tetap membukukan swap/overnight jika akhirnya terjadi. Saham tidak memakai cutoff 20:30 UTC forex. Kripto memakai kalender venue dan maintenance.

Penundaan satu bar menjadi stress spesifik strategi/timeframe. Uji latensi detik dan gap juga dilaporkan. Hasil dianggap rapuh jika hilang pada perubahan eksekusi yang relevan terhadap penggunaan strategi.

### FR-08 — Jeda dan batas harian

State minimal BOOTSTRAP, RECONCILING, ACTIVE, PAUSED_DD_LIMIT, HALTED_DAILY_CAP, HALTED_STALE_DATA, HALTED_RECON_MISMATCH dan HALTED_EXECUTION_DRIFT.

Ekuitas dipantau pada event valuasi, fill dan fee. Begitu batas DD/daily tercapai, state pause dilatch, entry diblokir, pending entry dibatalkan dan proteksi exit tetap aktif. Cancel belum dikonfirmasi tetap dicadangkan. Kenaikan harga berikutnya tidak otomatis menghapus pause.

Hari portofolio memakai Asia/Jakarta. Eday dan jumlah entry dipersistenkan. Daily cap dapat reset pada hari berikutnya hanya setelah rekonsiliasi. Pause DD bertahan sampai resume manual. Resume mencatat operator, waktu, alasan dan batas yang digunakan. H tetap dipertahankan kecuali ada trial baru yang diberi identitas baru.

Order pembuka pertama dengan fill menambah entry_count sekali, termasuk jika hanya terisi sebagian. Sebelum send, setiap intent aktif mencadangkan satu slot entry. Cancel/reject yang pasti tidak terisi melepas slot. UNKNOWN mempertahankan slot sampai statusnya diketahui.

Batas perencanaan dapat dilewati oleh gap atau kegagalan likuiditas. Catat overshoot_idr, unclosed_exposure dan alasan exit belum terlaksana.

### FR-09 — Intent, idempotency dan recovery

signal_id memuat strategy_version, instrument_id, timeframe, bar_close, direction. execution_intent_id menambahkan run_id, ledger_id, risk_profile_id dan venue_id. Sinyal yang sama pada trial pembanding tidak saling mengunci.

Dalam satu transaksi database, simpan intent, reservasi dan outbox. Constraint unik berlaku pada execution_intent_id. Status order minimal RESERVED, SENT, ACKNOWLEDGED, PARTIALLY_FILLED, FILLED, CANCEL_PENDING, CANCELLED, REJECTED dan UNKNOWN.

Timeout setelah pengiriman menghasilkan UNKNOWN. Rekonsiliasi client order ID atau broker reference terhadap pending orders, positions dan deals/history sebelum retry. Venue tanpa idempotency server tidak menjamin exactly-once. Intent ambigu dihentikan untuk review dan tidak dikirim ulang secara buta.

SQLite WAL menjadi sumber utama. Pakai synchronous=FULL untuk intent, kas dan risk state kritis. JSONL diekspor dari event sequence database dan dapat dibangun ulang. Uji crash proses dan power/system failure dengan batas jaminan yang dijelaskan. Deduplikasi fill memakai venue fill ID.

Rekonsiliasi mencakup kas, fees, kuantitas, posisi, proteksi dan pending orders. Posisi mismatch menghentikan entry. Data basi menghentikan entry pasar terkait dan dicatat. Dashboard atau notifikasi yang gagal tidak mematikan pengelolaan exit.

Kredensial diletakkan pada konfigurasi lokal di luar git dan disamarkan dari log serta laporan. Adapter broker demo memeriksa jenis akun dan server sebelum mengirim order, lalu menolak akun yang statusnya tidak dapat dipastikan demo. Ambil izin API minimum yang diperlukan. Dashboard mengikat localhost, tanpa kredensial atau jalur pengiriman order.

### FR-10 — AI, label dan eksperimen

Ridge awal memprediksi net_R langsung. ACCEPT ketika predicted_net_R > threshold_r yang dipilih hanya pada train/validation. Nilai awal 0.10R merupakan parameter eksperimen. Model mengeluarkan predicted_net_r, decision, reason dan versi.

Logistic menjadi trial pembanding. Definisikan y=1 ketika final net_R>0, lalu estimasi E[R|y=1] dan E[R|y=0] pada training. EV=p×E[R|y=1]+(1-p)×E[R|y=0]. Time exit dan partial outcome masuk sesuai hasil net yang sesungguhnya. Probabilitas dikalibrasi dalam fold latihan.

Label dibangun dengan simulator dan exit yang sama dengan strategi dasar. Target price pada label tidak boleh berbeda dari order pembanding. Model tidak boleh memakai realized fee/volatilitas masa depan sebagai fitur.

Fitur awal mencakup volatilitas, rasio spread/ATR, kekuatan breakout, waktu sesi dan kelas aset. Normalisasi lintas instrumen memakai satuan sebanding seperti persen atau R. HMM dan model lebih kompleks hanya ditambahkan sebagai trial setelah baseline berjalan. Semua fit dan pemilihan model berada dalam fold train.

### FR-11 — Validasi waktu dan keputusan

Setiap trial dicatat sebelum evaluasi. Catat jumlah variasi simbol, parameter, model, threshold dan profil risiko serta kaitan dengan eksperimen lama yang hasilnya sudah diketahui.

Walk-forward contoh 24 bulan train/3 bulan test memakai purge berdasarkan interval label. Embargo dikonfigurasi sesuai horizon dan dependensi data. Scaler, seleksi fitur, threshold, HMM dan calibration hanya fit pada train.

Holdout 12 bulan disisihkan sebelum pemilihan akhir bila riwayat cukup. Setelah dibuka sekali, catat revealed_at dan hasilnya. Trial baru tidak mengubah status data yang telah diketahui. Kekurangan riwayat atau benchmark menghasilkan INCONCLUSIVE.

Bandingkan cash, base dan AI dengan kalender, modal dan profil risiko setara. Untuk saham/kripto tambahkan benchmark pasif yang investable dengan eksposur dijelaskan.

Laporan mencakup rolling 6/12 bulan, total net return, median, periode terburuk, proporsi positif, max drawdown, durasi recovery, turnover, biaya, exposure, jumlah trade serta kontribusi instrumen/pasar. Window overlap dijelaskan.

Paired stationary block bootstrap memakai seri harian yang diselaraskan, geometric mean block length 15 hari, 10.000 iterasi dan seed tetap sebagai awal. Laporkan metode, jumlah hari, asumsi dependence dan sensitivitas panjang blok. Interval mencakup nol berarti nilai tambah AI belum terbukti.

Contoh batas minimum pelaporan kelayakan adalah 100 closed trades dan 252 hari kalender data OOS. Ini pemeriksaan kecukupan awal, dan tidak membuktikan signifikansi. Data lebih sedikit tetap dilaporkan dengan INSUFFICIENT_SAMPLE. Bukti horizon 12 bulan memerlukan rentang yang benar-benar mencukupi.

DSR/CPCV adalah audit tambahan yang dinyalakan per protokol, dengan jumlah trial efektif, metrik, dependency data dan asumsi dicatat. WFE hanya terdefinisi untuk IS positif dan metrik yang sama. Kegagalan atau ketakterdefinisian metrik tidak disembunyikan.

Hasil kandidat diberi ELIGIBLE, INCONCLUSIVE atau REJECTED. Promosi memerlukan OOS positif, risiko dalam rentang yang dinilai, stress biaya yang mendukung, konsentrasi terperiksa dan hasil independen yang mendukung. Nilai tambah AI dinilai terpisah dari kelayakan strategi dasar.

Sebelum reveal, tetapkan satu portofolio kandidat utama dan outcome primer. Pemilihan simbol, venue, risiko dan model selesai pada development. Pada hasil independen, kandidat dasar memerlukan hasil bersih positif serta batas bawah CI 95% excess terhadap kas di atas nol. Klaim nilai tambah AI juga memerlukan batas bawah CI paired AI-minus-dasar di atas nol. Median rolling 6/12 bulan harus positif ketika rentang datanya cukup, dan total return fixed-order stress harus positif tanpa pelanggaran toleransi risiko yang dibekukan. Kekurangan sampel atau CI mencakup nol menghasilkan INCONCLUSIVE.

Jika beberapa kandidat dibawa ke data independen yang sama, daftarkan family size dan koreksi pengujian ganda sebelum reveal, atau kumpulkan data independen baru. CI per simbol dan pencarian banyak model di development diberi label eksploratif. Jika strategi dasar didukung dan AI belum, status dasar boleh ELIGIBLE sementara status AI INCONCLUSIVE/REJECTED. Semua keputusan mencantumkan hasil holdout serta gate yang gagal.

### FR-12 — Stress biaya dan kalibrasi venue

Profil biaya mempunyai source_url, observed_at, valid_from, verification_status, denominasi, rumus pembulatan dan contoh uji. Komisi buy/sell, pajak serta komponen yang sudah termasuk paket fee dinyatakan eksplisit.

Spread minimum promosi adalah lower bound. Label VENUE_CALIBRATED memerlukan sampel aktual, distribusi sesi, ukuran dan timestamp. Dukascopy tidak mewakili fill atau spread MIFX secara otomatis.

Untuk stress 2× spread/slippage, bekukan daftar order, quantity dan sinyal baseline, bangun ulang quote/fill dan hitung ulang hasil. Laporkan pelanggaran risiko yang timbul. Jalankan trial tambahan dengan sizing/gate dihitung ulang untuk menilai kelayakan operasional. Jika seluruh order ter-skip, hasil tersebut tidak menjadi bukti ketahanan keuntungan strategi awal.

Fixed-order membekukan permintaan order, bukan menjamin fill. Re-evaluasi limit, partial fill dan penolakan terhadap quote stress. Laporkan perubahan fill secara terpisah dari perubahan ukuran atau sinyal.

Biaya pajak memakai versi aturan bertanggal. Biaya platform per sisi, minimum nominal, pembulatan, maker/taker dan withdrawal dikonfigurasi per venue. Laporan menampilkan gross-to-net bridge yang dapat direkonsiliasi.

### FR-13 — CLI, keluaran dan dashboard

CLI awal menyediakan perintah berikut sesuai tahap implementasinya.

- catalog import --market forex|crypto|idx --file PATH
- trace-signal --instrument ID --at TIMESTAMP --protocol PATH
- replay --protocol PATH --dataset PATH
- report --run-id ID
- evaluate-holdout --trial-id ID
- resume --ledger-id ID --audit-note TEXT

M1 minimal mengimplementasikan import dan trace. Perintah lain menyusul tahapnya. Trace mencetak mode, spesifikasi, harga, waktu, indikator, keputusan, fee, stop, quantity, reserve, MVC, risiko tersisa dan reason. Synthetic fixture diberi MECHANICS_FIXTURE.

Laporan HTML lokal menampilkan modal total dan lokasi kas, kurva ekuitas, DD, biaya, cakupan, skip dan status penelitian. Dashboard berjalan terpisah, bind 127.0.0.1 dan database read-only. Cantumkan mode serta timestamp. Telegram menjadi opsi M4 setelah akun/kanal dipilih.

## 4. Profil konfigurasi contoh

Blok berikut adalah kontrak awal untuk implementasi. Paths merujuk keluaran yang akan dibuat pada M0. Schema loader harus memvalidasi keberadaan serta konsistensinya saat run.

```json
{
  "protocol_version": "2.0.0",
  "run_mode": "RESEARCH",
  "live_allowed": false,
  "initial_capital_idr": 1000000,
  "portfolio_timezone": "Asia/Jakarta",
  "universe": {
    "asset_classes": ["FOREX", "CRYPTO", "IDX_EQUITY"],
    "selection": "all_discovered",
    "snapshot_paths": {
      "FOREX": "artifacts/catalog/forex.json",
      "CRYPTO": "artifacts/catalog/crypto.json",
      "IDX_EQUITY": "artifacts/catalog/idx.json"
    }
  },
  "allocation": {
    "manifest_path": "configs/venue_allocation.json",
    "require_initial_sum_equals_capital": true,
    "allow_unsettled_buying_power": false,
    "allow_instant_cross_venue_transfer": false
  },
  "risk": {
    "risk_per_trade_pct": 0.0025,
    "daily_loss_cap_pct": 0.01,
    "max_entries_per_day": 2,
    "max_open_positions": 1,
    "dd_scenarios": [0.03, 0.05],
    "comparison_profiles": [
      {"id": "legacy_fx_1_40", "risk_per_trade_pct": 0.014, "enabled": false},
      {"id": "legacy_fx_2_25", "risk_per_trade_pct": 0.0225, "enabled": false}
    ]
  },
  "strategy": {
    "family": "donchian",
    "lookback": 20,
    "atr_period": 14,
    "stop_atr_multiple": 1.5,
    "target_net_r": 2.0,
    "max_hold_active_bars": 12,
    "timeframe_by_market": {"FOREX": "H1", "CRYPTO": "H1", "IDX_EQUITY": "D1"},
    "candidate_order": ["breakout_strength_desc", "instrument_id_asc"],
    "short_enabled_by_market": {"FOREX": true, "CRYPTO": false, "IDX_EQUITY": false}
  },
  "ai": {
    "enabled": false,
    "family": "ridge",
    "target": "realized_net_r",
    "accept_threshold_r": 0.10,
    "fit_scope": "train_only"
  },
  "validation": {
    "train_months": 24,
    "test_months": 3,
    "holdout_months": 12,
    "min_closed_trades": 100,
    "min_oos_calendar_days": 252,
    "stress_spread_multiplier": 2.0,
    "stress_slippage_multiplier": 2.0,
    "cost_stress_modes": ["fixed_orders", "rerun_with_resizing"],
    "bootstrap": {
      "method": "paired_stationary",
      "mean_block_days": 15,
      "iterations": 10000,
      "seed": 20261203,
      "ci_level": 0.95
    },
    "dsr_enabled": false,
    "cpcv_enabled": false
  }
}
```

ai.enabled=false pada M0–M2 menjalankan baseline. Aktivasi AI membuat trial konfigurasi baru pada M3. Short forex tetap diperiksa per contract specification meskipun flag kelas aset aktif.

## 5. Harga, biaya dan label hasil

### 5.1 Konvensi PnL

Untuk kontrak linear, gross_pnl = direction × quantity × multiplier × (exit_fill - entry_fill), kemudian dikonversi ke IDR dengan kurs yang tercatat. Direction bernilai +1 untuk long dan -1 untuk short. Produk inverse, opsi, forward dan swap memakai fungsi payoff/arus kas adapter yang diuji tersendiri.

Net PnL mengurangi biaya eksplisit yang belum tercermin pada fill. Entry buy di ask dan exit sell di bid sudah mencerminkan spread. Slippage yang dimasukkan ke harga fill juga sudah tercermin pada gross PnL. Spread/slippage attribution pada laporan tidak dikurangkan ulang.

### 5.2 Stop dan target net R

Misalkan L jarak dari harga entry executable ke stop trigger, v nilai perubahan satu unit harga untuk quantity tersebut, C_loss estimasi biaya eksplisit plus slippage exit stop yang belum masuk L, dan C_win biaya eksplisit/slippage target yang belum masuk jarak target.

- Planned risk R = L × v + C_loss.
- Untuk target net kR, jarak target T = (k × R + C_win) / v.
- Setelah pembulatan tick target, hitung ulang achieved_planned_net_R.
- Actual net_R = actual_net_pnl / planned_risk_at_entry, termasuk time exit dan gap.

Jika stop/target dieksekusi pada bid/ask aktual, gunakan perbedaan fill serta biaya eksplisit untuk actual PnL. Biaya yang sudah masuk harga tidak masuk lagi ke C.

Contoh aritmetika memakai L=8 unit, v=1 dan C_loss=C_win=1,75, seluruh C merupakan biaya/cadangan yang belum tercermin pada jarak harga. R=9,75. Target net 2R memerlukan T=21,25. Rumus lama 2×8+1,75=17,75 hanya memberi net_R=16/9,75, sekitar 1,641. Fixture ini memeriksa formula dan bukan kuotasi broker.

### 5.3 Contoh risiko dan konservasi modal

| Contoh sintetis | Risiko rencana | Keputusan pada budget Rp2.500 |
| --- | --- | --- |
| Kripto, beli Rp50.000, stop 4%, total reserve fee/slippage Rp500 | Rp2.500 | Dapat diuji jika minimum dan kas venue terpenuhi |
| Saham, 100 lembar × Rp1.000, stop Rp980, reserve fee/slippage Rp500 | Rp2.500 | Dapat diuji jika lot, fraksi, sesi, kas dan model fill terpenuhi |
| Forex contoh lama, harga stop Rp19.600 dan biaya Rp2.450 | Rp22.050 | Skip pada profil dasar |
| Profil tambahan 2,25%, equity Rp977.950 | Budget Rp22.003,875 | Skip sinyal identik Rp22.050 |
| Rugi hari berjalan Rp9.000, cap Rp10.000, risiko entry Rp2.500 | Sisa harian Rp1.000 | DAILY_RISK_BUDGET_EXCEEDED |

Contoh pendanaan memakai Rp300.000 pada venue forex, Rp300.000 pada venue kripto dan Rp400.000 pada sekuritas. Jumlahnya tepat Rp1 juta. Ini fixture pembukuan. Alokasi trial historis/berjalan harus dipilih serta dicatat pada manifest sebelum dijalankan.

## 6. Verifikasi yang diperlukan

| Kelompok | Pemeriksaan regresi yang harus menangkap kesalahan |
| --- | --- |
| Katalog | Tiga pasar terbaca, pagination lengkap pada fixture, symbol collision, tanggal berlaku dan alasan unavailable |
| Kausalitas | Mutasi harga/fitur sesudah t tidak mengubah keputusan t, candle multi-timeframe belum selesai ditolak |
| Biaya | PnL bid/ask tanpa double charge, biaya per sisi dan rounding, gross-to-net cocok, target net 2R |
| Ukuran | Minimum/step/notional, perubahan pip dan FX rate, cash/margin venue, risiko baru setelah loss |
| Modal | Alokasi total Rp1 juta, reservasi tidak mengurangi ekuitas dua kali, transfer tidak instan, T+2 kalender bursa |
| Risiko | Budget baru tidak melampaui daily/DD tersisa, dua DD memakai risk sama, pause bertahan setelah restart |
| Fill | Partial, unknown, reject, gap, OHLC ambiguity, suspensi/lelang, exit tetap aktif ketika paused |
| Recovery | Crash pada setiap tahap intent/send/ack/fill/cancel, fill ID unik, rekonsiliasi pending+positions+history |
| AI | Fit hanya train, label sama dengan actual exit, Ridge bukan probability, hasil time exit ikut net_R |
| Validasi | Trial registry semua varian, single reveal holdout, fixed-order stress dan resized stress, sample tipis INCONCLUSIVE |
| Pelaporan | Mode, timestamp, coverage dan saldo dapat direproduksi, JSONL dibangun ulang dari event database |

Unit/fixture lulus hanya membuktikan kasus mekanika yang diperiksa. Hasil prefix invariance dilaporkan sebagai bukti pengujian terhadap kasus tersebut. Pengujian tidak diberi label profit atau bukti matematis universal bebas lookahead.

Replay deterministik memakai urutan event, konfigurasi, data, dependency dan seed yang sama. Nilai uang/lot cocok eksak. Skor ML diuji dengan toleransi numerik yang dicatat pada lingkungan yang dikunci.

## 7. Milestone dan syarat selesai

| Tahap | Keluaran | Kriteria selesai |
| --- | --- | --- |
| M0 | pyproject, paket, config loader, schema dan katalog CSV tiga pasar | Input invalid ditolak dengan alasan, snapshot/hash tercatat |
| M1 | Ledger, sizer/MVC, risk state dan CLI import/trace | Tiga trace menunjukkan fill/skip, semua posting dan regresi mekanika cocok |
| M2 | Adapter data/replay, kalender, laporan HTML | Coverage nyata, kualitas data dan hasil base/cash dapat diaudit, fill ambiguity terlihat |
| M3 | Features, labels, Ridge, walk-forward dan bootstrap | Trial registry, OOS, fixed/resized stress dan status kandidat lengkap |
| M4 | Shadow feed, dashboard dan adapter demo opsional | Rekonsiliasi serta recovery lolos, catatan prospektif bertanggal terkumpul |
| Tinjauan riil | Bukti akun/venue/biaya/akses dan keputusan Arthur | Ditinjau untuk konfigurasi tertentu setelah hasil serta modal mendukung |

Implementasi menggunakan struktur awal berikut yang disesuaikan dengan kebutuhan modul.

```text
src/ai_trading/
  catalog/
  data/
  strategy/
  ai/
  portfolio/
  risk/
  execution/
  ledger/
  validation/
  reporting/
  cli.py
configs/
tests/
artifacts/
```

Pemilihan framework lebih besar, bridge MT5, HMM, LightGBM, CUSUM dan SPRT dilakukan saat ada kebutuhan terukur. Detektor sekuensial memerlukan distribusi acuan, parameter, ambang dan false-alarm budget yang dikalibrasi. Angka 15–40 transaksi pada riset lama tidak menjadi jaminan waktu deteksi.

## 8. Bukti eksternal dan hal yang belum terverifikasi

Dokumentasi sumber primer serta batas cakupannya berada pada [SOURCES](docs/agent/SOURCES.md). Belum ada feed seluruh instrumen, sampel biaya venue, akun demo terhubung, spesifikasi akses otomasi sekuritas, hasil backtest atau hasil prospektif yang diverifikasi oleh proyek.

Hak penggunaan data, status venue/produk dan kebolehan order otomatis diperiksa pada adapter yang akan dipakai. PADG EA pada jalur forex tidak dijadikan angka modal umum untuk kripto atau saham. Penerapan pada skrip pribadi tetap ditandai perlu klarifikasi.

Pekerjaan yang dapat dimulai ada pada [OPEN_TASKS](docs/agent/OPEN_TASKS.md). Dokumen lama, hasil graf dan Word adalah riwayat. Rujukan runtime adalah PRD ini, Plan v3.0 dan keputusan penggantinya.

---

# PRD v3.0 Addendum — Integrated Quant Research Engine

**Addendum date:** 15 December 2026  
**Compatibility:** This addendum extends PRD v2.0. Existing FR-01–FR-13 and active decisions D-012–D-025 remain authoritative unless this addendum explicitly clarifies them. It does not change risk, capital, market scope, or LIVE policy.

## 14. Product objective and scope

Quant Research Engine (QRE) is an integrated subsystem of AI Trading Arthur. It provides a governed pipeline from research hypothesis to candidate strategy, test evidence, deterministic backtest, statistical validation, verdict, and human-approved prospective shadow evaluation.

QRE is not a second portfolio engine and not an autonomous trading terminal. It must reuse the canonical simulator, allocator, RiskEngine, fill/cost model, ledger, calendar, instrument catalog, and reporting contracts.

### In scope
- Hypothesis registry and structured research intake.
- Versioned StrategySpec and schema validator.
- Constrained strategy templates/DSL.
- Candidate workspace and code review evidence.
- Mandatory test and causal validation gates.
- Immutable experiment/run registry.
- Serial deterministic backtesting.
- Walk-forward, cost stress, robustness and uncertainty reporting.
- Candidate verdict and promotion review workflow.
- Bounded local parallel workers after serial equivalence is proven.
- Role-limited AI research agents after core contracts exist.
- Read-only dashboard views for research pipeline and evidence.

### Out of scope
- LLM-generated live trade decisions.
- Arbitrary generated code execution without sandbox.
- Agent authority to change risk, fees, fill, ledger, credentials, mode or LIVE.
- Automatic deployment to broker demo or LIVE.
- Profit guarantee or performance claims from synthetic fixtures.
- Independent simulator or independent per-symbol portfolio accounting.

## 15. Actors and permissions

| Actor | Can | Cannot |
| --- | --- | --- |
| Owner/operator | Create hypothesis, inspect results, approve a shadow protocol | Bypass required evidence silently |
| Research Analyst agent | Draft hypothesis and summarize cited research | Approve candidate or alter protocol |
| Spec Author agent | Draft StrategySpec and test cases | Modify risk/fee/fill/ledger |
| Strategy Builder agent | Produce constrained candidate patch | Access network, secrets, broker, host filesystem or main ledger |
| QA/Reviewer agent | Run and report checks | Waive mandatory failed gate |
| Orchestrator | Schedule immutable experiments | Mutate run inputs after start |
| MetaFilter model | Predict net R and ACCEPT/SKIP | Change size, risk, execution mode |
| RiskEngine | Compute size, limits, MVC and skip reasons | Be overridden by agents |
| Human approval | Promote candidate to defined shadow protocol | Enable LIVE merely by approving research |

## 16. QRE functional requirements

### FR-14 — Hypothesis Registry
Every hypothesis has immutable hypothesis_id/version, author, timestamp, rationale, falsifiable statement, market universe, timeframe, required data, benchmark, null hypothesis, parameter ranges, expected mechanism, failure modes and source references. Register before evaluation results are inspected.

### FR-15 — StrategySpec
A StrategySpec is typed, versioned and schema-validated. It defines strategy identity, hypothesis link, supported products/instruments, timeframe/calendar, data requirements, features, indicator formulas/warmup, entry/exit/stop/target/time-exit, parameter bounds/defaults/units, signal availability, TTL, test vectors and known limitations. It emits SignalIntent only. It cannot redefine canonical execution, fee, fill, risk, sizing, settlement, or accounting.

### FR-16 — Candidate Builder
MVP uses declarative specifications or deterministic templates. Generated Python is a later optional path and requires a tested sandbox. Candidate modules consume immutable input and return typed signal intents. They have no broker, network, secret, DB, risk-config, ledger-write, or host-filesystem access.

### FR-17 — Mandatory Test & Review Gate
Before any backtest, run spec validation, compile/static checks, unit tests, interface contract tests, deterministic fixtures, candle-closed/available_at checks, multi-timeframe alignment, prefix-invariance/lookahead tests, deterministic replay, resource limits, and sandbox checks where applicable. Any mandatory failure blocks backtest and sets REJECTED_FOR_TEST_FAILURE.

### FR-18 — Immutable Experiment Registry
Each run records run_id, hypothesis_id, candidate/spec hash, code commit, protocol/config hash, data snapshot ID/hash, instrument-spec snapshot hash, dependency lock hash, random seed, train/validation/test windows, worker plan, start/end timestamps, status, attempt IDs and artifact manifest. Inputs freeze at run start. Failed/aborted/incomplete trials remain recorded.

### FR-19 — Canonical Backtest
All trials call the same simulator and accounting path as baseline replay. A portfolio trial uses one shared Rp1m capital pool across venues. Independent worker jobs may partition independent experiments, not split one shared-capital portfolio into independent symbol accounts. Serial deterministic execution is the reference.

### FR-20 — Statistical Validation
Use chronological splits, train-only fitting, purge/embargo where labels overlap, walk-forward, fixed-order and re-sized cost stress, latency/gap/fill stress, concentration analysis, bootstrap/uncertainty, and trial-family/multiple-testing records. DSR/CPCV/WFE are reported only under an explicit protocol and when mathematically defined. Holdout remains single-reveal.

### FR-21 — Verdict & Promotion
Verdicts: DRAFT, BLOCKED, REJECTED_FOR_TEST_FAILURE, INCOMPLETE, REJECTED, INCONCLUSIVE, ELIGIBLE_FOR_SHADOW, SHADOW_APPROVED, LIVE_REVIEW_REQUIRED. Every verdict includes evidence references, limitations, reviewer, protocol and timestamp. No automated verdict enables broker demo or LIVE. ELIGIBLE_FOR_SHADOW requires human approval and a version-locked shadow protocol before prospective run.

### FR-22 — Bounded Backtest Workers
Parallel workers are introduced only after serial repeatability, ledger reconciliation, crash recovery, and serial/parallel equivalence tests pass. Workers have explicit CPU/RAM/disk/time/concurrency budgets, immutable inputs, idempotent attempts, isolated outputs and verified aggregation. Missing partitions, hash mismatch, timeout or partial output yields INCOMPLETE.

### FR-23 — Research Dashboard
Dashboard exposes hypothesis, candidate, test gate, run/worker, validation, coverage, ledger and verdict evidence. It is a separate read-only process bound to localhost and opens SQLite in read-only mode. It has no order, resume, credentials, risk mutation, destructive or LIVE controls.

## 17. Candidate verdict semantics

- DRAFT: hypothesis/spec incomplete.
- BLOCKED: unsupported market/data/contract or unresolved prerequisite.
- REJECTED_FOR_TEST_FAILURE: mandatory code, schema, causal or sandbox gate failed.
- INCOMPLETE: missing data/worker/partition/artifact or unreconciled run.
- REJECTED: completed evidence fails frozen research criteria.
- INCONCLUSIVE: sample, uncertainty or robustness evidence insufficient.
- ELIGIBLE_FOR_SHADOW: research gates passed; may be proposed for shadow approval.
- SHADOW_APPROVED: owner approved a defined prospective shadow protocol.
- LIVE_REVIEW_REQUIRED: informational state only; requires separate venue, legal, operational and owner review.

## 18. Non-functional requirements

- Deterministic: same immutable inputs produce same outputs within declared numeric tolerance.
- Auditable: every decision and artifact is linked to immutable hashes and timestamps.
- Causal: no future information at signal time.
- Safe: candidate code is untrusted and least-privilege.
- Recoverable: interrupted jobs are marked and resumed idempotently.
- Bounded: workers enforce resource/time quotas.
- Explainable: metrics include definitions, costs, sample size and limitations.
- Local-first: no external service is required for core replay after data snapshot acquisition.
- Read-only UX: dashboard cannot mutate trading state.

## 19. Acceptance criteria

QRE is accepted when:
1. Hypothesis and StrategySpec can be created, versioned, validated and retrieved.
2. Candidate cannot override canonical risk, fill, fees, ledger or execution.
3. Mandatory tests block failed candidates before backtest.
4. A serial run is deterministic and reproducible from its manifest.
5. All trials including failures are registered.
6. Shared-capital ledger reconciles across venues.
7. Walk-forward and stress outputs include provenance and uncertainty.
8. Holdout single-reveal controls are preserved.
9. Verdicts cannot automatically promote to live.
10. Dashboard is read-only and displays evidence/freshness/status.
11. Parallel workers, when enabled, match serial results within defined tolerance and incomplete work never yields PASS.

## 20. Dependencies and release gates

QRE depends on M0–M2 canonical catalog, ledger, risk, data, calendar, fill and replay foundations. AI strategy authoring and MetaFilter research begin only after baseline replay is reproducible. Arbitrary candidate Python requires a hardened sandbox; until then, only declarative templates are allowed. Parallel workers require a proven serial baseline. Agent orchestration is a later milestone, not a prerequisite for deterministic research.
