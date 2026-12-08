# Last scan 2026-12-08T16:19:16Z - mode: helius (box heartbeat stale (5448 min); budget 20/3000)

```
[fast_scan] 114 candidate mints from 10 source tags; 114 with pair data; 27 >= $50,000 liq; 10 pass survivor pre-gates (77s)
[fast_scan] scored ZEC in 68s
[fast_scan] scored ACT in 77s
[fast_scan] scored QRL in 77s
[fast_scan] scored SPCX in 77s
[fast_scan] scored UBF in 78s
# Market scan 2026-12-08 16:18 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,372 (-3.0% 24h), ETH $1,413 (-3.8% 24h), SOL $58.76 (-3.5% 24h)
- Fear & Greed: 7 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.9% (mcap $1.65B, vol $267.22M), pump-fun +0.3% (mcap $681.95M, vol $99.78M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [QRL](https://dexscreener.com/solana/6itiiRbJ2tDdDjSdFeu1pM3wdBX4se7YSrTc7gVBskug) | `6itiiRbJ2tDdDjSdFeu1pM3wdBX4se7YSrTc7gVBskug` | $122.2k | $75.0k | 1.6 h | h24 +136% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [UBF](https://pump.fun/coin/DCBmg7rht4Nq97Hk9MLwQojaNxBqMN5VP5unYjFapump) | `DCBmg7rht4Nq97Hk9MLwQojaNxBqMN5VP5unYjFapump` | $907.2k | $199.12M | 1.2 d | h24 +16% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.5% (+11.5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.20M | $11.00M | 780.2 d | h24 +19% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 24h (now 136,835) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.64M | $18.2k | 419.0 d | h24 -4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 11h (now 410,494) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.76M | $14.17M | 195.4 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.0% in 11h (now 431,137) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [BXBL](https://dexscreener.com/solana/BXBLRssB9cU9QxHZL9dGZXzXzXergzbpky3pLkb6wK9i) | `BXBLRssB9cU9QxHZL9dGZXzXzXergzbpky3pLkb6wK9i` | $101.0k | $101.3k | +42746% | +42746% | +42746% | 0.3x | spike (+42746% 1h, +42746% 6h); lopsided buys/sells 0.26; < 1h old | not scored |
| [URANUS](https://dexscreener.com/solana/H23JNBNuqta89icum8DBu7m6LYwMj6xqosEQqywhjxQF) | `H23JNBNuqta89icum8DBu7m6LYwMj6xqosEQqywhjxQF` | $36.8k | $297.2k | -6% | +1056% | +1056% | 16.7x | thin liq $36.8k; spike (-6% 1h, +1056% 6h) | not scored |
| [Shitcoin](https://pump.fun/coin/26fF1MMy3w1m2VniEcGDX1W9a2bUG412LsSWgERQpump) | `26fF1MMy3w1m2VniEcGDX1W9a2bUG412LsSWgERQpump` | $26.0k | $147.6k | -7% | +506% | +506% | 29.6x | thin liq $26.0k; churn 30x vol/liq; spike (-7% 1h, +506% 6h) | not scored |
| [SATOSHIT](https://pump.fun/coin/GABCTXA7oYhbcEK1QXwk64aVkR8wPgMdnR4av8HTpump) | `GABCTXA7oYhbcEK1QXwk64aVkR8wPgMdnR4av8HTpump` | $24.4k | $149.4k | +34% | +428% | +428% | 9.4x | thin liq $24.4k; spike (+34% 1h, +428% 6h) | not scored |
| [LIANG](https://pump.fun/coin/h649hRTwuLGWh68BzEq8EZqburVdLoiX8ckRcV3pump) | `h649hRTwuLGWh68BzEq8EZqburVdLoiX8ckRcV3pump` | $59.8k | $633.7k | +53% | +98% | +525% | 27.1x | churn 27x vol/liq | not scored |
| [SANTAHAT](https://dexscreener.com/solana/4it4auVMDWy5Bf4VhvYPhfV4LERvei5sTmyeKm5fj1Ru) | `4it4auVMDWy5Bf4VhvYPhfV4LERvei5sTmyeKm5fj1Ru` | $32.6k | $181.2k | +9% | +3% | +673% | 88.7x | thin liq $32.6k; churn 89x vol/liq | not scored |

_Timing: total 155s (discovery 71.5s, screen 5.3s, GT prime 0.7s, scoring 77.9s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/105; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
