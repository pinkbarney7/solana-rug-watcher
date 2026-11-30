# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-30 08:31 EST. Labeled coins: 1263 (1098 dead/pulled, 165 still alive). Base dead rate 86.9%. Forward 24h samples so far: 155.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1051 | 87% | 136 (13%) | 68% of 60 | +0% |
| 2 | 27 | 19% | 22 (81%) | 88% of 1101 | -68% |
| 3 | 409 | 88% | 48 (12%) | 85% of 708 | +1% |
| 4 | 155 | 95% | 7 (5%) | 85% of 963 | +9% |
| 5 | 895 | 91% | 77 (9%) | 66% of 234 | +4% |
| 6 | 102 | 59% | 42 (41%) | 89% of 932 | -28% |
| 7 | 478 | 78% | 107 (22%) | 94% of 530 | -9% |
| 8 | 531 | 83% | 88 (17%) | 86% of 463 | -4% |
| 9 | 830 | 90% | 87 (10%) | 76% of 288 | +3% |
| 10 | 845 | 93% | 63 (7%) | 66% of 270 | +6% |
| 11 | 673 | 88% | 81 (12%) | 84% of 478 | +1% |
| 12 | 1049 | 90% | 106 (10%) | 51% of 102 | +3% |
| 13 | 738 | 87% | 98 (13%) | 86% of 413 | -0% |
| 14 | 524 | 85% | 77 (15%) | 87% of 627 | -2% |
| 15 | 602 | 80% | 121 (20%) | 94% of 549 | -7% |
| 16 | 95 | 82% | 17 (18%) | 87% of 1056 | -5% |
| 18 | 814 | 90% | 82 (10%) | 78% of 337 | +3% |
| 19 | 377 | 89% | 42 (11%) | 88% of 585 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1051)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=409)
- check #6: lower weight: flagged coins die no more often than average (precision 59% vs base 87%, n=102)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=478)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=531)
- check #9: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=830)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=673)
- check #12: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=1049)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=738)
- check #14: lower weight: flagged coins die no more often than average (precision 85% vs base 87%, n=524)
- check #15: lower weight: flagged coins die no more often than average (precision 80% vs base 87%, n=602)
- check #16: lower weight: flagged coins die no more often than average (precision 82% vs base 87%, n=95)
- check #18: lower weight: flagged coins die no more often than average (precision 90% vs base 87%, n=814)
- check #19: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=377)
