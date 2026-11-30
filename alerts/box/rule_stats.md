# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 08:02 EST. Labeled coins: 1261 (1097 dead/pulled, 164 still alive). Base dead rate 87.0%. Forward 24h samples so far: 153.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1049 | 87% | 135 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1099 | -68% |
| 3 | 408 | 88% | 48 (12%) | 85% of 707 | +1% |
| 4 | 155 | 95% | 7 (5%) | 85% of 961 | +8% |
| 5 | 894 | 91% | 77 (9%) | 67% of 233 | +4% |
| 6 | 102 | 59% | 42 (41%) | 89% of 930 | -28% |
| 7 | 477 | 78% | 107 (22%) | 94% of 529 | -9% |
| 8 | 530 | 83% | 88 (17%) | 86% of 462 | -4% |
| 9 | 828 | 90% | 86 (10%) | 76% of 288 | +3% |
| 10 | 844 | 93% | 63 (7%) | 66% of 269 | +6% |
| 11 | 672 | 88% | 81 (12%) | 84% of 477 | +1% |
| 12 | 1047 | 90% | 105 (10%) | 51% of 102 | +3% |
| 13 | 737 | 87% | 97 (13%) | 86% of 412 | -0% |
| 14 | 523 | 85% | 77 (15%) | 88% of 626 | -2% |
| 15 | 601 | 80% | 120 (20%) | 94% of 548 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1054 | -5% |
| 18 | 814 | 90% | 82 (10%) | 78% of 335 | +3% |
| 19 | 376 | 89% | 42 (11%) | 89% of 584 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1049)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=408)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=102)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=477)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=530)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=828)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=672)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1047)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=737)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=523)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=601)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #18: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=814)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=376)
