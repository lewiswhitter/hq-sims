# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-20 05:28 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-14, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-112 (train -112, test +0), 63 trades, worst month £-106

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-21 (train -22, test +1), 108 trades, worst month £-13

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
16 of 144 distinct settings make money in both halves.
Current: P&L £+155 (train +160, test -6), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +103 | +76 | +27 | 122 | 47% | -57 | 6/7 | 23% | +80 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +73 | +47 | +26 | 92 | 40% | -38 | 4/7 | 37% | +51 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +79 | +59 | +21 | 101 | 42% | -21 | 2/7 | 30% | +7 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +78 | +61 | +18 | 116 | 50% | -58 | 4/7 | 26% | +71 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +50 | +43 | +7 | 132 | 20% | -27 | 4/7 | 40% | +14 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +43 | +37 | +6 | 102 | 24% | -50 | 3/7 | 44% | +21 |

## bbsq_pro
6 of 144 distinct settings make money in both halves.
Current: P&L £+32 (train +33, test -1), 133 trades, worst month £-8

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +24 | +22 | +2 | 126 | 48% | -7 | 4/7 | 10% | +20 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +17 | +15 | +2 | 120 | 47% | -17 | 4/7 | 8% | -1 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 6 bars | +10 | +8 | +2 | 115 | 50% | -12 | 4/7 | 9% | +10 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +8 | +4 | +4 | 92 | 40% | -9 | 4/7 | 11% | +4 |
| stop 1.0ATR, target 4.0R, time 120h, squeeze 10 bars | +5 | +4 | +1 | 102 | 24% | -13 | 3/7 | 14% | +3 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 6 bars | +31 | +30 | +1 | 118 | 45% | -11 | 4/7 | 10% | +22 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £+55 (train +20, test +34), 365 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 8% | +55 | +20 | +34 | 365 | 41% | -110 | 4/7 | 61% | +29 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £+10 (train +5, test +5), 364 trades, worst month £-17

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 8% | +10 | +5 | +5 | 364 | 40% | -17 | 4/7 | 18% | -6 |
