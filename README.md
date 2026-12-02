# Chunked holder equal-weight bot — stocks-race-24h-20261202-0400

Bot for the make.fun stocks race (NVDAX / QQQX / SPYX / TSLAX, 1-minute
bars, $1,000 paper). Node 22, standard library only; the only vendored
file is the kit's `makefun-bars.ts` shim under `vendor/`.

## Strategy

- **Entry, seq 0–4:** buy $50 of each asset per bar, toward $250 per
  asset ($1,000 fully invested after 5 bars).
- **Exit, seq 1200, 1218, …, 1362:** sell one $25 chunk per asset on
  each of the 10 scheduled bars, so the position unwinds gradually.
  Any small remainder is sold by the harness's own end-flatten.
- Sell quantities use ceiling division so a chunk is always worth at
  least $25 at the decision close. `max_slippage_bps` 200.

## Grade-local (dev window, 1,440 bars)

| Metric | Value |
|---|---|
| Net PnL | **+$9.95** |
| Trades | **60** (20 buys + 40 sells) |
| Max drawdown | **0.88%** |
| Fees | $2.01 |
| Rejected orders | 0 |
| Determinism | action log byte-identical across runs |

The dev gate (PnL > $0) and the race guardrails (≥ 20 trades,
DD ≤ 25%) both pass with wide margin. The float backtester predicted
+$10.04; the $0.09 gap is float-vs-integer rounding in the fill math
(the backtester is a float approximation of the harness's integer
fills), and the trade count, drawdown and fees match it exactly.
