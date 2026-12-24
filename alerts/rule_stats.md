# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-24 02:01 UTC. Labeled coins: 448 (323 dead/pulled, 125 still alive). Base dead rate 72.1%. Forward 24h samples so far: 252.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 420 | 75% | 105 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 76% of 424 | -68% |
| 3 | 143 | 72% | 40 (28%) | 72% of 305 | -0% |
| 5 | 330 | 85% | 49 (15%) | 36% of 118 | +13% |
| 6 | 58 | 38% | 36 (62%) | 77% of 378 | -34% |
| 7 | 317 | 67% | 105 (33%) | 91% of 97 | -5% |
| 8 | 365 | 80% | 74 (20%) | 39% of 83 | +8% |
| 9 | 186 | 70% | 55 (30%) | 73% of 262 | -2% |
| 10 | 289 | 82% | 52 (18%) | 54% of 159 | +10% |
| 11 | 448 | 72% | 125 (28%) | n/a | +0% |
| 12 | 448 | 72% | 125 (28%) | n/a | +0% |
| 13 | 448 | 72% | 125 (28%) | n/a | +0% |
| 14 | 448 | 72% | 125 (28%) | n/a | +0% |
| 15 | 448 | 72% | 125 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 394 | -2% |
| 18 | 448 | 72% | 125 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 72% vs base 72%, n=143)
- check #6: lower weight: flagged coins die no more often than average (precision 38% vs base 72%, n=58)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 72%, n=317)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=186)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
