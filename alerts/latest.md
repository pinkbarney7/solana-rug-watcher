# Last scan 2026-12-21T07:15:56Z - mode: helius (box heartbeat stale (23625 min); budget 0/3000)

```
[fast_scan] 122 candidate mints from 9 source tags; 119 with pair data; 24 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored INSTAR in 72s
[fast_scan] scored NoahAI in 79s
[fast_scan] scored Cheese in 79s
[fast_scan] scored MISANTHROPIC in 80s
[fast_scan] scored Pnut  in 80s
[fast_scan] scored CASH in 81s
[fast_scan] scored jellyjelly in 81s
# Market scan 2026-12-21 07:15 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,819 (-1.3% 24h), ETH $1,518 (-1.6% 24h), SOL $59.16 (-0.5% 24h)
- Fear & Greed: 14 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.5% (mcap $1.72B, vol $233.20M), pump-fun -1.2% (mcap $633.67M, vol $102.76M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $121.9k | $717.9k | 1.5 d | h24 -22% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $128.6k | $730.4k | 1.0 d | h24 +2740% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [NoahAI](https://dexscreener.com/solana/9JcW3NPQHd51KQhEf3RapkiLQ8aCY4UFbyfpPm1if7Er) | `9JcW3NPQHd51KQhEf3RapkiLQ8aCY4UFbyfpPm1if7Er` | $175.7k | $104.6k | 3.2 h | h24 +182% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [MISANTHROPIC](https://pump.fun/coin/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump) | `BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump` | $89.5k | $940.3k | 7.8 h | h24 +1288% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $977.8k | $7.06M | 780.7 d | h24 +31% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 6h (now 273,870) |
| 52* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $2.79M | $26.71M | 690.3 d | h24 +3% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.1% in 6h (now 146,451) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.69M | $104.5k | 478.3 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.0% in 6h (now 1,761,367) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $48.9k | $494.2k | -18% | +697% | +1858% | 28.0x | thin liq $48.9k; churn 28x vol/liq; spike (-18% 1h, +697% 6h) | not scored |
| [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $58.6k | $730.4k | -4% | +174% | +2740% | 22.1x | none flagged (still high risk) | 53 |
| [MISANTHROPIC](https://pump.fun/coin/BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump) | `BRCgfoHZxkqcayiL9BBCmPZp7sGCYRWJMBg5xKehpump` | $89.0k | $944.2k | +23% | +87% | +1294% | 27.4x | churn 27x vol/liq | 60 |
| [SLOP](https://pump.fun/coin/H5RXFYMdwYTjkCkv2MgUnB7jQEuZWsSJuqofRdJBpump) | `H5RXFYMdwYTjkCkv2MgUnB7jQEuZWsSJuqofRdJBpump` | $20.7k | $98.1k | +136% | +298% | +298% | 23.9x | thin liq $20.7k; spike (+136% 1h, +298% 6h) | not scored |
| [SantaMusk](https://dexscreener.com/solana/2zfdrTkuCtfWkTAjhnaK1kPYGL3QMGczXYq8pQEEo7Up) | `2zfdrTkuCtfWkTAjhnaK1kPYGL3QMGczXYq8pQEEo7Up` | $190.5k | $235.8k | +28% | +342% | +342% | 66.5x | churn 67x vol/liq; spike (+28% 1h, +342% 6h) | not scored |
| [NoahAI](https://dexscreener.com/solana/9JcW3NPQHd51KQhEf3RapkiLQ8aCY4UFbyfpPm1if7Er) | `9JcW3NPQHd51KQhEf3RapkiLQ8aCY4UFbyfpPm1if7Er` | $176.0k | $104.9k | +19% | +182% | +182% | 103.4x | churn 103x vol/liq | 53 |

_Timing: total 154s (discovery 70.9s, screen 1.3s, GT prime 0.3s, scoring 81.0s for 7 coins, 7 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 7/143; Helius 429s 80; DEX Screener ok._
_Source gaps: takeovers: empty_

_Full reports: out/<mint>.md (+ .json)_
```
