# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-13 04:51 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-13, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
1 of 1728 settings make money in both halves; 0 of 1 stress-tested top ones survive 2x fees.
Current setting: P&L £-113 (train -113, test +0), 13 trades, worst month £-73

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 5.0R, time 120h, window 8, trend on, zone 30/70 | +1041 | +539 | +502 | 641 | 28% | +42 | -480 | 14/25 | 71% | -159 |

## pionex_majors (£200 start)
249 of 1728 settings make money in both halves; 5 of 6 stress-tested top ones survive 2x fees.
Current setting: P&L £+527 (train +219, test +308), 119 trades, worst month £-124

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1151 | +725 | +426 | 114 | 32% | +48 | -156 | 15/24 | 34% | +838 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +985 | +616 | +369 | 115 | 33% | +41 | -138 | 14/24 | 39% | +687 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +1026 | +584 | +442 | 102 | 38% | +43 | -140 | 16/24 | 38% | +807 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +913 | +572 | +340 | 61 | 46% | +40 | -79 | 13/23 | 33% | +763 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +953 | +557 | +396 | 109 | 32% | +40 | -140 | 13/24 | 36% | +659 |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +950 | +555 | +395 | 105 | 37% | +40 | -138 | 15/24 | 47% | - |
| stop 2.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +849 | +549 | +300 | 96 | 31% | +35 | -136 | 12/24 | 66% | - |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +1000 | +544 | +455 | 113 | 22% | +42 | -158 | 11/24 | 36% | - |

## funded ($10000 start)
538 of 1728 settings make money in both halves; 10 of 10 stress-tested top ones survive 2x fees.
Current setting: P&L $+2751 (train +1022, test +1729), 108 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +9906 | +5562 | +4344 | 271 | 37% | +396 | -1037 | 14/25 | 23% | +8447 | 10/3 |
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +11162 | +5231 | +5931 | 340 | 26% | +446 | -911 | 12/25 | 35% | +10924 | 14/7 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7846 | +4688 | +3158 | 258 | 42% | +314 | -1050 | 15/25 | 13% | +7107 | 9/3 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7612 | +4333 | +3279 | 229 | 45% | +304 | -626 | 16/25 | 13% | +6761 | 7/1 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +8035 | +4175 | +3860 | 244 | 38% | +321 | -1004 | 14/25 | 17% | +6855 | 9/4 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +7999 | +4170 | +3829 | 350 | 27% | +320 | -1030 | 14/25 | 18% | - | 10/4 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6774 | +4142 | +2632 | 236 | 35% | +271 | -992 | 15/25 | 18% | - | 7/3 |
| stop 1.0ATR, target 8.0R, time 120h, window 5, trend off, zone 30/70 | +13961 | +3996 | +9966 | 390 | 18% | +558 | -1741 | 13/25 | 27% | - | 14/8 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.