# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 11:40 EST. Labeled coins: 1239 (1076 dead/pulled, 163 still alive). Base dead rate 86.8%. Forward 24h samples so far: 142.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1027 | 87% | 134 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1077 | -68% |
| 3 | 394 | 88% | 47 (12%) | 85% of 699 | +1% |
| 4 | 153 | 95% | 7 (5%) | 84% of 941 | +9% |
| 5 | 872 | 91% | 76 (9%) | 67% of 233 | +4% |
| 6 | 100 | 59% | 41 (41%) | 89% of 923 | -28% |
| 7 | 473 | 77% | 108 (23%) | 94% of 524 | -10% |
| 8 | 514 | 83% | 86 (17%) | 85% of 456 | -4% |
| 9 | 811 | 90% | 84 (10%) | 75% of 283 | +3% |
| 10 | 825 | 92% | 62 (8%) | 66% of 266 | +6% |
| 11 | 655 | 88% | 78 (12%) | 84% of 472 | +1% |
| 12 | 1025 | 90% | 103 (10%) | 50% of 102 | +3% |
| 13 | 724 | 87% | 95 (13%) | 85% of 403 | +0% |
| 14 | 514 | 85% | 76 (15%) | 87% of 613 | -2% |
| 15 | 594 | 80% | 120 (20%) | 94% of 533 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1032 | -5% |
| 18 | 804 | 90% | 81 (10%) | 77% of 323 | +3% |
| 19 | 370 | 88% | 43 (12%) | 88% of 575 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1027)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=394)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=100)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=473)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=514)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=811)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=655)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=724)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=514)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=594)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=370)
