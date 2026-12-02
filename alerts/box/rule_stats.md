# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 20:39 EST. Labeled coins: 1290 (1123 dead/pulled, 167 still alive). Base dead rate 87.1%. Forward 24h samples so far: 190.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1077 | 87% | 138 (13%) | 69% of 61 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1128 | -69% |
| 3 | 426 | 88% | 49 (12%) | 85% of 718 | +1% |
| 4 | 156 | 95% | 8 (5%) | 85% of 989 | +8% |
| 5 | 921 | 91% | 79 (9%) | 66% of 235 | +4% |
| 6 | 104 | 60% | 42 (40%) | 89% of 950 | -27% |
| 7 | 490 | 78% | 108 (22%) | 94% of 538 | -9% |
| 8 | 550 | 84% | 88 (16%) | 85% of 469 | -3% |
| 9 | 850 | 90% | 88 (10%) | 76% of 295 | +3% |
| 10 | 869 | 92% | 67 (8%) | 67% of 273 | +5% |
| 11 | 691 | 88% | 82 (12%) | 84% of 487 | +1% |
| 12 | 1075 | 90% | 107 (10%) | 50% of 103 | +3% |
| 13 | 760 | 87% | 98 (13%) | 86% of 418 | +0% |
| 14 | 529 | 86% | 75 (14%) | 87% of 649 | -1% |
| 15 | 613 | 80% | 121 (20%) | 93% of 565 | -7% |
| 16 | 98 | 84% | 16 (16%) | 87% of 1080 | -3% |
| 18 | 823 | 90% | 81 (10%) | 78% of 355 | +3% |
| 19 | 387 | 89% | 44 (11%) | 88% of 597 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1077)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=426)
- check #6: lower weight: flagged coins die no more often than average (precision 60% vs base 87%, n=104)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=490)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=550)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=850)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=691)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1075)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=760)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=529)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=613)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=98)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=387)
