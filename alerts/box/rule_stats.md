# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-01 21:30 EST. Labeled coins: 1292 (1124 dead/pulled, 168 still alive). Base dead rate 87.0%. Forward 24h samples so far: 191.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1079 | 87% | 139 (13%) | 69% of 61 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1130 | -68% |
| 3 | 428 | 88% | 50 (12%) | 85% of 718 | +1% |
| 4 | 156 | 95% | 8 (5%) | 85% of 991 | +8% |
| 5 | 923 | 91% | 80 (9%) | 66% of 235 | +4% |
| 6 | 104 | 60% | 42 (40%) | 89% of 952 | -27% |
| 7 | 491 | 78% | 109 (22%) | 94% of 539 | -9% |
| 8 | 551 | 84% | 89 (16%) | 85% of 470 | -3% |
| 9 | 852 | 90% | 89 (10%) | 76% of 295 | +3% |
| 10 | 871 | 92% | 68 (8%) | 67% of 273 | +5% |
| 11 | 692 | 88% | 83 (12%) | 84% of 488 | +1% |
| 12 | 1077 | 90% | 108 (10%) | 50% of 103 | +3% |
| 13 | 762 | 87% | 99 (13%) | 86% of 418 | +0% |
| 14 | 529 | 86% | 75 (14%) | 87% of 651 | -1% |
| 15 | 613 | 80% | 121 (20%) | 93% of 567 | -7% |
| 16 | 98 | 84% | 16 (16%) | 87% of 1082 | -3% |
| 18 | 823 | 90% | 81 (10%) | 78% of 357 | +3% |
| 19 | 387 | 89% | 44 (11%) | 88% of 598 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1079)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=428)
- check #6: lower weight: flagged coins die no more often than average (precision 60% vs base 87%, n=104)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=491)
- check #8: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=551)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=852)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=692)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1077)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=762)
- check #14: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=529)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=613)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=98)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=387)
