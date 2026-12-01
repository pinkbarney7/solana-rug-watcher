# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 17:50 EST. Labeled coins: 1286 (1118 dead/pulled, 168 still alive). Base dead rate 86.9%. Forward 24h samples so far: 187.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1073 | 87% | 139 (13%) | 69% of 61 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1124 | -68% |
| 3 | 426 | 88% | 50 (12%) | 85% of 714 | +1% |
| 4 | 156 | 95% | 8 (5%) | 85% of 985 | +8% |
| 5 | 917 | 91% | 80 (9%) | 66% of 235 | +4% |
| 6 | 104 | 60% | 42 (40%) | 89% of 946 | -27% |
| 7 | 486 | 78% | 108 (22%) | 94% of 538 | -9% |
| 8 | 547 | 84% | 89 (16%) | 85% of 469 | -3% |
| 9 | 849 | 90% | 89 (10%) | 76% of 292 | +3% |
| 10 | 865 | 92% | 68 (8%) | 67% of 273 | +5% |
| 11 | 689 | 88% | 82 (12%) | 84% of 485 | +1% |
| 12 | 1071 | 90% | 108 (10%) | 50% of 103 | +3% |
| 13 | 757 | 87% | 99 (13%) | 86% of 417 | -0% |
| 14 | 529 | 86% | 75 (14%) | 87% of 645 | -1% |
| 15 | 612 | 80% | 121 (20%) | 93% of 562 | -7% |
| 16 | 97 | 84% | 16 (16%) | 87% of 1077 | -3% |
| 18 | 821 | 90% | 82 (10%) | 78% of 353 | +3% |
| 19 | 385 | 89% | 44 (11%) | 88% of 595 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1073)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=426)
- check #6: lower weight: flagged coins die no more often than average (precision 60% vs base 87%, n=104)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=486)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=547)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=849)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=689)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1071)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=757)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=529)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=612)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=97)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=385)
