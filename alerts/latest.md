# Last scan 2026-12-06T08:57:20Z - mode: helius (box heartbeat stale (2126 min); budget 0/3000)

```
[fast_scan] 112 candidate mints from 9 source tags; 108 with pair data; 21 >= $50,000 liq; 7 pass survivor pre-gates (64s)
[fast_scan] scored MEMESTONK in 71s
[fast_scan] scored jellyjelly in 79s
[fast_scan] scored QI in 80s
[fast_scan] scored QTC in 80s
[fast_scan] scored ZEC in 81s
[fast_scan] scored QRL in 81s
[fast_scan] scored BIRB in 81s
# Market scan 2026-12-06 08:57 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $43,993 (-2.6% 24h), ETH $1,399 (-0.8% 24h), SOL $58.96 (+2.2% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.7% (mcap $1.60B, vol $453.00M), pump-fun +4.0% (mcap $648.59M, vol $148.31M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [QTC](https://dexscreener.com/solana/5jEgv8XqfcgsY7a4iCbiExXbEptsB4MS9bMGVo7ECvJj) | `5jEgv8XqfcgsY7a4iCbiExXbEptsB4MS9bMGVo7ECvJj` | $149.3k | $89.5k | 3.0 h | h24 +175% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [QRL](https://dexscreener.com/solana/2TAmaENmctAromyqkHygynoQGCp4oF8Mo3newSprcPN2) | `2TAmaENmctAromyqkHygynoQGCp4oF8Mo3newSprcPN2` | $148.8k | $87.3k | 2.2 h | h24 +137% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [QI](https://pump.fun/coin/9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump) | `9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump` | $103.4k | $2.20M | 2.3 d | h24 -35% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 4.7% (+6.4); #8 Turnover / bot pattern WARN (+4) |
| 68* | SKIP | [MEMESTONK](https://pump.fun/coin/CqsfiKuJmC3TFFgM4uN3frQ6cphP2TMP5yXUbHpipump) | `CqsfiKuJmC3TFFgM4uN3frQ6cphP2TMP5yXUbHpipump` | $118.3k | $2.92M | 11.9 h | h24 +3923% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 4.0% (+7.1) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $3.21M | $37.95M | 675.4 d | h24 +24% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders -0.1% in 508h (now 144,653) |
| 50* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.45M | $14.20M | 316.4 d | h24 +6% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3); GATES FAILED: rug-funder link; holders -0.0% in 21h (now 75,129) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.16M | $20.0k | 416.7 d | h24 -2% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +1.6% in 44h (now 409,470) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [HKR](https://pump.fun/coin/5DLMQuAJdQp4sWvPoNqNqLx8uEjWcFBaTLxLDRCBpump) | `5DLMQuAJdQp4sWvPoNqNqLx8uEjWcFBaTLxLDRCBpump` | $30.8k | $192.9k | +16% | +103% | +5582% | 13.1x | thin liq $30.8k | not scored |
| [MEMESTONK](https://pump.fun/coin/CqsfiKuJmC3TFFgM4uN3frQ6cphP2TMP5yXUbHpipump) | `CqsfiKuJmC3TFFgM4uN3frQ6cphP2TMP5yXUbHpipump` | $118.3k | $2.92M | +2% | +7% | +3923% | 19.9x | liq/mcap 4.0% | 68 |
| [qrBTC](https://pump.fun/coin/DfXxGVgxPz2gLP4cya65bLNRVC2WSBXsGCeRYYiDpump) | `DfXxGVgxPz2gLP4cya65bLNRVC2WSBXsGCeRYYiDpump` | $57.7k | $754.7k | +5% | +685% | +685% | 19.7x | spike (+5% 1h, +685% 6h) | not scored |
| [PMC](https://pump.fun/coin/GviMXQYgpdkTZJix1WDUxyhx8z8BoTMGfwWMis27pump) | `GviMXQYgpdkTZJix1WDUxyhx8z8BoTMGfwWMis27pump` | $53.6k | $640.5k | +26% | +606% | +606% | 26.9x | churn 27x vol/liq; spike (+26% 1h, +606% 6h) | not scored |
| [QXM](https://pump.fun/coin/HwmurLFF9M1YxjMKQPKpnQirvVKTZxgoh9Pdo7H9pump) | `HwmurLFF9M1YxjMKQPKpnQirvVKTZxgoh9Pdo7H9pump` | $39.2k | $340.3k | -9% | +47% | +967% | 24.2x | thin liq $39.2k | not scored |
| [SCUM](https://pump.fun/coin/F72YwaKcrHrmB8QUhqYbHS7hFHMFeHnpq1sKtmBMpump) | `F72YwaKcrHrmB8QUhqYbHS7hFHMFeHnpq1sKtmBMpump` | $15.2k | $61.3k | +150% | +150% | +150% | 7.7x | thin liq $15.2k; spike (+150% 1h, +150% 6h); < 1h old | not scored |

_Timing: total 146s (discovery 63.1s, screen 1.2s, GT prime 0.3s, scoring 81.3s for 7 coins, 7 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 7/137; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
