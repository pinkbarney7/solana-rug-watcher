# Last scan 2026-12-06T17:37:08Z - mode: helius (box heartbeat stale (2646 min); budget 20/3000)

```
[fast_scan] 118 candidate mints from 10 source tags; 115 with pair data; 22 >= $50,000 liq; 6 pass survivor pre-gates (72s)
[fast_scan] scored UBF in 71s
[fast_scan] scored jellyjelly in 79s
[fast_scan] scored MEMESTONK in 80s
[fast_scan] scored QI in 80s
[fast_scan] scored SPCX in 81s
[fast_scan] scored ZEC in 81s
[fast_scan] scored qrBTC in 81s
# Market scan 2026-12-06 17:36 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,665 (+5.5% 24h), ETH $1,443 (+6.9% 24h), SOL $62.03 (+9.6% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +10.9% (mcap $1.68B, vol $355.75M), pump-fun +15.4% (mcap $690.67M, vol $123.42M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 55* | SKIP | [QI](https://pump.fun/coin/9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump) | `9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump` | $116.3k | $2.61M | 2.6 d | h24 +9% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 4.5% (+6.6); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [UBF](https://dexscreener.com/solana/2mjyeWKBvU4GeMSty2WgnZr8ixCFSnUtLdHWT3NAe3kq) | `2mjyeWKBvU4GeMSty2WgnZr8ixCFSnUtLdHWT3NAe3kq` | $112.4k | $133.1k | 2.8 h | h24 +202% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 58* | SKIP | [qrBTC](https://pump.fun/coin/DfXxGVgxPz2gLP4cya65bLNRVC2WSBXsGCeRYYiDpump) | `DfXxGVgxPz2gLP4cya65bLNRVC2WSBXsGCeRYYiDpump` | $58.6k | $725.7k | 14.4 h | h24 +654% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 61* | SKIP | [MEMESTONK](https://pump.fun/coin/CqsfiKuJmC3TFFgM4uN3frQ6cphP2TMP5yXUbHpipump) | `CqsfiKuJmC3TFFgM4uN3frQ6cphP2TMP5yXUbHpipump` | $69.1k | $939.4k | 20.6 h | h24 +1193% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $3.57M | $44.61M | 675.8 d | h24 +41% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.0% in 9h (now 144,680) |
| 70* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.60M | $14.11M | 193.4 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #11 not checked (+3); GATES FAILED: authorities, rug-funder link; holders +0.4% in 22h (now 425,537) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.48M | $20.4k | 417.0 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 9h (now 408,980) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [QROLL](https://pump.fun/coin/Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump) | `Acta4Z1rzwyv8ZQxzmqAmjsSGfouJD5Z4EyP1LX8pump` | $48.1k | $517.5k | -10% | +1805% | +1805% | 10.7x | thin liq $48.1k; spike (-10% 1h, +1805% 6h) | not scored |
| [Blip](https://pump.fun/coin/2V1VcRwbu9qpdfApnZ8iMwX8dTjZJK8eRy55jR5Upump) | `2V1VcRwbu9qpdfApnZ8iMwX8dTjZJK8eRy55jR5Upump` | $72.2k | $651.7k | +20% | +1645% | +1645% | 25.3x | churn 25x vol/liq; spike (+20% 1h, +1645% 6h) | not scored |
| [HKR](https://pump.fun/coin/5DLMQuAJdQp4sWvPoNqNqLx8uEjWcFBaTLxLDRCBpump) | `5DLMQuAJdQp4sWvPoNqNqLx8uEjWcFBaTLxLDRCBpump` | $20.9k | $85.5k | +14% | -48% | +2611% | 25.8x | thin liq $20.9k; churn 26x vol/liq | not scored |
| [NYSE](https://pump.fun/coin/FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump) | `FZn8YubMe7q8GKQGB4SKr4gPxYczi2v7asu4sxnWpump` | $23.5k | $136.2k | +328% | +328% | +328% | 3.6x | thin liq $23.5k; spike (+328% 1h, +328% 6h); lopsided buys/sells 4.18; < 1h old | not scored |
| [MINT](https://dexscreener.com/solana/DYHe8XLXtdDoFHYp5zxjjqqthkN85esNettvdeSgKQhy) | `DYHe8XLXtdDoFHYp5zxjjqqthkN85esNettvdeSgKQhy` | $27.0k | $164.2k | +3% | +812% | +570% | 13.1x | thin liq $27.0k; spike (+3% 1h, +812% 6h) | not scored |
| [FIGHT](https://dexscreener.com/solana/HS66XCP3VjP1KCMHH2ZQNyqZBevQtojNAqXncHfGHMMR) | `HS66XCP3VjP1KCMHH2ZQNyqZBevQtojNAqXncHfGHMMR` | $176.3k | $254.8k | +57% | +496% | +496% | 72.0x | churn 72x vol/liq; spike (+57% 1h, +496% 6h) | not scored |

_Timing: total 154s (discovery 71.2s, screen 1.1s, GT prime 0.4s, scoring 81.3s for 7 coins, 7 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 7/137; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
