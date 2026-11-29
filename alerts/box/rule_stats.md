# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-29 14:32 EST. Labeled coins: 1246 (1082 dead/pulled, 164 still alive). Base dead rate 86.8%. Forward 24h samples so far: 144.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1034 | 87% | 135 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1084 | -68% |
| 3 | 399 | 88% | 48 (12%) | 85% of 701 | +1% |
| 4 | 153 | 95% | 7 (5%) | 84% of 948 | +9% |
| 5 | 879 | 91% | 77 (9%) | 67% of 233 | +4% |
| 6 | 100 | 59% | 41 (41%) | 88% of 926 | -28% |
| 7 | 475 | 77% | 109 (23%) | 94% of 525 | -10% |
| 8 | 518 | 83% | 87 (17%) | 85% of 459 | -4% |
| 9 | 816 | 90% | 85 (10%) | 75% of 285 | +3% |
| 10 | 832 | 92% | 63 (8%) | 66% of 266 | +6% |
| 11 | 660 | 88% | 79 (12%) | 84% of 474 | +1% |
| 12 | 1032 | 90% | 104 (10%) | 50% of 102 | +3% |
| 13 | 728 | 87% | 96 (13%) | 85% of 406 | -0% |
| 14 | 516 | 85% | 77 (15%) | 87% of 618 | -2% |
| 15 | 596 | 80% | 121 (20%) | 94% of 538 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1039 | -5% |
| 18 | 809 | 90% | 82 (10%) | 78% of 325 | +3% |
| 19 | 371 | 88% | 43 (12%) | 88% of 578 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1034)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=399)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=100)
- check #7: lower weight: flagged coins die no more often than average (precision 77% vs base 87%, n=475)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=518)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=816)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=660)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=728)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=516)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=596)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=371)
