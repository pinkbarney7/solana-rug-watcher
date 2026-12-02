# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 12:59 EST. Labeled coins: 1302 (1134 dead/pulled, 168 still alive). Base dead rate 87.1%. Forward 24h samples so far: 200.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1088 | 87% | 139 (13%) | 69% of 62 | +0% |
| 2 | 27 | 22% | 21 (78%) | 88% of 1140 | -65% |
| 3 | 437 | 88% | 51 (12%) | 85% of 719 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 1001 | +9% |
| 5 | 932 | 91% | 80 (9%) | 67% of 236 | +4% |
| 6 | 105 | 62% | 40 (38%) | 89% of 961 | -25% |
| 7 | 495 | 78% | 108 (22%) | 94% of 545 | -9% |
| 8 | 557 | 84% | 91 (16%) | 86% of 474 | -3% |
| 9 | 861 | 90% | 90 (10%) | 77% of 296 | +2% |
| 10 | 878 | 92% | 67 (8%) | 67% of 276 | +5% |
| 11 | 696 | 89% | 80 (11%) | 84% of 494 | +1% |
| 12 | 1086 | 90% | 107 (10%) | 50% of 104 | +3% |
| 13 | 767 | 87% | 98 (13%) | 86% of 423 | +0% |
| 14 | 532 | 87% | 71 (13%) | 87% of 658 | -0% |
| 15 | 618 | 81% | 119 (19%) | 93% of 572 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1091 | -3% |
| 18 | 825 | 91% | 78 (9%) | 78% of 365 | +3% |
| 19 | 390 | 88% | 45 (12%) | 88% of 603 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1088)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=437)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=105)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=495)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=557)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=861)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=696)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=767)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=532)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=618)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=390)
