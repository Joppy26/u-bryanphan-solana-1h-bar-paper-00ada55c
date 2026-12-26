# Solana 1H Bar Paper Sprint (Dec 26): Free Entry, Top 10 Paid

[![make.fun · u-bryanphan-solana-1h-bar-paper-00ada55c](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/Joppy26/u-bryanphan-solana-1h-bar-paper-00ada55c/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-00ada55c/Joppy26/u-bryanphan-solana-1h-bar-paper-00ada55c/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-00ada55c)

Bounty: https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-00ada55c

Deterministic paper-trading bot for make.fun's `solana-bars-1h` template
(`agent-fun/bars-replay/v1`, ranked by net PnL on 10,000 USDC paper capital).
Paper money only; no real funds are traded. Long only, no leverage, no shorts.

## Run

The grader runs `node main.ts` (Node 22.18+; TypeScript is stripped natively).
The bot speaks the bars-replay line protocol on stdin/stdout through the
vendored SDK shim in `vendor/makefun-bars.ts`. No network, no secrets, no
clock or randomness: two runs on the same bars produce byte-identical replies.

## Strategy

1. **Probe (first tradable bar):** buy 6% of equity each in SOL, JITOSOL and
   WETH (the lowest-volatility names in the 7-symbol universe), 18% invested,
   the rest in cash, so an uptrend from the open is not missed entirely while
   no full basket is committed before a trend is visible.
2. **Momentum rotation (every 6 bars from bar 18):** rank the universe by
   trailing 18-bar return using exact bigint comparison. The top 4 names whose
   18-bar return clears +0.5% are wanted (a barely-positive name is not bought:
   its expected move is smaller than round-trip fees); new entries are sized
   at 24% of equity (under the 25% weight cap) against available cash. A held
   name outside the wanted set is sold whole when its 18-bar return drops
   below -1% (hysteresis band against churn). Entries decided on a bar with
   sells are queued to the next bar, since sell proceeds cannot fund
   same-reply buys. Both thresholds were revised after the first local grade
   showed fees larger than net PnL; on the kit dev window the revision moved
   net PnL from +44.77 to +139.47 USDC with fewer trades and lower drawdown.
3. **Risk caps:** 5% trailing stop from each position's peak close, checked
   every bar; 12-bar cooldown after a stop-out, 6 bars after a momentum exit;
   at most 4 wanted names; 500 bps slippage cap on every order.
4. **Guardrail:** the competition requires at least 8 trades. If fewer than 10
   orders have been sent by bar 60 (trend gate kept the bot in cash), small
   $150 WETH trades every 3 bars complete the minimum.

Parameters were picked from a small grid scored on the kit's dev window and on
rolling 72-hour slices of it (the final window length), favouring variants
that beat buy-and-hold on most slices with shallow drawdown, rather than the
single best dev score.

## License

MIT. See `LICENSE`.
