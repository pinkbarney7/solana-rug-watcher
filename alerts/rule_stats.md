# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-26 22:05 UTC. Labeled coins: 479 (345 dead/pulled, 134 still alive). Base dead rate 72.0%. Forward 24h samples so far: 253.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 451 | 75% | 114 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 455 | -68% |
| 3 | 150 | 71% | 43 (29%) | 72% of 329 | -1% |
| 5 | 359 | 84% | 56 (16%) | 35% of 120 | +12% |
| 6 | 60 | 37% | 38 (63%) | 77% of 407 | -35% |
| 7 | 344 | 68% | 110 (32%) | 87% of 101 | -4% |
| 8 | 395 | 79% | 83 (21%) | 39% of 84 | +7% |
| 9 | 203 | 69% | 63 (31%) | 74% of 276 | -3% |
| 10 | 312 | 82% | 55 (18%) | 53% of 167 | +10% |
| 11 | 479 | 72% | 134 (28%) | n/a | +0% |
| 12 | 479 | 72% | 134 (28%) | n/a | +0% |
| 13 | 479 | 72% | 134 (28%) | n/a | +0% |
| 14 | 479 | 72% | 134 (28%) | n/a | +0% |
| 15 | 479 | 72% | 134 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 425 | -2% |
| 18 | 479 | 72% | 134 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=150)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=60)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=344)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=203)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
