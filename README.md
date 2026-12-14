# AI Trading Arthur

Riset dan simulasi AI untuk seluruh pasangan forex, kripto, dan saham Indonesia dengan **modal gabungan Rp1.000.000**. Sasaran evaluasi adalah pertumbuhan bersih selama 6–12 bulan dengan penurunan yang dapat dinilai Arthur.

**Status per 3 Desember 2026** — Spesifikasi diperbarui. Implementasi engine, adapter, dataset tervalidasi dan hasil pengujian masih harus dibuat. Belum ada bukti keuntungan strategi proyek ini.

## Dokumen kerja

| Dokumen | Fungsi |
| --- | --- |
| [Master Plan v3.0](PLAN_AI_TRADING_ARTHUR.md) | Tujuan, cakupan tiga pasar, urutan pekerjaan dan keputusan kelayakan |
| [PRD v2.0](PRD_AI_TRADING_ARTHUR.md) | Kontrak data, akuntansi, risiko, AI, pengujian dan keluaran implementasi |
| [Keputusan](docs/agent/DECISIONS.md) | Riwayat keputusan dan penggantinya |
| [Pekerjaan berikutnya](docs/agent/OPEN_TASKS.md) | Checklist implementasi yang dapat dimulai |
| [Keadaan proyek](docs/agent/PROJECT_STATE.md) | Status aktual dan batas pekerjaan yang telah selesai |
| [Sumber](docs/agent/SOURCES.md) | Rujukan primer, cakupan klaim dan kekurangan bukti |
| [Sumber](docs/agent/SOURCES.md) | Rujukan primer, cakupan klaim dan kekurangan bukti |
| [Quant Research Engine Integration](docs/agent/QUANT_RESEARCH_ENGINE_INTEGRATION.md) | Arsitektur integrasi AI research agents, strategy builder, test/review gates, backtest workers dan verdict ke proyek utama |

## Lingkup

| Pasar | Cakupan pemindai | Jalur simulasi awal |
| --- | --- | --- |
| Forex | Gabungan katalog penyedia, meliputi mayor, cross, eksotis, regional dan rupiah | Kontrak yang mempunyai data dan spesifikasi memadai. MIFX menjadi satu profil contoh. |
| Kripto | Daftar aset bursa dan pasangan aktif pada pedagang yang diperiksa | Spot dengan ukuran pecahan, minimum order, biaya dan pajak sesuai venue |
| Saham Indonesia | Seluruh saham BEI lintas sektor dan papan beserta riwayat status | Saham tunai dengan kalender, lot, fraksi harga, antrean dan penyelesaian dana |

Laporan cakupan menunjukkan instrumen yang ditemukan, memiliki data, dapat diuji dan belum layak beserta alasannya. Pengambilan data memakai antrean, cache dan batas akses penyedia.

Kripto derivatif serta forex forward, swap, futures dan opsi masuk katalog riset. Simulasi produk tersebut memerlukan adapter kontrak dan data yang sesuai. Aset tokenisasi saham pada venue kripto dicatat sebagai produk venue itu.

## Modal dan profil awal

- Satu portofolio lintas pasar memakai Rp1 juta, dengan saldo dan dana belum selesai per venue.
- Risiko dasar **0,25% ekuitas per transaksi**, yaitu Rp2.500 pada modal awal.
- Batas rugi harian **1%**, maksimum **dua entry per hari** dan **satu posisi terbuka** merupakan parameter awal eksperimen.
- Dua skenario jeda dari puncak **3%** dan **5%** memakai risiko per transaksi yang sama.
- Profil forex historis **1,40%** dan **2,25%** menjadi skenario tambahan nonaktif secara default.
- Ukuran posisi dibulatkan ke bawah sesuai produk. Sinyal yang melampaui anggaran dilewati dan tetap masuk laporan.
- Setoran riil selama riset Rp0. Mode saat ini adalah riset, replay dan simulasi berjalan.

## Hasil implementasi pertama

M0–M1 membangun katalog tiga pasar, ledger gabungan, kalkulator risiko dan CLI penelusuran sinyal per pasar. Keluaran mencakup harga, biaya, ukuran posisi, perubahan saldo dan alasan skip.

Fixture sintetis memeriksa mekanika. Klaim hasil historis memerlukan data nyata yang kualitasnya diperiksa. AI ditambahkan setelah strategi dasar dan pembukuan dapat direkonsiliasi.

Arthur telah mengizinkan penyempurnaan repositori dan pembaruan langsung ke main. Notifikasi M4 dan pilihan bridge dikerjakan pada tahap yang memerlukannya. Mekanika lokal dapat dimulai tanpa menunggu keputusan tersebut.

## Riwayat proyek

[Dokumen Word awal](Rencana_AI_Trading_Arthur.docx), [riset forex terdahulu](research/) dan [graf lama](graphify-out/GRAPH_REPORT.md) merupakan bahan historis. Instruksi yang berlaku ada pada Plan v3.0, PRD v2.0 dan keputusan penggantinya. Graf belum dibangun ulang terhadap revisi ini.
