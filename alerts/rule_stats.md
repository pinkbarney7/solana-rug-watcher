# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 02:21 UTC. Labeled coins: 292 (153 dead/pulled, 139 still alive). Base dead rate 52.4%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 271 | 55% | 122 (45%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 55% of 276 | -52% |
| 3 | 99 | 44% | 55 (56%) | 56% of 193 | -8% |
| 5 | 205 | 67% | 67 (33%) | 17% of 87 | +15% |
| 6 | 36 | 11% | 32 (89%) | 58% of 250 | -41% |
| 7 | 194 | 58% | 81 (42%) | 45% of 76 | +6% |
| 8 | 228 | 64% | 81 (36%) | 9% of 64 | +12% |
| 9 | 114 | 40% | 68 (60%) | 60% of 178 | -12% |
| 10 | 175 | 73% | 47 (27%) | 21% of 117 | +21% |
| 11 | 292 | 52% | 139 (48%) | n/a | +0% |
| 12 | 292 | 52% | 139 (48%) | n/a | +0% |
| 13 | 292 | 52% | 139 (48%) | n/a | +0% |
| 14 | 292 | 52% | 139 (48%) | n/a | +0% |
| 15 | 292 | 52% | 139 (48%) | n/a | +0% |
| 16 | 48 | 38% | 30 (62%) | 55% of 244 | -15% |
| 18 | 292 | 52% | 139 (48%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 44% vs base 52%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 11% vs base 52%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 40% vs base 52%, n=114)
- check #10: consider treating WARN like FAIL: strong lift (precision 73% vs base 52%, n=175)
- check #16: lower weight: flagged coins die no more often than average (precision 38% vs base 52%, n=48)
