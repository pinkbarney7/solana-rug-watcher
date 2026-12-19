# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-19 23:37 UTC. Labeled coins: 416 (295 dead/pulled, 121 still alive). Base dead rate 70.9%. Forward 24h samples so far: 233.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 389 | 74% | 101 (26%) | 24% of 25 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 392 | -67% |
| 3 | 134 | 70% | 40 (30%) | 71% of 282 | -1% |
| 5 | 301 | 85% | 45 (15%) | 34% of 115 | +14% |
| 6 | 54 | 35% | 35 (65%) | 76% of 350 | -36% |
| 7 | 287 | 66% | 97 (34%) | 86% of 95 | -5% |
| 8 | 336 | 79% | 70 (21%) | 36% of 80 | +8% |
| 9 | 166 | 70% | 50 (30%) | 72% of 250 | -1% |
| 10 | 265 | 82% | 49 (18%) | 52% of 151 | +11% |
| 11 | 416 | 71% | 121 (29%) | n/a | +0% |
| 12 | 416 | 71% | 121 (29%) | n/a | +0% |
| 13 | 416 | 71% | 121 (29%) | n/a | +0% |
| 14 | 416 | 71% | 121 (29%) | n/a | +0% |
| 15 | 416 | 71% | 121 (29%) | n/a | +0% |
| 16 | 54 | 69% | 17 (31%) | 71% of 362 | -2% |
| 18 | 416 | 71% | 121 (29%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 70% vs base 71%, n=134)
- check #6: lower weight: flagged coins die no more often than average (precision 35% vs base 71%, n=54)
- check #7: lower weight: flagged coins die no more often than average (precision 66% vs base 71%, n=287)
- check #9: lower weight: flagged coins die no more often than average (precision 70% vs base 71%, n=166)
- check #16: lower weight: flagged coins die no more often than average (precision 68% vs base 71%, n=54)
