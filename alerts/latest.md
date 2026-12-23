# Last scan 2026-12-23T16:58:01Z - mode: helius (box heartbeat stale (27086 min); budget 30/3000)

```
[fast_scan] 116 candidate mints from 10 source tags; 111 with pair data; 21 >= $50,000 liq; 10 pass survivor pre-gates (72s)
[fast_scan] scored GTFS in 78s
[fast_scan] scored SOLC in 79s
[fast_scan] scored Qavvi in 86s
[fast_scan] scored SPCX in 87s
[fast_scan] scored USFF in 87s
[fast_scan] scored USQR in 88s
[fast_scan] scored ZEC in 88s
[fast_scan] scored CSM in 88s
[fast_scan] scored GRIFFAIN in 71s
# Market scan 2026-12-23 16:57 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,860 (+3.3% 24h), ETH $1,506 (+2.5% 24h), SOL $58.74 (+2.3% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.5% (mcap $1.67B, vol $285.37M), pump-fun +1.5% (mcap $617.53M, vol $117.63M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $285.9k | $1.77M | 2.7 d | h24 -33% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [CSM](https://dexscreener.com/solana/8vG55fhwuCGBqispqcWjs4BA63SjfzNtv9emBZwkFKWB) | `8vG55fhwuCGBqispqcWjs4BA63SjfzNtv9emBZwkFKWB` | $148.1k | $89.7k | 2.5 h | h24 +188% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [Qavvi](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) | `F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump` | $138.3k | $730.2k | 23.2 h | h24 +3085% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 60* | SKIP | [GTFS](https://pump.fun/coin/vUPTX3M6BrTcmAifsLPd84t84VnUC7U44WuutFPpump) | `vUPTX3M6BrTcmAifsLPd84t84VnUC7U44WuutFPpump` | $783.5k | $148.64M | 1.0 d | h24 +59% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.5% (+11.4); #8 Turnover / bot pattern WARN (+4) |
| 62* | SKIP | [USQR](https://pump.fun/coin/SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump) | `SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump` | $1.42M | $255.38M | 1.7 d | h24 +77% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.6% (+11.3); #7 Insiders / bundles / LP lock WARN (+5) |
| 67* | SKIP | [USFF](https://pump.fun/coin/7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump) | `7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump` | $729.0k | $128.72M | 1.5 d | h24 +23% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 44* | SKIP | [GRIFFAIN](https://dexscreener.com/solana/KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP) | `KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP` | $1.12M | $8.05M | 780.7 d | h24 -18% | #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.2% in 7h (now 178,913) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.93M | $17.3k | 434.0 d | h24 +16% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.4% in 7h (now 451,005) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.81M | $16.45M | 210.4 d | h24 +7% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 14h (now 453,218) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [SOLQ](https://pump.fun/coin/y1c7sgyTzCPcUzug47gkyKEQegHwBsnL5JRV4u8pump) | `y1c7sgyTzCPcUzug47gkyKEQegHwBsnL5JRV4u8pump` | $28.3k | $203.5k | +524% | +524% | +524% | 3.4x | thin liq $28.3k; spike (+524% 1h, +524% 6h) | not scored |
| [Qavvi](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) | `F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump` | $62.7k | $719.6k | +5% | +129% | +3039% | 32.8x | churn 33x vol/liq | 55 |
| [NETCHY](https://dexscreener.com/solana/2dSSA3yXmQ2s6nWCMGVa9X2PPrbsWonLkB7MiqxFrLBv) | `2dSSA3yXmQ2s6nWCMGVa9X2PPrbsWonLkB7MiqxFrLBv` | $27.5k | $141.3k | +487% | +487% | +487% | 6.1x | thin liq $27.5k; spike (+487% 1h, +487% 6h); < 1h old | not scored |
| [ZOLC](https://pump.fun/coin/HB2dpKwaJteUxvCSnHRqRqtny1z5n4pDbkX8SW1wpump) | `HB2dpKwaJteUxvCSnHRqRqtny1z5n4pDbkX8SW1wpump` | $29.4k | $208.6k | +259% | +259% | +259% | 14.9x | thin liq $29.4k; spike (+259% 1h, +259% 6h); lopsided buys/sells 5.22; < 1h old | not scored |
| [Wifmas](https://dexscreener.com/solana/2LT2k9HzmZBGfe95Xzy6ssGUnnMGKT8sLurFMfvisWmk) | `2LT2k9HzmZBGfe95Xzy6ssGUnnMGKT8sLurFMfvisWmk` | $130.7k | $196.1k | +46% | +374% | +374% | 76.3x | churn 76x vol/liq; spike (+46% 1h, +374% 6h) | not scored |
| [DOUGH](https://dexscreener.com/solana/H9yaab4xL3FEm2ftiG3vBt7LLE8KpRtUU9ZX5LxauFKZ) | `H9yaab4xL3FEm2ftiG3vBt7LLE8KpRtUU9ZX5LxauFKZ` | $24.8k | $135.0k | -4% | +149% | +458% | 28.2x | thin liq $24.8k; churn 28x vol/liq | not scored |

_Timing: total 222s (discovery 70.8s, screen 1.1s, GT prime 0.5s, scoring 149.6s for 9 coins, 9 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 9/174; Helius 429s 100; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
