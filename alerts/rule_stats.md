# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-19 02:07 UTC. Labeled coins: 406 (289 dead/pulled, 117 still alive). Base dead rate 71.2%. Forward 24h samples so far: 227.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 379 | 74% | 97 (26%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 382 | -67% |
| 3 | 129 | 72% | 36 (28%) | 71% of 277 | +1% |
| 5 | 294 | 85% | 44 (15%) | 35% of 112 | +14% |
| 6 | 54 | 33% | 36 (67%) | 77% of 340 | -38% |
| 7 | 279 | 66% | 94 (34%) | 87% of 93 | -5% |
| 8 | 328 | 80% | 66 (20%) | 35% of 78 | +9% |
| 9 | 163 | 71% | 48 (29%) | 72% of 243 | -1% |
| 10 | 257 | 82% | 47 (18%) | 53% of 149 | +11% |
| 11 | 406 | 71% | 117 (29%) | n/a | +0% |
| 12 | 406 | 71% | 117 (29%) | n/a | +0% |
| 13 | 406 | 71% | 117 (29%) | n/a | +0% |
| 14 | 406 | 71% | 117 (29%) | n/a | +0% |
| 15 | 406 | 71% | 117 (29%) | n/a | +0% |
| 16 | 54 | 69% | 17 (31%) | 72% of 352 | -3% |
| 18 | 406 | 71% | 117 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 71%, n=129)
- check #6: lower weight: flagged coins die no more often than average (precision 33% vs base 71%, n=54)
- check #7: lower weight: flagged coins die no more often than average (precision 66% vs base 71%, n=279)
- check #9: lower weight: flagged coins die no more often than average (precision 71% vs base 71%, n=163)
- check #16: lower weight: flagged coins die no more often than average (precision 68% vs base 71%, n=54)
