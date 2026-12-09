# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-09 13:59 UTC. Labeled coins: 333 (202 dead/pulled, 131 still alive). Base dead rate 60.7%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 310 | 64% | 112 (36%) | 14% of 21 | +3% |
| 2 | 17 | 0% | 17 (100%) | 64% of 316 | -61% |
| 3 | 111 | 56% | 49 (44%) | 63% of 222 | -5% |
| 5 | 240 | 77% | 56 (23%) | 19% of 93 | +16% |
| 6 | 41 | 20% | 33 (80%) | 66% of 286 | -41% |
| 7 | 225 | 62% | 85 (38%) | 64% of 84 | +2% |
| 8 | 265 | 72% | 75 (28%) | 18% of 68 | +11% |
| 9 | 134 | 55% | 60 (45%) | 64% of 199 | -5% |
| 10 | 203 | 77% | 46 (23%) | 35% of 130 | +17% |
| 11 | 333 | 61% | 131 (39%) | n/a | +0% |
| 12 | 333 | 61% | 131 (39%) | n/a | +0% |
| 13 | 333 | 61% | 131 (39%) | n/a | +0% |
| 14 | 333 | 61% | 131 (39%) | n/a | +0% |
| 15 | 333 | 61% | 131 (39%) | n/a | +0% |
| 16 | 50 | 52% | 24 (48%) | 62% of 283 | -9% |
| 18 | 333 | 61% | 131 (39%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 56% vs base 61%, n=111)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 61%, n=41)
- check #7: lower weight: flagged coins die no more often than average (precision 62% vs base 61%, n=225)
- check #9: lower weight: flagged coins die no more often than average (precision 55% vs base 61%, n=134)
- check #16: lower weight: flagged coins die no more often than average (precision 52% vs base 61%, n=50)
