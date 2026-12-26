# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-26 13:34 UTC. Labeled coins: 470 (338 dead/pulled, 132 still alive). Base dead rate 71.9%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 442 | 75% | 112 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 446 | -68% |
| 3 | 148 | 72% | 42 (28%) | 72% of 322 | -0% |
| 5 | 350 | 85% | 54 (15%) | 35% of 120 | +13% |
| 6 | 59 | 37% | 37 (63%) | 77% of 399 | -35% |
| 7 | 336 | 68% | 109 (32%) | 88% of 100 | -4% |
| 8 | 386 | 79% | 81 (21%) | 39% of 84 | +7% |
| 9 | 198 | 70% | 60 (30%) | 74% of 272 | -2% |
| 10 | 306 | 82% | 55 (18%) | 53% of 164 | +10% |
| 11 | 470 | 72% | 132 (28%) | n/a | +0% |
| 12 | 470 | 72% | 132 (28%) | n/a | +0% |
| 13 | 470 | 72% | 132 (28%) | n/a | +0% |
| 14 | 470 | 72% | 132 (28%) | n/a | +0% |
| 15 | 470 | 72% | 132 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 416 | -2% |
| 18 | 470 | 72% | 132 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=148)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=59)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=336)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=198)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
