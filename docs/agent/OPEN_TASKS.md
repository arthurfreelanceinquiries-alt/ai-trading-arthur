# OPEN_TASKS — AI Trading Arthur

Spesifikasi aktif [Plan v3.0](../../PLAN_AI_TRADING_ARTHUR.md) dan [PRD v2.0](../../PRD_AI_TRADING_ARTHUR.md).

## M0 — Konfigurasi dan katalog tiga pasar

- [ ] Buat pyproject dan paket Python minimal yang mudah dijalankan pada Linux.
- [ ] Implementasikan loader protocol v2.0.0, validasi angka/profil/path dan run manifest.
- [ ] Buat InstrumentSpec bertanggal, catalog snapshot serta coverage report.
- [ ] Dukung impor CSV/Parquet untuk FOREX, CRYPTO dan IDX_EQUITY.
- [ ] Uji simbol berulang pada venue berbeda, pagination fixture, perubahan status dan field yang belum diketahui.
- [ ] Siapkan fixture sintetis berlabel per pasar, termasuk kurs, calendar dan spesifikasi biaya.

## M1 — Ledger, risiko dan trace

- [ ] Ledger persisten dengan posting berpasangan, kas tersedia, reservasi, aset, piutang/kewajiban dan transfer.
- [ ] Validasi alokasi modal gabungan tepat Rp1 juta dan identitas trial terpisah.
- [ ] Kalkulator quantity dengan minimum/step/notional, tick rounding, kas/margin venue dan MVC dinamis.
- [ ] Risiko dasar 0,25%, daily cap 1%, dua entry/hari dan satu posisi global.
- [ ] Jeda 3% dan 5% pada dua trial dengan risiko per transaksi identik.
- [ ] Profil 1,40% dan 2,25% hanya sebagai konfigurasi tambahan nonaktif.
- [ ] Satu fungsi fill/PnL/fee untuk simulator, label dan laporan. Spread/slippage pada fill tidak dibebankan ulang.
- [ ] Target net 2R memakai planned risk dan biaya target yang konsisten.
- [ ] CLI catalog import dan trace-signal per pasar, menunjukkan fill serta skip.
- [ ] Regresi contoh PRD, termasuk Rp977.950 setelah loss dan daily remaining Rp1.000.
- [ ] Jurnal, equity dan total kas/aset/biaya harus cocok eksak.

## M2 — Data nyata dan replay

- [ ] Forex, ambil katalog sumber dan periksa Dukascopy sebagai kandidat feed. Catat hak penggunaan dan perbedaan venue.
- [ ] Kripto, cocokkan daftar bursa dengan katalog venue, minimum order dan price increment aktual.
- [ ] Saham, impor daftar BEI serta historis berlisensi/berkas yang asalnya diketahui. Ukur cakupan historis dan aksi korporasi.
- [ ] Cache, rate limit, retry dan checkpoint download dengan laporan semua sumber yang gagal.
- [ ] Event time/available_at, candle tertutup, kalender, DST, suspensi, maintenance dan stale feed.
- [ ] Replay bid/ask atau model fill berlabel, OHLC ambiguity dan partial fill.
- [ ] Biaya bertanggal, rounding, konversi, settlement dan transfer latency.
- [ ] Fixed-order stress dan rerun dengan sizing ulang, termasuk pelanggaran risiko/seluruh order skip.
- [ ] Laporan HTML lokal untuk coverage, kas lintas venue, PnL, DD dan reason skip.

## M3 — AI dan validasi

- [ ] Donchian dasar/cash lebih dahulu, lalu fitur kausal dan label dari simulator yang sama.
- [ ] Ridge dengan target net R. Logistic hanya pada trial yang mendefinisikan probabilitas serta seluruh outcome.
- [ ] Walk-forward dengan seluruh transformasi fit pada train, purge interval label dan embargo.
- [ ] Trial registry yang mengikutsertakan varian model, simbol, risiko dan parameter.
- [ ] Holdout 12 bulan jika data memadai, catatan reveal persisten terpisah dari run folder.
- [ ] Bootstrap paired stationary, sample adequacy, konsentrasi dan ketidakpastian.
- [ ] Benchmark pasif saham/kripto dengan eksposur dijelaskan.
- [ ] DSR/CPCV opsional dengan asumsi terdaftar. WFE undefined ditampilkan.
- [ ] Status ELIGIBLE, INCONCLUSIVE atau REJECTED dengan alasan per kandidat dan kelas aset.

## M4 — Prospektif dan adapter demo

- [ ] Mulai pengumpulan feed serta shadow simulation setelah mekanika M2 stabil.
- [ ] Pilih venue dan alokasi kas awal per trial sebelum replay/prospektif.
- [ ] Verifikasi account type DEMO pada adapter broker demo sebelum order.
- [ ] Uji intent/reserve/outbox dan UNKNOWN, rekonsiliasi orders+positions+history sebelum retry.
- [ ] Uji restart pada send/ack/partial fill/cancel dan proteksi exit saat entry dijeda.
- [ ] Dashboard read-only terpisah, localhost, menampilkan mode dan timestamp.
- [ ] Pilih notifikasi lokal, kemudian Telegram bila akun/kanal sudah ditentukan.
- [ ] Kalibrasi biaya aktual. Tambah CUSUM/SPRT hanya setelah model dan false-alarm budget ditetapkan.
- [ ] Akumulasi data prospektif 6–12 bulan untuk sasaran horizon terkait.

## Tinjauan riil per venue

- [ ] Hasil yang memadai, kapasitas modal dan kerugian yang sanggup diterima ditinjau Arthur.
- [ ] Verifikasi entitas, kontrak/produk, akses API dan kebolehan mekanisme order.
- [ ] Jalur EA forex yang relevan mengklarifikasi PADG 32–33, termasuk cakupan skrip pribadi.
- [ ] Cocokkan fee, pajak, margin, withdrawal dan spesifikasi akun aktual.
- [ ] Aktivasi riil memerlukan keputusan eksplisit untuk akun, alokasi dan profil risiko tertentu.

## Ketergantungan yang benar-benar masih terbuka

Data historis seluruh instrumen, hak penggunaan data, sumber saham intraday, venue/akun spesifik dan alokasi kas untuk trial pasar nyata belum dipilih. Fixture dan impor lokal memungkinkan M0–M1 berjalan sambil ketergantungan tersebut diselesaikan.
