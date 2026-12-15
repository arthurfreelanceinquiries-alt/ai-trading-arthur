# AI Trading Arthur

Riset dan simulasi AI untuk seluruh pasangan forex, kripto, dan saham Indonesia dengan **modal gabungan Rp1.000.000**. Sasaran evaluasi adalah pertumbuhan bersih selama 6–12 bulan dengan penurunan yang dapat dinilai Arthur.

**Status per 15 Desember 2026** — Spesifikasi produk diperluas dengan Integrated Quant Research Engine dan Dashboard Blueprint. Repository masih berada pada tahap dokumentasi/perencanaan; implementasi engine, adapter, dataset tervalidasi, tes produk, dan hasil empiris harus diverifikasi sebelum dinyatakan tersedia. Belum ada bukti keuntungan strategi proyek ini.

## Dokumen utama

| Dokumen | Fungsi |
| --- | --- |
| [PRD v3.0](PRD_AI_TRADING_ARTHUR.md) | Kebutuhan produk, kontrak data, risiko, ledger, AI, QRE, acceptance criteria |
| [Master Blueprint v4.0](MASTER_BLUEPRINT_PLAN.md) | Arsitektur end-to-end, dashboard, security boundaries, M0–M7 roadmap |
| [Dashboard Blueprint v1.0](DASHBOARD_BLUEPRINT.md) | UX, page specifications, read-only API contract, security, delivery plan |
| [Antigravity Execution Plan v1.0](ANTIGRAVITY_EXECUTION_PLAN.md) | Instruksi eksekusi bertahap untuk Antigravity, ATX-000 hingga M0–M1, acceptance gates dan handover |
| [Master Plan v4.0](PLAN_AI_TRADING_ARTHUR.md) | Baseline tujuan dan keputusan terdahulu + extension QRE |
| [AGENTS.md](AGENTS.md) | Instruksi wajib untuk coding/research agents |
| [SKILLS.md](SKILLS.md) | Prosedur skill untuk research, implementation, QA, backtest, validation, release |

## Handover dan kontrol proyek

| Dokumen | Fungsi |
| --- | --- |
| [Keputusan](docs/agent/DECISIONS.md) | Keputusan aktif dan riwayat penggantian |
| [Pekerjaan berikutnya](docs/agent/OPEN_TASKS.md) | Checklist implementasi dan dependensi |
| [Keadaan proyek](docs/agent/PROJECT_STATE.md) | Status aktual; membedakan spesifikasi dari implementasi |
| [Current Task](.agent/CURRENT_TASK.md) | Instruksi task yang harus dikerjakan agent berikutnya |
| [Quant Research Integration](docs/agent/QUANT_RESEARCH_ENGINE_INTEGRATION.md) | Spesifikasi integrasi subsistem QRE |
| [Sumber](docs/agent/SOURCES.md) | Rujukan primer, cakupan klaim dan batas bukti |
| [Riset historis](research/) | Bahan penelitian terdahulu, bukan status implementasi aktif |

## Prinsip inti

- Satu portofolio lintas pasar memakai modal simulasi Rp1 juta.
- Risiko dasar 0,25% per trade, daily cap 1%, maksimal dua entry/hari dan satu posisi terbuka pada baseline.
- Dua trial drawdown 3% dan 5% memakai risiko per trade yang sama.
- Profil historis 1,40% dan 2,25% nonaktif secara default.
- Katalog meliputi forex, crypto dan seluruh saham IDX yang berhasil ditemukan; coverage aktual wajib dilaporkan.
- Kripto spot dan saham tunai menjadi jalur awal; produk lain memerlukan spesifikasi kontrak/data/biaya yang tervalidasi.
- SQLite WAL adalah sumber state persisten; JSONL dan laporan adalah artefak turunan.
- Dashboard read-only, localhost-only. LIVE dinonaktifkan.
- AI research agents tidak dapat mengubah RiskEngine, ledger, credential, kill switch, atau mode eksekusi.

## Urutan implementasi

M0–M2 membangun fondasi katalog, akuntansi, risiko, data dan replay deterministik. M3 menambahkan QRE MVP dan MetaFilter. M4 shadow serta dashboard read-only. M5 bounded parallel backtest workers. M6 agent orchestration. M7 pengumpulan bukti prospektif dan tinjauan operasional. Eksekusi Antigravity dimulai dengan ATX-000 (reconnaissance), lalu M0–M1 saja sampai exit gates terpenuhi. Lihat [Antigravity Execution Plan](ANTIGRAVITY_EXECUTION_PLAN.md), [Master Blueprint](MASTER_BLUEPRINT_PLAN.md) dan [Dashboard Blueprint](DASHBOARD_BLUEPRINT.md).

Arthur telah mengizinkan penyempurnaan repository dan pembaruan langsung ke main. Izin perubahan repository bukan izin mengaktifkan live trading.

## Riwayat

[Dokumen Word awal](Rencana_AI_Trading_Arthur.docx), [riset forex terdahulu](research/) dan [graf lama](graphify-out/GRAPH_REPORT.md) merupakan bahan historis. Keputusan aktif berada pada PRD, Master Blueprint, Master Plan dan DECISIONS.
