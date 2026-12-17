# Last scan 2026-12-17T08:54:14Z - mode: helius (box heartbeat stale (17963 min); budget 0/3000)

```
[fast_scan] 122 candidate mints from 9 source tags; 119 with pair data; 25 >= $50,000 liq; 10 pass survivor pre-gates (73s)
[fast_scan] scored NOAH in 71s
[fast_scan] scored USQR in 79s
[fast_scan] scored ASSTRA in 80s
[fast_scan] scored jellyjelly in 80s
[fast_scan] scored Christmas in 81s
[fast_scan] scored swarms in 81s
[fast_scan] scored Punch in 82s
# Market scan 2026-12-17 08:53 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,164 (+1.8% 24h), ETH $1,408 (+1.8% 24h), SOL $56.32 (+1.4% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +5.0% (mcap $1.68B, vol $396.67M), pump-fun +6.8% (mcap $681.52M, vol $153.87M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [Christmas](https://dexscreener.com/solana/2GLjcE2i1KDHcYzse9HCAEGsdZapV1FK6dG5WNfZXJoc) | `2GLjcE2i1KDHcYzse9HCAEGsdZapV1FK6dG5WNfZXJoc` | $128.9k | $75.1k | 1.6 h | h24 +113% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [ASSTRA](https://pump.fun/coin/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump) | `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump` | $107.7k | $886.0k | 13.1 h | h24 +2855% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 63* | SKIP | [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $143.7k | $2.13M | 14.3 h | h24 +9635% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 75* | SKIP | [USQR](https://pump.fun/coin/4DTazmrcRx91mwbXmpAyCEJVpLuPs6Ez9Y7iCW7Bpump) | `4DTazmrcRx91mwbXmpAyCEJVpLuPs6Ez9Y7iCW7Bpump` | $580.5k | $85.06M | 19.8 h | h24 +370790% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Punch](https://pump.fun/coin/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | `NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump` | $284.7k | $992.2k | 315.0 d | h24 -22% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders -0.0% in 18h (now 107,690) |
| 50* | SKIP | [swarms](https://pump.fun/coin/74SBV4zDXxTRgv1pEMoECskKBkZHc2yGPnc7GYVepump) | `74SBV4zDXxTRgv1pEMoECskKBkZHc2yGPnc7GYVepump` | $926.3k | $5.33M | 729.4 d | h24 -10% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders 120,490 (growth n/a: first sighting) |
| 53* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.17M | $67.51M | 686.4 d | h24 +17% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.0% in 6h (now 145,189) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [USQR](https://pump.fun/coin/4DTazmrcRx91mwbXmpAyCEJVpLuPs6Ez9Y7iCW7Bpump) | `4DTazmrcRx91mwbXmpAyCEJVpLuPs6Ez9Y7iCW7Bpump` | $580.5k | $85.07M | +1% | -7% | +370813% | 0.8x | liq/mcap 0.7%; lopsided buys/sells 158.43 | 75 |
| [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $144.9k | $2.23M | -10% | +0% | +10078% | 15.6x | none flagged (still high risk) | 63 |
| [BROK](https://pump.fun/coin/AhEQuwVHmBufqe9kNpsPah7qUEdAx4kETLD4R4R9pump) | `AhEQuwVHmBufqe9kNpsPah7qUEdAx4kETLD4R4R9pump` | $138.6k | $1.12M | -3% | -2% | +7399% | 15.1x | none flagged (still high risk) | not scored |
| [ASSTRA](https://pump.fun/coin/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump) | `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump` | $105.8k | $860.2k | +26% | +19% | +2769% | 23.0x | none flagged (still high risk) | 55 |
| [SI](https://pump.fun/coin/5oyBbwGkf87qaQSNG45VetPkpLNJNTS7QxnJjoZ7pump) | `5oyBbwGkf87qaQSNG45VetPkpLNJNTS7QxnJjoZ7pump` | $18.8k | $97.8k | +319% | +319% | +319% | 1.6x | thin liq $18.8k; spike (+319% 1h, +319% 6h); < 1h old | not scored |
| [TOYS](https://dexscreener.com/solana/Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M) | `Gw4Np728nu3buz8PUyDXVGawCiC6A5XoZvKQDsKzYb1M` | $47.0k | $292.3k | +74% | +537% | +537% | 10.1x | thin liq $47.0k; spike (+74% 1h, +537% 6h) | not scored |

_Timing: total 155s (discovery 71.2s, screen 1.4s, GT prime 0.4s, scoring 82.3s for 7 coins, 7 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 7/143; Helius 429s 85; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
