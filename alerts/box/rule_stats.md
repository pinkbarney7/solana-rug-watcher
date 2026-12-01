# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 08:44 EST. Labeled coins: 1282 (1112 dead/pulled, 170 still alive). Base dead rate 86.7%. Forward 24h samples so far: 181.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1070 | 87% | 141 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1120 | -68% |
| 3 | 424 | 88% | 52 (12%) | 85% of 712 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 982 | +9% |
| 5 | 913 | 91% | 81 (9%) | 66% of 235 | +4% |
| 6 | 104 | 59% | 43 (41%) | 89% of 942 | -28% |
| 7 | 483 | 77% | 109 (23%) | 93% of 537 | -9% |
| 8 | 545 | 83% | 90 (17%) | 85% of 467 | -3% |
| 9 | 846 | 89% | 90 (11%) | 76% of 291 | +3% |
| 10 | 861 | 92% | 69 (8%) | 67% of 273 | +5% |
| 11 | 686 | 88% | 85 (12%) | 84% of 484 | +1% |
| 12 | 1067 | 90% | 110 (10%) | 50% of 103 | +3% |
| 13 | 754 | 86% | 102 (14%) | 86% of 416 | -0% |
| 14 | 527 | 86% | 75 (14%) | 87% of 643 | -1% |
| 15 | 610 | 80% | 122 (20%) | 93% of 560 | -7% |
| 16 | 97 | 82% | 17 (18%) | 87% of 1073 | -4% |
| 18 | 819 | 90% | 82 (10%) | 77% of 351 | +3% |
| 19 | 385 | 88% | 45 (12%) | 88% of 591 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1070)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=424)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=104)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=483)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=545)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=846)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=686)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1067)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=754)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=527)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=610)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=97)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=385)
