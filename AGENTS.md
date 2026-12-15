# AGENTS.md — AI Trading Arthur

> Dokumen instruksi operasional untuk Antigravity, Codex, Claude Code, Gemini CLI, dan seluruh coding/research agents yang bekerja pada repository ini.
> Sumber kebenaran produk: [PRD](PRD_AI_TRADING_ARTHUR.md), [Master Blueprint](MASTER_BLUEPRINT_PLAN.md), [DECISIONS](docs/agent/DECISIONS.md), [PROJECT_STATE](docs/agent/PROJECT_STATE.md).

## 1. Misi

Bangun AI Trading Arthur sebagai sistem riset, simulasi, validasi, dan pemantauan strategi multi-pasar yang dapat diaudit. Quant Research Engine adalah subsistem dari produk utama, bukan aplikasi trading kedua. Prioritasnya adalah kebenaran data, kausalitas, akuntansi, risiko, reproduktibilitas, dan keamanan—bukan banyaknya agent atau kecanggihan UI.

## 2. Aturan prioritas dokumen

Jika instruksi bertentangan, gunakan urutan berikut:
1. Arahan eksplisit terbaru dari pemilik repository.
2. Keputusan aktif dalam `docs/agent/DECISIONS.md`.
3. PRD aktif `PRD_AI_TRADING_ARTHUR.md`.
4. Master Blueprint `MASTER_BLUEPRINT_PLAN.md` dan roadmap tahapannya.
5. `docs/agent/PROJECT_STATE.md` serta `OPEN_TASKS.md`.
6. Riset historis `research/`, dokumen Word awal, dan `graphify-out/` hanya sebagai referensi historis.

Jangan menghidupkan kembali keputusan lama D-001–D-011 jika sudah digantikan D-012–D-025. Jika menemukan konflik baru, jangan memilih diam-diam: dokumentasikan opsi, dampak, dan minta keputusan pemilik.

## 3. Konteks proyek yang tidak boleh berubah tanpa keputusan pemilik

- Modal satu portofolio gabungan: Rp1.000.000 per trial.
- Risiko dasar: 0,25% ekuitas per trade; daily loss cap 1%; maksimal 2 entry per hari; maksimal 1 posisi terbuka global pada baseline.
- Drawdown pause 3% dan 5% diuji sebagai trial terpisah dengan risiko per trade yang sama.
- Profil historis 1,40% dan 2,25% nonaktif secara default.
- Katalog: instrumen forex yang ditemukan, aset/pasangan crypto, dan seluruh saham IDX; coverage aktual wajib diungkapkan.
- Jalur implementasi awal: crypto spot dan saham tunai. Produk lain hanya jika kontrak, data, kalender, biaya, settlement, dan aturan venue terwakili.
- Mode awal: RESEARCH, HISTORICAL_REPLAY, PROSPECTIVE_SHADOW. Broker demo membutuhkan adapter dan pemeriksaan akun terpisah.
- LIVE dinonaktifkan secara default dan tidak boleh diaktifkan oleh agent, hasil backtest, konfigurasi kandidat, atau tombol dashboard.
- SQLite WAL adalah durable state authority. JSONL, CSV, HTML, dan dashboard adalah ekspor/view turunan.
- Dashboard 100% read-only, proses terpisah, bind localhost.
- Python 3.11+ dan target pengembangan lokal Linux.

## 4. Status dan kejujuran implementasi

Repository saat ini adalah spesifikasi dan perencanaan. Jangan mengklaim engine, data feed, unit test, backtest, hasil profit, worker farm, dashboard, atau integrasi broker telah tersedia sebelum file, test, dan bukti eksekusinya ada.

Setiap laporan kerja harus membedakan:
- SPECIFIED: persyaratan tertulis.
- IMPLEMENTED: kode sudah ada.
- TESTED: test yang relevan benar-benar dijalankan dan lulus.
- VERIFIED: perilaku dibuktikan dengan fixture/data/simulasi yang sesuai.
- BLOCKED / NOT IMPLEMENTED: belum tersedia atau bergantung keputusan/sumber eksternal.

Jangan menulis hasil simulasi sintetis seolah-olah hasil pasar historis. Jangan menyebut backtest menguntungkan sebagai bukti profitabilitas live.

## 5. Arsitektur dan batas tanggung jawab

Komponen kanonis:
- InstrumentCatalog dan InstrumentSpec.
- DataAdapter, DataQuality, Calendar dan Feature/Bar availability.
- Strategy interface yang hanya menghasilkan SignalIntent.
- AI MetaFilter (Ridge baseline) yang hanya ACCEPT/SKIP.
- Allocator dan RiskEngine.
- Canonical Fill/Cost Model.
- ExecutionAdapter (RESEARCH/REPLAY/SHADOW dahulu).
- Ledger dan state machine.
- Reporter, Trial Registry, Candidate Registry.
- Quant Research Orchestrator dan bounded worker runtime.
- Dashboard read-only.

Semua jalur replay, shadow, dan adapter yang diizinkan harus memakai fungsi biaya, fill, sizing, risk, ledger, dan PnL kanonis. Jangan membuat simulator kedua khusus Quant Research Engine.

LLM research agents berbeda dari AI MetaFilter. Agent boleh menyusun hipotesis, StrategySpec, patch kandidat, dan laporan. Agent tidak boleh mengubah RiskConfig, LotSizer, kill switch, credential, ledger, execution mode, atau LIVE permission.

## 6. Safety & security invariants

DILARANG:
- Mengirim order live atau mengaktifkan LIVE.
- Mengakses atau mencetak secret, token, password, private key, atau credential.
- Menjalankan candidate code tanpa sandbox.
- Memberi candidate code akses jaringan, filesystem host, environment secrets, database utama, broker API, atau proses utama.
- Mengubah biaya, fill, risk, calendar, data, atau ledger untuk memperbaiki hasil kandidat.
- Mengakses future bars, future labels, holdout, atau hasil trial lain ketika tidak diizinkan protokol.
- Menghapus atau menimpa trial, holdout reveal history, atau audit log.
- Menjalankan eksperimen dengan input berubah setelah run dimulai.
- Menganggap worker partial, stale, atau gagal sebagai PASS.

Candidate code diperlakukan sebagai untrusted code. Isolasi minimal: subprocess/container terpisah, non-root, no network, read-only input, output directory terbatas, CPU/memory/time limits, dependency allowlist/lock, dan cleanup. Jika sandbox belum tersedia, gunakan declarative StrategySpec/template saja; jangan mengeksekusi arbitrary generated Python.

## 7. Cara bekerja

Sebelum mengubah kode:
1. Baca dokumen prioritas dan PROJECT_STATE.
2. Periksa tree, implementasi aktual, tests, dependencies, dan git status.
3. Identifikasi kontrak yang sudah ada; jangan mengarang struktur package.
4. Buat implementation plan kecil dengan file yang akan berubah, risiko, dan test.
5. Pertahankan backward compatibility atau dokumentasikan migrasi.
6. Kerjakan satu milestone vertikal, bukan scaffolding luas tanpa perilaku.

Setelah mengubah kode:
1. Jalankan formatter/linter/type checker yang memang dikonfigurasi repo.
2. Jalankan unit tests terkait, lalu regression suite yang tersedia.
3. Tambahkan tests untuk setiap bug atau kontrak baru.
4. Periksa git diff dan secret leakage.
5. Perbarui PROJECT_STATE, OPEN_TASKS, DECISIONS (hanya bila keputusan baru), dan changelog.
6. Laporkan command yang dijalankan dan hasil sebenarnya. Jika tidak dapat menjalankan test, katakan secara eksplisit.

Jangan membuat dependency baru sebelum membandingkan kebutuhan, maintenance, lisensi, kompatibilitas Python/Linux, dan ukuran dependency. Hindari overengineering dan agent swarm sebelum fondasi deterministic selesai.

## 8. Definisi selesai

Task selesai hanya jika:
- Acceptance criteria task terpenuhi.
- Tests relevan lulus atau blocker dinyatakan.
- Diff tidak mengandung perubahan tidak terkait.
- Dokumentasi dan state repo diperbarui.
- Tidak ada pelanggaran safety boundary.
- Tidak ada klaim implementasi yang tidak didukung bukti.

## 9. Workflow Git

- Periksa branch dan working tree sebelum perubahan.
- Ikuti instruksi pemilik terkait target branch. Jika pemilik meminta main, commit langsung ke main; selain itu gunakan branch fitur.
- Jangan force-push, rewrite history, menghapus branch, atau merge PR tanpa otorisasi eksplisit.
- Commit kecil dengan pesan deskriptif.
- Jangan commit data market berlisensi, database lokal, credentials, model binaries besar, atau artifacts eksperimen mentah ke git.
- Setelah commit, verifikasi SHA dan file yang berubah.

## 10. Format laporan agent

Gunakan struktur:
1. Ringkasan hasil.
2. File yang dibuat/diubah.
3. Keputusan/assumption.
4. Test command dan hasil.
5. Known limitations / blocker.
6. Next task yang benar-benar siap dikerjakan.

Jangan menandai milestone selesai hanya karena dokumennya selesai.
