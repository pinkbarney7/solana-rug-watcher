# Last scan 2026-12-28T20:55:55Z - mode: helius (box heartbeat stale (34524 min); budget 20/3000)

```
[fast_scan] 117 candidate mints from 10 source tags; 113 with pair data; 28 >= $50,000 liq; 8 pass survivor pre-gates (72s)
[fast_scan] scored DOF in 73s
[fast_scan] scored MEOWZILLA in 81s
[fast_scan] scored 2027 in 81s
[fast_scan] scored TROLL in 82s
[fast_scan] scored CATCASH in 82s
[fast_scan] scored USOV in 82s
[fast_scan] scored ZEC in 83s
[fast_scan] scored PCT in 83s
[fast_scan] scored RUSH in 72s
# Market scan 2026-12-28 20:55 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $48,591 (-2.5% 24h), ETH $1,552 (-2.7% 24h), SOL $59.22 (-2.3% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.5% (mcap $1.69B, vol $223.21M), pump-fun +0.8% (mcap $684.12M, vol $116.34M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [CATCASH](https://dexscreener.com/solana/YCYYMPgT4yUEjatAuc2epycsQzgNY9iaSg5czuA1tRb) | `YCYYMPgT4yUEjatAuc2epycsQzgNY9iaSg5czuA1tRb` | $171.3k | $182.6k | 5.0 h | h24 +178% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [PCT](https://pump.fun/coin/5kaXfQUep7LDEueG5emg2EwFyD6PaBCh2PRq3vcTpump) | `5kaXfQUep7LDEueG5emg2EwFyD6PaBCh2PRq3vcTpump` | $120.7k | $503.9k | 19.9 h | h24 +227% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 55* | SKIP | [2027](https://pump.fun/coin/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump) | `8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump` | $112.3k | $774.0k | 17.5 h | h24 +2915% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 60* | SKIP | [USOV](https://pump.fun/coin/Bb8NKwoiuesYU7p4oF7ytB7cU29YGSVun1BZhzBpump) | `Bb8NKwoiuesYU7p4oF7ytB7cU29YGSVun1BZhzBpump` | $891.9k | $168.01M | 1.3 d | h24 +39% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.5% (+11.4); #8 Turnover / bot pattern WARN (+4) |
| 62* | SKIP | [DOF](https://pump.fun/coin/nJUUZ956e7xaFLBjTCduZVr15wQbZSNfKGqfkaBpump) | `nJUUZ956e7xaFLBjTCduZVr15wQbZSNfKGqfkaBpump` | $1.60M | $243.30M | 1.3 d | h24 +62% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.7% (+11.2); #7 Insiders / bundles / LP lock WARN (+5) |
| 64* | SKIP | [MEOWZILLA](https://pump.fun/coin/7c7ztKGreYR7fYyQQDeK2EHFNmyJjydqeZBtcymSpump) | `7c7ztKGreYR7fYyQQDeK2EHFNmyJjydqeZBtcymSpump` | $113.2k | $2.66M | 1.1 d | h24 +548% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 4.3% (+6.9) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 55* | SKIP | [TROLL](https://dexscreener.com/solana/5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2) | `5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2` | $2.10M | $29.58M | 878.4 d | h24 +23% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: rug-funder link; holders +0.1% in 11h (now 220,998) |
| 69* | SKIP | [RUSH](https://dexscreener.com/solana/SATqS9DYpLQsM2z51P4QCoqJRHa5wboV4qjJerJRUSH) | `SATqS9DYpLQsM2z51P4QCoqJRHa5wboV4qjJerJRUSH` | $736.7k | $3.62M | 109.2 d | h24 +53% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock WARN (+5); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +46.4% in 26h (now 28,089) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.56M | $20.0k | 439.2 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 11h (now 452,595) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [cubano](https://pump.fun/coin/GG1GDitfEmWDASsgWtQq8HDc52vdXde1Yq5LTdxfpump) | `GG1GDitfEmWDASsgWtQq8HDc52vdXde1Yq5LTdxfpump` | $29.5k | $162.4k | +531% | +531% | +531% | 48.8x | thin liq $29.5k; churn 49x vol/liq; spike (+531% 1h, +531% 6h); < 1h old | not scored |
| [2027](https://pump.fun/coin/8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump) | `8LfGm2V7n27JRxdNuJsWoWJxHCwtDGZUxU3SU1wpump` | $66.8k | $778.3k | +48% | +89% | +2931% | 46.0x | churn 46x vol/liq | 55 |
| [PCT](https://pump.fun/coin/5kaXfQUep7LDEueG5emg2EwFyD6PaBCh2PRq3vcTpump) | `5kaXfQUep7LDEueG5emg2EwFyD6PaBCh2PRq3vcTpump` | $58.9k | $562.3k | +43% | +168% | +2163% | 54.0x | churn 54x vol/liq | 55 |
| [US.CUBA](https://dexscreener.com/solana/4Yss7qXR8qWz3zvhcANqsucVfi83fWP46D7bno6gD1oU) | `4Yss7qXR8qWz3zvhcANqsucVfi83fWP46D7bno6gD1oU` | $127.1k | $148.8k | +18% | +375% | +375% | 225.7x | churn 226x vol/liq; spike (+18% 1h, +375% 6h) | not scored |
| [PUPPYBOWL](https://pump.fun/coin/4C1jo59g5AUQuVig4tukwyHWL5kyszbYsD7h9CYEpump) | `4C1jo59g5AUQuVig4tukwyHWL5kyszbYsD7h9CYEpump` | $13.9k | $52.1k | +152% | +152% | +152% | 5.4x | thin liq $13.9k; spike (+152% 1h, +152% 6h); < 1h old | not scored |
| [Max](https://dexscreener.com/solana/6n4ev4EuFt4E782kJm4kg4D1ENVJmPCzwSA9WiqaGrHh) | `6n4ev4EuFt4E782kJm4kg4D1ENVJmPCzwSA9WiqaGrHh` | $41.0k | $309.5k | +61% | +11% | +653% | 37.7x | thin liq $41.0k; churn 38x vol/liq | not scored |

_Timing: total 218s (discovery 71.0s, screen 1.1s, GT prime 0.4s, scoring 145.1s for 9 coins, 9 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 9/169; Helius 429s 100; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
