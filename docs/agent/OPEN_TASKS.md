# OPEN_TASKS — AI Trading Arthur

Spesifikasi aktif [PRD v3.0](../../PRD_AI_TRADING_ARTHUR.md), [Master Plan v4.0](../../PLAN_AI_TRADING_ARTHUR.md), [Master Blueprint v4.0](../../MASTER_BLUEPRINT_PLAN.md), [Dashboard Blueprint v1.0](../../DASHBOARD_BLUEPRINT.md), dan [Antigravity Execution Plan v1.0](../../ANTIGRAVITY_EXECUTION_PLAN.md). Ikuti [AGENTS.md](../../AGENTS.md) dan [SKILLS.md](../../SKILLS.md).

## Urutan prioritas

Task Antigravity pertama adalah **ATX-000 repository reconnaissance** sesuai execution plan. Jangan membuat scaffolding sebelum memeriksa tree, runtime, working tree, dependency, schema, tests dan CI. Setelah reconnaissance disetujui oleh acceptance gate, lanjutkan M0 lalu M1. Jangan mulai agent swarm, arbitrary generated Python, dashboard runtime terhadap schema yang belum stabil, atau worker farm sebelum fondasi serial deterministik, ledger dan replay terbukti. Dashboard design sudah dispesifikasikan; implementasi fungsional mengikuti dependency M2–M4.

## M0 — Konfigurasi dan katalog tiga pasar

- [ ] Periksa tree/runtime dan working tree; jangan mengasumsikan package belum ada sebelum reconnaissance.
- [ ] Buat pyproject dan paket Python minimal yang mudah dijalankan pada Linux bila memang belum ada.
- [ ] Implementasikan loader protocol, validasi angka/profil/path dan immutable run manifest.
- [ ] Buat InstrumentSpec bertanggal, catalog snapshot serta coverage report.
- [ ] Dukung impor CSV/Parquet untuk FOREX, CRYPTO dan IDX_EQUITY.
- [ ] Uji simbol berulang pada venue berbeda, pagination fixture, perubahan status dan field UNKNOWN.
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
- [ ] Dashboard static/report views harus membaca artefak laporan kanonis; bukan membuat hitungan PnL/risk alternatif.

## M3 — QRE MVP dan AI MetaFilter

- [ ] Hypothesis Registry dan StrategySpec schema/version/hash.
- [ ] Declarative strategy templates/DSL; jangan izinkan arbitrary generated Python sebelum sandbox tersedia.
- [ ] Candidate Registry dan immutable artifact manifest.
- [ ] Mandatory schema, compile/static, unit, contract, deterministic fixture dan prefix-invariance tests.
- [ ] Append-only trial registry termasuk failed/aborted/incomplete trials.
- [ ] Ridge MetaFilter dengan target net R; Logistic hanya trial pembanding dengan outcome lengkap.
- [ ] Walk-forward, train-only preprocessing, purge/embargo, holdout single-reveal.
- [ ] Paired stationary bootstrap, sample adequacy, konsentrasi dan uncertainty report.
- [ ] Benchmark pasif saham/kripto dengan eksposur dijelaskan.
- [ ] DSR/CPCV opsional sesuai protokol; WFE undefined harus dilaporkan.
- [ ] Verdict DRAFT/BLOCKED/REJECTED_FOR_TEST_FAILURE/INCOMPLETE/REJECTED/INCONCLUSIVE/ELIGIBLE_FOR_SHADOW.
- [ ] Human approval untuk setiap prospective shadow protocol.
- [ ] Dashboard research pipeline, candidate detail, dan validation views menggunakan registries/artifacts nyata; tidak membuat status sintetis.

## M4 — Prospektif dan dashboard read-only

- [ ] Mulai feed dan shadow simulation setelah mekanika M2 stabil.
- [ ] Pilih venue dan alokasi kas awal per trial sebelum replay/prospektif.
- [ ] Uji stale feed, restart, intent/outbox, UNKNOWN dan rekonsiliasi sebelum retry.
- [ ] Dashboard terpisah, localhost-only, SQLite read-only; tanpa order/resume/credential controls.
- [ ] Ikuti [Dashboard Blueprint](../../DASHBOARD_BLUEPRINT.md): overview, research, runs, performance, validation, coverage, ledger, health dan audit.
- [ ] API hanya menyediakan read resources; koneksi SQLite read-only diverifikasi dengan tes write-denied.
- [ ] Tampilkan provenance, coverage, mode, freshness, net cost, drawdown, uncertainty dan skip reasons.
- [ ] Uji loopback binding, path traversal, query bounds, redaksi secrets, DB busy/restart dan isolasi outage dashboard.
- [ ] Pilih notifikasi dan broker demo bridge hanya saat diperlukan; verifikasi account type DEMO.
- [ ] Akumulasi data prospektif 6–12 bulan sesuai kecukupan data.

## M5 — Bounded parallel backtest workers

- [ ] Serial replay deterministik dan ledger reconciliation lulus terlebih dahulu.
- [ ] Buat worker contract: immutable manifest, run_id, attempt_id, idempotency key, resource budgets.
- [ ] Partisi hanya eksperimen independen; satu trial portofolio lintas venue tetap satu shared capital pool.
- [ ] Isolasi output, retry idempotent, timeout dan telemetry.
- [ ] Aggregator verifikasi seluruh partisi dan data/config hashes.
- [ ] Serial/parallel equivalence tests; incomplete worker tidak pernah menghasilkan PASS.

## M6 — Research agent orchestration

- [ ] Implementasikan role-limited Research Analyst, Spec Author, Strategy Builder, QA Reviewer dan Orchestrator.
- [ ] Prompt/version logging, structured outputs, schema validation dan cost budget.
- [ ] Candidate workspace dan patch-only workflow; human review untuk merge.
- [ ] Agent sandbox dan least-privilege policy; no secrets/network/trading execution.
- [ ] Agent tidak dapat mengubah RiskConfig, Ledger, kill switch, credentials, mode atau LIVE.

## M7 — Prospective evidence & operational review

- [ ] Kumpulkan prospective shadow evidence 6–12 bulan bila data tersedia.
- [ ] Kalibrasi biaya venue dan audit independen strategi.
- [ ] Review legal/regulatory/venue/account/product dan batas modal.
- [ ] Status akhir dapat INCONCLUSIVE; jangan memaksakan approval.
- [ ] Setiap jalur real-money memerlukan keputusan eksplisit baru dari Arthur.

## Tinjauan riil per venue

- [ ] Verifikasi entitas, kontrak/produk, akses API dan kebolehan mekanisme order.
- [ ] Jalur EA forex yang relevan mengklarifikasi PADG 32–33 dan cakupan skrip pribadi.
- [ ] Cocokkan fee, pajak, margin, withdrawal dan spesifikasi akun aktual.
- [ ] LIVE tetap disabled sampai keputusan owner dan review independen terpisah.

## Ketergantungan terbuka

Data historis, hak penggunaan, sumber saham intraday, venue/akun spesifik, biaya aktual, kapasitas mesin, sandbox technology, alert channel dan broker demo bridge belum ditetapkan. Fixture dan impor lokal memungkinkan M0–M1 berjalan sambil dependency eksternal diselesaikan.
