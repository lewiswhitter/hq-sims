# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-04 08:11 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-05, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
1 of 1728 settings make money in both halves; 0 of 1 stress-tested top ones survive 2x fees.
Current setting: P&L £-105 (train -105, test +0), 9 trades, worst month £-105

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 2.5ATR, target 5.0R, time 120h, window 8, trend on, zone 30/70 | +904 | +633 | +271 | 647 | 28% | +36 | -480 | 13/25 | 66% | -114 |

## pionex_majors (£200 start)
244 of 1728 settings make money in both halves; 6 of 6 stress-tested top ones survive 2x fees.
Current setting: P&L £+609 (train +267, test +341), 120 trades, worst month £-134

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1106 | +709 | +397 | 115 | 31% | +46 | -156 | 15/24 | 42% | +795 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +941 | +601 | +340 | 116 | 33% | +39 | -136 | 14/24 | 43% | +639 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +922 | +566 | +356 | 110 | 32% | +38 | -140 | 13/24 | 40% | +634 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +1006 | +564 | +442 | 103 | 38% | +42 | -140 | 16/24 | 40% | +787 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +888 | +547 | +340 | 62 | 45% | +39 | -77 | 13/23 | 42% | +743 |
| stop 1.0ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +932 | +516 | +415 | 114 | 22% | +39 | -156 | 11/24 | 40% | - |
| stop 1.5ATR, target 8.0R, time 120h, window 3, trend on, zone 30/70 | +1082 | +511 | +570 | 108 | 28% | +45 | -160 | 12/24 | 50% | - |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +920 | +503 | +417 | 106 | 37% | +38 | -136 | 15/24 | 51% | - |

## funded ($10000 start)
521 of 1728 settings make money in both halves; 13 of 13 stress-tested top ones survive 2x fees.
Current setting: P&L $+2658 (train +751, test +1907), 109 trades, worst month $-579, 2 passes / 0 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +12898 | +6674 | +6224 | 335 | 27% | +516 | -911 | 12/25 | 31% | +10399 | 14/6 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +8234 | +4705 | +3530 | 259 | 43% | +329 | -982 | 16/25 | 12% | +6771 | 8/2 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +9224 | +4597 | +4627 | 275 | 36% | +369 | -1037 | 13/25 | 29% | +7737 | 10/4 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +9064 | +4390 | +4673 | 345 | 28% | +363 | -881 | 14/25 | 18% | +6554 | 10/4 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7594 | +4151 | +3444 | 231 | 45% | +304 | -622 | 16/25 | 12% | +6356 | 8/2 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6285 | +4080 | +2206 | 217 | 37% | +251 | -832 | 16/25 | 11% | - | 6/2 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 20/80 | +6668 | +4027 | +2641 | 237 | 35% | +267 | -1037 | 15/25 | 19% | - | 7/3 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7988 | +3973 | +4015 | 246 | 38% | +320 | -1004 | 14/25 | 18% | - | 9/4 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.