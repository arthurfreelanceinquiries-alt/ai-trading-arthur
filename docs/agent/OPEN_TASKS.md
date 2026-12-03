# OPEN_TASKS — AI Trading Arthur

## Gate Sebelum Coding (`M0`)
- [ ] Konfirmasi dari Arthur atas 3 Keputusan Terbuka (`PRD_AI_TRADING_ARTHUR.md` Bagian 12):
  1. Pengesahan **Dukascopy `.bi5` (`TickVault`/`dukascopy-python`)** 8–10 tahun BID+ASK + M1 sebagai sumber data primer (dikalibrasi profil MIFX Ultra Low & Standard).
  2. Pemilihan kanal alert M4 (**Telegram Bot API** Rp0 vs log/desktop lokal).
  3. Persetujuan memulai implementasi **M0–M1** secara lokal (`live_allowed = false`, `setoran = Rp0`).
- [ ] *(Opsional sebelum M4)* Tentukan apakah akan menambahkan **modul *High-Impact Economic Calendar Blackout*** (jeda 15–30 menit sebelum/sesudah berita NFP/FOMC/CPI/ECB/BoJ) untuk melindungi SL sempit 7–14 pip.

---

## Milestone M0 — Freeze & Scaffold (Minggu 1, Hari 1–2) `[READY setelah konfirmasi]`
- [ ] Buat struktur paket Python `src/ai_trading/`, `configs/`, `tests/`, `artifacts/`.
- [ ] Tulis `configs/PROTOCOL.json` (v1.1.0), `configs/broker_spec_mifx_ultralow.json`, dan `configs/broker_spec_mifx_std.json`.
- [ ] Implementasikan `src/ai_trading/protocol.py` (loader + SHA-256 freeze verifier).

## Milestone M1 — MVP End-to-End Trace (Minggu 1, Hari 3–7) `[PENDING M0]`
- [ ] Implementasikan `strategy/base.py` & `strategy/donchian_m30.py` (Donchian 20 M30 + 4 gerbang Rp1M).
- [ ] Implementasikan `risk/sizer.py` (Dual-Track `1,40%`/`2,25%`, Hard SL Cap, cek margin `1:100`, MVC) dan `risk/kill_switch.py` (DD 3% & 5%, `daily_loss_cap` terkalibrasi, `max_trades_per_day = 2`).
- [ ] Implementasikan `ledger/journal.py` (append-only JSONL + SQLite WAL) dan `cli.py` (`trace-signal`).
- [ ] Tulis & lulus 100% `tests/test_mechanics.py` (zero-lookahead/prefix invariance, UltraLow/Std, SL Cap, hash lock) dan `tests/test_reliability.py` (idempotency, WAL `kill -9` recovery).

## Milestone M2 — Data Dukascopy, Backtest M1-Subbar & Dashboard Riset Awal (Minggu 2) `[PENDING M1]`
- [ ] Unduh & validasi data **Dukascopy `.bi5` 8–10 tahun** (`EUR/USD` + `USD/JPY` BID/ASK + sub-bar M1).
- [ ] Implementasikan `data/quality.py` (gap, *price-collar*, holiday vs stale, `dual_breach_pct < 2%`).
- [ ] Implementasikan `execution/adapters.py` (M1 sub-bar fill, slippage `spread+ATR`, rollover 17:00 ET) dan uji stress 2×, Delay +1 bar, serta Tail-Gap.
- [ ] Bangun `dashboard/report_html.py` (HTML interaktif Plotly mandiri untuk ekuitas, drawdown, candlestick + marker skip).

## Milestone M3 — AI Meta-Filter, Validasi Statistik & Keputusan Gelombang 1/2 (Minggu 3–4) `[PENDING M2]`
- [ ] Implementasikan `ai/features.py`, `ai/labeling.py` (Triple-Barrier sadar biaya), dan `ai/meta_filter.py` (Ridge / Logistic).
- [ ] Implementasikan `validation/walk_forward.py` & `validation/stats.py` (`trial_registry.jsonl`, `DSR >= 0.95`, `WFE >= 50%`, `CPCV` `skfolio`, Stationary Block Bootstrap) + perluas `dashboard/report_html.py`.
- [ ] Evaluasi Gelombang 1; buka *sealed holdout* 12 bulan **hanya 1×** jika lolos gate. Jika 0 kandidat lolos → bekukan **Protokol v2.0** (3 keluarga Gelombang 2 ramah-Rp1M) dengan *future holdout* baru.

## Milestone M4 — Prospective Demo MT5 MIFX (`x86_64`) & Web Dashboard (Minggu 5+ → 6–12 Bulan) `[BLOCKED BY M3]`
- [ ] Pasang MT5 demo MIFX via Wine (`mt5linux.sh` + `mt5linux` RPyC, fallback `DWX Connect`) di bawah `systemd`.
- [ ] Jalankan shadow ledger paralel DD-3% & DD-5%, detektor **CUSUM & Wald SPRT**, alert Telegram/lokal, serta `dashboard/app.py` (`127.0.0.1`, SQLite `mode=ro`).
- [ ] Jalankan pengujian *fault injection* dan akumulasi rekam jejak demo prospektif **6–12 bulan**.

## Tahap 4 — Tinjauan Akun Riil `[BLOCKED BY M4 & REGULASI]`
- [ ] Hanya ditinjau bila: (1) bukti demo 6–12 bln positif & lulus drift audit, (2) modal aktual `>= MVC`, dan (3) konfirmasi tertulis pialang/EA/BI (**PADG 26/2025 Pasal 32–33**) & klarifikasi BI BICARA 131 tersedia.
