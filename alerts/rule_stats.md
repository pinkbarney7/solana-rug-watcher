# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-23 09:52 UTC. Labeled coins: 442 (320 dead/pulled, 122 still alive). Base dead rate 72.4%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 414 | 75% | 102 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 418 | -68% |
| 3 | 141 | 73% | 38 (27%) | 72% of 301 | +1% |
| 5 | 324 | 86% | 46 (14%) | 36% of 118 | +13% |
| 6 | 58 | 38% | 36 (62%) | 77% of 372 | -34% |
| 7 | 311 | 67% | 102 (33%) | 91% of 97 | -5% |
| 8 | 359 | 80% | 71 (20%) | 39% of 83 | +8% |
| 9 | 182 | 71% | 52 (29%) | 73% of 260 | -1% |
| 10 | 283 | 83% | 49 (17%) | 54% of 159 | +10% |
| 11 | 442 | 72% | 122 (28%) | n/a | +0% |
| 12 | 442 | 72% | 122 (28%) | n/a | +0% |
| 13 | 442 | 72% | 122 (28%) | n/a | +0% |
| 14 | 442 | 72% | 122 (28%) | n/a | +0% |
| 15 | 442 | 72% | 122 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 73% of 388 | -2% |
| 18 | 442 | 72% | 122 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 73% vs base 72%, n=141)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=311)
- check #9: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=182)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
