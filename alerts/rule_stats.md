# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-12 03:44 UTC. Labeled coins: 352 (214 dead/pulled, 138 still alive). Base dead rate 60.8%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 328 | 64% | 118 (36%) | 14% of 22 | +3% |
| 2 | 20 | 5% | 19 (95%) | 64% of 332 | -56% |
| 3 | 117 | 55% | 53 (45%) | 64% of 235 | -6% |
| 5 | 254 | 76% | 60 (24%) | 20% of 98 | +16% |
| 6 | 45 | 20% | 36 (80%) | 66% of 301 | -41% |
| 7 | 238 | 62% | 90 (38%) | 64% of 89 | +1% |
| 8 | 281 | 71% | 81 (29%) | 20% of 71 | +10% |
| 9 | 142 | 55% | 64 (45%) | 65% of 210 | -6% |
| 10 | 216 | 77% | 50 (23%) | 35% of 136 | +16% |
| 11 | 352 | 61% | 138 (39%) | n/a | +0% |
| 12 | 352 | 61% | 138 (39%) | n/a | +0% |
| 13 | 352 | 61% | 138 (39%) | n/a | +0% |
| 14 | 352 | 61% | 138 (39%) | n/a | +0% |
| 15 | 352 | 61% | 138 (39%) | n/a | +0% |
| 16 | 52 | 54% | 24 (46%) | 62% of 300 | -7% |
| 18 | 352 | 61% | 138 (39%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 55% vs base 61%, n=117)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 61%, n=45)
- check #7: lower weight: flagged coins die no more often than average (precision 62% vs base 61%, n=238)
- check #9: lower weight: flagged coins die no more often than average (precision 55% vs base 61%, n=142)
- check #16: lower weight: flagged coins die no more often than average (precision 54% vs base 61%, n=52)
