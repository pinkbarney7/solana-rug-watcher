# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 18:44 EST. Labeled coins: 1249 (1083 dead/pulled, 166 still alive). Base dead rate 86.7%. Forward 24h samples so far: 146.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1037 | 87% | 137 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1087 | -68% |
| 3 | 401 | 88% | 49 (12%) | 85% of 702 | +1% |
| 4 | 153 | 95% | 7 (5%) | 84% of 951 | +9% |
| 5 | 882 | 91% | 79 (9%) | 67% of 233 | +4% |
| 6 | 101 | 58% | 42 (42%) | 88% of 927 | -28% |
| 7 | 475 | 77% | 109 (23%) | 94% of 527 | -10% |
| 8 | 521 | 83% | 89 (17%) | 85% of 459 | -4% |
| 9 | 819 | 89% | 87 (11%) | 75% of 285 | +3% |
| 10 | 834 | 92% | 64 (8%) | 66% of 267 | +6% |
| 11 | 663 | 88% | 81 (12%) | 84% of 474 | +1% |
| 12 | 1035 | 90% | 106 (10%) | 50% of 102 | +3% |
| 13 | 731 | 87% | 98 (13%) | 85% of 406 | -0% |
| 14 | 519 | 85% | 79 (15%) | 87% of 618 | -2% |
| 15 | 598 | 79% | 123 (21%) | 94% of 539 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1042 | -5% |
| 18 | 811 | 90% | 84 (10%) | 78% of 326 | +3% |
| 19 | 371 | 88% | 43 (12%) | 88% of 579 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1037)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=401)
- check #6: lower weight: flagged coins die no more often than average (precision 58% vs base 87%, n=101)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=475)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=521)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=819)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=663)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=731)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=519)
- check #15: lower weight: flagged coins die no more often than average (precision 79% vs base 87%, n=598)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #18: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=811)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=371)
