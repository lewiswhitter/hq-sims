# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-13 04:51 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-07, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-106 (train -95, test -11), 86 trades, worst month £-48

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -23, test +3), 104 trades, worst month £-14

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
57 of 144 distinct settings make money in both halves.
Current: P&L £+417 (train +405, test +12), 131 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +291 | +247 | +45 | 129 | 21% | -43 | 3/7 | 24% | +237 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +214 | +173 | +41 | 71 | 31% | -31 | 5/7 | 21% | +142 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +276 | +236 | +40 | 99 | 44% | -21 | 3/7 | 19% | +222 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +255 | +220 | +35 | 119 | 50% | -70 | 4/7 | 16% | +233 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +163 | +128 | +34 | 124 | 49% | -70 | 3/7 | 24% | +140 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 10 bars | +144 | +110 | +34 | 75 | 35% | -60 | 3/7 | 30% | +117 |

## bbsq_pro
43 of 144 distinct settings make money in both halves.
Current: P&L £+73 (train +71, test +2), 131 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +63 | +56 | +8 | 129 | 21% | -16 | 3/7 | 13% | +55 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +58 | +53 | +5 | 117 | 50% | -21 | 5/7 | 8% | +35 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +39 | +34 | +5 | 123 | 50% | -20 | 3/7 | 10% | +31 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +27 | +23 | +4 | 73 | 36% | -10 | 4/7 | 9% | +25 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +27 | +23 | +4 | 111 | 42% | -9 | 3/7 | 11% | +23 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +38 | +34 | +4 | 113 | 54% | -14 | 3/7 | 9% | +35 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-112 (train -80, test -32), 263 trades, worst month £-76

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +123 | +64 | +59 | 603 | 41% | -37 | 4/8 | 37% | +33 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-12 (train -15, test +2), 369 trades, worst month £-15

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +35 | +26 | +9 | 602 | 41% | -7 | 4/8 | 13% | +19 |
