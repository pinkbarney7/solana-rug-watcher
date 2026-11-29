# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 13:00 EST. Labeled coins: 1242 (1078 dead/pulled, 164 still alive). Base dead rate 86.8%. Forward 24h samples so far: 143.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1030 | 87% | 135 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1080 | -68% |
| 3 | 397 | 88% | 48 (12%) | 85% of 699 | +1% |
| 4 | 153 | 95% | 7 (5%) | 84% of 944 | +9% |
| 5 | 875 | 91% | 77 (9%) | 67% of 233 | +4% |
| 6 | 100 | 59% | 41 (41%) | 88% of 925 | -28% |
| 7 | 474 | 77% | 109 (23%) | 94% of 525 | -10% |
| 8 | 515 | 83% | 87 (17%) | 85% of 458 | -4% |
| 9 | 814 | 90% | 85 (10%) | 75% of 283 | +3% |
| 10 | 828 | 92% | 63 (8%) | 66% of 266 | +6% |
| 11 | 657 | 88% | 79 (12%) | 84% of 473 | +1% |
| 12 | 1028 | 90% | 104 (10%) | 50% of 102 | +3% |
| 13 | 725 | 87% | 96 (13%) | 85% of 405 | -0% |
| 14 | 516 | 85% | 77 (15%) | 87% of 614 | -2% |
| 15 | 595 | 80% | 121 (20%) | 94% of 535 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1035 | -5% |
| 18 | 806 | 90% | 82 (10%) | 77% of 324 | +3% |
| 19 | 370 | 88% | 43 (12%) | 88% of 577 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1030)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=397)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=100)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=474)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=515)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=814)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=657)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=725)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=516)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=595)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=370)
