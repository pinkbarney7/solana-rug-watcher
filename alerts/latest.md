# Last scan 2026-12-04T07:48:48Z - mode: helius (box heartbeat stale (227 min); budget 80/3000)

```
[fast_scan] 115 candidate mints from 9 source tags; 97 with pair data; 18 >= $50,000 liq; 6 pass survivor pre-gates (73s)
[fast_scan] scored VAULT in 76s
[fast_scan] scored FSD in 85s
[fast_scan] scored SPCX in 86s
[fast_scan] scored Warren in 86s
[fast_scan] scored ACT in 86s
[fast_scan] scored CLAUDIA in 88s
# Market scan 2026-12-04 07:48 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,105 (-9.0% 24h), ETH $1,548 (-1.7% 24h), SOL $67.26 (+0.9% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -0.4% (mcap $1.81B, vol $638.95M), pump-fun -0.1% (mcap $732.78M, vol $167.68M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $92.0k | $364.4k | 2.4 d | h24 -12% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 53* | SKIP | [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $195.6k | $124.5k | 2.3 h | h24 +195% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $173.2k | $249.0k | 3.5 h | h24 +261% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $932.6k | $9.19M | 58.3 d | h24 -5% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders -0.0% in 2h (now 69,752) |
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.04M | $7.44M | 775.8 d | h24 +18% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,234 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.99M | $14.34M | 191.0 d | h24 -4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 419,289 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $104.5k | $2.07M | +36% | +1940% | +1940% | 18.7x | spike (+36% 1h, +1940% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $38.4k | $291.1k | -28% | +798% | +798% | 26.8x | thin liq $38.4k; churn 27x vol/liq; spike (-28% 1h, +798% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $173.2k | $249.0k | +37% | +261% | +261% | 86.6x | churn 87x vol/liq | 56 |
| [SUZY](https://pump.fun/coin/FT7wJDH92J3mtwHmpX3RViUDRKdKvLAcmVXCz9Uupump) | `FT7wJDH92J3mtwHmpX3RViUDRKdKvLAcmVXCz9Uupump` | $19.8k | $83.1k | +58% | +193% | +198% | 41.7x | thin liq $19.8k; churn 42x vol/liq | not scored |
| [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $196.4k | $125.4k | +22% | +197% | +197% | 96.7x | churn 97x vol/liq | 53 |
| [Kakapo](https://pump.fun/coin/55htpU7uyrWXurgqehH988Yq4phFZxxYbygJb5ULpump) | `55htpU7uyrWXurgqehH988Yq4phFZxxYbygJb5ULpump` | $10.7k | $29.8k | +31% | +86% | +282% | 3.8x | thin liq $10.7k | not scored |

_Timing: total 161s (discovery 71.7s, screen 1.1s, GT prime 0.4s, scoring 87.6s for 6 coins, 6 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 8/131; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
