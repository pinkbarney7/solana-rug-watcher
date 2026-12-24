# Last scan 2026-12-24T02:01:40Z - mode: helius (box heartbeat stale (27629 min); budget 70/3000)

```
[fast_scan] 122 candidate mints from 10 source tags; 120 with pair data; 30 >= $50,000 liq; 10 pass survivor pre-gates (73s)
[fast_scan] scored FCR in 72s
[fast_scan] scored FCR in 80s
[fast_scan] scored DGAi in 81s
[fast_scan] scored ZEC in 81s
[fast_scan] scored SPCX in 82s
[fast_scan] scored USQR in 82s
[fast_scan] scored USFF in 83s
[fast_scan] scored Qavvi in 83s
[fast_scan] scored 67 in 73s
# Market scan 2026-12-24 02:01 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,089 (-0.1% 24h), ETH $1,529 (+0.6% 24h), SOL $59.08 (+0.4% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.3% (mcap $1.70B, vol $228.84M), pump-fun +0.4% (mcap $624.89M, vol $89.29M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | CAUTION | [Qavvi](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) | `F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump` | $87.9k | $470.3k | 1.3 d | h24 +368% | #7 Insiders / bundles / LP lock WARN (+5); #9 Price momentum WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [DGAi](https://dexscreener.com/solana/4LqNLLLGtCcQmKPYAFTvLFj3YWSvT7mMiFEqdm7aQdvf) | `4LqNLLLGtCcQmKPYAFTvLFj3YWSvT7mMiFEqdm7aQdvf` | $162.5k | $122.0k | 3.0 h | h24 +86% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [USQR](https://pump.fun/coin/SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump) | `SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump` | $1.07M | $275.29M | 2.0 d | h24 +48% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.4% (+11.5); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [USFF](https://pump.fun/coin/7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump) | `7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump` | $756.7k | $137.77M | 1.9 d | h24 +19% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.5% (+11.3) |
| 69* | SKIP | [FCR](https://pump.fun/coin/4MvoyHyZbUnsj1yy67n85SuC5QtqZDQUq7D3DQ8ppump) | `4MvoyHyZbUnsj1yy67n85SuC5QtqZDQUq7D3DQ8ppump` | $1.27M | $238.89M | 8.9 h | h24 +972781% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.5% (+11.4) |
| 71* | SKIP | [FCR](https://pump.fun/coin/uFXk2XvXtxjL57E18dLQhkVHUKEKdNYMDw9WTqtpump) | `uFXk2XvXtxjL57E18dLQhkVHUKEKdNYMDw9WTqtpump` | $721.5k | $77.02M | 18.6 h | h24 +314239% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.9% (+10.9) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [67](https://pump.fun/coin/9AvytnUKsLxPxFHFqS6VLxaxt5p6BhYNr53SD2Chpump) | `9AvytnUKsLxPxFHFqS6VLxaxt5p6BhYNr53SD2Chpump` | $284.3k | $1.43M | 472.1 d | h24 +76% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders 67,934 (growth n/a: first sighting) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.08M | $17.5k | 434.4 d | h24 -6% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 4h (now 450,244) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.71M | $16.42M | 210.8 d | h24 +3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.6% in 9h (now 455,789) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [FCR](https://pump.fun/coin/4MvoyHyZbUnsj1yy67n85SuC5QtqZDQUq7D3DQ8ppump) | `4MvoyHyZbUnsj1yy67n85SuC5QtqZDQUq7D3DQ8ppump` | $996.6k | $238.92M | +9% | +10% | +972902% | 0.5x | liq/mcap 0.4%; lopsided buys/sells 18.49 | 69 |
| [FCR](https://pump.fun/coin/uFXk2XvXtxjL57E18dLQhkVHUKEKdNYMDw9WTqtpump) | `uFXk2XvXtxjL57E18dLQhkVHUKEKdNYMDw9WTqtpump` | $565.7k | $77.02M | +3% | +20% | +314226% | 0.9x | liq/mcap 0.7%; lopsided buys/sells 4.35 | 71 |
| [BRO](https://dexscreener.com/solana/D5foECEfswdi1yRa74sYKYM8Zy4BmhYecxmbUQ3Nmasb) | `D5foECEfswdi1yRa74sYKYM8Zy4BmhYecxmbUQ3Nmasb` | $13.1k | $32.1k | +437% | +437% | +437% | 1.1x | thin liq $13.1k; spike (+437% 1h, +437% 6h); lopsided buys/sells 3.27; < 1h old | not scored |
| [ELONIUS](https://pump.fun/coin/BEALaZLetsf2z2ug4vg3D11udy8ey8PPrRMP2taepump) | `BEALaZLetsf2z2ug4vg3D11udy8ey8PPrRMP2taepump` | $65.0k | $371.4k | +24% | +744% | +744% | 10.1x | spike (+24% 1h, +744% 6h) | not scored |
| [PLEDGY](https://dexscreener.com/solana/E4wBTD7sWMYS1NihTuFkpJsEb9rKW5BswfhvystVhjKQ) | `E4wBTD7sWMYS1NihTuFkpJsEb9rKW5BswfhvystVhjKQ` | $33.4k | $148.7k | -9% | +505% | +505% | 18.2x | thin liq $33.4k; spike (-9% 1h, +505% 6h) | not scored |
| [BRO](https://pump.fun/coin/2ZdKQhiUjA3oT1d1C8WmsENdfor7k4faPtf2T3SFpump) | `2ZdKQhiUjA3oT1d1C8WmsENdfor7k4faPtf2T3SFpump` | $24.5k | $133.2k | +11% | +454% | +454% | 27.1x | thin liq $24.5k; churn 27x vol/liq; spike (+11% 1h, +454% 6h) | not scored |

_Timing: total 219s (discovery 71.4s, screen 1.4s, GT prime 0.5s, scoring 145.2s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 10/180; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
