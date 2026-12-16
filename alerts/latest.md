# Last scan 2026-12-16T22:29:32Z - mode: helius (box heartbeat stale (17338 min); budget 20/3000)

```
[fast_scan] 126 candidate mints from 10 source tags; 124 with pair data; 28 >= $50,000 liq; 14 pass survivor pre-gates (73s)
[fast_scan] scored ULTIMA in 70s
[fast_scan] scored AgenC in 78s
[fast_scan] scored ZEC in 79s
[fast_scan] scored SPCX in 79s
[fast_scan] scored NOAH in 79s
[fast_scan] scored jellyjelly in 80s
# Market scan 2026-12-16 22:29 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $43,985 (-2.9% 24h), ETH $1,350 (-3.9% 24h), SOL $54.23 (-2.6% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.7% (mcap $1.60B, vol $421.93M), pump-fun +2.1% (mcap $656.74M, vol $156.42M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [NOAH](https://dexscreener.com/solana/GAQvU8LTyv4rVFxTFH5n54j7pi1Ut3nu841SqXyadhpb) | `GAQvU8LTyv4rVFxTFH5n54j7pi1Ut3nu841SqXyadhpb` | $149.3k | $113.1k | 2.8 h | h24 +90% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 64* | SKIP | [AgenC](https://dexscreener.com/solana/Bjt7yMmNatevfY6hNvdKYruJAyK5uDdwC8zNRwpapr4D) | `Bjt7yMmNatevfY6hNvdKYruJAyK5uDdwC8zNRwpapr4D` | $190.5k | $1.00M | 9.0 h | h24 +2481% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5) |
| 70* | SKIP | [ULTIMA](https://pump.fun/coin/duqfKmP4vgnFBupCvC4igcVDqeXQBte9tGG3nfepump) | `duqfKmP4vgnFBupCvC4igcVDqeXQBte9tGG3nfepump` | $160.7k | $6.71M | 18.5 h | h24 +28651% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 2.4% (+9.1) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.13M | $67.01M | 686.0 d | h24 +17% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.1% in 8h (now 145,129) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.48M | $15.36M | 203.6 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.6% in 38h (now 442,667) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $9.37M | $15.7k | 427.2 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.3% in 38h (now 415,842) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $145.3k | $2.44M | +1% | +11050% | +11050% | 13.4x | spike (+1% 1h, +11050% 6h) | not scored |
| [ULTIMA](https://pump.fun/coin/duqfKmP4vgnFBupCvC4igcVDqeXQBte9tGG3nfepump) | `duqfKmP4vgnFBupCvC4igcVDqeXQBte9tGG3nfepump` | $160.7k | $6.71M | +2% | +12% | +28651% | 4.8x | liq/mcap 2.4%; lopsided buys/sells 17.89 | 70 |
| [BROKBTC](https://pump.fun/coin/FipaxjcrHW4JAXmVua6coN8F9qfNsTCBDoGNRTCepump) | `FipaxjcrHW4JAXmVua6coN8F9qfNsTCBDoGNRTCepump` | $60.2k | $884.5k | +1083% | +1083% | +1083% | 16.3x | spike (+1083% 1h, +1083% 6h); lopsided buys/sells 3.19; < 1h old | not scored |
| [BROK](https://pump.fun/coin/AhEQuwVHmBufqe9kNpsPah7qUEdAx4kETLD4R4R9pump) | `AhEQuwVHmBufqe9kNpsPah7qUEdAx4kETLD4R4R9pump` | $126.4k | $913.8k | -4% | -53% | +5200% | 14.5x | none flagged (still high risk) | not scored |
| [AgenC](https://dexscreener.com/solana/Bjt7yMmNatevfY6hNvdKYruJAyK5uDdwC8zNRwpapr4D) | `Bjt7yMmNatevfY6hNvdKYruJAyK5uDdwC8zNRwpapr4D` | $190.5k | $1.00M | +5% | +133% | +2481% | 73.5x | churn 73x vol/liq | 64 |
| [ASSTRA](https://pump.fun/coin/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump) | `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump` | $53.4k | $254.0k | +29% | +747% | +747% | 12.5x | spike (+29% 1h, +747% 6h) | not scored |

_Timing: total 153s (discovery 71.5s, screen 1.4s, GT prime 0.4s, scoring 79.6s for 6 coins, 6 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/122; Helius 429s 75; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
