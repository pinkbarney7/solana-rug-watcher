# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-20 08:25 UTC. Labeled coins: 423 (299 dead/pulled, 124 still alive). Base dead rate 70.7%. Forward 24h samples so far: 237.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 396 | 74% | 104 (26%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 399 | -67% |
| 3 | 136 | 69% | 42 (31%) | 71% of 287 | -2% |
| 5 | 308 | 84% | 48 (16%) | 34% of 115 | +14% |
| 6 | 55 | 36% | 35 (64%) | 76% of 356 | -34% |
| 7 | 293 | 66% | 99 (34%) | 85% of 96 | -4% |
| 8 | 343 | 79% | 73 (21%) | 36% of 80 | +8% |
| 9 | 170 | 69% | 52 (31%) | 72% of 253 | -1% |
| 10 | 270 | 81% | 50 (19%) | 52% of 153 | +11% |
| 11 | 423 | 71% | 124 (29%) | n/a | +0% |
| 12 | 423 | 71% | 124 (29%) | n/a | +0% |
| 13 | 423 | 71% | 124 (29%) | n/a | +0% |
| 14 | 423 | 71% | 124 (29%) | n/a | +0% |
| 15 | 423 | 71% | 124 (29%) | n/a | +0% |
| 16 | 54 | 69% | 17 (31%) | 71% of 369 | -2% |
| 18 | 423 | 71% | 124 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 71%, n=136)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 71%, n=55)
- check #7: lower weight: flagged coins die no more often than average (precision 66% vs base 71%, n=293)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 71%, n=170)
- check #16: lower weight: flagged coins die no more often than average (precision 68% vs base 71%, n=54)
