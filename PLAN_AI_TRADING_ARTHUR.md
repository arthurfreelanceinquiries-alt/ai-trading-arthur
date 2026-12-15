# AI Trading Arthur — Master Plan v4.0 (v3.0 baseline + QRE extension)

Tanggal revisi 3 Desember 2026. Pemilik produk Arthur Reezan. Modal gabungan Rp1.000.000. Lingkungan lokal Linux dan Python 3.11+. Spesifikasi teknis berada pada [PRD v2.0](PRD_AI_TRADING_ARTHUR.md).

## 1. Tujuan dan ukuran keberhasilan

Bangun sistem yang menguji peluang forex, kripto dan saham Indonesia secara otomatis. Arthur ingin pertumbuhan modal pada horizon 6–12 bulan dan menerima kemungkinan bulan rugi. Keuntungan masih harus dibuktikan.

Ukur hasil bersih dalam rupiah dan persen setelah biaya transaksi, pajak, konversi, transfer dan biaya alat tambahan yang benar-benar digunakan. Laporkan penurunan dari puncak, waktu pulih, periode rugi dan ketidakpastian hasil.

Keberhasilan rekayasa adalah keputusan yang dapat ditelusuri dan direproduksi. Keberhasilan riset adalah hasil di luar data latih yang bertahan pada pengujian biaya dan periode berbeda. Penemuan bahwa suatu strategi atau venue tidak cocok dengan modal Rp1 juta menjadi hasil penelitian yang dapat diterima.

## 2. Cakupan tiga pasar

| Pasar | Daftar riset | Syarat agar dapat diuji |
| --- | --- | --- |
| Forex | Seluruh pasangan dari gabungan katalog penyedia, termasuk mayor, cross, eksotis, regional dan rupiah | Kontrak, harga, kurs, lot, biaya, kalender dan margin diketahui |
| Kripto | Daftar aset bursa dan seluruh pasangan aktif pada venue yang diperiksa | Identitas aset, minimum notional/quantity, data, fee dan pajak diketahui |
| Saham Indonesia | Seluruh saham BEI, semua sektor dan papan, termasuk riwayat delisting | Status pada tanggal historis, sesi, lot, fraksi harga dan aksi korporasi diketahui |

Daftar instrumen diambil dari snapshot yang dapat diaudit. Laporan mencantumkan jumlah ditemukan, memiliki data, dapat diuji dan tertunda per alasan. Instrumen baru masuk saat katalog diperbarui. Cakupan aktual dibatasi sumber yang berhasil diambil dan tercatat.

Pasangan mata uang dan jenis produk forex dicatat terpisah. Spot, kontrak bergulir, forward termasuk NDF, FX swap, currency swap, futures dan opsi mempunyai kebutuhan adapter serta data berbeda. Pasangan rupiah dapat masuk sebagai referensi jika tidak tersedia sebagai kontrak eksekusi. Produk tanpa adapter diberi status UNSUPPORTED_CONTRACT.

Kripto spot dan saham tunai menjadi jalur implementasi awal. Derivatif kripto dicatat sebagai riset lanjutan dengan kebutuhan margin, pendanaan, likuidasi dan verifikasi produk tersendiri. Aset tokenisasi saham pada venue kripto mempunyai identitas produk venue sendiri.

### Sumber awal

- Forex memakai katalog penyedia. MT5 symbols_get adalah salah satu opsi terminal terhubung. Dukascopy merupakan kandidat historis yang perlu dikalibrasi ke venue tujuan. MIFX menjadi contoh profil biaya.
- Kripto mencocokkan daftar aset bursa dengan katalog venue, misalnya pasangan pada API publik Indodax. Minimum order berasal dari respons aktual dan tanggal berlakunya.
- Saham menggunakan daftar BEI dan data dari sumber yang hak aksesnya jelas. Impor CSV/Parquet lokal menjadi jalur awal. Kelengkapan intraday seluruh saham belum terverifikasi.
- Snapshot mentah, tanggal akses, identitas sumber, hash dan hak penggunaan dicatat. Cache dan antrean mengikuti rate limit. Ketiadaan feed tidak menghalangi pembangunan parser serta fixture mekanika.
- Katalog historis mempertahankan aset yang delisting, perubahan simbol dan aksi korporasi agar pemilihan saham/kripto pada masa lalu tidak memakai daftar masa kini saja.

[SOURCES](docs/agent/SOURCES.md) mencatat rujukan primer dan batas klaim.

## 3. Satu modal lintas pasar

Satu trial memakai total awal Rp1.000.000. Alokasi kas per venue dibekukan sebelum trial dan jumlahnya harus sama dengan modal total. Saldo dalam perpindahan atau menunggu penyelesaian baru dapat dipakai di tujuan setelah dikreditkan.

Trial pembanding dapat masing-masing dimulai Rp1 juta. Hasil kelayakan lintas pasar memakai satu portofolio dengan dana gabungan Rp1 juta, lokasi kas dan waktu transfer yang nyata dalam simulasi.

Ledger mencatat kas tersedia, kas dipesan, piutang penyelesaian, kewajiban, aset, margin, biaya dan PnL. Konversi rupiah memakai kurs bertanggal yang tersedia saat itu. Stablecoin mempunyai harga konversinya sendiri. Pasar reguler saham BEI diselesaikan T+2 hari bursa. [Mekanisme BEI](https://www.idx.co.id/id/produk/mekanisme-dan-jam-perdagangan)

## 4. Risiko dasar dan eksperimen pembanding

| Parameter | Nilai awal |
| --- | --- |
| Risiko per transaksi | 0,25% ekuitas saat sinyal, Rp2.500 pada awal trial |
| Rugi harian | 1% ekuitas awal hari, hari portofolio Asia/Jakarta |
| Maksimum entry per hari | 2 untuk seluruh portofolio |
| Maksimum posisi terbuka | 1 untuk baseline |
| Jeda dari puncak | Dua trial paralel, 3% dan 5% |
| Margin saham dan pinjaman kripto | Nonaktif |
| Profil forex lama | 1,40% dan 2,25%, tambahan nonaktif secara default |

Parameter tersebut merupakan asumsi awal eksperimen. Setiap perubahan profil membuat trial baru. Perbandingan jeda 3% versus 5% memakai risiko per transaksi yang sama agar efek ambangnya dapat dinilai.

Anggaran entry adalah nilai terkecil antara batas per transaksi, sisa rugi harian dan sisa jarak ke ambang penurunan. Risiko order tertunda dicadangkan. Jumlah dibulatkan ke bawah dan sinyal dilewati jika di bawah minimum produk.

Banyak skip pada forex merupakan temuan kelayakan. Laporkan bersama modal minimum. Kenaikan risiko dan perubahan jarak stop harus memiliki hipotesis tersendiri.

Pertahankan gagasan dua buku sebagai diagnostik opsional. Buku executable mengikuti lot, dana dan aturan venue. Buku continuous dapat menguji ukuran pecahan hipotetis dengan biaya yang definisinya eksplisit. Label continuous adalah hasil penelitian yang tidak memenuhi ukuran venue, dan tidak masuk bukti kelayakan modal riil.

Pada puncak Rp1 juta, ambang 3% adalah Rp970.000 dan 5% adalah Rp950.000. Ambang dihitung ulang saat puncak naik. Jeda memblokir entry dan membatalkan order pembuka tertunda. Pengelolaan keluar serta proteksi posisi tetap aktif.

Proyeksi risiko bukan jaminan harga keluar. Gap, suspensi atau antrean jual bisa menghasilkan kerugian di luar proyeksi. Simulasi mencatat overshoot dan lamanya posisi belum dapat ditutup.

## 5. Harga, biaya dan modal minimum

Pembelian memakai ask dan penjualan memakai bid. Spread yang tercermin pada fill menjadi atribusi biaya. Komisi, pajak, swap dan biaya eksplisit lain dibukukan satu kali.

Definisi stop, biaya dan target identik pada eksekusi, pelabelan AI dan laporan. Target net 2R mencakup risiko sampai stop beserta biaya, lalu menambahkan biaya untuk mencapai target. [PRD bagian 5](PRD_AI_TRADING_ARTHUR.md#5-harga-biaya-dan-label-hasil) menjelaskan formula.

MVC dihitung per sinyal berdasarkan risiko, kas pembelian atau margin, biaya, kurs, aturan ukuran dan cadangan yang tersedia. Hitung ulang setelah setiap perubahan ekuitas atau spesifikasi.

Contoh profil forex lama memberi risiko Rp22.050 pada stop 14 pip di 0,01 lot. Pada risiko 2,25%, MVC dari syarat risiko saja Rp980.000. Satu kerugian menurunkan ekuitas menjadi Rp977.950 dan anggaran berikutnya Rp22.003,875. Sinyal identik harus dilewati. Contoh ini memeriksa mekanika dan belum membuktikan keberlanjutan strategi.

MIFX menyebut spread Ultra Low mulai 0,3 pip. Sampel per sesi dibutuhkan untuk memperkirakan distribusi biaya, termasuk pembulatan komisi. Profil promosi menjadi indikasi awal yang berstatus belum dikalibrasi. [Biaya MIFX](https://support.mifx.com/hc/id/articles/1500010227942-Berapa-Besar-Komisi-Spread-di-MIFX)

## 6. Strategi dasar dan AI

Baseline awal memakai penembusan kisaran 20 candle selesai pada forex/kripto per jam. Saham dapat memakai candle harian jika intraday belum tersedia. ATR 14 dihitung dari data yang tersedia, stop awal 1,5 ATR dan ukuran ditentukan setelah stop dibulatkan sesuai tick. Target awal net 2R dan batas tahan 12 candle aktif adalah parameter baseline.

Entry hanya terjadi setelah candle sinyal selesai. Saham tunai dan kripto spot hanya membeli, menutup posisi atau menyimpan kas. Posisi jual forex mengikuti kontrak. Mekanisme lelang dan suspensi memakai adapter sesuai venue.

AI awal memakai Ridge untuk memprediksi net R dari hasil mesin eksekusi yang sama. Model menerima atau melewatkan sinyal dan tidak mengubah risiko. Model per pasar atau pooling berpenanda pasar dapat diuji dalam data latihan.

Ketika sinyal bersamaan, baseline mengurutkan kekuatan breakout relatif ATR, lalu instrument_id sebagai pemutus seri. Filter AI mengevaluasi urutan yang sama. Pemeringkatan lintas pasar dengan skor AI menjadi eksperimen terpisah yang dicatat dalam trial registry.

## 7. Bukti pengujian

- Simpan event time, receive time, timezone, harga, status pasar, versi spesifikasi, kurs dan asal data.
- Latih pada masa lalu dan uji pada periode berikutnya. Contoh awal train 24 bulan/test 3 bulan diterapkan ketika riwayat mencukupi. Purge label latihan yang menyeberangi batas uji.
- Semua normalisasi, pemilihan fitur, HMM dan tuning berada dalam fold latihan. Sisihkan holdout 12 bulan sebelum pemilihan akhir bila datanya cukup.
- Kekurangan riwayat diberi INSUFFICIENT_HISTORY. Aset baru dapat dikumpulkan prospektif.
- Catat seluruh trial, termasuk profil risiko, simbol dan konfigurasi yang gagal. Holdout yang telah dilihat menjadi bagian sejarah penelitian.
- Bandingkan kas berbunga nol, strategi dasar dan versi AI pada modal serta risiko yang sama. Tambahkan benchmark pasif pada saham/kripto dengan eksposur dijelaskan.
- Laporkan rolling 6/12 bulan, median, periode terburuk, proporsi positif, penurunan, waktu pulih, kontribusi pasar, jumlah transaksi dan alasan skip.
- Bootstrap berblok memberi rentang ketidakpastian selisih harian AI dan dasar. Jendela yang tumpang tindih berbagi data. Hasil tipis atau tidak pasti diberi INCONCLUSIVE.
- DSR dan CPCV menjadi audit tambahan dengan asumsi eksplisit. WFE hanya dihitung saat IS positif dan metrik pembilang/penyebut sebanding. Rumus yang tidak terdefinisi dilaporkan.
- Stress biaya menguji 2× spread dan slippage dengan order dasar dibekukan, lalu simulasi ulang yang sizing-nya dihitung kembali. Kedua hasil ditampilkan agar tambahan skip tidak menyamarkan dampak biaya.
- Ambiguitas OHLC memakai skenario konservatif dan batas hasil terbaik/terburuk. Jika kesimpulan berubah, minta data lebih rinci.
- Uji gap, partial fill, order ditolak, data basi serta restart setelah venue menerima order sebelum respons disimpan.

Promosi membutuhkan hasil OOS positif, ketahanan biaya, kecukupan bukti, pemeriksaan konsentrasi dan evaluasi independen yang mendukung. Jika AI gagal memberi nilai tambah, strategi dasar tetap dinilai atas hasilnya sendiri.

## 8. Tahapan

| Tahap | Sasaran waktu | Hasil yang bisa diperiksa |
| --- | --- | --- |
| M0 | Awal minggu 1 | Struktur Python, konfigurasi simulasi dan impor katalog tiga pasar, termasuk CSV |
| M1 | Minggu 1 | Ledger gabungan, risiko/MVC, CLI trace per pasar, fixture fill dan skip serta rekonsiliasi |
| M2 | Minggu 2–3 | Adapter data, kalender dan replay kausal, audit cakupan, benchmark serta HTML laporan |
| M3 | Minggu 3–5 | Filter AI, walk-forward, trial registry, stress biaya dan keputusan per kandidat |
| M4 | Setelah mekanika M2 stabil | Pengumpulan prospektif dan shadow simulation, dashboard lokal, pengamatan 6–12 bulan |
| Tinjauan riil | Setelah bukti mencukupi | Penilaian per akun, venue dan konfigurasi yang ditetapkan Arthur |

Waktu merupakan estimasi kerja yang diperbarui setelah volume data dan kapasitas mesin diketahui. Pengumpulan prospektif dapat berjalan sambil riset AI berlangsung. Uji order demo broker memerlukan adapter demo tervalidasi.

## 9. Operasional dan jalur riil

Ledger persisten adalah catatan utama. Intent dan cadangan dana disimpan sebelum order demo dikirim. Timeout menghasilkan UNKNOWN yang wajib direkonsiliasi terhadap order aktif, posisi serta riwayat fill sebelum retry. Dashboard terpisah membaca data dan menampilkan status serta timestamp.

Jalur riil diperiksa per kelas aset dan venue. Pasal 32–33 PADG 26/2025 mengatur layanan EA pada Derivatif PUVA, termasuk pemeriksaan kemampuan margin Rp50 juta saat penyedia menerima pengguna layanan tersebut. Penerapan pada skrip pribadi dan produk yang dipilih tetap memerlukan klarifikasi yang sesuai. Ketentuan ini dicatat pada jalur forex yang relevan. [PADG 26/2025](https://www.bi.go.id/id/publikasi/peraturan/Documents/PADG-262025.pdf#page=18)

Kripto memerlukan kecocokan entitas, kanal, produk, biaya dan akses API. Saham memerlukan pemeriksaan perusahaan efek, aturan order elektronik dan penyelesaian. Sebelum transaksi riil, Arthur menetapkan akun, alokasi modal, risiko dan mekanisme yang diperbolehkan.

M0–M1 lokal dapat dimulai sesuai spesifikasi ini. Pilihan notifikasi, bridge dan akun demo tahap lanjut diselesaikan saat dibutuhkan. [Keadaan proyek](docs/agent/PROJECT_STATE.md) dan [pekerjaan berikutnya](docs/agent/OPEN_TASKS.md) mencatat status sebenarnya.

---

# Master Blueprint v4.0 — Integrated Quant Research Engine Extension

**Date:** 15 December 2026  
This section extends Master Plan v3.0 without changing its active capital, risk, market, mode, or accounting decisions. For the full architecture, agent boundaries, UI and M0–M7 execution roadmap see [MASTER_BLUEPRINT_PLAN.md](MASTER_BLUEPRINT_PLAN.md).

## 10. Quant Research Engine integration

The QRE pipeline is: Research Intake → Hypothesis Registry → StrategySpec → Candidate Builder → Test/Review Gate → Immutable Trial Registry → Canonical Simulator → Walk-Forward/Robustness → Verdict → Human-approved Shadow.

QRE is a module inside AI Trading Arthur. It reuses the main simulator, RiskEngine, allocator, canonical fill/cost functions, instrument catalog, calendars, ledger and report definitions. No second portfolio/accounting engine is permitted.

### 10.1 Research agents and MetaFilter are separate

LLM agents assist with hypothesis/specification/code/test review and research reports. The predictive MetaFilter remains a separate Ridge-first model that predicts net R and emits ACCEPT/SKIP. Neither can change risk, size, fee, fill, kill switch, credential, ledger, execution mode or LIVE permission.

### 10.2 Candidate safety

Start with declarative StrategySpec and deterministic templates. Arbitrary generated Python is disabled until an isolated sandbox is implemented and security-tested. Candidate code returns typed SignalIntent only; it cannot place orders, access network/secrets/host filesystem, or mutate global state.

### 10.3 Experiment integrity

Every experiment is immutable and includes code, protocol, data, instrument specification, dependency and seed hashes. Register failed trials. A single shared Rp1m portfolio is preserved across venues. Parallel workers partition independent experiments only; no shared mutable portfolio state. Incomplete partitions or hash mismatch produce INCOMPLETE.

### 10.4 Promotion

Research PASS means only that defined research gates passed. ELIGIBLE_FOR_SHADOW is not deployment approval. Shadow requires owner approval and a locked protocol. LIVE remains disabled.

## 11. Additional milestones

The original M0–M4 remain in force. The integrated roadmap adds:
- M3: StrategySpec, candidate registry, constrained templates and mandatory gates.
- M4: prospective shadow and read-only research cockpit.
- M5: bounded local backtest workers after serial equivalence.
- M6: role-limited AI research-agent orchestration.
- M7: 6–12 month prospective evidence and venue-specific operational review.

See MASTER_BLUEPRINT_PLAN.md for detailed deliverables, dependencies and exit criteria. Milestone completion is based on evidence and tests, not dates or documentation.

