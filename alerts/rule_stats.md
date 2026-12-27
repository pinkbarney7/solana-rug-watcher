# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-27 19:13 UTC. Labeled coins: 486 (350 dead/pulled, 136 still alive). Base dead rate 72.0%. Forward 24h samples so far: 268.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 457 | 75% | 116 (25%) | 30% of 27 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 462 | -68% |
| 3 | 153 | 71% | 44 (29%) | 72% of 333 | -1% |
| 5 | 364 | 84% | 57 (16%) | 35% of 122 | +12% |
| 6 | 60 | 37% | 38 (63%) | 77% of 414 | -35% |
| 7 | 349 | 68% | 112 (32%) | 87% of 103 | -4% |
| 8 | 401 | 79% | 84 (21%) | 39% of 85 | +7% |
| 9 | 206 | 68% | 65 (32%) | 75% of 280 | -4% |
| 10 | 316 | 83% | 55 (17%) | 52% of 170 | +11% |
| 11 | 486 | 72% | 136 (28%) | n/a | +0% |
| 12 | 486 | 72% | 136 (28%) | n/a | +0% |
| 13 | 486 | 72% | 136 (28%) | n/a | +0% |
| 14 | 486 | 72% | 136 (28%) | n/a | +0% |
| 15 | 486 | 72% | 136 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 432 | -2% |
| 18 | 486 | 72% | 136 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=153)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=60)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=349)
- check #9: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=206)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
