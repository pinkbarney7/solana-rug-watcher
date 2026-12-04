# Last scan 2026-12-04T06:47:03Z - mode: helius (box heartbeat stale (166 min); budget 30/3000)

```
[fast_scan] 118 candidate mints from 10 source tags; 101 with pair data; 15 >= $50,000 liq; 7 pass survivor pre-gates (72s)
[fast_scan] scored ZEC in 67s
[fast_scan] scored ACT in 75s
[fast_scan] scored CATE in 75s
[fast_scan] scored MTC in 76s
# Market scan 2026-12-04 06:47 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $52,392 (-8.5% 24h), ETH $1,570 (-2.0% 24h), SOL $67.95 (-0.2% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.4% (mcap $1.80B, vol $647.89M), pump-fun -2.3% (mcap $726.17M, vol $155.85M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $202.1k | $121.8k | 2.5 h | h24 +135% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.07M | 775.8 d | h24 +11% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,226 (growth n/a: first sighting) |
| 51* | SKIP | [CATE](https://pump.fun/coin/Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump) | `Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump` | $1.70M | $18.30M | 130.6 d | h24 -2% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders 441,509 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.15M | $22.6k | 414.6 d | h24 +25% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,612 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $44.7k | $398.9k | +1911% | +1130% | +1130% | 15.5x | thin liq $44.7k; spike (+1911% 1h, +1130% 6h) | not scored |
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $88.1k | $1.49M | -9% | +1365% | +1365% | 18.4x | spike (-9% 1h, +1365% 6h) | not scored |
| [ELON](https://pump.fun/coin/CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump) | `CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump` | $24.4k | $126.3k | +345% | +345% | +345% | 11.8x | thin liq $24.4k; spike (+345% 1h, +345% 6h); < 1h old | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $23.6k | $93.0k | -39% | +227% | +227% | 119.2x | thin liq $23.6k; churn 119x vol/liq | not scored |
| [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $202.1k | $121.8k | +17% | +135% | +135% | 78.6x | churn 79x vol/liq | 53 |
| [SUZY](https://pump.fun/coin/AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump) | `AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump` | $13.2k | $42.0k | +106% | +46% | +46% | 10.4x | thin liq $13.2k; spike (+106% 1h, +46% 6h) | not scored |

_Timing: total 148s (discovery 70.9s, screen 1.1s, GT prime 0.2s, scoring 75.9s for 4 coins, 4 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/89; Helius 429s 51; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
