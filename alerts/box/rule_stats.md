# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 22:27 EST. Labeled coins: 1256 (1089 dead/pulled, 167 still alive). Base dead rate 86.7%. Forward 24h samples so far: 148.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1044 | 87% | 138 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1094 | -68% |
| 3 | 405 | 88% | 50 (12%) | 85% of 705 | +1% |
| 4 | 154 | 95% | 7 (5%) | 84% of 957 | +9% |
| 5 | 889 | 91% | 80 (9%) | 67% of 233 | +4% |
| 6 | 102 | 59% | 42 (41%) | 88% of 929 | -28% |
| 7 | 477 | 77% | 109 (23%) | 94% of 528 | -10% |
| 8 | 526 | 83% | 90 (17%) | 85% of 461 | -4% |
| 9 | 824 | 89% | 88 (11%) | 76% of 287 | +3% |
| 10 | 840 | 92% | 65 (8%) | 66% of 268 | +6% |
| 11 | 668 | 88% | 82 (12%) | 84% of 476 | +1% |
| 12 | 1042 | 90% | 107 (10%) | 50% of 102 | +3% |
| 13 | 735 | 87% | 99 (13%) | 86% of 409 | -0% |
| 14 | 520 | 85% | 79 (15%) | 87% of 624 | -2% |
| 15 | 599 | 79% | 123 (21%) | 94% of 545 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1049 | -5% |
| 18 | 813 | 90% | 84 (10%) | 78% of 331 | +3% |
| 19 | 373 | 88% | 43 (12%) | 88% of 583 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1044)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=405)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=102)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=477)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=526)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=824)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=668)
- check #13: lower weight: flagged coins die no more often than average (precision 86% vs base 87%, n=735)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=520)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=599)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #18: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=813)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=373)
