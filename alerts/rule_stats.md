# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-25 01:01 UTC. Labeled coins: 456 (329 dead/pulled, 127 still alive). Base dead rate 72.1%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 428 | 75% | 107 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 432 | -68% |
| 3 | 145 | 72% | 40 (28%) | 72% of 311 | +0% |
| 5 | 337 | 85% | 50 (15%) | 35% of 119 | +13% |
| 6 | 58 | 38% | 36 (62%) | 77% of 386 | -34% |
| 7 | 323 | 67% | 105 (33%) | 89% of 99 | -5% |
| 8 | 373 | 80% | 76 (20%) | 39% of 83 | +7% |
| 9 | 190 | 71% | 56 (29%) | 73% of 266 | -2% |
| 10 | 296 | 82% | 53 (18%) | 54% of 160 | +10% |
| 11 | 456 | 72% | 127 (28%) | n/a | +0% |
| 12 | 456 | 72% | 127 (28%) | n/a | +0% |
| 13 | 456 | 72% | 127 (28%) | n/a | +0% |
| 14 | 456 | 72% | 127 (28%) | n/a | +0% |
| 15 | 456 | 72% | 127 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 402 | -2% |
| 18 | 456 | 72% | 127 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=145)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=323)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=190)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
