# SMART sweep: 1296 settings, last 200 days (Hyperliquid 1h/4h + real funding, £200 per book)
Updated 2026-12-10 03:30 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-10-04, test = after. '2x fees' = same setting with double fees.

## trend_lewis
0 of 3 distinct settings make money in both halves.
Current: P&L £-106 (train -77, test -29), 86 trades, worst month £-48

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## trend_pro
0 of 3 distinct settings make money in both halves.
Current: P&L £-19 (train -20, test +1), 102 trades, worst month £-14

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| none pass | | | | | | | | | |

## bbsq_lewis
52 of 144 distinct settings make money in both halves.
Current: P&L £+423 (train +398, test +25), 129 trades, worst month £-25

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 2.0ATR, target 2.0R, time 240h, squeeze 6 bars | +281 | +235 | +46 | 98 | 45% | -21 | 3/7 | 19% | +227 |
| stop 2.5ATR, target 6.0R, time 240h, squeeze 6 bars | +214 | +169 | +45 | 71 | 31% | -31 | 5/7 | 21% | +142 |
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +301 | +262 | +40 | 127 | 21% | -43 | 3/7 | 24% | +247 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 6 bars | +154 | +115 | +39 | 80 | 31% | -25 | 4/7 | 24% | +158 |
| stop 2.0ATR, target 3.0R, time 240h, squeeze 10 bars | +144 | +106 | +37 | 75 | 35% | -60 | 3/7 | 30% | +117 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +173 | +138 | +35 | 118 | 48% | -70 | 4/8 | 20% | +152 |

## bbsq_pro
40 of 144 distinct settings make money in both halves.
Current: P&L £+74 (train +69, test +5), 129 trades, worst month £-10

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 6.0R, time 240h, squeeze 6 bars | +65 | +59 | +7 | 127 | 21% | -16 | 3/7 | 13% | +57 |
| stop 2.5ATR, target 4.0R, time 240h, squeeze 6 bars | +27 | +22 | +5 | 73 | 36% | -10 | 4/7 | 9% | +25 |
| stop 2.5ATR, target 3.0R, time 120h, squeeze 3 bars | +40 | +36 | +5 | 117 | 49% | -20 | 5/8 | 8% | +20 |
| stop 1.5ATR, target 3.0R, time 120h, squeeze 6 bars | +74 | +69 | +5 | 129 | 41% | -10 | 2/7 | 11% | +67 |
| stop 2.0ATR, target 2.0R, time 240h, squeeze 3 bars | +44 | +39 | +5 | 111 | 44% | -10 | 4/8 | 11% | +39 |
| stop 2.0ATR, target 4.0R, time 240h, squeeze 10 bars | +38 | +33 | +4 | 71 | 34% | -18 | 5/7 | 11% | +35 |

## movers_lewis
2 of 3 distinct settings make money in both halves.
Current: P&L £+40 (train +22, test +18), 371 trades, worst month £-110

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +415 | +375 | +40 | 601 | 41% | -37 | 5/8 | 22% | +309 |
| 24h move 8% | +40 | +22 | +18 | 371 | 40% | -110 | 5/8 | 64% | -102 |

## movers_pro
2 of 3 distinct settings make money in both halves.
Current: P&L £+4 (train +2, test +2), 370 trades, worst month £-16

| setting | P&L | train | test | trades | win% | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|
| 24h move 5% | +78 | +71 | +7 | 600 | 41% | -8 | 5/8 | 13% | +60 |
| 24h move 8% | +4 | +2 | +2 | 370 | 40% | -16 | 4/8 | 18% | -1 |
