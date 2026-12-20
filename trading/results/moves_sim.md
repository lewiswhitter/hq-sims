# Big-move scenario farm (115,200 scenarios, 10 coins, 749 days of 1m data)

**Verdict:** NO RELIABLE EDGE: 29 scenarios passed the pick + confirm periods (~61 by luck; similar scenarios share trades so they pass in clusters), and 0 held up in the newest period.

- Scenarios tested: 115,200; with enough trades in every period: 115,200
- Up with t>=2 in A (oldest half, pick): 3,640
- ...and in B (next quarter, confirm): 29 (luck alone ~61, rough: scenarios share trades)
- ...and in C (newest quarter, final): 0
- Costs: taker 0.045% + 0.02% slippage per market fill, maker 0.015%. 'C 2x' = C with costs doubled.

Where the A+B survivors came from: bar: {1: 0, 15: 1, 3: 0, 30: 9, 5: 0, 60: 19}; mode: {'fade': 0, 'follow': 29}; entry: {'limit': 11, 'market': 18}; vol: {0: 0, 1.5: 0, 2: 0, 3: 2, 5: 27}

## Top 30 A+B survivors and their final (C) result
| scenario | A avg % (t) | B avg % (t) | **C avg %** (t) | C 2x costs | C trades/day | C shorts avg % | C longs avg % |
|---|---|---|---|---|---|---|---|
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.547 (3.2) | +0.233 (2.4) | **+0.016** (0.3) | -0.064 | 2.2 | +0.119 | -0.172 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 6 bars | +0.443 (3.1) | +0.185 (2.4) | **+0.040** (0.8) | -0.040 | 2.8 | +0.135 | -0.128 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.469 (2.4) | +0.324 (2.5) | **-0.255** (-3.3) | -0.385 | 1.4 | -0.313 | -0.181 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.469 (2.4) | +0.322 (2.4) | **-0.255** (-3.3) | -0.385 | 1.4 | -0.312 | -0.181 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.469 (2.4) | +0.322 (2.4) | **-0.255** (-3.3) | -0.385 | 1.4 | -0.312 | -0.181 |
| 60m break 48 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.466 (2.4) | +0.325 (2.5) | **-0.253** (-3.3) | -0.383 | 1.4 | -0.313 | -0.176 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.291 (2.3) | +0.346 (3.0) | **-0.276** (-4.1) | -0.406 | 1.6 | -0.324 | -0.204 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.287 (2.3) | +0.342 (3.0) | **-0.279** (-4.1) | -0.409 | 1.6 | -0.325 | -0.208 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.287 (2.3) | +0.340 (3.0) | **-0.278** (-4.1) | -0.408 | 1.6 | -0.324 | -0.208 |
| 60m break 12 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.287 (2.3) | +0.340 (3.0) | **-0.278** (-4.1) | -0.408 | 1.6 | -0.324 | -0.208 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.444 (3.1) | +0.176 (2.3) | **+0.004** (0.1) | -0.076 | 2.8 | +0.088 | -0.144 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.444 (3.1) | +0.176 (2.3) | **+0.004** (0.1) | -0.076 | 2.8 | +0.088 | -0.144 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 48 bars | +0.552 (3.2) | +0.221 (2.3) | **-0.028** (-0.5) | -0.108 | 2.2 | +0.060 | -0.187 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 144 bars | +0.552 (3.2) | +0.221 (2.3) | **-0.028** (-0.5) | -0.108 | 2.2 | +0.060 | -0.187 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.553 (3.2) | +0.220 (2.3) | **-0.029** (-0.5) | -0.109 | 2.2 | +0.057 | -0.186 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.412 (2.3) | +0.362 (3.0) | **-0.288** (-4.1) | -0.418 | 1.5 | -0.354 | -0.194 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.412 (2.3) | +0.360 (3.0) | **-0.288** (-4.1) | -0.418 | 1.5 | -0.353 | -0.194 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.412 (2.3) | +0.360 (3.0) | **-0.288** (-4.1) | -0.418 | 1.5 | -0.353 | -0.194 |
| 30m break 48 bars, vol 5x, follow, limit, stop 1 ATR, TP none, trail on, hold 12 bars | +0.444 (3.1) | +0.173 (2.3) | **+0.003** (0.1) | -0.077 | 2.8 | +0.085 | -0.143 |
| 60m break 24 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.409 (2.3) | +0.361 (3.0) | **-0.286** (-4.0) | -0.416 | 1.5 | -0.353 | -0.190 |
| 30m break 96 bars, vol 5x, follow, limit, stop 1.5 ATR, TP none, trail on, hold 6 bars | +0.488 (2.9) | +0.228 (2.2) | **-0.074** (-1.1) | -0.154 | 2.2 | +0.025 | -0.253 |
| 60m break 288 bars, vol 3x, follow, limit, stop 2 ATR, TP 3R, trail off, hold 12 bars | +0.496 (2.2) | +0.678 (2.5) | **-0.260** (-1.2) | -0.336 | 1.2 | -0.520 | +0.328 |
| 60m break 24 bars, vol 5x, follow, market, stop 1.5 ATR, TP none, trail on, hold 6 bars | +0.401 (2.1) | +0.305 (2.3) | **-0.451** (-5.3) | -0.581 | 1.5 | -0.602 | -0.233 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 12 bars | +0.478 (2.1) | +0.389 (2.6) | **-0.268** (-2.8) | -0.398 | 1.1 | -0.314 | -0.194 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 48 bars | +0.478 (2.1) | +0.389 (2.6) | **-0.267** (-2.8) | -0.397 | 1.1 | -0.313 | -0.194 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 144 bars | +0.478 (2.1) | +0.389 (2.6) | **-0.267** (-2.8) | -0.397 | 1.1 | -0.313 | -0.194 |
| 15m break 192 bars, vol 5x, follow, market, stop 3 ATR, TP 1R, trail off, hold 144 bars | +0.324 (4.0) | +0.152 (2.1) | **-0.062** (-0.8) | -0.167 | 4.1 | +0.010 | -0.179 |
| 60m break 288 bars, vol 3x, follow, limit, stop 3 ATR, TP 2R, trail on, hold 12 bars | +0.449 (2.1) | +0.640 (2.3) | **-0.047** (-0.2) | -0.123 | 1.2 | -0.535 | +1.059 |
| 60m break 96 bars, vol 5x, follow, market, stop 1 ATR, TP none, trail on, hold 6 bars | +0.469 (2.1) | +0.394 (2.6) | **-0.266** (-2.8) | -0.396 | 1.1 | -0.315 | -0.188 |

## What picking the best-looking (A only) would have done
| scenario | A avg % | C avg % |
|---|---|---|
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.729 | -0.436 |
| 60m break 192 bars, vol 5x, follow, limit, stop 3 ATR, TP none, trail on, hold 144 bars | +1.717 | +0.157 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 48 bars | +1.703 | -0.502 |
| 30m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 12 bars | +1.655 | -0.505 |
| 60m break 288 bars, vol 5x, follow, market, stop 3 ATR, TP none, trail on, hold 144 bars | +1.544 | -0.162 |

Per trade % is of the position. At 30% of the account x 10x, account % per trade = 3x that.
