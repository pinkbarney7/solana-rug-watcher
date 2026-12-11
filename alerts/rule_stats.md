# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-11 10:32 UTC. Labeled coins: 348 (209 dead/pulled, 139 still alive). Base dead rate 60.1%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 324 | 63% | 119 (37%) | 14% of 22 | +3% |
| 2 | 20 | 5% | 19 (95%) | 63% of 328 | -55% |
| 3 | 117 | 54% | 54 (46%) | 63% of 231 | -6% |
| 5 | 250 | 76% | 60 (24%) | 19% of 98 | +16% |
| 6 | 45 | 20% | 36 (80%) | 66% of 297 | -40% |
| 7 | 234 | 62% | 89 (38%) | 62% of 89 | +2% |
| 8 | 277 | 71% | 81 (29%) | 18% of 71 | +11% |
| 9 | 140 | 54% | 64 (46%) | 64% of 208 | -6% |
| 10 | 214 | 76% | 51 (24%) | 34% of 134 | +16% |
| 11 | 348 | 60% | 139 (40%) | n/a | +0% |
| 12 | 348 | 60% | 139 (40%) | n/a | +0% |
| 13 | 348 | 60% | 139 (40%) | n/a | +0% |
| 14 | 348 | 60% | 139 (40%) | n/a | +0% |
| 15 | 348 | 60% | 139 (40%) | n/a | +0% |
| 16 | 52 | 52% | 25 (48%) | 61% of 296 | -8% |
| 18 | 348 | 60% | 139 (40%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 54% vs base 60%, n=117)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 60%, n=45)
- check #7: lower weight: flagged coins die no more often than average (precision 62% vs base 60%, n=234)
- check #9: lower weight: flagged coins die no more often than average (precision 54% vs base 60%, n=140)
- check #16: lower weight: flagged coins die no more often than average (precision 52% vs base 60%, n=52)
