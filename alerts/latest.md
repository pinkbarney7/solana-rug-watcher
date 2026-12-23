# Last scan 2026-12-23T03:06:44Z - mode: helius (box heartbeat stale (26255 min); budget 50/3000)

```
[fast_scan] 111 candidate mints from 9 source tags; 106 with pair data; 25 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored USQR in 72s
[fast_scan] scored QUANTAPAWS in 81s
[fast_scan] scored Grinch in 81s
[fast_scan] scored SPCX in 82s
[fast_scan] scored USFF in 82s
[fast_scan] scored ZEC in 83s
[fast_scan] scored USFF in 83s
[fast_scan] scored SOLC in 84s
[fast_scan] scored Pnut  in 72s
# Market scan 2026-12-23 03:06 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,385 (+4.3% 24h), ETH $1,526 (+1.6% 24h), SOL $58.89 (+1.8% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.6% (mcap $1.67B, vol $263.63M), pump-fun +1.4% (mcap $620.71M, vol $102.77M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $290.6k | $1.70M | 2.1 d | h24 -23% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 52* | SKIP | [QUANTAPAWS](https://dexscreener.com/solana/F2XVmVrn4xy4vTemvzVjzLxG2EJWjVfrCQRbf9WfEqRj) | `F2XVmVrn4xy4vTemvzVjzLxG2EJWjVfrCQRbf9WfEqRj` | $181.8k | $138.3k | 3.7 h | h24 +103% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [Grinch](https://dexscreener.com/solana/FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler) | `FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler` | $114.2k | $574.0k | 15.5 h | h24 +2340% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 60* | SKIP | [USQR](https://pump.fun/coin/SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump) | `SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump` | $886.7k | $190.02M | 1.1 d | h24 +126% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.5% (+11.4); #8 Turnover / bot pattern WARN (+4) |
| 69* | SKIP | [USFF](https://pump.fun/coin/47MpD2CfEZEmJESzkrAmtGi74ieuWC96o1hRRbTDpump) | `47MpD2CfEZEmJESzkrAmtGi74ieuWC96o1hRRbTDpump` | $1.11M | $246.30M | 12.6 h | h24 +1025346% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.5% (+11.5) |
| 75* | SKIP | [USFF](https://pump.fun/coin/7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump) | `7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump` | $693.9k | $116.52M | 23.1 h | h24 +483165% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $893.1k | $5.90M | 782.5 d | h24 +7% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 273,990) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.96M | $18.1k | 433.4 d | h24 +18% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +2.8% in 4h (now 448,140) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.57M | $15.79M | 209.8 d | h24 -2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.0% in 4h (now 452,763) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [USFF](https://pump.fun/coin/47MpD2CfEZEmJESzkrAmtGi74ieuWC96o1hRRbTDpump) | `47MpD2CfEZEmJESzkrAmtGi74ieuWC96o1hRRbTDpump` | $1.01M | $246.31M | +2% | +13% | +1025395% | 0.5x | liq/mcap 0.4%; lopsided buys/sells 248.27 | 69 |
| [USFF](https://pump.fun/coin/7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump) | `7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump` | $693.9k | $116.52M | +1% | +3% | +483165% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 440.08 | 75 |
| [KNOTPAD](https://dexscreener.com/solana/2KMKKTqXuaM2tQktwvBDiR2CFkAp8PatNVP6qhiBknot) | `2KMKKTqXuaM2tQktwvBDiR2CFkAp8PatNVP6qhiBknot` | $13.7k | $35.7k | +17% | +1973% | +1973% | 4.4x | thin liq $13.7k; spike (+17% 1h, +1973% 6h) | not scored |
| [Grinch](https://dexscreener.com/solana/FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler) | `FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler` | $59.2k | $566.8k | +53% | -33% | +2309% | 81.5x | churn 82x vol/liq | 56 |
| [SOLG](https://pump.fun/coin/GBrutL3SuQDybAhd8qgJjw3csKuYnkUh81hmENVcpump) | `GBrutL3SuQDybAhd8qgJjw3csKuYnkUh81hmENVcpump` | $23.1k | $123.1k | +304% | +362% | +362% | 14.4x | thin liq $23.1k; spike (+304% 1h, +362% 6h) | not scored |
| [ZSHIB](https://dexscreener.com/solana/2uVrGFAKNZZrytXra3X5dN22CM15tBFpCucZnr2f1krv) | `2uVrGFAKNZZrytXra3X5dN22CM15tBFpCucZnr2f1krv` | $29.7k | $200.8k | +9% | +655% | +655% | 20.2x | thin liq $29.7k; spike (+9% 1h, +655% 6h) | not scored |

_Timing: total 217s (discovery 71.5s, screen 1.2s, GT prime 0.4s, scoring 144.1s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 9/174; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
