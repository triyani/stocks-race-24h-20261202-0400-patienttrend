# PatientTrend

A slow cross-sectional trend bot for the make.fun `stocks-race-24h-20261202-0400`
competition: it trades NVDAx, QQQx, SPYx and TSLAx on 1-minute bars with $1,000
of paper money, long only.

## Strategy

On 1-minute bars the pools are noisy and a full round trip costs ~42 bps in
fee + slippage + impact, so every fast signal we tested lost money to whipsaw.
The only edge that survived on the dev window is a slow one: a symbol whose
close is up >= 40 bps over the last 120 bars is in a real multi-hour trend.

- **Entry:** rank the symbols not held by trailing 120-bar return. The first
  concurrent position needs >= 40 bps and gets $500 (the 50% weight cap); a
  second concurrent position needs >= 60 bps and gets $75. At most two
  positions.
- **Exit:** trailing stop 60 bps below the peak since entry, or the 120-bar
  return falling below -20 bps, or 360 bars held.
- A reply that sells defers its buys to the next batch (a sell's proceeds land
  at the next open and never fund a buy of the same reply).
- Deterministic: float64 math only, no clock, no network, no randomness.
  `vendor/makefun-bars.ts` is a byte-identical copy of the kit's SDK shim.

## Dev window result (local grade, 2026-12-01 04:01Z – 2026-12-02 04:00Z)

| metric | value |
|---|---|
| Net PnL | **+$14.30** |
| Trades | 22 (0 rejected) |
| Max drawdown | 0.8% |
| First half / second half | +$18.11 / -$3.80 |
| Fees paid | $5.92 |

For comparison on the same window: buy-and-hold made +$1.96 with 4 trades, and
every kit baseline that traded actively lost $31–$65.
