# ASW v1.1.2 — EURUSD 2025-H1 MT5 Backtest Requirements (frozen)

- Date: 2026-11-14 · Owner authority: granted by owner in session, 2026-11-14
- Class: `validation_research`, resource class R2 (one workload, one worker, resource_guard acquire/release)
- Status: **REQUIREMENTS_FROZEN — NOT_RUN**. Research/backtest only. Changes no state:
  candidate stays `CANDIDATE_PENDING_OWNER_CONFIRM`, `economic_status: NOT_EVALUATED`,
  `edge_verified: false`. A result here never implies `EDGE_VERIFIED`, `DEMO_AUTHORIZED` or `LIVE_AUTHORIZED`.

## 1. Frozen test definition

| Item | Frozen value | Source |
|---|---|---|
| Strategy | `ST_ASIAN_SWEEP_5R_V1` @ 1.1.2, `strategies/ST_ASIAN_SWEEP_5R_V1_1_1_2.yaml` | registry `candidate_versions."1.1.2"` |
| Contract identity | `d7a8ebe5b176e8089905c75a6b0223eebd893c2b9324ca61865aa135d2eec7d5`; run aborts if the file hash differs | registry `logic_verified_identity` |
| Symbol | EURUSD → `EURUSD-VIP` (5 digits, point 0.00001, contract 100,000) | `config/broker_symbol_map/vt_markets_demo.yaml`, MT5 symbol info |
| Period | 2025-01-01 00:00 UTC to 2025-06-30 23:59 UTC; no tuning on this window | owner |
| Timeframe | M15 signal; ticks for fills | contract |
| Sessions | ASIAN_LONDON and LONDON_NEWYORK, UTC, as the contract defines | contract `session_pairs` |
| Entry/exit | Contract only: 75% TP1 / 25% 5R runner, 15-min signal expiry, spread gates (≤2.0 pips, ≤15% of stop, unmeasurable → FAIL_CLOSED) | contract |
| Tester model | "Every tick based on real ticks" | owner |
| Starting deposit | **USD 10,000** (MT5 tester default; *not* the demo balance) | owner-authority choice, conservative |
| Sizing | Fixed fractional **1.0% of equity per trade**, stop-based, rounded *down* to `volume_step`; skip the trade if below `volume_min` | `config/trading.yaml` `risk_per_trade_pct: 1.0` |
| Leverage | Broker account default for `EURUSD-VIP`; record value in the report | MT5 tester |
| Spread | Recorded bid/ask from real ticks (no fixed spread) | data |
| Commission | Broker symbol/account commission as the MT5 tester applies it; record the per-lot value. If it is unknown → report `OSS_BLOCKED/COST_UNKNOWN` and run a 0 + USD 7/lot round-turn stress | conservative choice |
| Swap | Broker swap table applied by the tester; record the values | MT5 tester |
| Slippage | 0 in base run; replay stress +0.5 pip on entry and stop | conservative choice |
| Data provenance | VT Markets MT5 only, `source=VT_MT5`; never mixed with LIVE cohorts | INVARIANTS / OSS-FIRST §3 |

## 2. Execution paths

1. **MT5 Strategy Tester (owner-requested).** This needs a compiled EA (`.ex5`) that implements
   exactly v1.1.2. **None exists in the repo → BLOCKER B1.** If the EA is built later, it is an
   ORACLE only. Any divergence from the engine goes in a divergence table for the owner to decide.
   The EA must have no `OrderSend` path outside the tester and must not run on a live chart.
2. **Repository replay (authority).** `scripts/asw_v112_60d_replay.py`, which drives
   `scripts/asw_v112_logic_verification.py`. It currently reads only the 60-day 2026 recorded
   fixtures, so it needs a period/data-path input for the 2025 files → **BLOCKER B2**. That
   change is a separate task. It must not change strategy logic.

## 3. Data requirements (host, owner-run)

- Export `EURUSD-VIP` real ticks (time_msc, bid, ask, flags) and M15 bars for 2024-12-31 to
  2025-07-01 (one-day buffer on each side) from the VT Markets MT5 terminal **→ BLOCKER B3**.
- `market-data-quality` audit before any run. It must cover: gaps and weekend/holiday coverage,
  duplicate timestamps, broker server time → UTC offset including the DST shifts on 2025-03-09
  (US) and 2025-03-30 (EU), spread distribution, and a check that M15 bars reconcile with the ticks.
- Store a sha256 manifest for every file. Redact host paths to `<HOST_SCRATCHPAD>/...` and record
  the account as `login_suffix` only.

## 4. Required outputs

Trade list (entry/exit time UTC, direction, lots, R, cost breakdown), net P&L after costs,
equity curve, max drawdown, trade count per session, hit rate, average R. Also: the base run
plus the slippage and commission stress runs, and the input hashes and contract hash.
Label everything `RESEARCH_BACKTEST — NOT_EDGE_VERIFIED`.

## 5. Blockers (in order)

| ID | Blocker | Owner of the action |
|---|---|---|
| B3 | Export the 2025-H1 real ticks from VT MT5 and pass the data audit | owner (host) |
| B2 | Add a period/data-path input to the replay | agent, separate PR |
| B1 | Build the v1.1.2 EA for the MT5 tester (oracle only) | agent, separate PR, optional |
| — | Commission value per lot for `EURUSD-VIP` | read from MT5 symbol spec at export |

## OSS-FIRST

| COMPONENT | OSS_CANDIDATE | DECISION | REASON |
|---|---|---|---|
| Backtest engine | backtesting.py / vectorbt | REJECTED | The repo replay harness exists and is the authority |
| Tick data | Dukascopy loaders | REJECTED | Provenance must be VT MT5 for this cohort; Dukascopy is allowed only as a separate EXTERNAL cross-check |
| Tester | MT5 Strategy Tester | WRAPPED (oracle) | Owner-requested; needs an EA |
