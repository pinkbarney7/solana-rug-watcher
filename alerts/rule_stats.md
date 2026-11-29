# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 03:50 UTC. Labeled coins: 284 (146 dead/pulled, 138 still alive). Base dead rate 51.4%. Forward 24h samples so far: 197.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 264 | 54% | 122 (46%) | 17% of 18 | +2% |
| 2 | 16 | 0% | 16 (100%) | 54% of 268 | -51% |
| 3 | 95 | 40% | 57 (60%) | 57% of 189 | -11% |
| 5 | 201 | 66% | 68 (34%) | 16% of 83 | +15% |
| 6 | 36 | 8% | 33 (92%) | 57% of 242 | -43% |
| 7 | 190 | 58% | 79 (42%) | 40% of 72 | +7% |
| 8 | 223 | 64% | 80 (36%) | 5% of 61 | +13% |
| 9 | 110 | 37% | 69 (63%) | 60% of 174 | -14% |
| 10 | 174 | 72% | 48 (28%) | 18% of 110 | +21% |
| 11 | 284 | 51% | 138 (49%) | n/a | +0% |
| 12 | 284 | 51% | 138 (49%) | n/a | +0% |
| 13 | 284 | 51% | 138 (49%) | n/a | +0% |
| 14 | 284 | 51% | 138 (49%) | n/a | +0% |
| 15 | 284 | 51% | 138 (49%) | n/a | +0% |
| 16 | 48 | 35% | 31 (65%) | 55% of 236 | -16% |
| 18 | 284 | 51% | 138 (49%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 40% vs base 51%, n=95)
- check #6: lower weight: flagged coins die no more often than average (precision 8% vs base 51%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 37% vs base 51%, n=110)
- check #10: consider treating WARN like FAIL: strong lift (precision 72% vs base 51%, n=174)
- check #16: lower weight: flagged coins die no more often than average (precision 35% vs base 51%, n=48)
