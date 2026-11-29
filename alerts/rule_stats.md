# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 01:08 UTC. Labeled coins: 281 (146 dead/pulled, 135 still alive). Base dead rate 52.0%. Forward 24h samples so far: 194.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 261 | 54% | 119 (46%) | 17% of 18 | +2% |
| 2 | 16 | 0% | 16 (100%) | 55% of 265 | -52% |
| 3 | 93 | 41% | 55 (59%) | 57% of 188 | -11% |
| 5 | 198 | 67% | 65 (33%) | 16% of 83 | +15% |
| 6 | 36 | 8% | 33 (92%) | 58% of 239 | -44% |
| 7 | 190 | 58% | 79 (42%) | 42% of 69 | +6% |
| 8 | 220 | 65% | 77 (35%) | 5% of 61 | +13% |
| 9 | 107 | 38% | 66 (62%) | 60% of 174 | -14% |
| 10 | 173 | 73% | 47 (27%) | 19% of 108 | +21% |
| 11 | 281 | 52% | 135 (48%) | n/a | +0% |
| 12 | 281 | 52% | 135 (48%) | n/a | +0% |
| 13 | 281 | 52% | 135 (48%) | n/a | +0% |
| 14 | 281 | 52% | 135 (48%) | n/a | +0% |
| 15 | 281 | 52% | 135 (48%) | n/a | +0% |
| 16 | 48 | 35% | 31 (65%) | 55% of 233 | -17% |
| 18 | 281 | 52% | 135 (48%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 41% vs base 52%, n=93)
- check #6: lower weight: flagged coins die no more often than average (precision 8% vs base 52%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 38% vs base 52%, n=107)
- check #10: consider treating WARN like FAIL: strong lift (precision 73% vs base 52%, n=173)
- check #16: lower weight: flagged coins die no more often than average (precision 35% vs base 52%, n=48)
