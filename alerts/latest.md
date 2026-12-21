# Last scan 2026-12-21T16:57:08Z - mode: helius (box heartbeat stale (24206 min); budget 20/3000)

```
[fast_scan] 107 candidate mints from 10 source tags; 104 with pair data; 22 >= $50,000 liq; 10 pass survivor pre-gates (72s)
[fast_scan] scored CSM in 71s
[fast_scan] scored BANTHROPIC in 80s
[fast_scan] scored SOLC in 81s
[fast_scan] scored Pnut  in 81s
[fast_scan] scored jellyjelly in 81s
[fast_scan] scored SPCX in 81s
[fast_scan] scored MISANTHROPIC in 82s
# Market scan 2026-12-21 16:56 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,369 (-2.9% 24h), ETH $1,487 (-3.7% 24h), SOL $57.76 (-3.8% 24h)
- Fear & Greed: 14 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -3.4% (mcap $1.68B, vol $218.07M), pump-fun -3.6% (mcap $611.87M, vol $97.27M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 49* | CAUTION | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $162.2k | $738.3k | 16.5 h | h24 +271% | #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5); #9 Price momentum WARN (+5) |
| 49* | CAUTION | [MISANTHROPIC](https://pump.fun/coin/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump) | `BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump` | $56.2k | $347.0k | 17.5 h | h24 +412% | #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5); #9 Price momentum WARN (+5) |
| 56* | SKIP | [CSM](https://dexscreener.com/solana/Bsqpk4Wkxb9Ra8KU8Add6GTBZjZ59T3PveqnGN6FsV5R) | `Bsqpk4Wkxb9Ra8KU8Add6GTBZjZ59T3PveqnGN6FsV5R` | $164.4k | $99.8k | 3.2 h | h24 +226% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 59* | SKIP | [BANTHROPIC](https://pump.fun/coin/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump) | `A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump` | $78.8k | $1.38M | 17.7 h | h24 +1579% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.7% (+5.1) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $875.8k | $5.79M | 781.1 d | h24 -33% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 10h (now 273,917) |
| 52* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $2.60M | $23.43M | 690.7 d | h24 +4% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 10h (now 146,524) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.58M | $15.93M | 208.4 d | h24 -2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.7% in 19h (now 451,166) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $61.9k | $742.2k | -11% | +27% | +2841% | 40.0x | churn 40x vol/liq | 49 |
| [Bears](https://pump.fun/coin/ERebgQUsVT8VX9mih6Xw9WRpyJaQb9g9FksPpnSJpump) | `ERebgQUsVT8VX9mih6Xw9WRpyJaQb9g9FksPpnSJpump` | $21.0k | $103.6k | +343% | +343% | +343% | 7.5x | thin liq $21.0k; spike (+343% 1h, +343% 6h); < 1h old | not scored |
| [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $49.9k | $525.2k | -17% | -43% | +1942% | 35.1x | thin liq $49.9k; churn 35x vol/liq | not scored |
| [BANTHROPIC](https://pump.fun/coin/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump) | `A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump` | $78.8k | $1.38M | -21% | -40% | +1579% | 23.3x | none flagged (still high risk) | 59 |
| [CSM](https://dexscreener.com/solana/Bsqpk4Wkxb9Ra8KU8Add6GTBZjZ59T3PveqnGN6FsV5R) | `Bsqpk4Wkxb9Ra8KU8Add6GTBZjZ59T3PveqnGN6FsV5R` | $164.5k | $99.8k | +20% | +226% | +226% | 116.4x | churn 116x vol/liq | 56 |
| [MISANTHROPIC](https://pump.fun/coin/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump) | `BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump` | $56.7k | $372.0k | +25% | -48% | +449% | 68.7x | churn 69x vol/liq | 49 |

_Timing: total 155s (discovery 71.2s, screen 1.1s, GT prime 0.4s, scoring 82.3s for 7 coins, 7 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 7/147; Helius 429s 85; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
