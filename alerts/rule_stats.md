# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-04 13:46 UTC. Labeled coins: 296 (170 dead/pulled, 126 still alive). Base dead rate 57.4%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 275 | 60% | 109 (40%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 61% of 280 | -57% |
| 3 | 99 | 56% | 44 (44%) | 58% of 197 | -2% |
| 5 | 209 | 73% | 56 (27%) | 20% of 87 | +16% |
| 6 | 36 | 17% | 30 (83%) | 63% of 254 | -41% |
| 7 | 198 | 60% | 80 (40%) | 59% of 76 | +2% |
| 8 | 232 | 70% | 70 (30%) | 12% of 64 | +12% |
| 9 | 114 | 50% | 57 (50%) | 62% of 182 | -7% |
| 10 | 179 | 75% | 44 (25%) | 30% of 117 | +18% |
| 11 | 296 | 57% | 126 (43%) | n/a | +0% |
| 12 | 296 | 57% | 126 (43%) | n/a | +0% |
| 13 | 296 | 57% | 126 (43%) | n/a | +0% |
| 14 | 296 | 57% | 126 (43%) | n/a | +0% |
| 15 | 296 | 57% | 126 (43%) | n/a | +0% |
| 16 | 48 | 42% | 28 (58%) | 60% of 248 | -16% |
| 18 | 296 | 57% | 126 (43%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 56% vs base 57%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 17% vs base 57%, n=36)
- check #7: lower weight: flagged coins die no more often than average (precision 60% vs base 57%, n=198)
- check #9: lower weight: flagged coins die no more often than average (precision 50% vs base 57%, n=114)
- check #16: lower weight: flagged coins die no more often than average (precision 42% vs base 57%, n=48)
