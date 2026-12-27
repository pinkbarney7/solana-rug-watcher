# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-27 07:31 UTC. Labeled coins: 481 (347 dead/pulled, 134 still alive). Base dead rate 72.1%. Forward 24h samples so far: 261.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 453 | 75% | 114 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 457 | -68% |
| 3 | 150 | 73% | 41 (27%) | 72% of 331 | +1% |
| 5 | 360 | 84% | 56 (16%) | 36% of 121 | +12% |
| 6 | 60 | 37% | 38 (63%) | 77% of 409 | -35% |
| 7 | 346 | 68% | 112 (32%) | 89% of 101 | -5% |
| 8 | 396 | 79% | 82 (21%) | 39% of 85 | +7% |
| 9 | 204 | 69% | 63 (31%) | 74% of 277 | -3% |
| 10 | 312 | 83% | 53 (17%) | 52% of 169 | +11% |
| 11 | 481 | 72% | 134 (28%) | n/a | +0% |
| 12 | 481 | 72% | 134 (28%) | n/a | +0% |
| 13 | 481 | 72% | 134 (28%) | n/a | +0% |
| 14 | 481 | 72% | 134 (28%) | n/a | +0% |
| 15 | 481 | 72% | 134 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 427 | -2% |
| 18 | 481 | 72% | 134 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 73% vs base 72%, n=150)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=60)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=346)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=204)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
