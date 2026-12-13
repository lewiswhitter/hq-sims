# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-13 22:06 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-08, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-58

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-19 (train -22, test +3), 103 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
46 of 144 distinct settings make money in both halves.
Current: P&L £+417 (train +405, test +12), 131 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +219 | +173 | +46 | 72 | 32% | -31 | 5/7 | 21% | +147 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 6 bars | +161 | +120 | +40 | 81 | 32% | -25 | 4/7 | 24% | +164 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +276 | +236 | +40 | 99 | 44% | -21 | 3/7 | 19% | +222 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +142 | +111 | +31 | 111 | 42% | -25 | 3/7 | 27% | +129 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 3 bars | +95 | +65 | +30 | 75 | 41% | -34 | 4/7 | 28% | +84 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 3 bars | +90 | +58 | +33 | 84 | 35% | -39 | 3/7 | 34% | +76 |

## bbsq_pro
31 of 144 distinct settings make money in both halves.
Current: P&L £+73 (train +71, test +2), 131 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +28 | +23 | +5 | 74 | 36% | -10 | 4/7 | 9% | +26 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +27 | +23 | +4 | 111 | 42% | -9 | 3/7 | 11% | +23 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +19 | +15 | +4 | 72 | 31% | -7 | 5/7 | 8% | +6 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +38 | +34 | +4 | 71 | 34% | -18 | 5/7 | 11% | +35 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +57 | +53 | +4 | 118 | 50% | -21 | 5/7 | 8% | +34 |
| stop 2.0ATR, target 6.0R, time 240h, squeeze 6 bars | +30 | +26 | +3 | 76 | 32% | -7 | 5/7 | 10% | +28 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-101 (train -28, test -73), 267 trades, worst month £-105

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +244 | +213 | +31 | 601 | 41% | -37 | 4/8 | 28% | +73 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-9 (train -10, test +1), 366 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +40 | +35 | +5 | 600 | 41% | -7 | 4/8 | 13% | +25 |
