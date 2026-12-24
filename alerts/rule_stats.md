# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-24 08:19 UTC. Labeled coins: 451 (325 dead/pulled, 126 still alive). Base dead rate 72.1%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 423 | 75% | 106 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 427 | -68% |
| 3 | 144 | 72% | 40 (28%) | 72% of 307 | +0% |
| 5 | 333 | 85% | 50 (15%) | 36% of 118 | +13% |
| 6 | 58 | 38% | 36 (62%) | 77% of 381 | -34% |
| 7 | 319 | 67% | 105 (33%) | 90% of 98 | -5% |
| 8 | 368 | 80% | 75 (20%) | 39% of 83 | +8% |
| 9 | 188 | 70% | 56 (30%) | 73% of 263 | -2% |
| 10 | 292 | 82% | 53 (18%) | 54% of 159 | +10% |
| 11 | 451 | 72% | 126 (28%) | n/a | +0% |
| 12 | 451 | 72% | 126 (28%) | n/a | +0% |
| 13 | 451 | 72% | 126 (28%) | n/a | +0% |
| 14 | 451 | 72% | 126 (28%) | n/a | +0% |
| 15 | 451 | 72% | 126 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 397 | -2% |
| 18 | 451 | 72% | 126 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=144)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=319)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=188)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
