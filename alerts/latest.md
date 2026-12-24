# Last scan 2026-12-24T08:20:01Z - mode: helius (box heartbeat stale (28009 min); budget 0/3000)

```
[fast_scan] 114 candidate mints from 9 source tags; 110 with pair data; 26 >= $50,000 liq; 8 pass survivor pre-gates (72s)
[fast_scan] scored ZEC in 69s
[fast_scan] scored BIRB in 78s
[fast_scan] scored USQR in 79s
[fast_scan] scored SPCX in 79s
[fast_scan] scored CHRISTMAS in 79s
[fast_scan] scored Qavvi in 79s
# Market scan 2026-12-24 08:19 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,907 (+1.4% 24h), ETH $1,560 (+2.5% 24h), SOL $59.92 (+1.5% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +3.2% (mcap $1.72B, vol $217.69M), pump-fun +2.0% (mcap $634.99M, vol $83.67M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [Qavvi](https://pump.fun/coin/F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump) | `F1GWmp725bKSEuMkc2sqiMyrzR3WqdbsGsmYoR1mpump` | $77.6k | $478.1k | 1.6 d | h24 +149% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [CHRISTMAS](https://dexscreener.com/solana/ABsex9ZDgkCfn5Jas9okgBHYBErpVHsVUDhoV7udvxQo) | `ABsex9ZDgkCfn5Jas9okgBHYBErpVHsVUDhoV7udvxQo` | $146.4k | $85.4k | 2.0 h | h24 +127% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [USQR](https://pump.fun/coin/SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump) | `SQhKHvJ1jHjcv5VwifMGvGWHkrPdhAxcB9pkJSApump` | $1.11M | $289.77M | 2.3 d | h24 +35% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.4% (+11.5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.71M | $27.54M | 334.4 d | h24 +20% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 6.2% (+4.6); GATES FAILED: rug-funder link; holders +0.1% in 38h (now 74,957) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.23M | $17.9k | 434.6 d | h24 +2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 6h (now 449,754) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.74M | $16.44M | 211.0 d | h24 +2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 6h (now 455,480) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [JUNE](https://pump.fun/coin/4zNvaRvz75H8GvNEzKJ1vBoAgBJd7zvC4gqpNdxjpump) | `4zNvaRvz75H8GvNEzKJ1vBoAgBJd7zvC4gqpNdxjpump` | $84.3k | $1.52M | +17% | +2487% | +2487% | 17.0x | spike (+17% 1h, +2487% 6h) | not scored |
| [KolMas](https://pump.fun/coin/3hZDcUFZLUUj6wyUmharAmySu5X7NhhXdddbCXvdpump) | `3hZDcUFZLUUj6wyUmharAmySu5X7NhhXdddbCXvdpump` | $61.2k | $713.9k | +35% | +1013% | +2788% | 36.0x | churn 36x vol/liq; spike (+35% 1h, +1013% 6h) | not scored |
| [QSOLC](https://pump.fun/coin/ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump) | `ToMBSVhfkq7xnkJRN4TfvHPBziq45AXizTwjxBcpump` | $93.2k | $1.13M | +114% | +1286% | +1286% | 12.6x | spike (+114% 1h, +1286% 6h) | not scored |
| [PUMPBOOK](https://dexscreener.com/solana/B5hLR9k5tc9jZwf7yqFD7XuAqqrQ7LRNTPxDsXk6book) | `B5hLR9k5tc9jZwf7yqFD7XuAqqrQ7LRNTPxDsXk6book` | $12.6k | $43.6k | +322% | +77% | +77% | 5.0x | thin liq $12.6k; spike (+322% 1h, +77% 6h) | not scored |
| [KEKIUS](https://pump.fun/coin/3NB4NWyVC3zDyQzGmDeBWnwY4hZ9vLH6eUwcy3urpump) | `3NB4NWyVC3zDyQzGmDeBWnwY4hZ9vLH6eUwcy3urpump` | $37.1k | $121.1k | +201% | +198% | +198% | 10.2x | thin liq $37.1k; spike (+201% 1h, +198% 6h) | not scored |
| [SA](https://dexscreener.com/solana/JB73qUVGVZ8EFbEnvAMp5ypfBDSPxrBFR4jRob7BJGqC) | `JB73qUVGVZ8EFbEnvAMp5ypfBDSPxrBFR4jRob7BJGqC` | $18.2k | $72.5k | +56% | +206% | +206% | 10.9x | thin liq $18.2k | not scored |

_Timing: total 152s (discovery 71.0s, screen 1.1s, GT prime 0.2s, scoring 79.4s for 6 coins, 6 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/126; Helius 429s 70; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
