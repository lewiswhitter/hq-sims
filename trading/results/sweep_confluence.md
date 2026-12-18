# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-18 22:20 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-19, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
2 of 1728 settings make money in both halves; 1 of 2 stress-tested top ones survive 2x fees.
Current setting: P&L £-154 (train -154, test +0), 21 trades, worst month £-114

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 4.0ATR, target 2.0R, time 120h, window 2, trend on, zone 20/80 | +557 | +330 | +228 | 165 | 45% | +22 | -90 | 11/25 | 41% | +456 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 20/80 | +416 | +289 | +127 | 180 | 28% | +17 | -120 | 13/25 | 76% | -121 |

## pionex_majors (£200 start)
284 of 1728 settings make money in both halves; 6 of 7 stress-tested top ones survive 2x fees.
Current setting: P&L £+632 (train +343, test +289), 117 trades, worst month £-133

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1185 | +779 | +406 | 112 | 31% | +47 | -156 | 15/25 | 29% | +866 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +1010 | +662 | +347 | 101 | 38% | +40 | -140 | 16/25 | 36% | +792 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +1010 | +660 | +349 | 113 | 33% | +40 | -140 | 14/25 | 34% | +710 |
| stop 3.0ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +957 | +611 | +346 | 241 | 36% | +38 | -245 | 15/25 | 71% | -122 |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +957 | +581 | +375 | 103 | 37% | +38 | -140 | 15/25 | 42% | +726 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +931 | +555 | +376 | 108 | 31% | +37 | -140 | 13/25 | 35% | - |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +892 | +552 | +340 | 60 | 45% | +39 | -77 | 13/23 | 40% | - |
| stop 2.0ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +834 | +529 | +306 | 100 | 33% | +33 | -140 | 13/25 | 60% | - |

## funded ($10000 start)
627 of 1728 settings make money in both halves; 14 of 14 stress-tested top ones survive 2x fees.
Current setting: P&L $+3128 (train +1724, test +1404), 107 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +12260 | +6934 | +5326 | 336 | 27% | +490 | -911 | 12/25 | 29% | +10421 | 14/6 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +10123 | +6524 | +3598 | 269 | 37% | +405 | -1037 | 14/25 | 22% | +8501 | 10/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +8391 | +5493 | +2898 | 257 | 44% | +336 | -982 | 16/25 | 13% | +7211 | 8/1 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7658 | +4949 | +2709 | 229 | 45% | +306 | -638 | 16/25 | 12% | +6736 | 7/1 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7959 | +4849 | +3110 | 244 | 38% | +318 | -1004 | 14/25 | 18% | +6695 | 9/4 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +7988 | +4806 | +3183 | 350 | 27% | +320 | -1030 | 14/25 | 17% | - | 10/4 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend off, zone 30/70 | +8889 | +4199 | +4690 | 170 | 33% | +356 | -760 | 13/25 | 25% | - | 8/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 20/80 | +6175 | +4171 | +2004 | 227 | 42% | +247 | -830 | 15/25 | 12% | - | 5/0 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.