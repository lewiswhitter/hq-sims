# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-10 23:16 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-05, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-106 (train -82, test -24), 86 trades, worst month £-48

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-19 (train -21, test +2), 102 trades, worst month £-14

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
62 of 144 distinct settings make money in both halves.
Current: P&L £+422 (train +388, test +34), 130 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +301 | +252 | +50 | 127 | 21% | -43 | 3/7 | 24% | +247 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +281 | +231 | +49 | 98 | 45% | -21 | 3/7 | 19% | +227 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +214 | +173 | +41 | 71 | 31% | -31 | 5/7 | 21% | +142 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 10 bars | +144 | +106 | +37 | 75 | 35% | -60 | 3/7 | 30% | +117 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +173 | +138 | +34 | 119 | 48% | -70 | 4/8 | 20% | +152 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 6 bars | +422 | +388 | +34 | 130 | 41% | -25 | 3/7 | 18% | +391 |

## bbsq_pro
58 of 144 distinct settings make money in both halves.
Current: P&L £+74 (train +67, test +7), 130 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +65 | +57 | +9 | 127 | 21% | -16 | 3/7 | 13% | +57 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 6 bars | +74 | +67 | +7 | 130 | 41% | -10 | 2/7 | 11% | +67 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +44 | +39 | +5 | 111 | 44% | -10 | 4/8 | 11% | +39 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +40 | +36 | +5 | 117 | 49% | -20 | 5/8 | 8% | +20 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +38 | +33 | +4 | 71 | 34% | -18 | 5/7 | 11% | +35 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +27 | +23 | +4 | 73 | 36% | -10 | 4/7 | 9% | +25 |

## movers_lewis
1 of 3 distinct settings make money in both halves.
Current: P&L £-104 (train -42, test -62), 273 trades, worst month £-90

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +300 | +248 | +52 | 603 | 41% | -37 | 4/8 | 26% | +160 |

## movers_pro
1 of 3 distinct settings make money in both halves.
Current: P&L £-4 (train -6, test +3), 371 trades, worst month £-16

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +60 | +51 | +9 | 602 | 41% | -7 | 5/8 | 13% | +43 |
