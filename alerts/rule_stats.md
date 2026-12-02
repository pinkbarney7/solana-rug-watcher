# Rule stats - outcome learning (info/risk only, not advice)
Updated 2026-12-02 23:01 UTC. Labeled coins: 292 (162 dead/pulled, 130 still alive). Base dead rate 55.5%. Forward 24h samples so far: 208.

**Caveats:** history labels are 'dead now vs alive now' plus the liquidity-pull watch, which mostly watched SKIP coins, so precision is biased upward for SKIP-heavy rules. Clean 1h/6h/24h forward samples need ~a week before thresholds should move. Nothing here changes alerting automatically.

| check # | flagged (FAIL/WARN) n | dead when flagged (precision) | false positives (flagged, alive) | dead when PASS | lift vs base |
|---|---|---|---|---|---|
| 1 | 271 | 58% | 113 (42%) | 16% of 19 | +3% |
| 2 | 16 | 0% | 16 (100%) | 59% of 276 | -55% |
| 3 | 99 | 53% | 47 (47%) | 57% of 193 | -3% |
| 5 | 205 | 71% | 59 (29%) | 18% of 87 | +16% |
| 6 | 36 | 17% | 30 (83%) | 60% of 250 | -39% |
| 7 | 194 | 59% | 80 (41%) | 55% of 76 | +3% |
| 8 | 228 | 68% | 73 (32%) | 11% of 64 | +13% |
| 9 | 114 | 46% | 61 (54%) | 61% of 178 | -9% |
| 10 | 175 | 74% | 45 (26%) | 27% of 117 | +19% |
| 11 | 292 | 55% | 130 (45%) | n/a | +0% |
| 12 | 292 | 55% | 130 (45%) | n/a | +0% |
| 13 | 292 | 55% | 130 (45%) | n/a | +0% |
| 14 | 292 | 55% | 130 (45%) | n/a | +0% |
| 15 | 292 | 55% | 130 (45%) | n/a | +0% |
| 16 | 48 | 40% | 29 (60%) | 59% of 244 | -16% |
| 18 | 292 | 55% | 130 (45%) | n/a | +0% |

## Suggested bar changes (logged to bar_changes.jsonl, need Barney's yes; not applied)
- check #3: lower weight: flagged coins die no more often than average (precision 52% vs base 56%, n=99)
- check #6: lower weight: flagged coins die no more often than average (precision 17% vs base 56%, n=36)
- check #9: lower weight: flagged coins die no more often than average (precision 46% vs base 56%, n=114)
- check #16: lower weight: flagged coins die no more often than average (precision 40% vs base 56%, n=48)
