# Last scan 2026-12-22T23:00:38Z - mode: helius (box heartbeat stale (26009 min); budget 40/3000)

```
[fast_scan] 114 candidate mints from 9 source tags; 112 with pair data; 24 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored SOLC in 74s
[fast_scan] scored USQR in 80s
[fast_scan] scored CSM in 81s
[fast_scan] scored SPCX in 81s
[fast_scan] scored USFF in 82s
[fast_scan] scored ZEC in 82s
[fast_scan] scored 善绵绵 in 83s
[fast_scan] scored Pilly in 83s
[fast_scan] scored Pnut  in 72s
# Market scan 2026-12-22 23:00 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $48,707 (+8.0% 24h), ETH $1,563 (+5.2% 24h), SOL $61.66 (+6.3% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.8% (mcap $1.73B, vol $255.92M), pump-fun +5.5% (mcap $648.27M, vol $99.64M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $300.9k | $1.79M | 1.9 d | h24 -44% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [善绵绵](https://dexscreener.com/solana/4Sej4MZ6oVncxSpPVopytpuuNEq7FR3weDdgDVhL4Tyr) | `4Sej4MZ6oVncxSpPVopytpuuNEq7FR3weDdgDVhL4Tyr` | $174.9k | $119.5k | 1.9 h | h24 +181% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [CSM](https://dexscreener.com/solana/FVVtqULtiTtjcDQk9q39KFV5UZAYBHzWFi36aTy51sK6) | `FVVtqULtiTtjcDQk9q39KFV5UZAYBHzWFi36aTy51sK6` | $190.5k | $120.6k | 4.4 h | h24 +297% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 59* | SKIP | [Pilly](https://pump.fun/coin/5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump) | `5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump` | $89.4k | $407.3k | 23.3 h | h24 +818% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 71* | SKIP | [USQR](https://pump.fun/coin/SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump) | `SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump` | $1.21M | $180.53M | 22.0 h | h24 +745660% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.7% (+11.2) |
| 75* | SKIP | [USFF](https://pump.fun/coin/7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump) | `7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump` | $714.6k | $118.20M | 19.0 h | h24 +490134% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $945.0k | $6.32M | 782.4 d | h24 +17% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 30h (now 273,988) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.50M | $19.9k | 433.3 d | h24 +31% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +4.6% in 19h (now 435,993) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.58M | $15.95M | 209.6 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.3% in 5h (now 452,919) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [USQR](https://pump.fun/coin/SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump) | `SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump` | $883.7k | $180.53M | +3% | +25% | +745660% | 0.5x | liq/mcap 0.5% | 71 |
| [USFF](https://pump.fun/coin/7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump) | `7LsdmHaDukkQzYT9GrzGS2RmJEVdNGRqgErbCFVDpump` | $714.6k | $118.21M | +1% | +13% | +490161% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 481.49 | 75 |
| [KISHU](https://dexscreener.com/solana/DiDtW4qmsxgGpsKRniBhCwa5z7zTrNbKojzpTH9yNgeW) | `DiDtW4qmsxgGpsKRniBhCwa5z7zTrNbKojzpTH9yNgeW` | $26.3k | $138.7k | +423% | +423% | +423% | 25.0x | thin liq $26.3k; churn 25x vol/liq; spike (+423% 1h, +423% 6h); < 1h old | not scored |
| [ZSHIB](https://dexscreener.com/solana/2uVrGFAKNZZrytXra3X5dN22CM15tBFpCucZnr2f1krv) | `2uVrGFAKNZZrytXra3X5dN22CM15tBFpCucZnr2f1krv` | $23.9k | $120.1k | +352% | +352% | +352% | 15.7x | thin liq $23.9k; spike (+352% 1h, +352% 6h); < 1h old | not scored |
| [Grinch](https://dexscreener.com/solana/FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler) | `FmfvfVzs34gWQgCQ2w4qdP8ZBX9JvS3fPFJawJJJ6Ler` | $50.9k | $425.6k | -38% | -55% | +1709% | 83.3x | churn 83x vol/liq | not scored |
| [zANT](https://dexscreener.com/solana/6beEYCVeDAYhyPJYDt6rXz7KUEfhsTyUh5aAxUmaP4Bv) | `6beEYCVeDAYhyPJYDt6rXz7KUEfhsTyUh5aAxUmaP4Bv` | $46.3k | $146.5k | -32% | +502% | +502% | 27.6x | thin liq $46.3k; churn 28x vol/liq; spike (-32% 1h, +502% 6h) | not scored |

_Timing: total 219s (discovery 71.5s, screen 1.1s, GT prime 0.4s, scoring 145.7s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 9/174; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
