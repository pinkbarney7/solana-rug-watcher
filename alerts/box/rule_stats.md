# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 09:29 EST. Labeled coins: 1300 (1133 dead/pulled, 167 still alive). Base dead rate 87.2%. Forward 24h samples so far: 198.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1086 | 87% | 138 (13%) | 69% of 62 | +0% |
| 2 | 27 | 22% | 21 (78%) | 88% of 1138 | -65% |
| 3 | 436 | 88% | 51 (12%) | 85% of 718 | +1% |
| 4 | 156 | 96% | 6 (4%) | 85% of 999 | +9% |
| 5 | 931 | 91% | 80 (9%) | 67% of 235 | +4% |
| 6 | 105 | 62% | 40 (38%) | 89% of 959 | -25% |
| 7 | 493 | 78% | 107 (22%) | 94% of 545 | -9% |
| 8 | 556 | 84% | 91 (16%) | 86% of 473 | -4% |
| 9 | 860 | 90% | 90 (10%) | 77% of 295 | +2% |
| 10 | 877 | 92% | 67 (8%) | 67% of 275 | +5% |
| 11 | 695 | 88% | 80 (12%) | 84% of 493 | +1% |
| 12 | 1085 | 90% | 107 (10%) | 50% of 103 | +3% |
| 13 | 766 | 87% | 98 (13%) | 86% of 422 | +0% |
| 14 | 532 | 87% | 71 (13%) | 87% of 656 | -0% |
| 15 | 617 | 81% | 119 (19%) | 93% of 571 | -6% |
| 16 | 99 | 84% | 16 (16%) | 87% of 1089 | -3% |
| 18 | 824 | 91% | 78 (9%) | 78% of 364 | +3% |
| 19 | 390 | 88% | 45 (12%) | 88% of 602 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1086)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=436)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=105)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=493)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=556)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=860)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=695)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1085)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=766)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=532)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=617)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=99)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=390)
