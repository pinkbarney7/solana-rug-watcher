# Last scan 2026-12-19T07:48:44Z - mode: helius (box heartbeat stale (20778 min); budget 0/3000)

```
[fast_scan] 128 candidate mints from 11 source tags; 125 with pair data; 30 >= $50,000 liq; 13 pass survivor pre-gates (64s)
[fast_scan] scored USFF in 72s
[fast_scan] scored DOF in 81s
[fast_scan] scored USFF in 81s
[fast_scan] scored NOAH in 82s
[fast_scan] scored jellyjelly in 82s
[fast_scan] scored SPCX in 82s
[fast_scan] scored BIRB in 83s
[fast_scan] scored P27 in 83s
# Market scan 2026-12-19 07:48 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,097 (+5.2% 24h), ETH $1,569 (+9.8% 24h), SOL $60.26 (+8.3% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +4.8% (mcap $1.76B, vol $280.81M), pump-fun +6.0% (mcap $702.76M, vol $117.53M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 39* | CAUTION | [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $135.1k | $217.2k | 2.6 d | h24 -46% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 59* | SKIP | [USFF](https://pump.fun/coin/d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump) | `d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump` | $239.7k | $13.54M | 1.2 d | h24 +51% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 1.8% (+9.9); #8 Turnover / bot pattern WARN (+4) |
| 62* | SKIP | [P27](https://pump.fun/coin/FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump) | `FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump` | $267.8k | $16.84M | 1.3 d | h24 +42% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 1.6% (+10.1); #7 Insiders / bundles / LP lock WARN (+5) |
| 67* | SKIP | [DOF](https://pump.fun/coin/HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump) | `HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump` | $745.1k | $130.86M | 2.6 d | h24 +28% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |
| 67* | SKIP | [USFF](https://pump.fun/coin/4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump) | `4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump` | $689.7k | $112.29M | 1.1 d | h24 +30% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.56M | $72.92M | 688.3 d | h24 +8% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.1% in 23h (now 145,306) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.63M | $23.10M | 329.3 d | h24 +8% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 117h (now 74,810) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.57M | $16.41M | 206.0 d | h24 +4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 6h (now 445,625) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [RATTLE](https://pump.fun/coin/AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump) | `AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump` | $29.8k | $198.5k | -2% | +1503% | +730% | 16.5x | thin liq $29.8k; spike (-2% 1h, +1503% 6h) | not scored |
| [SCLAUDE](https://pump.fun/coin/6gJUpPPrkkWNgaTyb83rV3Bfcgfd3iGfxd2cLS4spump) | `6gJUpPPrkkWNgaTyb83rV3Bfcgfd3iGfxd2cLS4spump` | $26.3k | $161.6k | -16% | +551% | +551% | 22.1x | thin liq $26.3k; spike (-16% 1h, +551% 6h) | not scored |
| [BAWK](https://pump.fun/coin/8J1rJYZN5S3zhFqm19mMY3pB7gW3CjJ3CM6VxczGpump) | `8J1rJYZN5S3zhFqm19mMY3pB7gW3CjJ3CM6VxczGpump` | $36.4k | $277.0k | +39% | +49% | +1074% | 28.8x | thin liq $36.4k; churn 29x vol/liq | not scored |
| [GEMINI HEL](https://dexscreener.com/solana/HeW9KMwjYW5P7rkSbRdtCaD6B8tko8FUWNEcQMqdKMJf) | `HeW9KMwjYW5P7rkSbRdtCaD6B8tko8FUWNEcQMqdKMJf` | $154.3k | $186.1k | +38% | +344% | +344% | 65.8x | churn 66x vol/liq; spike (+38% 1h, +344% 6h); lopsided buys/sells 3.04 | not scored |
| [USWR](https://dexscreener.com/solana/7RA65CRwy87J394aZkocCKcVww5rzUrHGSidGbZDYNw5) | `7RA65CRwy87J394aZkocCKcVww5rzUrHGSidGbZDYNw5` | $116.8k | $69.1k | +82% | +82% | +82% | 55.0x | churn 55x vol/liq; < 1h old | not scored |
| [Santa](https://pump.fun/coin/EKfyQFrUNsqnfjcVtrjxUkyNWKCmr9zo46H2VujVpump) | `EKfyQFrUNsqnfjcVtrjxUkyNWKCmr9zo46H2VujVpump` | $16.0k | $55.4k | -31% | +124% | +124% | 72.7x | thin liq $16.0k; churn 73x vol/liq | not scored |

_Timing: total 147s (discovery 62.9s, screen 1.3s, GT prime 0.3s, scoring 82.9s for 8 coins, 8 newly scored). ~30 Helius credits (smart-money discovery 30). HTTP cache hits 9/159; Helius 429s 85; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
