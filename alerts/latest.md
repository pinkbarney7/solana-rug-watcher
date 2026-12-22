# Last scan 2026-12-22T11:26:23Z - mode: helius (box heartbeat stale (25315 min); budget 0/3000)

```
[fast_scan] 100 candidate mints from 9 source tags; 96 with pair data; 17 >= $50,000 liq; 7 pass survivor pre-gates (72s)
[fast_scan] scored GRIFFAIN in 69s
[fast_scan] scored Pilly in 78s
[fast_scan] scored Cheese in 78s
[fast_scan] scored BIRB in 79s
[fast_scan] scored SOLC in 79s
[fast_scan] scored JOB in 81s
# Market scan 2026-12-22 11:26 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,519 (+0.7% 24h), ETH $1,477 (-1.1% 24h), SOL $57.75 (-0.2% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.5% (mcap $1.64B, vol $220.84M), pump-fun -0.5% (mcap $616.36M, vol $100.30M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | CAUTION | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $285.1k | $2.03M | 1.5 d | h24 +297% | #7 Insiders / bundles / LP lock WARN (+5); #9 Price momentum WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 52* | SKIP | [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $119.1k | $782.5k | 2.2 d | h24 -6% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #6 unknown (+3) |
| 56* | SKIP | [Pilly](https://pump.fun/coin/5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump) | `5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump` | $189.2k | $889.7k | 11.7 h | h24 +1905% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [JOB](https://pump.fun/coin/9Pq7aLAbhDG2tTnS22cm6kuysZVcZpLFE368HWuypump) | `9Pq7aLAbhDG2tTnS22cm6kuysZVcZpLFE368HWuypump` | $146.5k | $1.22M | 55.7 d | h24 -11% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3); GATES FAILED: rug-funder link; holders +7.7% in 105h (now 11,900) |
| 45* | SKIP | [GRIFFAIN](https://dexscreener.com/solana/KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP) | `KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP` | $1.25M | $10.45M | 779.5 d | h24 +9% | #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 7h (now 178,558) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.62M | $22.28M | 332.5 d | h24 -10% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 7h (now 74,931) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [币安未来](https://dexscreener.com/solana/8eTV3UdUPJo25DUHSzdY1PykcvGrxf5ceR8KVdkq2MR9) | `8eTV3UdUPJo25DUHSzdY1PykcvGrxf5ceR8KVdkq2MR9` | $34.4k | $209.6k | +274% | +3592% | +3592% | 15.3x | thin liq $34.4k; spike (+274% 1h, +3592% 6h) | not scored |
| [RYOSHI ](https://pump.fun/coin/DKTPwb7sq8nWsNzet8MwBbqW8sbgTmbr7WwEsJF3pump) | `DKTPwb7sq8nWsNzet8MwBbqW8sbgTmbr7WwEsJF3pump` | $30.1k | $196.8k | -26% | +771% | +771% | 33.2x | thin liq $30.1k; churn 33x vol/liq; spike (-26% 1h, +771% 6h) | not scored |
| [SPILLY](https://pump.fun/coin/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump) | `47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump` | $82.7k | $1.52M | +14% | +328% | +1509% | 19.7x | spike (+14% 1h, +328% 6h) | not scored |
| [Pilly](https://pump.fun/coin/5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump) | `5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump` | $97.6k | $890.1k | +7% | -38% | +1906% | 53.1x | churn 53x vol/liq | 56 |
| [Light](https://pump.fun/coin/C1qyL1Q6eDgiABxk2GVXHCzdHWbZqjXZZnQkqpCVpump) | `C1qyL1Q6eDgiABxk2GVXHCzdHWbZqjXZZnQkqpCVpump` | $21.3k | $108.5k | -8% | +376% | +351% | 31.1x | thin liq $21.3k; churn 31x vol/liq; spike (-8% 1h, +376% 6h) | not scored |
| [OBLIT](https://dexscreener.com/solana/6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR) | `6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR` | $29.7k | $171.1k | +6% | +64% | +565% | 56.8x | thin liq $29.7k; churn 57x vol/liq | not scored |

_Timing: total 153s (discovery 70.8s, screen 1.1s, GT prime 0.3s, scoring 80.5s for 6 coins, 6 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/129; Helius 429s 70; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
