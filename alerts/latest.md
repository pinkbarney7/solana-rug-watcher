# Last scan 2026-12-23T09:53:14Z - mode: helius (box heartbeat stale (26661 min); budget 0/3000)

```
[fast_scan] 126 candidate mints from 10 source tags; 124 with pair data; 23 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored SOLC in 74s
[fast_scan] scored Grinch in 80s
[fast_scan] scored USQR in 81s
[fast_scan] scored GRIFFAIN in 82s
[fast_scan] scored USFF in 82s
[fast_scan] scored USFF in 82s
[fast_scan] scored KIMCHI in 83s
[fast_scan] scored ZEC in 83s
[fast_scan] scored CLAUDIA in 72s
# Market scan 2026-12-23 09:52 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,124 (+3.9% 24h), ETH $1,518 (+3.7% 24h), SOL $58.92 (+2.7% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.9% (mcap $1.68B, vol $264.35M), pump-fun +3.3% (mcap $624.57M, vol $95.13M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $278.1k | $2.09M | 2.4 d | h24 +45% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [KIMCHI](https://dexscreener.com/solana/7dcyUNeUxKscCbr7i5WmF76jaYN3KHwWW3yeUCpFFjbA) | `7dcyUNeUxKscCbr7i5WmF76jaYN3KHwWW3yeUCpFFjbA` | $146.9k | $160.3k | 2.6 h | h24 +173% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [Grinch](https://dexscreener.com/solana/FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler) | `FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler` | $97.0k | $435.0k | 22.3 h | h24 +1749% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 60* | SKIP | [USQR](https://pump.fun/coin/SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump) | `SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump` | $961.4k | $222.58M | 1.4 d | h24 +151% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.4% (+11.5); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [USFF](https://pump.fun/coin/7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump) | `7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump` | $713.7k | $122.88M | 1.2 d | h24 +22% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |
| 69* | SKIP | [USFF](https://pump.fun/coin/47MpD2CfEZEmJESzkrAmtGi74ieuWC96o1hRRbTDpump) | `47MpD2CfEZEmJESzkrAmtGi74ieuWC96o1hRRbTDpump` | $1.08M | $274.03M | 19.4 h | h24 +1140785% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.4% (+11.5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [GRIFFAIN](https://dexscreener.com/solana/KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP) | `KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP` | $1.19M | $9.15M | 780.4 d | h24 -12% | #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 16h (now 178,635) |
| 51* | SKIP | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $822.4k | $8.86M | 77.3 d | h24 -2% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders +13.1% in 458h (now 78,888) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.98M | $17.6k | 433.7 d | h24 +16% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.3% in 7h (now 449,263) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [USFF](https://pump.fun/coin/47MpD2CfEZEmJESzkrAmtGi74ieuWC96o1hRRbTDpump) | `47MpD2CfEZEmJESzkrAmtGi74ieuWC96o1hRRbTDpump` | $1.07M | $274.06M | +2% | +10% | +1140895% | 0.5x | liq/mcap 0.4%; lopsided buys/sells 53.60 | 69 |
| [Monkey](https://pump.fun/coin/56GLyLm9Aix4b55PxoYM6uhY51WPjUYLmjXkNPLepump) | `56GLyLm9Aix4b55PxoYM6uhY51WPjUYLmjXkNPLepump` | $35.1k | $253.7k | +2% | +537% | +1010% | 35.1x | thin liq $35.1k; churn 35x vol/liq; spike (+2% 1h, +537% 6h) | not scored |
| [Grinch](https://dexscreener.com/solana/FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler) | `FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler` | $52.4k | $438.2k | +16% | -22% | +1762% | 97.5x | churn 97x vol/liq | 56 |
| [BTCC](https://pump.fun/coin/7U1x6vRB67XJvXefLygFpURJHQph3L1MDRttHaXpump) | `7U1x6vRB67XJvXefLygFpURJHQph3L1MDRttHaXpump` | $37.9k | $342.8k | +186% | +185% | +519% | 12.4x | thin liq $37.9k; spike (+186% 1h, +185% 6h) | not scored |
| [Qavvi](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) | `F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump` | $34.9k | $248.0k | +4% | +98% | +982% | 30.0x | thin liq $34.9k; churn 30x vol/liq | not scored |
| [popferret](https://pump.fun/coin/eEeceMfDqgeHUCo8AxaRTad3WUnRC4kY1rKDf7Hpump) | `eEeceMfDqgeHUCo8AxaRTad3WUnRC4kY1rKDf7Hpump` | $216.9k | $10.69M | +0% | +222% | +605% | 0.5x | liq/mcap 2.0%; lopsided buys/sells 3.15 | not scored |

_Timing: total 218s (discovery 71.2s, screen 1.3s, GT prime 0.3s, scoring 145.4s for 9 coins, 9 newly scored). ~30 Helius credits (smart-money discovery 20). HTTP cache hits 10/177; Helius 429s 100; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
