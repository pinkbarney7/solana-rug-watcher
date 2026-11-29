# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 14:44 UTC. Labeled coins: 290 (147 dead/pulled, 143 still alive). Base dead rate 50.7%. Forward 24h samples so far: 206.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 269 | 53% | 126 (47%) | 16% of 19 | +2% |
| 2 | 16 | 0% | 16 (100%) | 54% of 274 | -51% |
| 3 | 99 | 38% | 61 (62%) | 57% of 191 | -12% |
| 5 | 204 | 65% | 71 (35%) | 16% of 86 | +15% |
| 6 | 36 | 8% | 33 (92%) | 56% of 248 | -42% |
| 7 | 194 | 58% | 82 (42%) | 39% of 74 | +7% |
| 8 | 227 | 63% | 84 (37%) | 6% of 63 | +12% |
| 9 | 113 | 36% | 72 (64%) | 60% of 177 | -14% |
| 10 | 175 | 73% | 48 (27%) | 17% of 115 | +22% |
| 11 | 290 | 51% | 143 (49%) | n/a | +0% |
| 12 | 290 | 51% | 143 (49%) | n/a | +0% |
| 13 | 290 | 51% | 143 (49%) | n/a | +0% |
| 14 | 290 | 51% | 143 (49%) | n/a | +0% |
| 15 | 290 | 51% | 143 (49%) | n/a | +0% |
| 16 | 48 | 35% | 31 (65%) | 54% of 242 | -15% |
| 18 | 290 | 51% | 143 (49%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 38% vs base 51%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 8% vs base 51%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 36% vs base 51%, n=113)
- check #10: consider treating WARN like FAIL: strong lift (precision 73% vs base 51%, n=175)
- check #16: lower weight: flagged coins die no more often than average (precision 35% vs base 51%, n=48)
