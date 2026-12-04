# Last scan 2026-12-04T06:41:28Z - mode: helius (box heartbeat stale (160 min); budget 20/3000)

```
[fast_scan] 116 candidate mints from 9 source tags; 100 with pair data; 18 >= $50,000 liq; 7 pass survivor pre-gates (73s)
[fast_scan] scored Warren in 77s
[fast_scan] scored MTC in 84s
[fast_scan] scored ZEC in 85s
[fast_scan] scored ACT in 85s
[fast_scan] scored CATE in 85s
# Market scan 2026-12-04 06:41 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $52,265 (-9.0% 24h), ETH $1,567 (-2.4% 24h), SOL $67.66 (-1.0% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.4% (mcap $1.80B, vol $647.89M), pump-fun -2.3% (mcap $726.17M, vol $155.85M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $91.7k | $350.0k | 2.3 d | h24 -22% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 53* | SKIP | [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $200.2k | $119.9k | 2.4 h | h24 +132% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.02M | $7.06M | 775.8 d | h24 +10% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,226 (growth n/a: first sighting) |
| 51* | SKIP | [CATE](https://pump.fun/coin/Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump) | `Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump` | $1.69M | $18.09M | 130.6 d | h24 -5% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders 441,509 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.07M | $22.5k | 414.6 d | h24 +24% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,612 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $43.0k | $378.9k | +2372% | +1068% | +1068% | 14.8x | thin liq $43.0k; spike (+2372% 1h, +1068% 6h) | not scored |
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $90.4k | $1.57M | +7% | +1448% | +1448% | 17.8x | spike (+7% 1h, +1448% 6h) | not scored |
| [ELON](https://pump.fun/coin/CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump) | `CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump` | $24.6k | $133.4k | +370% | +370% | +370% | 10.1x | thin liq $24.6k; spike (+370% 1h, +370% 6h); < 1h old | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $23.4k | $92.3k | -2% | +225% | +225% | 119.8x | thin liq $23.4k; churn 120x vol/liq | not scored |
| [Tuktakpotato](https://pump.fun/coin/D1DrWsR5dBkYR4jd5BKFv3crsM7hcwWKDmCr6x3bpump) | `D1DrWsR5dBkYR4jd5BKFv3crsM7hcwWKDmCr6x3bpump` | $10.6k | $28.0k | +57% | +262% | -2% | 22.9x | thin liq $10.6k | not scored |
| [SUZY](https://pump.fun/coin/AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump) | `AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump` | $12.9k | $40.5k | +154% | +41% | +41% | 10.6x | thin liq $12.9k; spike (+154% 1h, +41% 6h) | not scored |

_Timing: total 158s (discovery 71.4s, screen 1.1s, GT prime 0.5s, scoring 85.3s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/110; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
