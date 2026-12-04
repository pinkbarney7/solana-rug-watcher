# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-04 11:34 EST. Labeled coins: 1330 (1154 dead/pulled, 176 still alive). Base dead rate 86.8%. Forward 24h samples so far: 230.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 1113 | 87% | 144 (13%) | 66% of 65 | +0% |
| 2 | 29 | 21% | 23 (79%) | 88% of 1166 | -66% |
| 3 | 454 | 88% | 56 (12%) | 85% of 730 | +1% |
| 4 | 156 | 96% | 6 (4%) | 84% of 1029 | +9% |
| 5 | 956 | 91% | 84 (9%) | 65% of 240 | +4% |
| 6 | 108 | 62% | 41 (38%) | 88% of 986 | -25% |
| 7 | 512 | 78% | 114 (22%) | 94% of 555 | -9% |
| 8 | 579 | 83% | 96 (17%) | 85% of 479 | -3% |
| 9 | 880 | 89% | 94 (11%) | 76% of 305 | +3% |
| 10 | 900 | 92% | 73 (8%) | 67% of 282 | +5% |
| 11 | 711 | 88% | 83 (12%) | 83% of 507 | +2% |
| 12 | 1111 | 90% | 112 (10%) | 49% of 107 | +3% |
| 13 | 786 | 87% | 101 (13%) | 85% of 432 | +0% |
| 14 | 536 | 87% | 71 (13%) | 86% of 682 | -0% |
| 15 | 627 | 81% | 119 (19%) | 92% of 591 | -6% |
| 16 | 100 | 84% | 16 (16%) | 86% of 1118 | -3% |
| 18 | 838 | 90% | 82 (10%) | 78% of 380 | +3% |
| 19 | 401 | 88% | 47 (12%) | 87% of 616 | +2% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #1: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=1113)
- check #3: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=454)
- check #6: lower weight: flagged coins die no more often than average (precision 62% vs base 87%, n=108)
- check #7: lower weight: flagged coins die no more often than average (precision 78% vs base 87%, n=512)
- check #8: lower weight: flagged coins die no more often than average (precision 83% vs base 87%, n=579)
- check #9: lower weight: flagged coins die no more often than average (precision 89% vs base 87%, n=880)
- check #11: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=711)
- check #13: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=786)
- check #14: lower weight: flagged coins die no more often than average (precision 87% vs base 87%, n=536)
- check #15: lower weight: flagged coins die no more often than average (precision 81% vs base 87%, n=627)
- check #16: lower weight: flagged coins die no more often than average (precision 84% vs base 87%, n=100)
- check #19: lower weight: flagged coins die no more often than average (precision 88% vs base 87%, n=401)
