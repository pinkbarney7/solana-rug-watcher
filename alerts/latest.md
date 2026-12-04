# Last scan 2026-12-04T08:11:43Z - mode: helius (box heartbeat stale (250 min); budget 90/3000)

```
[fast_scan] 120 candidate mints from 9 source tags; 102 with pair data; 20 >= $50,000 liq; 6 pass survivor pre-gates (73s)
[fast_scan] scored Warren in 73s
[fast_scan] scored SPCX in 79s
[fast_scan] scored BANANAS31 in 79s
[fast_scan] scored FSD in 79s
[fast_scan] scored CLAUDIA in 80s
[fast_scan] scored VAULT in 80s
# Market scan 2026-12-04 08:11 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,516 (-10.0% 24h), ETH $1,543 (-2.3% 24h), SOL $66.74 (-0.2% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.5% (mcap $1.79B, vol $651.54M), pump-fun -1.0% (mcap $726.01M, vol $171.65M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $90.7k | $353.5k | 2.4 d | h24 -11% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 56* | SKIP | [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $183.3k | $274.0k | 3.9 h | h24 +297% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 56* | SKIP | [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $155.1k | $134.7k | 2.7 h | h24 +219% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $910.5k | $8.73M | 58.3 d | h24 -8% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders 69,765 (growth n/a: first sighting) |
| 57* | SKIP | [BANANAS31](https://dexscreener.com/solana/35zRL2QxCAUACQpHq2genasijr9TycwM3N14315GFGjW) | `35zRL2QxCAUACQpHq2genasijr9TycwM3N14315GFGjW` | $7.93M | $8.08M | 112.7 d | h24 -0% | #16 Exit liquidity (Jupiter quotes) FAIL (+24); #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); GATES FAILED: rug-funder link, exit test; holders 30 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.97M | $14.37M | 191.0 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 419,289 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $34.2k | $235.0k | -39% | +625% | +625% | 32.6x | thin liq $34.2k; churn 33x vol/liq; spike (-39% 1h, +625% 6h) | not scored |
| [Schrödinger](https://pump.fun/coin/9DReGGDKtFHbiB3dBiTQLpuoEiSBcWMHFyMPCdZVpump) | `9DReGGDKtFHbiB3dBiTQLpuoEiSBcWMHFyMPCdZVpump` | $18.3k | $76.5k | +169% | +169% | +169% | 15.0x | thin liq $18.3k; spike (+169% 1h, +169% 6h); < 1h old | not scored |
| [VAULT](https://dexscreener.com/solana/5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH) | `5zE3CaN9kMiwWJVFPuwnry8mS5JsZhZCDfRedCWbuBmH` | $183.4k | $274.2k | +33% | +298% | +298% | 87.3x | churn 87x vol/liq | 56 |
| [FSD](https://dexscreener.com/solana/AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d) | `AcyacVvTrGgUp2XWPqMCrmzBNdKeuJj3Um1sNnCHLH8d` | $155.1k | $134.3k | +20% | +218% | +218% | 143.0x | churn 143x vol/liq | 56 |
| [SUZY](https://pump.fun/coin/FT7wJDH92J3mtwHmpX3RViUDRKdKvLAcmVXCz9Uupump) | `FT7wJDH92J3mtwHmpX3RViUDRKdKvLAcmVXCz9Uupump` | $19.7k | $82.8k | +42% | +106% | +197% | 42.3x | thin liq $19.7k; churn 42x vol/liq | not scored |
| [OPCAT](https://dexscreener.com/solana/9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh) | `9ebU8NAv26Sj5XpfVQc81pgfH33LizusJRYb81WYKXCh` | $32.1k | $128.7k | +68% | -16% | +194% | 57.9x | thin liq $32.1k; churn 58x vol/liq | not scored |

_Timing: total 153s (discovery 71.5s, screen 1.2s, GT prime 0.4s, scoring 79.6s for 6 coins, 6 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/131; Helius 429s 75; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
