# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-28 10:19 UTC. Labeled coins: 491 (356 dead/pulled, 135 still alive). Base dead rate 72.5%. Forward 24h samples so far: 273.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 462 | 75% | 115 (25%) | 30% of 27 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 467 | -68% |
| 3 | 155 | 72% | 43 (28%) | 73% of 336 | -0% |
| 5 | 369 | 85% | 56 (15%) | 35% of 122 | +12% |
| 6 | 61 | 38% | 38 (62%) | 77% of 418 | -35% |
| 7 | 353 | 69% | 110 (31%) | 87% of 104 | -4% |
| 8 | 405 | 80% | 83 (20%) | 40% of 86 | +7% |
| 9 | 209 | 69% | 64 (31%) | 75% of 282 | -3% |
| 10 | 320 | 83% | 54 (17%) | 53% of 171 | +11% |
| 11 | 491 | 73% | 135 (27%) | n/a | +0% |
| 12 | 491 | 73% | 135 (27%) | n/a | +0% |
| 13 | 491 | 73% | 135 (27%) | n/a | +0% |
| 14 | 491 | 73% | 135 (27%) | n/a | +0% |
| 15 | 491 | 73% | 135 (27%) | n/a | +0% |
| 16 | 54 | 72% | 15 (28%) | 73% of 437 | -0% |
| 18 | 491 | 73% | 135 (27%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=155)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=61)
- check #7: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=353)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=209)
- check #16: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=54)
