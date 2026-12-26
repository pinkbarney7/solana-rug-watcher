# Last scan 2026-12-26T06:25:57Z - mode: helius (box heartbeat stale (30774 min); budget 0/3000)

```
[fast_scan] 113 candidate mints from 10 source tags; 107 with pair data; 30 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored CATCASH in 72s
[fast_scan] scored HELP in 80s
[fast_scan] scored ZEC in 80s
[fast_scan] scored FMM in 81s
[fast_scan] scored KM in 81s
[fast_scan] scored FMM in 82s
[fast_scan] scored FMM in 82s
[fast_scan] scored BIRB in 82s
[fast_scan] scored $1 in 73s
# Market scan 2026-12-26 06:25 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $48,953 (-1.5% 24h), ETH $1,560 (-0.7% 24h), SOL $59.86 (-2.9% 24h)
- Fear & Greed: 15 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -0.7% (mcap $1.75B, vol $211.56M), pump-fun +4.1% (mcap $677.14M, vol $86.53M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [CATCASH](https://dexscreener.com/solana/EVXhpVM74ac242TeLEFgmpYGS7MJ8M76JRq2pejQyj7Y) | `EVXhpVM74ac242TeLEFgmpYGS7MJ8M76JRq2pejQyj7Y` | $173.0k | $98.2k | 1.7 h | h24 +62% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [FMM](https://dexscreener.com/solana/5FtjMkt6QstncPA8JEVi6maPVvvpDdPWBF7DfnJB7dP) | `5FtjMkt6QstncPA8JEVi6maPVvvpDdPWBF7DfnJB7dP` | $106.2k | $60.6k | 1.4 h | h24 +80% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [FMM](https://dexscreener.com/solana/7hf3KxfYAp7BM9ts1Ayyfjt8NRDVLxFc6ZZt261oY4S) | `7hf3KxfYAp7BM9ts1Ayyfjt8NRDVLxFc6ZZt261oY4S` | $94.2k | $53.4k | 1.0 h | h24 +62% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [FMM](https://dexscreener.com/solana/6rkBkaLpEKwo1BPScWKV68wqV4GyGBLr84e7x7szrLMq) | `6rkBkaLpEKwo1BPScWKV68wqV4GyGBLr84e7x7szrLMq` | $130.0k | $76.4k | 1.4 h | h24 +103% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [KM](https://dexscreener.com/solana/6QtDyF5GYjibY5dbmscSArdZTJghaiwtbp7WJfssWgLn) | `6QtDyF5GYjibY5dbmscSArdZTJghaiwtbp7WJfssWgLn` | $165.6k | $134.4k | 3.0 h | h24 +248% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 65* | SKIP | [HELP](https://dexscreener.com/solana/2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG) | `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG` | $124.4k | $1.67M | 22.5 h | h24 +6262% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [$1](https://pump.fun/coin/GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump) | `GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump` | $229.2k | $586.6k | 761.8 d | h24 +8% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders 197,317 (growth n/a: first sighting) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.74M | $29.05M | 336.3 d | h24 +2% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 6.0% (+4.8); GATES FAILED: rug-funder link; holders -0.0% in 6h (now 75,083) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.70M | $19.6k | 436.6 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 6h (now 454,431) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [HELP](https://dexscreener.com/solana/2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG) | `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG` | $93.0k | $1.67M | +15% | -12% | +6262% | 50.4x | churn 50x vol/liq | 65 |
| [TAPP](https://pump.fun/coin/2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump) | `2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump` | $63.4k | $673.2k | -18% | -34% | +2461% | 68.2x | churn 68x vol/liq | not scored |
| [FlyTrader](https://pump.fun/coin/8vNF7pyB33EyUn6fJVi2j6RimGtV7DUaDYojRzmLpump) | `8vNF7pyB33EyUn6fJVi2j6RimGtV7DUaDYojRzmLpump` | $23.3k | $122.2k | +385% | +385% | +385% | 22.1x | thin liq $23.3k; spike (+385% 1h, +385% 6h); < 1h old | not scored |
| [FMM](https://pump.fun/coin/CV7xZTRa6RtoxPdmF7ZijjDq9nML84hGXZXTGW97pump) | `CV7xZTRa6RtoxPdmF7ZijjDq9nML84hGXZXTGW97pump` | $24.6k | $121.7k | -38% | +409% | +409% | 61.8x | thin liq $24.6k; churn 62x vol/liq; spike (-38% 1h, +409% 6h) | not scored |
| [HELP](https://dexscreener.com/solana/FYXEJgKPg1FByQ6nkbsbfL9ePgZWqzkfeRjguFzBHQbZ) | `FYXEJgKPg1FByQ6nkbsbfL9ePgZWqzkfeRjguFzBHQbZ` | $190.1k | $166.4k | +33% | +309% | +309% | 45.6x | churn 46x vol/liq; spike (+33% 1h, +309% 6h) | not scored |
| [KM](https://dexscreener.com/solana/6QtDyF5GYjibY5dbmscSArdZTJghaiwtbp7WJfssWgLn) | `6QtDyF5GYjibY5dbmscSArdZTJghaiwtbp7WJfssWgLn` | $165.6k | $134.4k | +37% | +248% | +248% | 124.0x | churn 124x vol/liq | 56 |

_Timing: total 217s (discovery 70.7s, screen 1.1s, GT prime 0.3s, scoring 144.7s for 9 coins, 9 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 9/174; Helius 429s 100; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
