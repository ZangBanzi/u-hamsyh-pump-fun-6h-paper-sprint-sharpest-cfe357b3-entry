# STATUS: built locally, not submitted

Competition: Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins
(pumpfun-replay/v2, closes 2026-12-14T04:30Z, free entry).
Guardrails: round trip >= 0.01 SOL on >= 20 coins, max drawdown <= 50%,
net PnL > 0 to be prize-eligible. 10 SOL paper capital, 5 open
positions, buys capped at 1% of real reserves, 2-slot latency.

## Strategy (Dip Rebound)
Established coins (>=800 slots, 60+ trades, 18-80 SOL real reserves)
that pulled back 18-38% from a slowly-decaying peak while reserves
held >=75% of peak and price stayed above first sight; buy the first
confirmed bounce (last sample up, prior not down). Stake 0.1-0.2 SOL
scaled by dip depth and liquidity. Exits: half at 1.35x, all at 2.2x,
trail 12% under peak once up 30%, hard stop -15%, reserve-collapse
exit under 55% of entry reserves, time stop 8000 slots if peak < 1.25x.
One buy per mint; dip band widens at 20k/40k/65k elapsed slots if
fewer than 20 mints traded (final window is 6h vs 24h dev dataset, so
guardrail pacing matters more than dev coin count suggests).

Iteration note: v1 (0.4-0.6 SOL stakes, looser bars) scored -2.07 SOL
on the dev replay over 29 coins. Tighter establishment bars, quarter
size, and quicker exits cut the dev loss by ~86%.

## Local verification
- Synthetic streams: run-up -> dip -> bounce buy ~0.109 SOL -> half
  sell on rebound -> crash exit; chop -> 31 replies, no orders; all
  replies valid protocol JSON, terminates on done/EOF, empty stdin
  exits cleanly.
- Kit grade-local (process driver, Python 3.12 aliased as 3.13 locally;
  server uses pinned 3.13): finished, net PnL -0.289 SOL, 50 fills /
  23 coins, win rate 13.0%, max drawdown 3.1%, guardrails met,
  regrade reproduced byte for byte. Dev PnL is negative: this bot
  limits damage and keeps rebound upside, it does not beat cash on
  the dev window.

## Remaining for parent
Transcript bundle, GitHub repo
ZangBanzi/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3-entry,
About/topics, submit. Nothing pushed or submitted by this builder.
