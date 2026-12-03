# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-03 22:44 UTC. Labeled coins: 292 (165 dead/pulled, 127 still alive). Base dead rate 56.5%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 271 | 59% | 110 (41%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 60% of 276 | -57% |
| 3 | 99 | 55% | 45 (45%) | 58% of 193 | -2% |
| 5 | 205 | 72% | 57 (28%) | 20% of 87 | +16% |
| 6 | 36 | 17% | 30 (83%) | 62% of 250 | -40% |
| 7 | 194 | 59% | 80 (41%) | 59% of 76 | +2% |
| 8 | 228 | 69% | 70 (31%) | 11% of 64 | +13% |
| 9 | 114 | 49% | 58 (51%) | 61% of 178 | -7% |
| 10 | 175 | 75% | 44 (25%) | 29% of 117 | +18% |
| 11 | 292 | 57% | 127 (43%) | n/a | +0% |
| 12 | 292 | 57% | 127 (43%) | n/a | +0% |
| 13 | 292 | 57% | 127 (43%) | n/a | +0% |
| 14 | 292 | 57% | 127 (43%) | n/a | +0% |
| 15 | 292 | 57% | 127 (43%) | n/a | +0% |
| 16 | 48 | 42% | 28 (58%) | 59% of 244 | -15% |
| 18 | 292 | 57% | 127 (43%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 55% vs base 56%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 17% vs base 56%, n=36)
- check #7: lower weight: flagged coins die no more often than average (precision 59% vs base 56%, n=194)
- check #9: lower weight: flagged coins die no more often than average (precision 49% vs base 56%, n=114)
- check #16: lower weight: flagged coins die no more often than average (precision 42% vs base 56%, n=48)
