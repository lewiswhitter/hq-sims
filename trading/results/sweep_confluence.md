# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-16 21:23 UTC on 16 free GitHub machines (public hq-sims repo) in 1 min. Paper maths only. Train = before 2026-04-17, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
15 of 1728 settings make money in both halves; 2 of 5 stress-tested top ones survive 2x fees.
Current setting: P&L £-136 (train -136, test +0), 24 trades, worst month £-163

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.0ATR, target 8.0R, time 120h, window 5, trend off, zone 30/70 | +3496 | +1990 | +1507 | 1203 | 16% | +140 | -874 | 15/25 | 78% | -101 |
| stop 1.0ATR, target 8.0R, time 120h, window 5, trend off, zone 20/80 | +2885 | +1840 | +1045 | 1021 | 16% | +115 | -654 | 15/25 | 86% | -103 |
| stop 1.5ATR, target 8.0R, time 120h, window 8, trend off, zone 30/70 | +2801 | +2166 | +635 | 1048 | 20% | +112 | -364 | 14/25 | 40% | +1182 |
| stop 1.5ATR, target 8.0R, time 120h, window 5, trend off, zone 30/70 | +2111 | +1213 | +897 | 866 | 20% | +84 | -524 | 14/25 | 56% | +754 |
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend on, zone 30/70 | +1154 | +634 | +519 | 696 | 22% | +46 | -500 | 13/25 | 80% | -120 |
| stop 2.0ATR, target 8.0R, time 120h, window 5, trend on, zone 30/70 | +1318 | +477 | +841 | 539 | 24% | +53 | -400 | 15/25 | 79% | - |
| stop 2.5ATR, target 5.0R, time 120h, window 8, trend on, zone 30/70 | +1015 | +465 | +550 | 642 | 28% | +41 | -480 | 14/25 | 84% | - |
| stop 1.5ATR, target 8.0R, time 120h, window 5, trend off, zone 20/80 | +1508 | +421 | +1087 | 788 | 20% | +60 | -757 | 15/25 | 78% | - |

## pionex_majors (£200 start)
344 of 1728 settings make money in both halves; 6 of 9 stress-tested top ones survive 2x fees.
Current setting: P&L £+625 (train +282, test +343), 119 trades, worst month £-133

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1200 | +794 | +406 | 113 | 32% | +48 | -156 | 15/25 | 29% | +879 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +1046 | +699 | +347 | 101 | 39% | +42 | -140 | 16/25 | 35% | +827 |
| stop 3.0ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +1025 | +678 | +346 | 239 | 36% | +41 | -245 | 15/25 | 62% | +744 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +1025 | +676 | +349 | 114 | 33% | +41 | -140 | 14/25 | 34% | +722 |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +1054 | +599 | +455 | 112 | 22% | +42 | -160 | 11/25 | 32% | +636 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +973 | +597 | +376 | 108 | 32% | +39 | -140 | 13/25 | 34% | - |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +968 | +593 | +375 | 104 | 38% | +39 | -140 | 15/25 | 43% | - |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +932 | +592 | +340 | 60 | 47% | +42 | -80 | 13/22 | 31% | - |

## funded ($10000 start)
619 of 1728 settings make money in both halves; 13 of 14 stress-tested top ones survive 2x fees.
Current setting: P&L $+3030 (train +1219, test +1811), 108 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +12133 | +6807 | +5327 | 338 | 27% | +485 | -946 | 12/25 | 30% | +10387 | 14/6 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +10116 | +6517 | +3599 | 269 | 37% | +405 | -1037 | 14/25 | 22% | +8497 | 10/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +8494 | +5685 | +2809 | 256 | 44% | +340 | -982 | 16/25 | 13% | +7319 | 8/1 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7874 | +5221 | +2654 | 228 | 46% | +328 | -641 | 16/24 | 12% | +6911 | 7/1 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +8055 | +5041 | +3014 | 243 | 38% | +322 | -1004 | 14/25 | 18% | +6801 | 9/4 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +7992 | +4808 | +3183 | 350 | 27% | +320 | -1030 | 14/25 | 17% | - | 10/4 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend off, zone 30/70 | +8365 | +4189 | +4176 | 171 | 33% | +335 | -780 | 13/25 | 25% | - | 9/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 20/80 | +6277 | +4165 | +2112 | 226 | 42% | +251 | -830 | 15/25 | 12% | - | 5/0 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.