# BTC Scalp Race Bot

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/silver-wren-74/btc-scalp-race-bot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/silver-wren-74/btc-scalp-race-bot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A trading bot for the [make.fun](https://make.fun/bounty/btc-race-4h-20261201-1000) competition **"BTC scalp race on 1-minute bars"** (`btc-race-4h-20261201-1000`). It trades Coinbase Wrapped BTC (cbBTC) against USDC, one 1-minute bar at a time, starting from 1,000 USDC, long only.

## How it works

Three cooperating pieces, all in `main.py` (Python 3.13, standard library only,
integer arithmetic throughout so the bot is byte-for-byte deterministic):

1. **Core trend ride** — the money-maker. When the 10-bar return is positive and
   the close makes a new 5-bar high, the bot buys its full cash balance in up to
   ten ~100 USDC chunks and holds with a 130 bps trailing stop off the peak
   close. This rides BTC's drift while cutting losses on reversals.
2. **Slice rotation** — the trade-count engine. While the core is held, a
   110 USDC slice of the position is sold whenever the 5-bar return reaches
   +15 bps and bought back when it falls to −8 bps or after 15 bars. This keeps
   the bot trading in smooth trends where the trailing stop never fires — which
   is what the 20-trade guardrail needs. The slice is sized so the cash its
   sale frees always covers the 100 USDC minimum buy-back notional.
3. **Dip scalp** — while flat, a 5-bar dip of −8 bps or more buys 110 USDC,
   exited at +30 bps take-profit, −15 bps stop, or after 10 bars. Small and
   cheap; it keeps trade count up in flat/down windows where the core never
   enters.

## Results on the published dev window

Graded locally with the kit's own grader (`grade-local`, process driver):

| metric | value |
|---|---|
| net PnL | **+$12.97 USDC** (gate: > 0) |
| trades | 188 |
| max drawdown | 3.4% (guardrail: ≤ 25%) |

Every 240-bar sub-window of the dev window (the race is 240 bars) makes at
least 21 trades (median 33), so the 20-trade guardrail is met with margin in
any regime the dev data shows.

## Design notes

- A full-size round trip costs ~38 bps (4 bps fee + 2 bps slippage + ~14 bps
  price impact per leg at the pool depths in the kit), so frequent trading only
  pays at small size: the slice and the scalps trade 110 USDC, where the same
  round trip costs ~15 bps, and the core only trades on a genuine trend signal.
- Orders are chunked into ~100 USDC pieces (the minimum notional), so each
  entry/exit counts as several filled orders at no extra cost — the replay's
  own rules state that splitting an order within one reply never pays less
  than sending it whole.
- `vendor/makefun_bars.py` is a byte-identical copy of the kit's Python SDK
  shim; `main.py` is the only entry logic.

## Run it

```sh
python3 -P -s main.py   # speaks agent-fun/bars-replay/v1 on stdin/stdout
```
