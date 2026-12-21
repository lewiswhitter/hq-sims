# CONFLUENCE sweep: 1728 settings x 3 books, last 730 days of 1h bars
Updated 2026-12-21 15:56 UTC on 16 free GitHub machines (public hq-sims repo) in 0 min. Paper maths only. Train = before 2026-04-22, test = after. 'Passes' = both halves make money; '2x fees' column = same setting with double fees (the top ones only).

## pionex (£200 start)
2 of 1728 settings make money in both halves; 1 of 2 stress-tested top ones survive 2x fees.
Current setting: P&L £-154 (train -154, test +0), 21 trades, worst month £-114

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 4.0ATR, target 2.0R, time 120h, window 2, trend on, zone 20/80 | +537 | +330 | +208 | 166 | 45% | +21 | -90 | 11/25 | 41% | +436 |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 20/80 | +396 | +289 | +107 | 181 | 28% | +16 | -120 | 13/25 | 76% | -121 |

## pionex_majors (£200 start)
295 of 1728 settings make money in both halves; 6 of 8 stress-tested top ones survive 2x fees.
Current setting: P&L £+612 (train +343, test +269), 118 trades, worst month £-133

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees |
|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +1165 | +779 | +386 | 113 | 31% | +47 | -156 | 15/25 | 29% | +846 |
| stop 1.5ATR, target 5.0R, time 48h, window 3, trend on, zone 30/70 | +990 | +660 | +329 | 114 | 32% | +40 | -140 | 14/25 | 34% | +690 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend on, zone 30/70 | +990 | +662 | +327 | 102 | 37% | +40 | -140 | 16/25 | 36% | +772 |
| stop 3.0ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +976 | +625 | +351 | 240 | 36% | +39 | -245 | 15/25 | 67% | -102 |
| stop 2.0ATR, target 8.0R, time 48h, window 3, trend on, zone 30/70 | +937 | +581 | +355 | 104 | 37% | +37 | -140 | 15/25 | 42% | +706 |
| stop 1.5ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +911 | +555 | +356 | 109 | 31% | +36 | -140 | 13/25 | 35% | - |
| stop 2.0ATR, target 4.0R, time 120h, window 2, trend on, zone 30/70 | +872 | +552 | +320 | 61 | 44% | +36 | -77 | 13/24 | 40% | - |
| stop 2.0ATR, target 5.0R, time 120h, window 3, trend on, zone 30/70 | +814 | +529 | +286 | 101 | 33% | +33 | -140 | 13/25 | 60% | - |

## funded ($10000 start)
641 of 1728 settings make money in both halves; 12 of 12 stress-tested top ones survive 2x fees.
Current setting: P&L $+2981 (train +1724, test +1257), 108 trades, worst month $-579, 3 passes / 1 fails

| setting | P&L | train | test | trades | win% | per month | worst month | months up | max DD | 2x fees | pass/fail |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stop 1.5ATR, target 5.0R, time 120h, window 5, trend off, zone 30/70 | +12311 | +6882 | +5430 | 337 | 27% | +492 | -911 | 12/25 | 29% | +10328 | 14/7 |
| stop 2.5ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +10116 | +6419 | +3697 | 269 | 37% | +405 | -1037 | 14/25 | 22% | +8565 | 10/3 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +8471 | +5549 | +2922 | 259 | 44% | +339 | -982 | 16/25 | 13% | +7311 | 8/1 |
| stop 4.0ATR, target 2.0R, time 120h, window 5, trend off, zone 30/70 | +7658 | +5018 | +2640 | 229 | 45% | +319 | -642 | 16/24 | 12% | +6684 | 7/1 |
| stop 3.0ATR, target 3.0R, time 120h, window 5, trend off, zone 30/70 | +7947 | +4896 | +3051 | 244 | 38% | +318 | -1004 | 14/25 | 18% | +6659 | 9/4 |
| stop 1.5ATR, target 4.0R, time 120h, window 5, trend off, zone 30/70 | +8324 | +4812 | +3511 | 352 | 27% | +333 | -1030 | 14/25 | 16% | - | 10/4 |
| stop 3.0ATR, target 2.0R, time 120h, window 5, trend off, zone 20/80 | +6508 | +4234 | +2274 | 227 | 43% | +260 | -830 | 15/25 | 11% | - | 5/0 |
| stop 2.0ATR, target 4.0R, time 120h, window 3, trend off, zone 30/70 | +8692 | +4199 | +4493 | 172 | 33% | +348 | -760 | 13/25 | 25% | - | 8/3 |

Next: Claude picks the best robust setting per book for the 16 Nov review (research/ftmo-pionex-frameworks.md). Nothing changes in the live paper bots until Lewis says yes.