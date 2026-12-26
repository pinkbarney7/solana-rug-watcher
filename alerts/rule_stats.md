# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-26 00:24 UTC. Labeled coins: 463 (332 dead/pulled, 131 still alive). Base dead rate 71.7%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 435 | 74% | 111 (26%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 439 | -68% |
| 3 | 148 | 72% | 42 (28%) | 72% of 315 | -0% |
| 5 | 343 | 85% | 53 (15%) | 35% of 120 | +13% |
| 6 | 58 | 38% | 36 (62%) | 76% of 393 | -34% |
| 7 | 329 | 67% | 108 (33%) | 88% of 100 | -5% |
| 8 | 379 | 79% | 80 (21%) | 39% of 84 | +7% |
| 9 | 195 | 70% | 59 (30%) | 73% of 268 | -2% |
| 10 | 300 | 82% | 55 (18%) | 53% of 163 | +10% |
| 11 | 463 | 72% | 131 (28%) | n/a | +0% |
| 12 | 463 | 72% | 131 (28%) | n/a | +0% |
| 13 | 463 | 72% | 131 (28%) | n/a | +0% |
| 14 | 463 | 72% | 131 (28%) | n/a | +0% |
| 15 | 463 | 72% | 131 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 409 | -1% |
| 18 | 463 | 72% | 131 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=148)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=329)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=195)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
