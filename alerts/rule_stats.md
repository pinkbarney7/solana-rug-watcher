# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-20 14:45 UTC. Labeled coins: 424 (301 dead/pulled, 123 still alive). Base dead rate 71.0%. Forward 24h samples so far: 239.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 397 | 74% | 103 (26%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 400 | -67% |
| 3 | 136 | 69% | 42 (31%) | 72% of 288 | -2% |
| 5 | 309 | 84% | 48 (16%) | 35% of 115 | +13% |
| 6 | 55 | 36% | 35 (64%) | 76% of 357 | -35% |
| 7 | 294 | 67% | 98 (33%) | 85% of 96 | -4% |
| 8 | 343 | 79% | 72 (21%) | 37% of 81 | +8% |
| 9 | 170 | 70% | 51 (30%) | 72% of 254 | -1% |
| 10 | 271 | 82% | 50 (18%) | 52% of 153 | +11% |
| 11 | 424 | 71% | 123 (29%) | n/a | +0% |
| 12 | 424 | 71% | 123 (29%) | n/a | +0% |
| 13 | 424 | 71% | 123 (29%) | n/a | +0% |
| 14 | 424 | 71% | 123 (29%) | n/a | +0% |
| 15 | 424 | 71% | 123 (29%) | n/a | +0% |
| 16 | 54 | 69% | 17 (31%) | 71% of 370 | -2% |
| 18 | 424 | 71% | 123 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 69% vs base 71%, n=136)
- check #6: lower weight: flagged coins die no more often than average (precision 36% vs base 71%, n=55)
- check #7: lower weight: flagged coins die no more often than average (precision 67% vs base 71%, n=294)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 71%, n=170)
- check #16: lower weight: flagged coins die no more often than average (precision 68% vs base 71%, n=54)
