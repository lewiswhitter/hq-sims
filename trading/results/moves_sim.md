# Big-move scenario farm (115,200 scenarios, 10 coins, 756 days of 1m data)

**Verdict:** NO RELIABLE EDGE: 29 scenarios passed the pick + confirm periods (~61 by luck; similar scenarios share trades so they pass in clusters), and 0 held up in the newest period.

- Scenarios tested: 115,200; with enough trades in every period: 115,200
- Up with t>=2 in A (oldest half, pick): 3,570
- ...and in B (next quarter, confirm): 29 (luck alone ~61, rough: scenarios share trades)
- ...and in C (newest quarter, final): 0
- Costs: taker 0.045% + 0.02% slippage per market fill, maker 0.015%. 'C 2x' = C with costs doubled.

Where the A+B survivors came from: bar: {1: 0, 15: 1, 3: 0, 30: 9, 5: 0, 60: 19}; mode: {'fade': 0, 'follow': 29}; entry: {'limit': 11, 'market': 18}; vol: {0: 0, 1.5: 0, 2: 0, 3: 2, 5: 27}

## Top 30 A+B survivors and their final (C) result
| scenario | A avg % (t) | B avg % (t) | **C avg %** (t) | C 2x costs | C trades/day | C shorts avg % | C longs avg % |
|---|---|---|---|---|---|---|---|
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.543 (3.2) | +0.232 (2.4) | **+0.019** (0.3) | -0.061 | 2.2 | +0.122 | -0.159 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.467 (2.4) | +0.312 (2.4) | **-0.257** (-3.3) | -0.387 | 1.4 | -0.318 | -0.181 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.464 (2.4) | +0.313 (2.4) | **-0.255** (-3.3) | -0.385 | 1.4 | -0.318 | -0.176 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.467 (2.4) | +0.310 (2.4) | **-0.257** (-3.3) | -0.387 | 1.4 | -0.317 | -0.181 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.467 (2.4) | +0.310 (2.4) | **-0.257** (-3.3) | -0.387 | 1.4 | -0.317 | -0.181 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.439 (3.1) | +0.179 (2.3) | **+0.052** (1.0) | -0.028 | 2.8 | +0.142 | -0.102 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.289 (2.3) | +0.334 (2.9) | **-0.278** (-4.1) | -0.408 | 1.6 | -0.329 | -0.204 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.286 (2.3) | +0.330 (2.9) | **-0.281** (-4.1) | -0.411 | 1.6 | -0.330 | -0.208 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.286 (2.3) | +0.328 (2.9) | **-0.280** (-4.1) | -0.410 | 1.6 | -0.329 | -0.208 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.286 (2.3) | +0.328 (2.9) | **-0.280** (-4.1) | -0.410 | 1.6 | -0.329 | -0.208 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.549 (3.2) | +0.220 (2.3) | **-0.025** (-0.4) | -0.105 | 2.2 | +0.061 | -0.174 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.549 (3.2) | +0.220 (2.3) | **-0.025** (-0.4) | -0.105 | 2.2 | +0.061 | -0.174 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.549 (3.2) | +0.219 (2.3) | **-0.026** (-0.5) | -0.106 | 2.2 | +0.059 | -0.172 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.410 (2.3) | +0.349 (2.9) | **-0.291** (-4.1) | -0.421 | 1.5 | -0.360 | -0.194 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.410 (2.3) | +0.347 (2.9) | **-0.290** (-4.1) | -0.420 | 1.5 | -0.359 | -0.194 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.410 (2.3) | +0.347 (2.9) | **-0.290** (-4.1) | -0.420 | 1.5 | -0.359 | -0.194 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.408 (2.3) | +0.348 (2.9) | **-0.289** (-4.0) | -0.419 | 1.5 | -0.360 | -0.190 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.440 (3.1) | +0.170 (2.2) | **+0.016** (0.3) | -0.064 | 2.8 | +0.094 | -0.117 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.440 (3.1) | +0.170 (2.2) | **+0.016** (0.3) | -0.064 | 2.8 | +0.094 | -0.117 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1.5 ATR, TP none, trail on, hold 6 bars | +0.482 (2.9) | +0.228 (2.2) | **-0.072** (-1.1) | -0.152 | 2.2 | +0.030 | -0.249 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.440 (3.1) | +0.167 (2.2) | **+0.015** (0.3) | -0.065 | 2.8 | +0.091 | -0.116 |
| 60m break 288 bars, vol 3x, follow, limit, stop 2 ATR, TP 3R, trail off, hold 12 bars | +0.496 (2.2) | +0.665 (2.5) | **-0.259** (-1.2) | -0.335 | 1.2 | -0.520 | +0.328 |
| 60m break 24 bars, vol 5x, follow, market, stop 1.5 ATR, TP none, trail on, hold 6 bars | +0.399 (2.1) | +0.283 (2.1) | **-0.444** (-5.1) | -0.574 | 1.5 | -0.596 | -0.233 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.478 (2.1) | +0.375 (2.5) | **-0.272** (-2.9) | -0.402 | 1.1 | -0.321 | -0.194 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.478 (2.1) | +0.375 (2.5) | **-0.271** (-2.9) | -0.401 | 1.1 | -0.320 | -0.194 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.478 (2.1) | +0.375 (2.5) | **-0.271** (-2.9) | -0.401 | 1.1 | -0.320 | -0.194 |
| 60m break 288 bars, vol 3x, follow, limit, stop 3 ATR, TP 2R, trail on, hold 12 bars | +0.449 (2.1) | +0.628 (2.3) | **-0.046** (-0.2) | -0.123 | 1.2 | -0.537 | +1.059 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.469 (2.1) | +0.380 (2.6) | **-0.270** (-2.8) | -0.400 | 1.1 | -0.322 | -0.188 |
| 15m break 192 bars, vol 5x, follow, market, stop 3 ATR, TP 1R, trail off, hold 144 bars | +0.322 (4.0) | +0.147 (2.0) | **-0.074** (-1.0) | -0.179 | 4.0 | +0.010 | -0.205 |

## What picking the best-looking (A only) would have done
| scenario | A avg % | C avg % |
|---|---|---|
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.729 | -0.458 |
| 60m break 192 bars, vol 5x, follow, limit, stop 3 ATR, TP none, trail on, hold 144 bars | +1.717 | +0.140 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 48 bars | +1.703 | -0.528 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 12 bars | +1.655 | -0.527 |
| 60m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.544 | -0.216 |

Per trade % is of the position. At 30% of the account x 10x, account % per trade = 3x that.
