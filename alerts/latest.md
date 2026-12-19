# Last scan 2026-12-19T23:37:52Z - mode: helius (box heartbeat stale (21727 min); budget 90/3000)

```
[fast_scan] 127 candidate mints from 10 source tags; 124 with pair data; 24 >= $50,000 liq; 11 pass survivor pre-gates (73s)
[fast_scan] scored GEMINI HEL in 69s
[fast_scan] scored 梁杰财 in 77s
[fast_scan] scored Pnut  in 77s
[fast_scan] scored BIRB in 78s
[fast_scan] scored CASH in 78s
# Market scan 2026-12-19 23:37 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,090 (+3.0% 24h), ETH $1,563 (+3.1% 24h), SOL $60.31 (+4.5% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +4.3% (mcap $1.77B, vol $238.59M), pump-fun -3.7% (mcap $655.68M, vol $115.46M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 56* | SKIP | [梁杰财](https://dexscreener.com/solana/9nQP11Z1SP9bDY8FKVw1RMJA1zJ5YufCEaasd84TcKQF) | `9nQP11Z1SP9bDY8FKVw1RMJA1zJ5YufCEaasd84TcKQF` | $191.6k | $116.8k | 3.9 h | h24 +209% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 56* | SKIP | [GEMINI HEL](https://dexscreener.com/solana/4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC) | `4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC` | $209.1k | $240.0k | 7.9 h | h24 +466% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $812.8k | $4.82M | 779.4 d | h24 +67% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 273,422) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.67M | $25.00M | 330.0 d | h24 +18% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 74,876) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.69M | $104.5k | 477.0 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.1% in 10h (now 1,757,518) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [INUTILITY](https://dexscreener.com/solana/EK6tgcfXs5KLwf3pNr9Av6rA2ny7x7qVyUioVKbLzmyM) | `EK6tgcfXs5KLwf3pNr9Av6rA2ny7x7qVyUioVKbLzmyM` | $49.8k | $409.8k | +228% | +4679% | +4679% | 13.5x | thin liq $49.8k; spike (+228% 1h, +4679% 6h) | not scored |
| [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $56.8k | $605.9k | +10% | +1980% | +1980% | 32.9x | churn 33x vol/liq; spike (+10% 1h, +1980% 6h) | not scored |
| [OSTR](https://pump.fun/coin/5kgQQTnQpfTKL1u4dEquQqTosUDMz7wqpKGrjmKWpump) | `5kgQQTnQpfTKL1u4dEquQqTosUDMz7wqpKGrjmKWpump` | $31.1k | $212.4k | +695% | +695% | +695% | 25.7x | thin liq $31.1k; churn 26x vol/liq; spike (+695% 1h, +695% 6h); < 1h old | not scored |
| [SixM](https://pump.fun/coin/HHZ7Mq8rGp8jSeFHqAB7KeC2RY3hzWfjsueGsJ6rpump) | `HHZ7Mq8rGp8jSeFHqAB7KeC2RY3hzWfjsueGsJ6rpump` | $36.5k | $266.3k | +43% | +924% | +924% | 32.6x | thin liq $36.5k; churn 33x vol/liq; spike (+43% 1h, +924% 6h) | not scored |
| [DECLAUDE](https://pump.fun/coin/EAyUeqxTvXLizwAvLt6k65aQv72KvGf8mLYDjVHppump) | `EAyUeqxTvXLizwAvLt6k65aQv72KvGf8mLYDjVHppump` | $33.9k | $258.4k | +328% | +509% | +509% | 20.9x | thin liq $33.9k; spike (+328% 1h, +509% 6h) | not scored |
| [Bella](https://pump.fun/coin/BxhRFAin3NykXQ8PmWsktSnLqBYo4TUKosg7byLspump) | `BxhRFAin3NykXQ8PmWsktSnLqBYo4TUKosg7byLspump` | $26.7k | $129.4k | -1% | +701% | +550% | 16.8x | thin liq $26.7k; spike (-1% 1h, +701% 6h) | not scored |

_Timing: total 151s (discovery 71.5s, screen 1.3s, GT prime 0.4s, scoring 78.2s for 5 coins, 5 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 5/106; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
