# Last scan 2026-12-26T13:35:09Z - mode: helius (box heartbeat stale (31204 min); budget 20/3000)

```
[fast_scan] 104 candidate mints from 10 source tags; 100 with pair data; 23 >= $50,000 liq; 6 pass survivor pre-gates (72s)
[fast_scan] scored IFRG in 69s
[fast_scan] scored TAPP in 78s
[fast_scan] scored BIRB in 79s
[fast_scan] scored $1 in 79s
[fast_scan] scored FCR in 79s
[fast_scan] scored ZEC in 79s
# Market scan 2026-12-26 13:34 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,295 (-0.5% 24h), ETH $1,575 (-0.6% 24h), SOL $60.14 (-2.1% 24h)
- Fear & Greed: 15 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.5% (mcap $1.73B, vol $174.54M), pump-fun -2.2% (mcap $670.87M, vol $83.93M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [TAPP](https://pump.fun/coin/2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump) | `2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump` | $203.2k | $1.02M | 21.0 h | h24 +41% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [IFRG](https://dexscreener.com/solana/DHXA8CBnHD5w5t5UjiaJNZsLBX37ae3trhp6DMTqtxMX) | `DHXA8CBnHD5w5t5UjiaJNZsLBX37ae3trhp6DMTqtxMX` | $151.4k | $88.1k | 2.2 h | h24 +133% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [FCR](https://pump.fun/coin/4MvoyHyZbUnsj1yy67n85SuC5QtqZDQUq7D3DQ8ppump) | `4MvoyHyZbUnsj1yy67n85SuC5QtqZDQUq7D3DQ8ppump` | $924.9k | $149.95M | 2.9 d | h24 +47% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.6% (+11.3); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [$1](https://pump.fun/coin/GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump) | `GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump` | $247.7k | $681.2k | 762.1 d | h24 +44% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +0.1% in 7h (now 197,492) |
| 58* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.75M | $29.78M | 336.6 d | h24 -7% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.9% (+5); GATES FAILED: rug-funder link; holders +0.0% in 7h (now 75,084) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.83M | $20.1k | 436.9 d | h24 +2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 7h (now 454,173) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [HELP](https://dexscreener.com/solana/FYXEJgKPg1FByQ6nkbsbfL9ePgZWqzkfeRjguFzBHQbZ) | `FYXEJgKPg1FByQ6nkbsbfL9ePgZWqzkfeRjguFzBHQbZ` | $173.0k | $1.21M | +39% | +563% | +2869% | 165.7x | churn 166x vol/liq; spike (+39% 1h, +563% 6h) | not scored |
| [TAPP](https://pump.fun/coin/2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump) | `2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump` | $79.1k | $1.01M | +6% | +37% | +3754% | 59.2x | churn 59x vol/liq | 52 |
| [ARRAKEEN](https://pump.fun/coin/3oUZobaFH3gdcfTYG6vswQVBYtqpNBDj1faf3Mofpump) | `3oUZobaFH3gdcfTYG6vswQVBYtqpNBDj1faf3Mofpump` | $93.2k | $1.88M | +24% | +562% | +2337% | 15.2x | liq/mcap 5.0%; spike (+24% 1h, +562% 6h) | not scored |
| [Freenet](https://pump.fun/coin/4fLuSiBTiMsJRmYqnY5sGuVsaDR7UwRt3cZTur4npump) | `4fLuSiBTiMsJRmYqnY5sGuVsaDR7UwRt3cZTur4npump` | $38.3k | $265.8k | +3% | +976% | +976% | 56.3x | thin liq $38.3k; churn 56x vol/liq; spike (+3% 1h, +976% 6h) | not scored |
| [FlyTrader](https://pump.fun/coin/8vNF7pyB33EyUn6fJVi2j6RimGtV7DUaDYojRzmLpump) | `8vNF7pyB33EyUn6fJVi2j6RimGtV7DUaDYojRzmLpump` | $31.4k | $188.7k | +21% | +339% | +649% | 46.6x | thin liq $31.4k; churn 47x vol/liq; spike (+21% 1h, +339% 6h) | not scored |
| [unpaid](https://pump.fun/coin/JBfA7XS64uQ2dxY2MqMCCFSgsyoAnwBtPkFnSZ8Bpump) | `JBfA7XS64uQ2dxY2MqMCCFSgsyoAnwBtPkFnSZ8Bpump` | $21.4k | $101.4k | +73% | +288% | +288% | 27.0x | thin liq $21.4k; churn 27x vol/liq | not scored |

_Timing: total 152s (discovery 70.9s, screen 1.1s, GT prime 0.3s, scoring 79.3s for 6 coins, 6 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/126; Helius 429s 70; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
