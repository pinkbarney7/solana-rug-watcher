# Last scan 2026-12-04T08:00:01Z - mode: helius (box heartbeat stale (238 min); budget 80/3000)

```
[fast_scan] 119 candidate mints from 10 source tags; 101 with pair data; 18 >= $50,000 liq; 6 pass survivor pre-gates (73s)
[fast_scan] scored ACT in 71s
[fast_scan] scored MEEBO in 79s
[fast_scan] scored SPCX in 80s
[fast_scan] scored VAULT in 81s
[fast_scan] scored FSD in 81s
[fast_scan] scored CLAUDIA in 81s
[fast_scan] scored Warren in 83s
# Market scan 2026-12-04 07:59 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,226 (-10.4% 24h), ETH $1,536 (-2.4% 24h), SOL $66.63 (-0.5% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.7% (mcap $1.79B, vol $627.73M), pump-fun -1.0% (mcap $725.83M, vol $164.48M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $90.8k | $354.2k | 2.4 d | h24 -14% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 53* | SKIP | [MEEBO](https://dexscreener.com/solana/998nsFRGNfby288zcKTcLt1iYNQoF5DnpbkiKFaALMGd) | `998nsFRGNfby288zcKTcLt1iYNQoF5DnpbkiKFaALMGd` | $196.1k | $108.7k | 1.5 h | h24 +46% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $177.4k | $259.8k | 3.7 h | h24 +277% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 56* | SKIP | [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $147.5k | $128.7k | 2.5 h | h24 +205% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $910.3k | $8.72M | 58.3 d | h24 -9% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders 69,751 (growth n/a: first sighting) |
| 50* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.05M | $7.52M | 775.9 d | h24 +19% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 136,242 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.99M | $14.35M | 191.0 d | h24 -4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 419,289 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $37.9k | $284.6k | -6% | +778% | +778% | 28.3x | thin liq $37.9k; churn 28x vol/liq; spike (-6% 1h, +778% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $177.4k | $259.8k | +35% | +277% | +277% | 87.2x | churn 87x vol/liq | 56 |
| [KROOBERT](https://pump.fun/coin/5mY22SG46PY6nnawsqM6E4HL2fh1ECKNRqiEFd2Ppump) | `5mY22SG46PY6nnawsqM6E4HL2fh1ECKNRqiEFd2Ppump` | $19.1k | $86.0k | +122% | +207% | +207% | 3.1x | thin liq $19.1k; spike (+122% 1h, +207% 6h) | not scored |
| [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $147.5k | $128.5k | +20% | +204% | +204% | 138.3x | churn 138x vol/liq | 56 |
| [SUZY](https://pump.fun/coin/FT7wJDH92J3mtwHmpX3RViUDRKdKvLAcmVXCz9Uupump) | `FT7wJDH92J3mtwHmpX3RViUDRKdKvLAcmVXCz9Uupump` | $19.7k | $82.3k | +68% | +113% | +195% | 42.2x | thin liq $19.7k; churn 42x vol/liq | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $29.0k | $106.7k | +55% | -33% | +144% | 63.7x | thin liq $29.0k; churn 64x vol/liq | not scored |

_Timing: total 156s (discovery 71.4s, screen 1.2s, GT prime 0.4s, scoring 82.9s for 7 coins, 7 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 7/147; Helius 429s 85; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
