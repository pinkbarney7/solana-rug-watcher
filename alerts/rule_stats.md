# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-14 10:57 UTC. Labeled coins: 366 (236 dead/pulled, 130 still alive). Base dead rate 64.5%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 341 | 68% | 110 (32%) | 17% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 69% of 343 | -60% |
| 3 | 119 | 64% | 43 (36%) | 65% of 247 | -1% |
| 5 | 263 | 81% | 50 (19%) | 22% of 103 | +17% |
| 6 | 49 | 22% | 38 (78%) | 71% of 311 | -42% |
| 7 | 249 | 63% | 91 (37%) | 77% of 90 | -1% |
| 8 | 293 | 75% | 72 (25%) | 21% of 73 | +11% |
| 9 | 147 | 64% | 53 (36%) | 65% of 219 | -1% |
| 10 | 226 | 76% | 54 (24%) | 46% of 140 | +12% |
| 11 | 366 | 64% | 130 (36%) | n/a | +0% |
| 12 | 366 | 64% | 130 (36%) | n/a | +0% |
| 13 | 366 | 64% | 130 (36%) | n/a | +0% |
| 14 | 366 | 64% | 130 (36%) | n/a | +0% |
| 15 | 366 | 64% | 130 (36%) | n/a | +0% |
| 16 | 52 | 54% | 24 (46%) | 66% of 314 | -11% |
| 18 | 366 | 64% | 130 (36%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 64% vs base 64%, n=119)
- check #6: lower weight: flagged coins die no more often than average (precision 22% vs base 64%, n=49)
- check #7: lower weight: flagged coins die no more often than average (precision 64% vs base 64%, n=249)
- check #9: lower weight: flagged coins die no more often than average (precision 64% vs base 64%, n=147)
- check #16: lower weight: flagged coins die no more often than average (precision 54% vs base 64%, n=52)
