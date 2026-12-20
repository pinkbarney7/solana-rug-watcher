# Last scan 2026-12-20T02:21:39Z - mode: helius (box heartbeat stale (21890 min); budget 100/3000)

```
[fast_scan] 121 candidate mints from 10 source tags; 119 with pair data; 25 >= $50,000 liq; 10 pass survivor pre-gates (72s)
[fast_scan] scored CASH in 77s
[fast_scan] scored Pnut  in 86s
[fast_scan] scored BIRB in 86s
[fast_scan] scored GEMINI HEL in 87s
[fast_scan] scored INSTAR in 87s
[fast_scan] scored UGOS in 87s
[fast_scan] scored GUNGUN in 88s
# Market scan 2026-12-20 02:21 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,698 (-0.7% 24h), ETH $1,555 (-0.5% 24h), SOL $59.75 (+0.1% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.2% (mcap $1.76B, vol $230.59M), pump-fun -6.6% (mcap $649.89M, vol $107.58M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [GUNGUN](https://dexscreener.com/solana/3HMaYxGUaSJ7KzKDHmZGpjVmyzZ4MSJFeydTTAcyiy9k) | `3HMaYxGUaSJ7KzKDHmZGpjVmyzZ4MSJFeydTTAcyiy9k` | $174.0k | $97.4k | 1.4 h | h24 +45% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $123.1k | $476.3k | 7.6 h | h24 +1535% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 59* | SKIP | [UGOS](https://dexscreener.com/solana/9L7KdiwsMpXcYMxvgAh9DCR1sW5cLttdEYJAXpVJoZMJ) | `9L7KdiwsMpXcYMxvgAh9DCR1sW5cLttdEYJAXpVJoZMJ` | $215.1k | $162.3k | 3.5 h | h24 +279% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 64* | SKIP | [GEMINI HEL](https://dexscreener.com/solana/4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC) | `4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC` | $158.8k | $348.5k | 10.6 h | h24 +722% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $889.8k | $5.82M | 779.5 d | h24 +56% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 273,487) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.67M | $25.08M | 330.1 d | h24 +18% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 74,906) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.69M | $104.5k | 477.1 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.0% in 3h (now 1,757,869) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [funny](https://pump.fun/coin/wTrgnR2KqhVbhK8oVF5BDSkScUb7hk5G6u3RmYcpump) | `wTrgnR2KqhVbhK8oVF5BDSkScUb7hk5G6u3RmYcpump` | $47.3k | $532.5k | +1932% | +1932% | +1932% | 5.3x | thin liq $47.3k; spike (+1932% 1h, +1932% 6h); lopsided buys/sells 3.39; < 1h old | not scored |
| [WAVE](https://pump.fun/coin/5V9ATsr78UaZzGxyhvifduHAUuxTmfG3mMLB7ghwpump) | `5V9ATsr78UaZzGxyhvifduHAUuxTmfG3mMLB7ghwpump` | $143.0k | $1.63M | +81% | +2959% | +2959% | 3.3x | spike (+81% 1h, +2959% 6h); lopsided buys/sells 4.31 | not scored |
| [RATTLE](https://pump.fun/coin/AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump) | `AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump` | $27.5k | $156.1k | -31% | -37% | +8274% | 46.1x | thin liq $27.5k; churn 46x vol/liq | not scored |
| [SANTABALLS](https://pump.fun/coin/GwNxtDhjTk8Mzz2mjGccKKf2V2GvC3YVJHRFpiWCpump) | `GwNxtDhjTk8Mzz2mjGccKKf2V2GvC3YVJHRFpiWCpump` | $38.4k | $333.7k | +29% | +714% | +714% | 18.0x | thin liq $38.4k; spike (+29% 1h, +714% 6h) | not scored |
| [DECLAUDE](https://pump.fun/coin/EAyUeqxTvXLizwAvLt6k65aQv72KvGf8mLYDjVHppump) | `EAyUeqxTvXLizwAvLt6k65aQv72KvGf8mLYDjVHppump` | $52.5k | $337.1k | -4% | +695% | +695% | 22.8x | spike (-4% 1h, +695% 6h) | not scored |
| [Claudn't](https://pump.fun/coin/GF3XUJD3cCBjBW48mC9m6sNfYGjBHDaPFG9Ae6yWpump) | `GF3XUJD3cCBjBW48mC9m6sNfYGjBHDaPFG9Ae6yWpump` | $36.6k | $317.8k | +282% | +282% | +282% | 12.1x | thin liq $36.6k; spike (+282% 1h, +282% 6h); lopsided buys/sells 10.77; < 1h old | not scored |

_Timing: total 160s (discovery 71.0s, screen 1.4s, GT prime 0.3s, scoring 87.5s for 7 coins, 7 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 7/138; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
