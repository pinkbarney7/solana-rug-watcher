# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 03:28 UTC. Labeled coins: 292 (149 dead/pulled, 143 still alive). Base dead rate 51.0%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 271 | 54% | 126 (46%) | 16% of 19 | +2% |
| 2 | 16 | 0% | 16 (100%) | 54% of 276 | -51% |
| 3 | 99 | 40% | 59 (60%) | 56% of 193 | -11% |
| 5 | 205 | 66% | 70 (34%) | 16% of 87 | +15% |
| 6 | 36 | 8% | 33 (92%) | 56% of 250 | -43% |
| 7 | 194 | 58% | 82 (42%) | 41% of 76 | +7% |
| 8 | 228 | 64% | 83 (36%) | 6% of 64 | +13% |
| 9 | 114 | 38% | 71 (62%) | 60% of 178 | -13% |
| 10 | 175 | 73% | 48 (27%) | 19% of 117 | +22% |
| 11 | 292 | 51% | 143 (49%) | n/a | +0% |
| 12 | 292 | 51% | 143 (49%) | n/a | +0% |
| 13 | 292 | 51% | 143 (49%) | n/a | +0% |
| 14 | 292 | 51% | 143 (49%) | n/a | +0% |
| 15 | 292 | 51% | 143 (49%) | n/a | +0% |
| 16 | 48 | 35% | 31 (65%) | 54% of 244 | -16% |
| 18 | 292 | 51% | 143 (49%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 40% vs base 51%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 8% vs base 51%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 38% vs base 51%, n=114)
- check #10: consider treating WARN like FAIL: strong lift (precision 73% vs base 51%, n=175)
- check #16: lower weight: flagged coins die no more often than average (precision 35% vs base 51%, n=48)
