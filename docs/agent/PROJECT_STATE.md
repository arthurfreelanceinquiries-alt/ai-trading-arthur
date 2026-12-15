# PROJECT_STATE — AI Trading Arthur

Tanggal pembaruan: 15 Desember 2026. Dokumen aktif: PRD v3.0 addendum, Master Plan v4.0, Master Blueprint v4.0, Dashboard Blueprint v1.0, Antigravity Execution Plan v1.0, AGENTS.md dan SKILLS.md. Keputusan produk D-012–D-025 tetap berlaku.

## Keadaan aktual

| Area | Status |
| --- | --- |
| Product scope | Tiga pasar; modal gabungan Rp1.000.000 |
| Baseline risk | 0,25%/trade; daily cap 1%; max 2 entry/day; max 1 posisi global |
| Drawdown trials | 3% dan 5%, risiko per trade identik |
| Quant Research Engine | Sudah dispesifikasikan; belum diimplementasikan |
| Research agents | Role dan authority boundary sudah dispesifikasikan; belum diimplementasikan |
| StrategySpec / candidate registry | Kebutuhan dan schema minimum didokumentasikan; belum diimplementasikan |
| Dashboard UX / architecture | Dashboard Blueprint v1.0 dibuat; design/specification only |
| Dashboard runtime / API | Belum diimplementasikan atau diverifikasi |
| Runtime engine / package | Belum diverifikasi tersedia |
| Product tests / CI | Belum diverifikasi tersedia |
| Historical market datasets | Belum diverifikasi diunduh, berizin, atau tervalidasi |
| Backtest workers | Belum diimplementasikan |
| Broker/demo adapters | Belum terhubung atau diverifikasi |
| Historical/prospective strategy results | Belum ada hasil empiris proyek yang terverifikasi |
| Real-money deposits | Rp0; LIVE disabled |
| Repository write authority | Pemilik mengizinkan dokumentasi/perubahan langsung ke main |

Dokumen, arsitektur dan rencana bukan bukti engine sudah berjalan. Status IMPLEMENTED/TESTED/VERIFIED hanya boleh diperbarui dengan bukti kode dan hasil perintah/test aktual.

## Profil baseline

- Risiko 0,25% dari ekuitas terkini.
- Batas rugi harian 1% ekuitas awal hari, timezone Asia/Jakarta.
- Maksimum dua entry per hari dan satu posisi terbuka untuk seluruh portofolio.
- Dua trial drawdown 3% dan 5% memakai profil risiko sama.
- Skenario lama 1,40% dan 2,25% nonaktif secara default.
- Satu modal gabungan Rp1 juta dengan kas/reserve/settlement per venue.
- Kripto spot dan saham tunai sebagai jalur awal; produk lain membutuhkan adapter kontrak terverifikasi.
- Mode RESEARCH, HISTORICAL_REPLAY dan PROSPECTIVE_SHADOW; LIVE nonaktif.

## Urutan kerja yang berlaku

1. ATX-000: Antigravity melakukan repository reconnaissance sesuai [Antigravity Execution Plan](../../ANTIGRAVITY_EXECUTION_PLAN.md); belum ada runtime code yang diklaim selesai.
2. M0–M1: konfigurasi, katalog, ledger, risk/MVC, fill/cost/PnL dan CLI trace setelah reconnaissance gate.
3. M2: ingestion, data quality, kalender, causal replay, coverage dan report.
4. M3: StrategySpec, candidate registry, test gates, QRE MVP, Ridge MetaFilter dan walk-forward.
5. M4: prospective shadow dan dashboard read-only.
6. M5: bounded local process workers setelah serial/parallel equivalence.
7. M6: role-limited AI research-agent orchestration.
8. M7: 6–12 bulan prospective evidence dan venue-specific operational review.

Detail task dan exit gates berada di [OPEN_TASKS](OPEN_TASKS.md), [Antigravity Execution Plan](../../ANTIGRAVITY_EXECUTION_PLAN.md), [Master Blueprint](../../MASTER_BLUEPRINT_PLAN.md), dan [Dashboard Blueprint](../../DASHBOARD_BLUEPRINT.md).

## Status dokumentasi

Pada revisi 15 Desember 2026 dibuat/diperbarui:
- PRD v3.0 addendum untuk FR-14–FR-23.
- Master Plan v4.0 extension.
- Master Blueprint v4.0 lengkap M0–M7.
- Dashboard Blueprint v1.0 (UX, page specs, provisional read-only API contract, security dan delivery dependencies).
- Antigravity Execution Plan v1.0 (ATX-000 reconnaissance, task breakdown M0–M1, acceptance gates, test/Git/handover protocol dan stop conditions).
- AGENTS.md dan SKILLS.md.
- README dan handover status.

Tidak ada klaim implementasi engine, dashboard runtime, atau pengujian runtime yang dibuat oleh perubahan dokumentasi ini.
