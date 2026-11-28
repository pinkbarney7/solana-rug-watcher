# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-11-28 18:54 UTC. Labeled coins: 280 (144 dead/pulled, 136 still alive). Base dead rate 51.4%. Forward 24h samples so far: 194.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 260 | 54% | 120 (46%) | 17% of 18 | +2% |
| 2 | 16 | 0% | 16 (100%) | 55% of 264 | -51% |
| 3 | 93 | 40% | 56 (60%) | 57% of 187 | -12% |
| 5 | 197 | 67% | 65 (33%) | 14% of 83 | +16% |
| 6 | 36 | 8% | 33 (92%) | 57% of 239 | -43% |
| 7 | 190 | 58% | 79 (42%) | 41% of 69 | +7% |
| 8 | 219 | 65% | 77 (35%) | 3% of 61 | +13% |
| 9 | 107 | 38% | 66 (62%) | 60% of 173 | -13% |
| 10 | 172 | 73% | 47 (27%) | 18% of 108 | +21% |
| 11 | 280 | 51% | 136 (49%) | n/a | +0% |
| 12 | 280 | 51% | 136 (49%) | n/a | +0% |
| 13 | 280 | 51% | 136 (49%) | n/a | +0% |
| 14 | 280 | 51% | 136 (49%) | n/a | +0% |
| 15 | 280 | 51% | 136 (49%) | n/a | +0% |
| 16 | 48 | 33% | 32 (67%) | 55% of 232 | -18% |
| 18 | 280 | 51% | 136 (49%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 40% vs base 51%, n=93)
- check #6: lower weight: flagged coins die no more often than average (precision 8% vs base 51%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 38% vs base 51%, n=107)
- check #10: consider treating WARN like FAIL: strong lift (precision 73% vs base 51%, n=172)
- check #16: lower weight: flagged coins die no more often than average (precision 33% vs base 51%, n=48)
