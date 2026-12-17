# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-17 15:32 UTC. Labeled coins: 386 (269 dead/pulled, 117 still alive). Base dead rate 69.7%. Forward 24h samples so far: 219.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 361 | 73% | 98 (27%) | 22% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 74% of 363 | -65% |
| 3 | 123 | 69% | 38 (31%) | 70% of 263 | -1% |
| 5 | 277 | 83% | 46 (17%) | 35% of 109 | +14% |
| 6 | 51 | 31% | 35 (69%) | 76% of 327 | -38% |
| 7 | 263 | 67% | 87 (33%) | 80% of 93 | -3% |
| 8 | 310 | 78% | 68 (22%) | 36% of 76 | +8% |
| 9 | 156 | 68% | 50 (32%) | 71% of 230 | -2% |
| 10 | 239 | 82% | 42 (18%) | 49% of 147 | +13% |
| 11 | 386 | 70% | 117 (30%) | n/a | +0% |
| 12 | 386 | 70% | 117 (30%) | n/a | +0% |
| 13 | 386 | 70% | 117 (30%) | n/a | +0% |
| 14 | 386 | 70% | 117 (30%) | n/a | +0% |
| 15 | 386 | 70% | 117 (30%) | n/a | +0% |
| 16 | 52 | 71% | 15 (29%) | 69% of 334 | +1% |
| 18 | 386 | 70% | 117 (30%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 70%, n=123)
- check #6: lower weight: flagged coins die no more often than average (precision 31% vs base 70%, n=51)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 70%, n=263)
- check #9: lower weight: flagged coins die no more often than average (precision 68% vs base 70%, n=156)
- check #16: lower weight: flagged coins die no more often than average (precision 71% vs base 70%, n=52)
