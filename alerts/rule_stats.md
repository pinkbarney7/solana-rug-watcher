# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-20 02:21 UTC. Labeled coins: 421 (297 dead/pulled, 124 still alive). Base dead rate 70.5%. Forward 24h samples so far: 237.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 394 | 74% | 104 (26%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 397 | -66% |
| 3 | 136 | 69% | 42 (31%) | 71% of 285 | -1% |
| 5 | 306 | 84% | 48 (16%) | 34% of 115 | +14% |
| 6 | 54 | 35% | 35 (65%) | 75% of 355 | -35% |
| 7 | 291 | 66% | 99 (34%) | 85% of 96 | -5% |
| 8 | 341 | 79% | 73 (21%) | 36% of 80 | +8% |
| 9 | 169 | 69% | 52 (31%) | 71% of 252 | -1% |
| 10 | 268 | 81% | 50 (19%) | 52% of 153 | +11% |
| 11 | 421 | 71% | 124 (29%) | n/a | +0% |
| 12 | 421 | 71% | 124 (29%) | n/a | +0% |
| 13 | 421 | 71% | 124 (29%) | n/a | +0% |
| 14 | 421 | 71% | 124 (29%) | n/a | +0% |
| 15 | 421 | 71% | 124 (29%) | n/a | +0% |
| 16 | 54 | 69% | 17 (31%) | 71% of 367 | -2% |
| 18 | 421 | 71% | 124 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 70%, n=136)
- check #6: lower weight: flagged coins die no more often than average (precision 35% vs base 70%, n=54)
- check #7: lower weight: flagged coins die no more often than average (precision 66% vs base 70%, n=291)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 70%, n=169)
- check #16: lower weight: flagged coins die no more often than average (precision 68% vs base 70%, n=54)
