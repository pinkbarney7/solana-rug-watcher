# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-28 20:55 UTC. Labeled coins: 494 (356 dead/pulled, 138 still alive). Base dead rate 72.1%. Forward 24h samples so far: 274.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 465 | 75% | 118 (25%) | 30% of 27 | +3% |
| 2 | 25 | 4% | 24 (96%) | 76% of 469 | -68% |
| 3 | 157 | 71% | 45 (29%) | 72% of 337 | -1% |
| 5 | 370 | 85% | 57 (15%) | 35% of 124 | +13% |
| 6 | 62 | 37% | 39 (63%) | 77% of 420 | -35% |
| 7 | 355 | 68% | 112 (32%) | 86% of 105 | -4% |
| 8 | 407 | 79% | 85 (21%) | 39% of 87 | +7% |
| 9 | 211 | 69% | 66 (31%) | 75% of 283 | -3% |
| 10 | 322 | 83% | 56 (17%) | 52% of 172 | +11% |
| 11 | 494 | 72% | 138 (28%) | n/a | +0% |
| 12 | 494 | 72% | 138 (28%) | n/a | +0% |
| 13 | 494 | 72% | 138 (28%) | n/a | +0% |
| 14 | 494 | 72% | 138 (28%) | n/a | +0% |
| 15 | 494 | 72% | 138 (28%) | n/a | +0% |
| 16 | 54 | 72% | 15 (28%) | 72% of 440 | +0% |
| 18 | 494 | 72% | 138 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=157)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=62)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=355)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=211)
- check #16: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=54)
