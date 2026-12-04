# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-04 13:38 UTC. Labeled coins: 295 (169 dead/pulled, 126 still alive). Base dead rate 57.3%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 274 | 60% | 109 (40%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 61% of 279 | -57% |
| 3 | 99 | 56% | 44 (44%) | 58% of 196 | -2% |
| 5 | 208 | 73% | 56 (27%) | 20% of 87 | +16% |
| 6 | 36 | 17% | 30 (83%) | 62% of 253 | -41% |
| 7 | 197 | 59% | 80 (41%) | 59% of 76 | +2% |
| 8 | 231 | 70% | 70 (30%) | 12% of 64 | +12% |
| 9 | 114 | 50% | 57 (50%) | 62% of 181 | -7% |
| 10 | 178 | 75% | 44 (25%) | 30% of 117 | +18% |
| 11 | 295 | 57% | 126 (43%) | n/a | +0% |
| 12 | 295 | 57% | 126 (43%) | n/a | +0% |
| 13 | 295 | 57% | 126 (43%) | n/a | +0% |
| 14 | 295 | 57% | 126 (43%) | n/a | +0% |
| 15 | 295 | 57% | 126 (43%) | n/a | +0% |
| 16 | 48 | 42% | 28 (58%) | 60% of 247 | -16% |
| 18 | 295 | 57% | 126 (43%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 56% vs base 57%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 17% vs base 57%, n=36)
- check #7: lower weight: flagged coins die no more often than average (precision 59% vs base 57%, n=197)
- check #9: lower weight: flagged coins die no more often than average (precision 50% vs base 57%, n=114)
- check #16: lower weight: flagged coins die no more often than average (precision 42% vs base 57%, n=48)
