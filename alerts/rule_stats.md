# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-13 07:54 UTC. Labeled coins: 361 (228 dead/pulled, 133 still alive). Base dead rate 63.2%. Forward 24h samples so far: 218.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 336 | 66% | 113 (34%) | 17% of 23 | +3% |
| 2 | 23 | 4% | 22 (96%) | 67% of 338 | -59% |
| 3 | 118 | 61% | 46 (39%) | 64% of 243 | -2% |
| 5 | 260 | 79% | 54 (21%) | 22% of 101 | +16% |
| 6 | 48 | 21% | 38 (79%) | 69% of 307 | -42% |
| 7 | 244 | 63% | 90 (37%) | 72% of 90 | -0% |
| 8 | 288 | 74% | 75 (26%) | 21% of 73 | +11% |
| 9 | 146 | 61% | 57 (39%) | 65% of 215 | -2% |
| 10 | 222 | 76% | 53 (24%) | 42% of 139 | +13% |
| 11 | 361 | 63% | 133 (37%) | n/a | +0% |
| 12 | 361 | 63% | 133 (37%) | n/a | +0% |
| 13 | 361 | 63% | 133 (37%) | n/a | +0% |
| 14 | 361 | 63% | 133 (37%) | n/a | +0% |
| 15 | 361 | 63% | 133 (37%) | n/a | +0% |
| 16 | 52 | 54% | 24 (46%) | 65% of 309 | -9% |
| 18 | 361 | 63% | 133 (37%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 61% vs base 63%, n=118)
- check #6: lower weight: flagged coins die no more often than average (precision 21% vs base 63%, n=48)
- check #7: lower weight: flagged coins die no more often than average (precision 63% vs base 63%, n=244)
- check #9: lower weight: flagged coins die no more often than average (precision 61% vs base 63%, n=146)
- check #16: lower weight: flagged coins die no more often than average (precision 54% vs base 63%, n=52)
