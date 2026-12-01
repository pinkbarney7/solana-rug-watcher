# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 13:29 EST. Labeled coins: 1285 (1116 dead/pulled, 169 still alive). Base dead rate 86.8%. Forward 24h samples so far: 186.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1072 | 87% | 140 (13%) | 69% of 61 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1123 | -68% |
| 3 | 426 | 88% | 52 (12%) | 85% of 713 | +1% |
| 4 | 155 | 95% | 7 (5%) | 84% of 985 | +9% |
| 5 | 916 | 91% | 80 (9%) | 66% of 235 | +4% |
| 6 | 104 | 60% | 42 (40%) | 89% of 945 | -27% |
| 7 | 485 | 78% | 108 (22%) | 93% of 538 | -9% |
| 8 | 547 | 84% | 90 (16%) | 85% of 468 | -3% |
| 9 | 849 | 89% | 90 (11%) | 76% of 291 | +3% |
| 10 | 864 | 92% | 68 (8%) | 67% of 273 | +5% |
| 11 | 689 | 88% | 84 (12%) | 84% of 484 | +1% |
| 12 | 1070 | 90% | 109 (10%) | 50% of 103 | +3% |
| 13 | 757 | 87% | 101 (13%) | 86% of 416 | -0% |
| 14 | 528 | 86% | 75 (14%) | 87% of 645 | -1% |
| 15 | 611 | 80% | 122 (20%) | 93% of 562 | -7% |
| 16 | 97 | 84% | 16 (16%) | 87% of 1076 | -3% |
| 18 | 820 | 90% | 81 (10%) | 78% of 353 | +3% |
| 19 | 385 | 88% | 45 (12%) | 88% of 594 | +1% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1072)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=426)
- check #6: lower weight: flagged coins die no more often than average (precision 60% vs base 87%, n=104)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=485)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=547)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=849)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=689)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1070)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=757)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=528)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=611)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=97)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=385)
