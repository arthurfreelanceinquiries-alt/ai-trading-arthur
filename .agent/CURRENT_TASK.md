# CURRENT_TASK

- status ready_for_implementation
- active_milestone M0–M1, sesuai Plan v3.0 dan PRD v2.0
- scope Forex seluruh pasangan yang ditemukan, kripto dan saham BEI, modal gabungan Rp1 juta
- completed Revisi dokumentasi setelah review commit awal 9a55b4d
- implementation_status Belum ada engine, configs runtime, tes produk atau hasil strategi
- next_action Bangun katalog tiga pasar dan ledger gabungan, lalu kalkulator risiko serta CLI import/trace dengan fixture per pasar
- default_risk 0,25% per transaksi, daily cap 1%, maksimum dua entry/hari dan satu posisi global
- drawdown_trials 3% dan 5% dengan risiko per transaksi identik
- legacy_risk_profiles 1,40% dan 2,25%, skenario tambahan nonaktif
- current_modes RESEARCH, HISTORICAL_REPLAY, PROSPECTIVE_SHADOW, setoran riil Rp0
- authority Arthur mengizinkan perubahan repositori dan pembaruan langsung main. Keputusan notifikasi atau bridge M4 tidak menjadi prasyarat mekanika M0–M1.
- reading_order README, PROJECT_STATE, DECISIONS bagian keputusan aktif, OPEN_TASKS, bagian PRD yang dibutuhkan
- historical_context Word awal, research/01–04 dan graphify-out berasal dari spesifikasi forex lama. Graph belum diperbarui dan tidak menentukan parameter runtime.
