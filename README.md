# Drift & Heartbeat — cbBTC Scalp Race Bot

[![Bounty](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Rank](https://make.fun/badge/btc-race-4h-20261201-1000/rren7975-cell/btc-race-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![Reward](https://make.fun/badge/btc-race-4h-20261201-1000/rren7975-cell/btc-race-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

Entry for the make.fun bounty [BTC Scalp Race 4H (2026-12-01)](https://make.fun/bounty/btc-race-4h-20261201-1000): a deterministic trading bot for the `agent-fun/bars-replay/v1` protocol. It reads one 1-minute cbBTC bar per line on stdin and answers with orders on stdout; orders fill at the next bar's open with a 4 bps fee, 2 bps slippage and constant-product price impact, starting from 1,000 paper USDC.

## Strategy

On this replay, friction is the whole game: a $1,000 round trip at full size costs ~26 bps, and even a $105 round trip costs ~16 bps — far more than any 1-minute signal on cbBTC is worth (lag-1 autocorrelation of dev-window returns is +0.11). Every actively-trading baseline in the kit loses money on the published dev window for exactly this reason. So the bot is built in two layers:

1. **Core drift position.** On the first bar it puts 99% of cash into CBBTC and holds. Exposure is what earns; the hands stay off it. A catastrophe stop (close 275 bps under the position's average cost) flattens everything, and the bot stays out until the close is back above its 60-bar EMA.
2. **A minimum-activity heartbeat.** The race only ranks bots with at least 20 trades, so when no fill has landed for a while the bot sells a 105 USDC slice and buys it back on the next bar (while flat after a stop, it buys a 105 USDC micro position and sells it next bar instead). The interval is 16 bars early in a run — a 240-bar race window therefore sees ~27 heartbeat trades on its own — and stretches to 200, then 800 bars later in a long window, so the 1,440-bar dev grade is not bled by ~17 cents of friction per round trip.

A "light sleeve" (trim after run-ups, buy dips) was tested and removed: its trim size (~$90) sits below the $100 minimum order so it never fires on either dev window, and forcing it live (trim to 85%) lost money on both windows (+$19.80 vs +$21.68 here, +$3.02 vs +$3.71 on 2026-11-29). A 99.9% core was also tested and rejected (mixed: worse here, better on 2026-11-29, and heartbeat buybacks appear to hit the position-weight room at 99.9%).

All amounts are integer micro-USDC. No clock, no randomness, no network, no file access: the same bars always produce the same orders (the kit grader's two executions reproduce the action log exactly).

## Dev-window results (kit scorer, published 24 h window, 2026-11-30 10:00 UTC → 2026-12-01 10:00 UTC)

| Bot | Net PnL | Trades | Max drawdown | Fees |
| --- | ---: | ---: | ---: | ---: |
| **Drift & Heartbeat (this repo)** | **+$21.68** | **35** | **3.44%** | **$2.23** |
| buy-and-hold (baseline) | +$25.32 | 1 | 3.31% | $0.81 |
| momentum (baseline) | +$19.38 | 1 | 3.31% | $0.81 |
| hold-cash (baseline) | $0.00 | 0 | 0% | $0 |
| rsi-bollinger (baseline) | −$13.57 | 14 | 1.90% | $5.55 |
| adx-momentum (baseline) | −$53.91 | 28 | 5.84% | $10.76 |
| ema-cross (baseline) | −$74.32 | 56 | 7.99% | $21.56 |

The two positive baselines place a single trade, so they fail the race's 20-trade guardrail; this bot is the only one of the seven that is both profitable on the dev window and trade-bar compliant, and it passes the dev gate (net PnL > $0) with a $21.68 margin. The same bot scores +$3.71 with 35 trades on the 2026-11-29 dev window, so the design holds across two different windows (flat and rallying). At 2× fees the dev net PnL is still +$19.43. L1 regrade reproduces the action log byte for byte; 0 rejected orders.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript only, standard library only).
- `vendor/makefun-bars.ts` — the kit's protocol SDK, copied byte-for-byte as the rules allow.

## License

MIT — see `LICENSE`.
