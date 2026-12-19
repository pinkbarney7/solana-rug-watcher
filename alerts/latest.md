# Last scan 2026-12-19T17:55:26Z - mode: helius (box heartbeat stale (21384 min); budget 40/3000)

```
[fast_scan] 115 candidate mints from 11 source tags; 112 with pair data; 23 >= $50,000 liq; 12 pass survivor pre-gates (72s)
[fast_scan] scored 梁杰财 in 71s
[fast_scan] scored jellyjelly in 79s
[fast_scan] scored SPCX in 80s
[fast_scan] scored GEMINI HEL in 80s
[fast_scan] scored USFF in 81s
[fast_scan] scored BIRB in 81s
[fast_scan] scored WHOSRIGHT in 81s
# Market scan 2026-12-19 17:55 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,827 (+2.5% 24h), ETH $1,543 (+3.1% 24h), SOL $59.41 (+3.6% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +4.8% (mcap $1.76B, vol $244.19M), pump-fun +0.7% (mcap $689.42M, vol $102.89M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [WHOSRIGHT](https://dexscreener.com/solana/13vYSsqAFSREBy1kfi9Xub2bnSwmNgieq6cuq8Erqs7A) | `13vYSsqAFSREBy1kfi9Xub2bnSwmNgieq6cuq8Erqs7A` | $97.7k | $56.2k | 1.1 h | h24 +65% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [梁杰财](https://dexscreener.com/solana/6TWSwrt6fcxAHu3evys2c9VHDxddEdxrr5zkxeL75jBy) | `6TWSwrt6fcxAHu3evys2c9VHDxddEdxrr5zkxeL75jBy` | $149.6k | $88.0k | 2.1 h | h24 +131% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [GEMINI HEL](https://dexscreener.com/solana/4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC) | `4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC` | $149.4k | $146.9k | 2.1 h | h24 +247% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 67* | SKIP | [USFF](https://pump.fun/coin/4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump) | `4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump` | $705.3k | $118.96M | 1.5 d | h24 +24% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.66M | $24.64M | 329.8 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.1% in 4h (now 74,863) |
| 59* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.31M | $65.91M | 688.8 d | h24 -11% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 145,352) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.53M | $16.36M | 206.4 d | h24 +4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 10h (now 446,178) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [RATTLE](https://pump.fun/coin/AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump) | `AGaMrsHMrdAJ6ZdFLQirUtFidMzAL8qufVfaDqnTpump` | $32.8k | $230.3k | -23% | +24% | +862% | 32.4x | thin liq $32.8k; churn 32x vol/liq | not scored |
| [WHOSRIGHT](https://pump.fun/coin/DVQMnYGWBA4VXFcf8Eswv5dmNvNPo39o4LF1akLLpump) | `DVQMnYGWBA4VXFcf8Eswv5dmNvNPo39o4LF1akLLpump` | $31.8k | $216.5k | +43% | +16% | +802% | 29.4x | thin liq $31.8k; churn 29x vol/liq | not scored |
| [GEMINI HEL](https://dexscreener.com/solana/4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC) | `4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC` | $149.4k | $146.9k | +33% | +247% | +247% | 44.0x | churn 44x vol/liq | 56 |
| [PIKACHU](https://pump.fun/coin/JCXE5MVxvJHbw6pUFdibYEqQ6J6sp7UbkcdHx9rPpump) | `JCXE5MVxvJHbw6pUFdibYEqQ6J6sp7UbkcdHx9rPpump` | $16.1k | $65.5k | +74% | +160% | +160% | 15.4x | thin liq $16.1k | not scored |
| [梁杰财](https://dexscreener.com/solana/6TWSwrt6fcxAHu3evys2c9VHDxddEdxrr5zkxeL75jBy) | `6TWSwrt6fcxAHu3evys2c9VHDxddEdxrr5zkxeL75jBy` | $149.9k | $88.1k | +20% | +131% | +131% | 91.5x | churn 91x vol/liq | 53 |
| [Banthropic](https://dexscreener.com/solana/2W7mzxUnYwUqdi5fFVArAi5WpwKPVqTc956xQnkgnWq3) | `2W7mzxUnYwUqdi5fFVArAi5WpwKPVqTc956xQnkgnWq3` | $12.5k | $35.9k | -48% | +47% | +47% | 66.9x | thin liq $12.5k; churn 67x vol/liq | not scored |

_Timing: total 154s (discovery 71.3s, screen 1.1s, GT prime 0.3s, scoring 81.3s for 7 coins, 7 newly scored). ~30 Helius credits (smart-money discovery 20). HTTP cache hits 7/139; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
