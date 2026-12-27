# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-27 01:26 UTC. Labeled coins: 480 (345 dead/pulled, 135 still alive). Base dead rate 71.9%. Forward 24h samples so far: 255.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 452 | 75% | 115 (25%) | 27% of 26 | +3% |
| 2 | 24 | 4% | 23 (96%) | 75% of 456 | -68% |
| 3 | 150 | 71% | 43 (29%) | 72% of 330 | -1% |
| 5 | 360 | 84% | 57 (16%) | 35% of 120 | +12% |
| 6 | 60 | 37% | 38 (63%) | 77% of 408 | -35% |
| 7 | 345 | 68% | 111 (32%) | 87% of 101 | -4% |
| 8 | 396 | 79% | 84 (21%) | 39% of 84 | +7% |
| 9 | 204 | 69% | 64 (31%) | 74% of 276 | -3% |
| 10 | 312 | 82% | 55 (18%) | 52% of 168 | +10% |
| 11 | 480 | 72% | 135 (28%) | n/a | +0% |
| 12 | 480 | 72% | 135 (28%) | n/a | +0% |
| 13 | 480 | 72% | 135 (28%) | n/a | +0% |
| 14 | 480 | 72% | 135 (28%) | n/a | +0% |
| 15 | 480 | 72% | 135 (28%) | n/a | +0% |
| 16 | 54 | 70% | 16 (30%) | 72% of 426 | -2% |
| 18 | 480 | 72% | 135 (28%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 71% vs base 72%, n=150)
- check #6: lower weight: flagged coins die no more often than average (precision 37% vs base 72%, n=60)
- check #7: lower weight: flagged coins die no more often than average (precision 68% vs base 72%, n=345)
- check #9: lower weight: flagged coins die no more often than average (precision 69% vs base 72%, n=204)
- check #16: lower weight: flagged coins die no more often than average (precision 70% vs base 72%, n=54)
