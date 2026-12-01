# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 18:37 UTC. Labeled coins: 292 (156 dead/pulled, 136 still alive). Base dead rate 53.4%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 271 | 56% | 119 (44%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 57% of 276 | -53% |
| 3 | 99 | 46% | 53 (54%) | 57% of 193 | -7% |
| 5 | 205 | 68% | 65 (32%) | 18% of 87 | +15% |
| 6 | 36 | 14% | 31 (86%) | 58% of 250 | -40% |
| 7 | 194 | 59% | 80 (41%) | 47% of 76 | +5% |
| 8 | 228 | 65% | 79 (35%) | 11% of 64 | +12% |
| 9 | 114 | 41% | 67 (59%) | 61% of 178 | -12% |
| 10 | 175 | 74% | 45 (26%) | 22% of 117 | +21% |
| 11 | 292 | 53% | 136 (47%) | n/a | +0% |
| 12 | 292 | 53% | 136 (47%) | n/a | +0% |
| 13 | 292 | 53% | 136 (47%) | n/a | +0% |
| 14 | 292 | 53% | 136 (47%) | n/a | +0% |
| 15 | 292 | 53% | 136 (47%) | n/a | +0% |
| 16 | 48 | 40% | 29 (60%) | 56% of 244 | -14% |
| 18 | 292 | 53% | 136 (47%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 46% vs base 53%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 14% vs base 53%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 41% vs base 53%, n=114)
- check #10: consider treating WARN like FAIL: strong lift (precision 74% vs base 53%, n=175)
- check #16: lower weight: flagged coins die no more often than average (precision 40% vs base 53%, n=48)
