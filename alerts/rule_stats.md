# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-24 20:55 UTC. Labeled coins: 455 (327 dead/pulled, 128 still alive). Base dead rate 71.9%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 427 | 75% | 108 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 431 | -68% |
| 3 | 145 | 72% | 41 (28%) | 72% of 310 | -0% |
| 5 | 336 | 85% | 51 (15%) | 35% of 119 | +13% |
| 6 | 58 | 38% | 36 (62%) | 77% of 385 | -34% |
| 7 | 322 | 67% | 106 (33%) | 89% of 99 | -5% |
| 8 | 372 | 79% | 77 (21%) | 39% of 83 | +7% |
| 9 | 189 | 70% | 57 (30%) | 73% of 266 | -2% |
| 10 | 295 | 82% | 54 (18%) | 54% of 160 | +10% |
| 11 | 455 | 72% | 128 (28%) | n/a | +0% |
| 12 | 455 | 72% | 128 (28%) | n/a | +0% |
| 13 | 455 | 72% | 128 (28%) | n/a | +0% |
| 14 | 455 | 72% | 128 (28%) | n/a | +0% |
| 15 | 455 | 72% | 128 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 401 | -1% |
| 18 | 455 | 72% | 128 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=145)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=322)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=189)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
