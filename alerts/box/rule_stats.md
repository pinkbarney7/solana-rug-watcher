# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-04 09:05 EST. Labeled coins: 1328 (1154 dead/pulled, 174 still alive). Base dead rate 86.9%. Forward 24h samples so far: 226.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1111 | 87% | 142 (13%) | 66% of 65 | +0% |
| 2 | 29 | 21% | 23 (79%) | 88% of 1164 | -66% |
| 3 | 452 | 88% | 54 (12%) | 85% of 730 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1027 | +9% |
| 5 | 954 | 91% | 82 (9%) | 65% of 240 | +5% |
| 6 | 108 | 62% | 41 (38%) | 88% of 984 | -25% |
| 7 | 510 | 78% | 112 (22%) | 94% of 555 | -9% |
| 8 | 577 | 84% | 94 (16%) | 85% of 479 | -3% |
| 9 | 878 | 90% | 92 (10%) | 76% of 305 | +3% |
| 10 | 898 | 92% | 71 (8%) | 67% of 282 | +5% |
| 11 | 709 | 89% | 81 (11%) | 83% of 507 | +2% |
| 12 | 1109 | 90% | 110 (10%) | 49% of 107 | +3% |
| 13 | 784 | 87% | 99 (13%) | 85% of 432 | +0% |
| 14 | 536 | 87% | 71 (13%) | 86% of 680 | -0% |
| 15 | 627 | 81% | 119 (19%) | 92% of 589 | -6% |
| 16 | 100 | 84% | 16 (16%) | 87% of 1116 | -3% |
| 18 | 836 | 90% | 80 (10%) | 78% of 380 | +4% |
| 19 | 400 | 88% | 46 (12%) | 87% of 616 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1111)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=452)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=510)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=577)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=878)
- check #11: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=709)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=784)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=536)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=627)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=100)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=400)
