# Last scan 2026-12-04T08:16:44Z - mode: helius (box heartbeat stale (255 min); budget 100/3000)

```
[fast_scan] 115 candidate mints from 9 source tags; 97 with pair data; 19 >= $50,000 liq; 7 pass survivor pre-gates (74s)
[fast_scan] scored MEEBO in 70s
[fast_scan] scored Warren in 72s
[fast_scan] scored SPCX in 78s
[fast_scan] scored ZEC in 79s
[fast_scan] scored BANANAS31 in 79s
[fast_scan] scored FSD in 79s
# Market scan 2026-12-04 08:16 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,576 (-9.9% 24h), ETH $1,545 (-2.2% 24h), SOL $66.85 (+0.1% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.5% (mcap $1.79B, vol $651.54M), pump-fun -1.0% (mcap $726.01M, vol $171.65M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $89.8k | $349.1k | 2.4 d | h24 -17% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 53* | SKIP | [MEEBO](https://dexscreener.com/solana/998nsFRGNfby288zcKTcLt1iYNQoF5DnpbkiKFaALMGd) | `998nsFRGNfby288zcKTcLt1iYNQoF5DnpbkiKFaALMGd` | $202.6k | $113.0k | 1.7 h | h24 +52% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $158.0k | $136.4k | 2.8 h | h24 +223% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 57* | SKIP | [BANANAS31](https://dexscreener.com/solana/35zRL2QxCAUACQpHq2genasijr9TycwM3N14315GFGjW) | `35zRL2QxCAUACQpHq2genasijr9TycwM3N14315GFGjW` | $7.93M | $8.08M | 112.7 d | h24 -0% | #16 Exit liquidity (Jupiter quotes) FAIL (+24); #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); GATES FAILED: rug-funder link, exit test; holders 30 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.98M | $22.0k | 414.6 d | h24 +24% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 1h (now 402,615) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.98M | $14.47M | 191.0 d | h24 -4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 419,521 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $36.0k | $258.2k | -38% | +696% | +696% | 31.2x | thin liq $36.0k; churn 31x vol/liq; spike (-38% 1h, +696% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $186.2k | $280.8k | +33% | +307% | +307% | 87.1x | churn 87x vol/liq; spike (+33% 1h, +307% 6h) | not scored |
| [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $158.0k | $136.4k | +20% | +223% | +223% | 144.4x | churn 144x vol/liq | 56 |
| [SUZY](https://pump.fun/coin/FT7wJDH92J3mtwHmpX3RViUDRKdKvLAcmVXCz9Uupump) | `FT7wJDH92J3mtwHmpX3RViUDRKdKvLAcmVXCz9Uupump` | $20.3k | $87.6k | +59% | +90% | +214% | 41.0x | thin liq $20.3k; churn 41x vol/liq | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $32.8k | $134.3k | +78% | -18% | +207% | 56.6x | thin liq $32.8k; churn 57x vol/liq | not scored |
| [Pois](https://pump.fun/coin/CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump) | `CM65K38bqGePYkNQBjGRRDYMhyxgh9xTQg2HPQTFpump` | $134.2k | $2.31M | +44% | +69% | +306% | 6.1x | none flagged (still high risk) | not scored |

_Timing: total 153s (discovery 71.9s, screen 1.6s, GT prime 0.4s, scoring 79.5s for 6 coins, 6 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 8/126; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
