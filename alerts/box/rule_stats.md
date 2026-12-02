# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 22:22 EST. Labeled coins: 1295 (1126 dead/pulled, 169 still alive). Base dead rate 86.9%. Forward 24h samples so far: 192.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1081 | 87% | 140 (13%) | 69% of 62 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1133 | -68% |
| 3 | 431 | 88% | 51 (12%) | 85% of 718 | +1% |
| 4 | 156 | 95% | 8 (5%) | 85% of 994 | +8% |
| 5 | 926 | 91% | 81 (9%) | 66% of 235 | +4% |
| 6 | 105 | 60% | 42 (40%) | 89% of 954 | -27% |
| 7 | 492 | 78% | 110 (22%) | 94% of 541 | -9% |
| 8 | 552 | 84% | 90 (16%) | 85% of 472 | -3% |
| 9 | 855 | 89% | 90 (11%) | 76% of 295 | +3% |
| 10 | 874 | 92% | 69 (8%) | 67% of 273 | +5% |
| 11 | 694 | 88% | 84 (12%) | 84% of 489 | +1% |
| 12 | 1080 | 90% | 109 (10%) | 50% of 103 | +3% |
| 13 | 764 | 87% | 100 (13%) | 86% of 419 | -0% |
| 14 | 530 | 86% | 75 (14%) | 87% of 653 | -1% |
| 15 | 614 | 80% | 121 (20%) | 93% of 569 | -7% |
| 16 | 98 | 84% | 16 (16%) | 87% of 1085 | -3% |
| 18 | 823 | 90% | 81 (10%) | 78% of 360 | +3% |
| 19 | 387 | 89% | 44 (11%) | 88% of 600 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1081)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=431)
- check #6: lower weight: flagged coins die no more often than average (precision 60% vs base 87%, n=105)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=492)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=552)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=855)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=694)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1080)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=764)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=530)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=614)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=98)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=387)
