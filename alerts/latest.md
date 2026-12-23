# Last scan 2026-12-23T21:47:28Z - mode: helius (box heartbeat stale (27376 min); budget 50/3000)

```
[fast_scan] 129 candidate mints from 10 source tags; 127 with pair data; 28 >= $50,000 liq; 10 pass survivor pre-gates (72s)
[fast_scan] scored USQR in 72s
[fast_scan] scored Pilly in 80s
[fast_scan] scored CASH in 80s
[fast_scan] scored Qavvi in 82s
[fast_scan] scored GTFS in 82s
[fast_scan] scored ZEC in 82s
[fast_scan] scored SOLC in 82s
[fast_scan] scored GRIFFAIN in 82s
[fast_scan] scored Pnut  in 72s
# Market scan 2026-12-23 21:47 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,884 (-1.7% 24h), ETH $1,515 (-1.6% 24h), SOL $58.69 (-3.0% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.6% (mcap $1.69B, vol $261.87M), pump-fun -3.1% (mcap $623.30M, vol $94.08M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $370.7k | $2.62M | 2.9 d | h24 +36% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 50* | SKIP | [Pilly](https://pump.fun/coin/5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump) | `5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump` | $117.6k | $520.0k | 1.9 d | h24 +41% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 52* | SKIP | [Qavvi](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) | `F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump` | $88.2k | $461.7k | 1.2 d | h24 +704% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [CASH](https://dexscreener.com/solana/HvnwzNqGPmUL81YvzgCZZmWuRNpBUQNCmJTxVkgEaonm) | `HvnwzNqGPmUL81YvzgCZZmWuRNpBUQNCmJTxVkgEaonm` | $176.8k | $108.5k | 3.6 h | h24 +246% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 60* | SKIP | [USQR](https://pump.fun/coin/SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump) | `SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump` | $1.05M | $265.85M | 1.9 d | h24 +54% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.4% (+11.5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [GTFS](https://pump.fun/coin/vUPTX3M6BrTcmAifsLPd84t84VnUC7U44WuutFPpump) | `vUPTX3M6BrTcmAifsLPd84t84VnUC7U44WuutFPpump` | $834.2k | $168.47M | 1.2 d | h24 +75% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.5% (+11.4); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 44* | SKIP | [GRIFFAIN](https://dexscreener.com/solana/KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP) | `KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP` | $1.10M | $7.85M | 780.9 d | h24 -30% | #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.1% in 5h (now 178,787) |
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $846.8k | $5.31M | 783.3 d | h24 -24% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.1% in 19h (now 274,150) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.10M | $17.7k | 434.2 d | h24 -8% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 5h (now 450,645) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [FCR](https://pump.fun/coin/uFXk2XvXtxjL57E18dLQhkVHUKEKdNYMDw9WTqtpump) | `uFXk2XvXtxjL57E18dLQhkVHUKEKdNYMDw9WTqtpump` | $525.6k | $66.93M | +2% | -23% | +273076% | 0.9x | liq/mcap 0.8%; lopsided buys/sells 4.38 | not scored |
| [ELONIUS](https://pump.fun/coin/BEALaZLetsf2z2ug4vg3D11udy8ey8PPrRMP2taepump) | `BEALaZLetsf2z2ug4vg3D11udy8ey8PPrRMP2taepump` | $66.4k | $399.2k | +68% | +807% | +807% | 4.2x | spike (+68% 1h, +807% 6h) | not scored |
| [GPRO](https://dexscreener.com/solana/BKXtSJWJk8s6DGEv71a3HohqHMhzn1iXLAzxMm6ZXjmy) | `BKXtSJWJk8s6DGEv71a3HohqHMhzn1iXLAzxMm6ZXjmy` | $20.1k | $36.5k | +26% | +547% | +557% | 11.4x | thin liq $20.1k; spike (+26% 1h, +547% 6h) | not scored |
| [Elephantidae](https://pump.fun/coin/E9tNYh1TNPiuParN4h56T38LAkdE5xSxiAaDQYmkpump) | `E9tNYh1TNPiuParN4h56T38LAkdE5xSxiAaDQYmkpump` | $24.2k | $129.3k | -17% | +417% | +417% | 39.5x | thin liq $24.2k; churn 39x vol/liq; spike (-17% 1h, +417% 6h) | not scored |
| [Monkey](https://pump.fun/coin/7ytLAaDwAuGcH3qebhX6TNmFvUUF25kYYfH9EYkVpump) | `7ytLAaDwAuGcH3qebhX6TNmFvUUF25kYYfH9EYkVpump` | $23.7k | $128.2k | +20% | +415% | +415% | 32.1x | thin liq $23.7k; churn 32x vol/liq; spike (+20% 1h, +415% 6h) | not scored |
| [Assthropic](https://pump.fun/coin/6EEd5FL8Ajhia88cSdcUqWLQzKPCMdubV9c8kDNepump) | `6EEd5FL8Ajhia88cSdcUqWLQzKPCMdubV9c8kDNepump` | $32.5k | $254.9k | +86% | +312% | +312% | 11.6x | thin liq $32.5k; spike (+86% 1h, +312% 6h); lopsided buys/sells 5.86 | not scored |

_Timing: total 216s (discovery 70.9s, screen 1.4s, GT prime 0.4s, scoring 143.6s for 9 coins, 9 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 9/175; Helius 429s 101; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
