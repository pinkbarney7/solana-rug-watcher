# Last scan 2026-12-04T06:23:05Z - mode: helius (box heartbeat stale (141 min); budget 20/3000)

```
[fast_scan] 117 candidate mints from 9 source tags; 101 with pair data; 16 >= $50,000 liq; 7 pass survivor pre-gates (73s)
[fast_scan] scored MTC in 67s
[fast_scan] scored CATE in 75s
[fast_scan] scored ZEC in 76s
[fast_scan] scored ACT in 116s
# Market scan 2026-12-04 06:23 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,869 (-7.8% 24h), ETH $1,556 (-1.4% 24h), SOL $67.25 (+0.0% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.4% (mcap $1.80B, vol $627.07M), pump-fun -3.4% (mcap $724.46M, vol $157.19M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $191.9k | $114.2k | 2.1 h | h24 +121% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $994.6k | $6.78M | 775.8 d | h24 +7% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 137h (now 136,226) |
| 51* | SKIP | [CATE](https://pump.fun/coin/Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump) | `Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump` | $1.67M | $17.87M | 130.6 d | h24 -1% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders 441,516 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.03M | $22.4k | 414.6 d | h24 +26% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,612 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $35.9k | $265.5k | +719% | +719% | +719% | 7.0x | thin liq $35.9k; spike (+719% 1h, +719% 6h); < 1h old | not scored |
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $87.2k | $1.48M | -16% | +1353% | +1353% | 18.0x | spike (-16% 1h, +1353% 6h) | not scored |
| [ELON](https://pump.fun/coin/CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump) | `CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump` | $20.6k | $92.7k | +226% | +226% | +226% | 9.0x | thin liq $20.6k; spike (+226% 1h, +226% 6h); < 1h old | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $24.7k | $102.7k | -29% | +261% | +261% | 112.6x | thin liq $24.7k; churn 113x vol/liq | not scored |
| [SUZY](https://pump.fun/coin/AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump) | `AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump` | $13.1k | $41.8k | +194% | +45% | +45% | 10.2x | thin liq $13.1k; spike (+194% 1h, +45% 6h) | not scored |
| [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $192.0k | $114.3k | +21% | +121% | +121% | 76.9x | churn 77x vol/liq | 53 |

_Timing: total 189s (discovery 71.9s, screen 1.1s, GT prime 0.3s, scoring 116.1s for 4 coins, 4 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 6/89; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
