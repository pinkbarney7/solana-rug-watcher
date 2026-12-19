# Last scan 2026-12-19T13:41:22Z - mode: helius (box heartbeat stale (21129 min); budget 30/3000)

```
[fast_scan] 121 candidate mints from 10 source tags; 116 with pair data; 26 >= $50,000 liq; 11 pass survivor pre-gates (73s)
[fast_scan] scored SuperGeorg in 72s
[fast_scan] scored USFF in 81s
[fast_scan] scored DOF in 81s
[fast_scan] scored NOAH in 82s
[fast_scan] scored jellyjelly in 82s
[fast_scan] scored BIRB in 82s
[fast_scan] scored SPEED in 83s
[fast_scan] scored USFF in 83s
[fast_scan] scored CASH in 72s
# Market scan 2026-12-19 13:41 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,162 (+7.5% 24h), ETH $1,558 (+9.4% 24h), SOL $59.97 (+9.5% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +6.8% (mcap $1.75B, vol $275.69M), pump-fun +5.8% (mcap $696.79M, vol $110.15M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 39* | CAUTION | [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $131.6k | $195.9k | 2.8 d | h24 -49% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 50* | SKIP | [SPEED](https://dexscreener.com/solana/8yr5GZSwEhmPBCRxPig6gkN5w3EoqGf9TdwWTA7UAauc) | `8yr5GZSwEhmPBCRxPig6gkN5w3EoqGf9TdwWTA7UAauc` | $80.0k | $400.1k | 14.0 h | h24 +0% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #11 not checked (+3) |
| 53* | SKIP | [SuperGeorg](https://dexscreener.com/solana/85oXn2ySVdGwbSE2r9iyZDdM5xi6SM31rNSQc5pPQZLg) | `85oXn2ySVdGwbSE2r9iyZDdM5xi6SM31rNSQc5pPQZLg` | $142.0k | $109.6k | 2.4 h | h24 +80% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 59* | SKIP | [USFF](https://pump.fun/coin/d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump) | `d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump` | $246.6k | $14.40M | 1.4 d | h24 +59% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 1.7% (+9.9); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [DOF](https://pump.fun/coin/HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump) | `HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump` | $755.9k | $135.38M | 2.8 d | h24 +29% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |
| 67* | SKIP | [USFF](https://pump.fun/coin/4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump) | `4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump` | $700.3k | $116.38M | 1.3 d | h24 +34% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.48M | $70.65M | 688.6 d | h24 -1% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.0% in 6h (now 145,340) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.66M | $24.57M | 329.6 d | h24 +17% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.1% in 6h (now 74,908) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.69M | $104.5k | 476.6 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.1% in 14h (now 1,755,738) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [善绵绵](https://dexscreener.com/solana/nvLeqCsYR9KKdg5EQyEo6cwAWLxqctyzHmZYtYZwk3f) | `nvLeqCsYR9KKdg5EQyEo6cwAWLxqctyzHmZYtYZwk3f` | $16.8k | $48.8k | +717% | +717% | +717% | 17.9x | thin liq $16.8k; spike (+717% 1h, +717% 6h); lopsided buys/sells 3.35; < 1h old | not scored |
| [INUTILITY](https://dexscreener.com/solana/595qbnYgrnwHDSrCN9FbX2u8LQD8BKEaAgeEQfnTUUx8) | `595qbnYgrnwHDSrCN9FbX2u8LQD8BKEaAgeEQfnTUUx8` | $32.3k | $223.0k | +35% | +788% | +788% | 16.2x | thin liq $32.3k; spike (+35% 1h, +788% 6h) | not scored |
| [WHOSRIGHT](https://pump.fun/coin/DVQMnYGWBA4VXFcf8Eswv5dmNvNPo39o4LF1akLLpump) | `DVQMnYGWBA4VXFcf8Eswv5dmNvNPo39o4LF1akLLpump` | $29.5k | $192.4k | +48% | +702% | +702% | 25.0x | thin liq $29.5k; churn 25x vol/liq; spike (+48% 1h, +702% 6h) | not scored |
| [RATTLE](https://pump.fun/coin/AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump) | `AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump` | $41.2k | $363.5k | -11% | +49% | +1419% | 21.6x | thin liq $41.2k | not scored |
| [Santa](https://pump.fun/coin/EKfyQFrUNsqnfjcVtrjxUkyNWKCmr9zo46H2VujVpump) | `EKfyQFrUNsqnfjcVtrjxUkyNWKCmr9zo46H2VujVpump` | $25.6k | $133.2k | +70% | +114% | +439% | 51.5x | thin liq $25.6k; churn 51x vol/liq | not scored |
| [ 豆豆](https://pump.fun/coin/2oCoQPziQKkJ42ivPc8gJBSBzJm9XokeUpLKxXiNpump) | `2oCoQPziQKkJ42ivPc8gJBSBzJm9XokeUpLKxXiNpump` | $14.8k | $54.4k | -4% | -18% | +932% | 21.9x | thin liq $14.8k | not scored |

_Timing: total 217s (discovery 71.4s, screen 1.4s, GT prime 0.4s, scoring 144.0s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 9/175; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
