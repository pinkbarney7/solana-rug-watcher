# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-27 22:56 UTC. Labeled coins: 488 (354 dead/pulled, 134 still alive). Base dead rate 72.5%. Forward 24h samples so far: 269.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 459 | 75% | 114 (25%) | 30% of 27 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 464 | -68% |
| 3 | 154 | 73% | 42 (27%) | 72% of 334 | +0% |
| 5 | 366 | 85% | 55 (15%) | 35% of 122 | +12% |
| 6 | 61 | 38% | 38 (62%) | 77% of 415 | -35% |
| 7 | 351 | 69% | 110 (31%) | 87% of 103 | -4% |
| 8 | 403 | 79% | 83 (21%) | 40% of 85 | +7% |
| 9 | 207 | 70% | 63 (30%) | 75% of 281 | -3% |
| 10 | 318 | 83% | 53 (17%) | 52% of 170 | +11% |
| 11 | 488 | 73% | 134 (27%) | n/a | +0% |
| 12 | 488 | 73% | 134 (27%) | n/a | +0% |
| 13 | 488 | 73% | 134 (27%) | n/a | +0% |
| 14 | 488 | 73% | 134 (27%) | n/a | +0% |
| 15 | 488 | 73% | 134 (27%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 73% of 434 | -2% |
| 18 | 488 | 73% | 134 (27%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 73% vs base 72%, n=154)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=61)
- check #7: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=351)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=207)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
