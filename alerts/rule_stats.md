# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-12 19:00 UTC. Labeled coins: 354 (221 dead/pulled, 133 still alive). Base dead rate 62.4%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 330 | 65% | 114 (35%) | 18% of 22 | +3% |
| 2 | 20 | 5% | 19 (95%) | 66% of 334 | -57% |
| 3 | 118 | 58% | 49 (42%) | 64% of 236 | -4% |
| 5 | 256 | 78% | 57 (22%) | 22% of 98 | +15% |
| 6 | 45 | 20% | 36 (80%) | 68% of 303 | -42% |
| 7 | 239 | 63% | 89 (37%) | 69% of 90 | +0% |
| 8 | 283 | 73% | 77 (27%) | 21% of 71 | +10% |
| 9 | 144 | 58% | 60 (42%) | 65% of 210 | -4% |
| 10 | 217 | 76% | 51 (24%) | 40% of 137 | +14% |
| 11 | 354 | 62% | 133 (38%) | n/a | +0% |
| 12 | 354 | 62% | 133 (38%) | n/a | +0% |
| 13 | 354 | 62% | 133 (38%) | n/a | +0% |
| 14 | 354 | 62% | 133 (38%) | n/a | +0% |
| 15 | 354 | 62% | 133 (38%) | n/a | +0% |
| 16 | 52 | 54% | 24 (46%) | 64% of 302 | -9% |
| 18 | 354 | 62% | 133 (38%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 58% vs base 62%, n=118)
- check #6: lower weight: flagged coins die no more often than average (precision 20% vs base 62%, n=45)
- check #7: lower weight: flagged coins die no more often than average (precision 63% vs base 62%, n=239)
- check #9: lower weight: flagged coins die no more often than average (precision 58% vs base 62%, n=144)
- check #16: lower weight: flagged coins die no more often than average (precision 54% vs base 62%, n=52)
