# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-06 08:57 UTC. Labeled coins: 309 (183 dead/pulled, 126 still alive). Base dead rate 59.2%. Forward 24h samples so far: 210.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 288 | 62% | 109 (38%) | 16% of 19 | +3% |
| 2 | 17 | 0% | 17 (100%) | 63% of 292 | -59% |
| 3 | 102 | 55% | 46 (45%) | 61% of 207 | -4% |
| 5 | 218 | 76% | 52 (24%) | 19% of 91 | +17% |
| 6 | 37 | 22% | 29 (78%) | 64% of 266 | -38% |
| 7 | 209 | 61% | 82 (39%) | 64% of 77 | +2% |
| 8 | 242 | 71% | 69 (29%) | 15% of 67 | +12% |
| 9 | 119 | 53% | 56 (47%) | 63% of 190 | -6% |
| 10 | 190 | 76% | 46 (24%) | 33% of 119 | +17% |
| 11 | 309 | 59% | 126 (41%) | n/a | +0% |
| 12 | 309 | 59% | 126 (41%) | n/a | +0% |
| 13 | 309 | 59% | 126 (41%) | n/a | +0% |
| 14 | 309 | 59% | 126 (41%) | n/a | +0% |
| 15 | 309 | 59% | 126 (41%) | n/a | +0% |
| 16 | 49 | 49% | 25 (51%) | 61% of 260 | -10% |
| 18 | 309 | 59% | 126 (41%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 55% vs base 59%, n=102)
- check #6: lower weight: flagged coins die no more often than average (precision 22% vs base 59%, n=37)
- check #7: lower weight: flagged coins die no more often than average (precision 61% vs base 59%, n=209)
- check #9: lower weight: flagged coins die no more often than average (precision 53% vs base 59%, n=119)
- check #16: lower weight: flagged coins die no more often than average (precision 49% vs base 59%, n=49)
