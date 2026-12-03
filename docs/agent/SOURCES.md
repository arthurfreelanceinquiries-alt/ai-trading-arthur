# SOURCES — AI Trading Arthur

Diperiksa pada 3 Desember 2026 untuk revisi Plan v3.0/PRD v2.0. Rujukan mendukung klaim pada kolom cakupan. Pemeriksaan sumber ini belum memvalidasi dataset pasar, akun, akses API pribadi atau profit strategi.

## Sumber primer untuk implementasi

| Sumber | Cakupan yang dipakai | Batas dan tindak lanjut |
| --- | --- | --- |
| [MQL5 symbols_get](https://www.mql5.com/en/docs/python_metatrader5/mt5symbolsget_py) | Daftar simbol pada terminal yang terhubung | Katalog tergantung penyedia/akun. Perlu snapshot aktual. |
| [API publik Indodax](https://github.com/btcid/indodax-official-api-docs/blob/master/Public-RestAPI.md) | Pairs, quantity increment, minimum, price increment, ticker/depth dan rate limit | Contoh respons bukan daftar terkini. Ambil field aktual, pagination bila ada dan tanggal akses. |
| [Daftar aset CFX](https://www.cfx.co.id/id/products-and-services/crypto-asset-list) | Referensi aset bursa, ID dan nama | Daftar berhalaman. Aset bursa perlu dicocokkan lagi dengan pasangan venue. |
| [Daftar saham BEI](https://www.idx.co.id/id/data-pasar/data-saham/daftar-saham) | Rujukan universe saham | Akses otomatis halaman tidak selalu berhasil. Katalog berkas resmi atau input berprovenance dapat dipakai. |
| [Mekanisme BEI](https://www.idx.co.id/id/produk/mekanisme-dan-jam-perdagangan) | 100 efek per lot di pasar reguler/tunai dan T+2 pasar reguler, sesi, fraksi dan batas harga | Konten terindeks diperiksa. Halaman langsung sempat gagal diakses. Implementasi perlu snapshot aturan bertanggal, termasuk revisi fraksi 2026. |
| [Lelang papan pemantauan khusus](https://www.idx.co.id/Media/0dfb0coz/signed_peraturan_ii_x_perdagangan_ebe_pada_papan_pemantauan_khusus.pdf) | Perbedaan mekanisme periodic call auction | Verifikasi aturan/status yang berlaku pada tanggal simulasi. |
| [Komisi dan spread MIFX](https://support.mifx.com/hc/id/articles/1500010227942-Berapa-Besar-Komisi-Spread-di-MIFX) | Spread Ultra Low mulai 0,3 pip dan komisi contoh per lot settled, rounding MT5 | Mulai dari bukan distribusi tipikal. Rounding bergantung ukuran. Perlu sampel quote dan statement aktual. |
| [Lot MIFX](https://support.mifx.com/hc/id/articles/1500010247481-Berapa-Jumlah-Minimum-dan-Maksimal-Lot-Transaksi-di-MIFX) | Ukuran minimum dan perbedaan produk | Pakai spesifikasi instrumen/akun aktual. |
| [Nilai pip MIFX](https://support.mifx.com/hc/id/articles/1500010248841-Apa-itu-Contract-Size-dan-Bagaimana-Cara-Menghitung-Value-per-Pips) | Contract size dan contoh major USD quote | Nilai pip pasangan lain harus dikonversi dengan kurs saat itu. |
| [Kurs akun MIFX](https://support.mifx.com/hc/id/articles/1500010054742-Apa-Saja-Pilihan-Nilai-Tukar-Kurs-yang-Tersedia-di-MIFX) | Contoh akun kurs tetap Rp14.000/USD dan floating | Verifikasi pilihan pada akun yang akan digunakan. |
| [SQLite synchronous](https://www.sqlite.org/pragma.html#pragma_synchronous) | WAL NORMAL bertahan terhadap crash aplikasi, FULL menambah durabilitas commit untuk kegagalan sistem/daya | Pengujian proses kill saja tidak menguji seluruh kegagalan sistem. |

## Regulasi dan pajak

| Sumber | Klaim dan batas |
| --- | --- |
| [PADG 26/2025](https://www.bi.go.id/id/publikasi/peraturan/Documents/PADG-262025.pdf#page=18) | Pasal 32–33 tentang penyedia/penggunaan EA Derivatif PUVA dan pemeriksaan kemampuan menyetor margin Rp50 juta saat penerimaan pengguna layanan terkait. Cakupan skrip pribadi dan produk akun harus diklarifikasi. |
| [PADG 26/2025, ketentuan pasangan](https://www.bi.go.id/id/publikasi/peraturan/Documents/PADG-262025.pdf#page=9) | Pasangan kontrak domestik mengikuti ketentuan BI. Katalog referensi global dan kontrak yang dapat diakses harus mempunyai status sendiri. |
| [Whitelist dan kanal pembaruan OJK](https://ojk.go.id/id/berita-dan-kegiatan/siaran-pers/Pages/OJK-Terbitkan-Whitelist-Penyelenggara-Perdagangan-Aset-Keuangan-Digital-Dan-Aset-Kripto-Berizin.aspx) | Entitas/kanal resmi diverifikasi pada direktori pembaruan OJK ketika venue dipilih. Halaman ini sendiri merupakan pengumuman 19 Desember 2025. |
| [Direktori penyelenggara aset digital OJK](https://ojk.go.id/id/Fungsi-Utama/ITSK/Perizinan-ITSK-Aset-Keuangan-Digital-Aset-Kripto/Default.aspx) | Titik pemeriksaan status entitas yang dipakai. Belum ada akun proyek yang ditetapkan. |
| [POJK 23/2025](https://ojk.go.id/id/regulasi/Pages/POJK-23-2025-Perubahan-POJK-27-Tahun-2024-tentang-Penyelenggaraan-Perdagangan-Aset-Keuangan-Digital-Termasuk-Aset-Kripto.aspx) | Perubahan ketentuan perdagangan aset digital termasuk derivatif. Perizinan produk tidak disimpulkan dari keberadaan daftar aset saja. |
| [PADK OJK 3/2026](https://ojk.go.id/id/regulasi/Pages/PADK-Nomor-3-Tahun-2026-Penyelenggaraan-Perdagangan-Aset-Keuangan-Digital-termasuk-Aset-Kripto.aspx) | Ketentuan pelaksanaan dan pelaporan, berlaku 1 September 2026. Periksa perubahan relevan saat venue/produk dipilih. |
| [DJP, pajak aset kripto](https://www.pajak.go.id/id/siaran-pers/pemerintah-perkuat-pengaturan-pajak-aset-kripto) | Penjelasan PMK berlaku 1 Agustus 2025, termasuk PPh transaksi. Profil pajak harus bertanggal dan mencatat komponen yang telah dipungut venue. |
| [Daftar perusahaan efek OJK](https://ojk.go.id/id/kanal/pasar-modal/data-dan-statistik/data-perusahaan-efek/Default.aspx) | Pemeriksaan entitas sekuritas. Dokumentasi otomasi order akun spesifik masih perlu diperoleh. |
| [BI BICARA](https://www.bi.go.id/id/layanan/pengaduan-konsumen/default.aspx) | Kanal klarifikasi cakupan transaksi/layanan forex yang akan dipakai. |

## Protokol riset

[Arnott, Harvey dan Markowitz](https://people.duke.edu/~charvey/Research/Published_Papers/SSRN-id3275654.pdf) membahas keterbatasan data finansial, pemilihan strategi dan biaya implementasi. Penelitian ini mendukung disiplin evaluasi. Parameter 0,25%, daily cap 1%, 100 trade dan aturan model proyek adalah rancangan eksperimen, belum merupakan angka optimal yang dibuktikan paper tersebut.

Penelitian DSR, CPCV, meta-labeling, HMM dan deteksi sekuensial tetap tersedia pada [research](../../research/). Sebelum metode diaktifkan, catat estimator, asumsi ketergantungan data, parameter, jumlah trial efektif dan validasi implementasinya.

## Kekurangan bukti aktual

- Belum ada snapshot katalog seluruh sumber yang dipilih.
- Belum ada historis intraday lengkap seluruh saham/kripto/forex beserta hak penggunaannya.
- Belum ada sampel spread, slippage dan statement biaya venue proyek.
- Belum ada koneksi demo atau akses API order saham yang diverifikasi.
- Belum ada backtest, estimasi interval hasil, uji recovery engine atau bukti prospektif.
- Klaim historis 143 URL tanpa 404 pada riset lama merupakan catatan pemeriksaan tautan saat riset itu dibuat. Dukungan klaim ilmiah/finansial membutuhkan pemeriksaan isi sumber terkait.

Setiap adapter selanjutnya harus menambah evidence record yang memuat source_url, retrieved_at, valid_from, account/product scope, verification_status dan batas penggunaannya.
