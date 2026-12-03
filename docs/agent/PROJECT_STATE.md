# PROJECT_STATE — AI Trading Arthur

Tanggal 3 Desember 2026. Spesifikasi aktif Plan v3.0 dan PRD v2.0.

## Keadaan aktual

| Bagian | Status |
| --- | --- |
| Tujuan dan modal | Satu portofolio gabungan Rp1.000.000, sasaran evaluasi 6–12 bulan |
| Pasar | Forex seluruh pasangan yang ditemukan, kripto dan semua saham BEI |
| Dokumen aktif | README, Plan v3.0, PRD v2.0 dan keputusan pengganti |
| Engine dan konfigurasi runtime | Belum dibuat |
| Tes produk dan CI | Belum dibuat |
| Dataset pasar | Belum diunduh atau diverifikasi oleh implementasi proyek |
| Akun dan adapter demo | Belum terhubung |
| Hasil historis/prospektif | Belum ada |
| Dana riil untuk pengujian | Rp0 |
| Izin repositori | Arthur mengizinkan perubahan serta pembaruan langsung ke main |

Validasi dokumen mencakup konsistensi parameter, contoh aritmetika, konfigurasi JSON dan tautan lokal. Pemeriksaan tersebut terpisah dari tes engine yang akan dibangun.

## Profil awal

- Risiko 0,25% dari ekuitas terkini.
- Batas rugi harian 1% ekuitas awal hari, timezone Asia/Jakarta.
- Maksimum dua entry per hari dan satu posisi terbuka untuk seluruh portofolio.
- Dua trial drawdown 3% dan 5% memakai profil risiko yang sama.
- Skenario lama 1,40% dan 2,25% nonaktif secara default.
- Kas tersedia, dana dipesan dan dana belum selesai dicatat per venue.
- Kripto spot dan saham tunai menjadi asumsi awal. Produk lain dicatat dengan status kemampuan adapter.

Sumber aktual untuk seluruh pasar, hak penggunaan data, biaya venue, aturan akun dan akses otomasi masih perlu diverifikasi ketika adapter dibangun.

## Urutan pekerjaan

1. M0 memvalidasi konfigurasi dan katalog tiga pasar, termasuk impor CSV.
2. M1 menelusuri sinyal per pasar melalui fee, stop, ukuran, kas, reserve, MVC dan jurnal.
3. M2 mengumpulkan data nyata bertahap serta menjalankan replay dan laporan cakupan.
4. M3 menguji filter AI setelah baseline serta ledger dapat direkonsiliasi.
5. M4 mengumpulkan data prospektif dan shadow simulation setelah mekanika stabil.

Detail ada di [OPEN_TASKS](OPEN_TASKS.md). Pilihan notifikasi, framework visual dan bridge broker diselesaikan saat tahap tersebut membutuhkan.

## Riwayat

Commit awal 9a55b4d memuat Plan v2.1, PRD v1.1 dan riset forex. Revisi aktif memperbaiki lingkup, risiko, modal setelah kerugian, daily cap, target net R dan pencatatan biaya.

Dokumen Word di root dan graf pengetahuan lama menjadi referensi historis. Riset terdahulu yang disebut pada dokumen historis belum diimpor sebagai hasil eksperimen proyek ini.
