# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-26 06:25 UTC. Labeled coins: 465 (333 dead/pulled, 132 still alive). Base dead rate 71.6%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 437 | 74% | 112 (26%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 441 | -67% |
| 3 | 148 | 72% | 42 (28%) | 72% of 317 | +0% |
| 5 | 345 | 84% | 54 (16%) | 35% of 120 | +13% |
| 6 | 59 | 37% | 37 (63%) | 76% of 394 | -34% |
| 7 | 331 | 67% | 109 (33%) | 88% of 100 | -5% |
| 8 | 381 | 79% | 81 (21%) | 39% of 84 | +7% |
| 9 | 197 | 70% | 60 (30%) | 73% of 268 | -2% |
| 10 | 301 | 82% | 55 (18%) | 53% of 164 | +10% |
| 11 | 465 | 72% | 132 (28%) | n/a | +0% |
| 12 | 465 | 72% | 132 (28%) | n/a | +0% |
| 13 | 465 | 72% | 132 (28%) | n/a | +0% |
| 14 | 465 | 72% | 132 (28%) | n/a | +0% |
| 15 | 465 | 72% | 132 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 411 | -1% |
| 18 | 465 | 72% | 132 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=148)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=59)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=331)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=197)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
