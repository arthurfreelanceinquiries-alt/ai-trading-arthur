# CURRENT_TASK

- **status:** `ready`
- **active_milestone:** `M0 — Freeze & Scaffold (Menunggu konfirmasi mulai coding)`
- **summary:** Tahap perencanaan, riset swarm terverifikasi (01–04), kalibrasi penuh modal Rp1.000.000 (Plan v2.1 & PRD v1.1), spesifikasi Dashboard Visual Read-Only (FR-13), handover lintas-AI (`docs/agent/`), dan knowledge graph (`graphify-out/`) telah selesai dan diverifikasi.
- **next_action:**
  1. Konfirmasi 3 keputusan terbuka pada `PRD_AI_TRADING_ARTHUR.md` Bagian 12 (sumber data Dukascopy `.bi5` + kalibrasi MIFX, kanal alert Telegram/lokal untuk M4, dan izin mulai M0–M1 lokal dengan `live_allowed = false`).
  2. Setelah disetujui, eksekusi Milestone **M0–M1**: scaffold `configs/PROTOCOL.json`, `configs/broker_spec_mifx_ultralow.json`, `configs/broker_spec_mifx_std.json`, Dual-Track `sizer.py`, `kill_switch.py`, `journal.py` (SQLite WAL), CLI `trace-signal`, serta `tests/test_mechanics.py` & `tests/test_reliability.py`.
- **hard_constraints:**
  - `live_allowed = false`, `setoran_riil = Rp0`.
  - Dilarang menyentuh akun live atau mengirim order nyata.
  - Gunakan `graphify query` terlebih dahulu sebelum membaca seluruh dokumen berulang kali agar hemat kuota/token.
