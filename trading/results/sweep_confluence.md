# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-10 03:30 UTC on 16 free GitHub machines (public hq-sims repo) in 1 min. Paper maths only. Train = before 2026-04-10, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
2 of 1728 settings make money in both halves; 1 of 2 stress-tested top ones survive 2x fees.
Current setting: P&L £-113 (train -113, test +0), 13 trades, worst month £-73

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 3.0ATR, target 8.0R, time 120h, window 8, trend off, zone 20/80 | +342 | +227 | +116 | 610 | 28% | +14 | -536 | 14/25 | 90% | -139 |
| stop 4.0ATR, target 8.0R, time 120h, window 8, trend off, zone 20/80 | +584 | +535 | +49 | 516 | 37% | +23 | -324 | 13/25 | 75% | +238 |

## pionex_majors (£200 start)
252 of 1728 settings make money in both halves; 5 of 6 stress-tested top ones survive 2x fees.
Current setting: P&L £+527 (train +166, test +361), 119 trades, worst month £-124

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1151 | +734 | +417 | 114 | 32% | +48 | -156 | 15/24 | 34% | +838 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +985 | +625 | +360 | 115 | 33% | +41 | -138 | 14/24 | 39% | +687 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +1026 | +584 | +442 | 102 | 38% | +43 | -140 | 16/24 | 38% | +807 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +953 | +577 | +376 | 109 | 32% | +40 | -140 | 13/24 | 36% | +659 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +913 | +572 | +340 | 61 | 46% | +40 | -79 | 13/23 | 33% | +763 |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +1000 | +564 | +435 | 113 | 22% | +42 | -158 | 11/24 | 36% | - |
| stop 2.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +849 | +549 | +300 | 96 | 31% | +35 | -136 | 12/24 | 66% | - |
| stop 3.0ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +981 | +543 | +437 | 240 | 36% | +39 | -245 | 15/25 | 72% | - |

## funded ($10000 start)
530 of 1728 settings make money in both halves; 10 of 10 stress-tested top ones survive 2x fees.
Current setting: P&L $+2751 (train +751, test +2000), 108 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +10013 | +5562 | +4451 | 270 | 37% | +401 | -1037 | 14/25 | 23% | +8555 | 10/3 |
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +11260 | +5328 | +5932 | 339 | 26% | +450 | -911 | 12/25 | 35% | +11020 | 14/7 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7846 | +4688 | +3158 | 258 | 42% | +314 | -1050 | 15/25 | 13% | +7107 | 9/3 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7612 | +4333 | +3279 | 229 | 45% | +304 | -626 | 16/25 | 13% | +6761 | 7/1 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +8035 | +4175 | +3860 | 244 | 38% | +321 | -1004 | 14/25 | 17% | +6855 | 9/4 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6881 | +4142 | +2739 | 235 | 35% | +275 | -992 | 15/25 | 18% | - | 7/3 |
| stop 1.0ATR, target 8.0R, time 120h, window 5, trend off, zone 30/70 | +13961 | +4092 | +9869 | 390 | 18% | +558 | -1741 | 13/25 | 27% | - | 14/8 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +8097 | +3806 | +4291 | 349 | 27% | +324 | -1030 | 14/25 | 18% | - | 10/4 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.