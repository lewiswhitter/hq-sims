# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-11-29 20:50 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-03-31, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
2 of 1728 settings make money in both halves; 1 of 2 stress-tested top ones survive 2x fees.
Current setting: P&L £-126 (train -126, test +0), 20 trades, worst month £-67

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 120h, window 8, trend off, zone 30/70 | +2791 | +2247 | +545 | 1057 | 20% | +116 | -364 | 13/24 | 59% | +1166 |
| stop 4.0ATR, target 4.0R, time 120h, window 8, trend off, zone 30/70 | +314 | +117 | +197 | 529 | 39% | +13 | -256 | 14/24 | 82% | -133 |

## pionex_majors (£200 start)
328 of 1728 settings make money in both halves; 5 of 7 stress-tested top ones survive 2x fees.
Current setting: P&L £+609 (train +287, test +321), 120 trades, worst month £-134

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1106 | +729 | +377 | 115 | 31% | +46 | -156 | 15/24 | 42% | +795 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +941 | +621 | +320 | 116 | 33% | +39 | -136 | 14/24 | 43% | +639 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +922 | +586 | +336 | 110 | 32% | +38 | -140 | 13/24 | 40% | +634 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +1006 | +584 | +422 | 103 | 38% | +42 | -140 | 16/24 | 40% | +787 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +955 | +678 | +277 | 240 | 37% | +40 | -193 | 15/24 | 68% | -119 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +888 | +547 | +340 | 62 | 45% | +39 | -77 | 13/23 | 42% | - |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +932 | +536 | +395 | 114 | 22% | +39 | -156 | 11/24 | 40% | - |
| stop 1.5ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +1082 | +531 | +550 | 108 | 28% | +45 | -160 | 12/24 | 50% | - |

## funded ($10000 start)
588 of 1728 settings make money in both halves; 12 of 13 stress-tested top ones survive 2x fees.
Current setting: P&L $+2658 (train +751, test +1907), 109 trades, worst month $-579, 2 passes / 0 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +10523 | +5797 | +4726 | 272 | 37% | +438 | -1037 | 14/24 | 22% | +8874 | 10/3 |
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +11761 | +5536 | +6225 | 339 | 27% | +490 | -911 | 12/24 | 36% | +11522 | 14/7 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +7527 | +4787 | +2740 | 235 | 36% | +314 | -993 | 15/24 | 17% | +6181 | 7/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +8023 | +4742 | +3281 | 261 | 43% | +334 | -1050 | 15/24 | 14% | +7081 | 9/3 |
| stop 2.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7524 | +4254 | +3271 | 306 | 32% | +314 | -738 | 12/24 | 19% | +6714 | 11/6 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7791 | +4174 | +3617 | 232 | 45% | +325 | -622 | 16/24 | 12% | - | 8/2 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +8126 | +4012 | +4114 | 247 | 38% | +339 | -1004 | 14/24 | 20% | - | 9/4 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +8494 | +3999 | +4495 | 349 | 27% | +354 | -1030 | 14/24 | 19% | - | 9/3 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.