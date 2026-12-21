# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-21 07:15 UTC. Labeled coins: 429 (308 dead/pulled, 121 still alive). Base dead rate 71.8%. Forward 24h samples so far: 244.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 402 | 75% | 101 (25%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 405 | -68% |
| 3 | 136 | 71% | 40 (29%) | 72% of 293 | -1% |
| 5 | 314 | 85% | 47 (15%) | 36% of 115 | +13% |
| 6 | 55 | 36% | 35 (64%) | 77% of 362 | -35% |
| 7 | 299 | 68% | 97 (32%) | 86% of 96 | -4% |
| 8 | 348 | 80% | 70 (20%) | 37% of 81 | +8% |
| 9 | 172 | 70% | 51 (30%) | 73% of 257 | -1% |
| 10 | 275 | 82% | 49 (18%) | 53% of 154 | +10% |
| 11 | 429 | 72% | 121 (28%) | n/a | +0% |
| 12 | 429 | 72% | 121 (28%) | n/a | +0% |
| 13 | 429 | 72% | 121 (28%) | n/a | +0% |
| 14 | 429 | 72% | 121 (28%) | n/a | +0% |
| 15 | 429 | 72% | 121 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 375 | -1% |
| 18 | 429 | 72% | 121 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=136)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 72%, n=55)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=299)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=172)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
