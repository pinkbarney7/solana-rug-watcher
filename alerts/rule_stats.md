# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 22:53 UTC. Labeled coins: 290 (149 dead/pulled, 141 still alive). Base dead rate 51.4%. Forward 24h samples so far: 206.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 269 | 54% | 124 (46%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 54% of 274 | -51% |
| 3 | 99 | 40% | 59 (60%) | 57% of 191 | -11% |
| 5 | 204 | 66% | 69 (34%) | 16% of 86 | +15% |
| 6 | 36 | 8% | 33 (92%) | 57% of 248 | -43% |
| 7 | 194 | 58% | 82 (42%) | 42% of 74 | +6% |
| 8 | 227 | 64% | 82 (36%) | 6% of 63 | +12% |
| 9 | 113 | 38% | 70 (62%) | 60% of 177 | -13% |
| 10 | 175 | 73% | 48 (27%) | 19% of 115 | +21% |
| 11 | 290 | 51% | 141 (49%) | n/a | +0% |
| 12 | 290 | 51% | 141 (49%) | n/a | +0% |
| 13 | 290 | 51% | 141 (49%) | n/a | +0% |
| 14 | 290 | 51% | 141 (49%) | n/a | +0% |
| 15 | 290 | 51% | 141 (49%) | n/a | +0% |
| 16 | 48 | 35% | 31 (65%) | 55% of 242 | -16% |
| 18 | 290 | 51% | 141 (49%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 40% vs base 51%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 8% vs base 51%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 38% vs base 51%, n=113)
- check #10: consider treating WARN like FAIL: strong lift (precision 73% vs base 51%, n=175)
- check #16: lower weight: flagged coins die no more often than average (precision 35% vs base 51%, n=48)
