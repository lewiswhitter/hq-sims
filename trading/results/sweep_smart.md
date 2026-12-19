# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-19 12:40 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-13, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-110 (train -110, test +0), 79 trades, worst month £-57

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -20, test -0), 108 trades, worst month £-12

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
18 of 144 distinct settings make money in both halves.
Current: P&L £+271 (train +292, test -21), 133 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +141 | +115 | +26 | 95 | 42% | -38 | 4/7 | 31% | +126 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 6 bars | +109 | +84 | +25 | 92 | 32% | -20 | 3/7 | 25% | +104 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +81 | +58 | +22 | 126 | 46% | -57 | 3/7 | 27% | +59 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +227 | +212 | +16 | 103 | 44% | -21 | 3/7 | 20% | +175 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +200 | +185 | +15 | 129 | 49% | -18 | 4/7 | 24% | +178 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 3 bars | +51 | +36 | +15 | 145 | 43% | -65 | 4/7 | 42% | +62 |

## bbsq_pro
10 of 144 distinct settings make money in both halves.
Current: P&L £+60 (train +65, test -4), 133 trades, worst month £-9

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 120h, squeeze 10 bars | +26 | +21 | +4 | 95 | 42% | -10 | 4/7 | 11% | +22 |
| stop 2.0ATR, target 2.0R, time 120h, squeeze 6 bars | +48 | +45 | +3 | 128 | 49% | -8 | 4/7 | 10% | +43 |
| stop 2.5ATR, target 2.0R, time 120h, squeeze 3 bars | +20 | +18 | +3 | 125 | 46% | -19 | 3/7 | 10% | +14 |
| stop 2.0ATR, target 3.0R, time 120h, squeeze 10 bars | +7 | +6 | +1 | 91 | 37% | -10 | 3/7 | 10% | +3 |
| stop 2.5ATR, target 3.0R, time 240h, squeeze 6 bars | +12 | +11 | +1 | 79 | 35% | -7 | 3/7 | 9% | +12 |
| stop 1.0ATR, target 4.0R, time 240h, squeeze 10 bars | +34 | +34 | +1 | 102 | 23% | -13 | 3/7 | 16% | +31 |

## movers_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-108 (train -108, test +0), 81 trades, worst month £-57

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## movers_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-20 (train -24, test +4), 365 trades, worst month £-14

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |
