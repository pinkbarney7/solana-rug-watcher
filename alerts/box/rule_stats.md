# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 19:19 EST. Labeled coins: 1252 (1086 dead/pulled, 166 still alive). Base dead rate 86.7%. Forward 24h samples so far: 146.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1040 | 87% | 137 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1090 | -68% |
| 3 | 401 | 88% | 49 (12%) | 85% of 705 | +1% |
| 4 | 154 | 95% | 7 (5%) | 84% of 953 | +9% |
| 5 | 885 | 91% | 79 (9%) | 67% of 233 | +4% |
| 6 | 102 | 59% | 42 (41%) | 88% of 928 | -28% |
| 7 | 476 | 77% | 109 (23%) | 94% of 528 | -10% |
| 8 | 524 | 83% | 89 (17%) | 85% of 459 | -4% |
| 9 | 820 | 89% | 87 (11%) | 76% of 287 | +3% |
| 10 | 836 | 92% | 64 (8%) | 66% of 268 | +6% |
| 11 | 665 | 88% | 81 (12%) | 84% of 475 | +1% |
| 12 | 1038 | 90% | 106 (10%) | 50% of 102 | +3% |
| 13 | 732 | 87% | 98 (13%) | 86% of 408 | -0% |
| 14 | 520 | 85% | 79 (15%) | 87% of 620 | -2% |
| 15 | 599 | 79% | 123 (21%) | 94% of 541 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1045 | -5% |
| 18 | 813 | 90% | 84 (10%) | 78% of 327 | +3% |
| 19 | 372 | 88% | 43 (12%) | 88% of 581 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1040)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=401)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=102)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=476)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=524)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=820)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=665)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=732)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=520)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=599)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #18: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=813)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=372)
