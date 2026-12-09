# Last scan 2026-12-09T13:59:40Z - mode: helius (box heartbeat stale (6749 min); budget 0/3000)

```
[fast_scan] 111 candidate mints from 10 source tags; 109 with pair data; 22 >= $50,000 liq; 7 pass survivor pre-gates (64s)
[fast_scan] scored UBF in 70s
[fast_scan] scored CASH in 78s
[fast_scan] scored ZEC in 79s
[fast_scan] scored ALM in 79s
[fast_scan] scored VINE in 79s
[fast_scan] scored STRN in 80s
# Market scan 2026-12-09 13:59 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,674 (+4.2% 24h), ETH $1,476 (+1.9% 24h), SOL $62.15 (+3.8% 24h)
- Fear & Greed: 5 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.6% (mcap $1.68B, vol $279.40M), pump-fun +2.1% (mcap $698.07M, vol $108.61M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [STRN](https://dexscreener.com/solana/HyUiN3jjLVwtkx6ga2hCuJJCc6FcTGLai6QamdaDKGgM) | `HyUiN3jjLVwtkx6ga2hCuJJCc6FcTGLai6QamdaDKGgM` | $176.6k | $136.1k | 3.0 h | h24 +102% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [ALM](https://pump.fun/coin/BqAxNGA9h6Aib8ByZTg4tre3v98iH3vijMceF568pump) | `BqAxNGA9h6Aib8ByZTg4tre3v98iH3vijMceF568pump` | $52.6k | $589.9k | 16.4 h | h24 +543% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 67* | SKIP | [UBF](https://pump.fun/coin/DCBmg7rht4Nq97Hk9MLwQojaNxBqMN5VP5unYjFapump) | `DCBmg7rht4Nq97Hk9MLwQojaNxBqMN5VP5unYjFapump` | $686.1k | $107.62M | 2.1 d | h24 -46% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.2) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 51* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.23M | $7.10M | 685.6 d | h24 +6% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 46h (now 345,492) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.10M | $19.4k | 419.9 d | h24 +6% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 12h (now 410,823) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.70M | $104.5k | 466.6 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.1% in 12h (now 1,714,580) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [TWO](https://pump.fun/coin/7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump) | `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump` | $36.0k | $276.3k | +239% | +888% | +888% | 20.8x | thin liq $36.0k; spike (+239% 1h, +888% 6h) | not scored |
| [chomik](https://dexscreener.com/solana/EngayhhahJGPZ4mqbnDQtVRnhjjf1uoEmbpevBVFJdLM) | `EngayhhahJGPZ4mqbnDQtVRnhjjf1uoEmbpevBVFJdLM` | $36.3k | $175.8k | +54% | +109% | +1534% | 3.0x | thin liq $36.3k | not scored |
| [LDR](https://pump.fun/coin/63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump) | `63SErNtBMa4oM2P2QFFu62YTzuNQCtxwBufH5rLHpump` | $29.9k | $193.6k | +2% | +155% | +686% | 24.2x | thin liq $29.9k | not scored |
| [TWO](https://dexscreener.com/solana/AEcxQkkXEU511sfgjKUYAuEyVtA7cymfwayfS6YfsvTQ) | `AEcxQkkXEU511sfgjKUYAuEyVtA7cymfwayfS6YfsvTQ` | $127.5k | $91.9k | +132% | +132% | +132% | 24.4x | spike (+132% 1h, +132% 6h); < 1h old | not scored |
| [ALM](https://pump.fun/coin/BqAxNGA9h6Aib8ByZTg4tre3v98iH3vijMceF568pump) | `BqAxNGA9h6Aib8ByZTg4tre3v98iH3vijMceF568pump` | $52.3k | $582.4k | -37% | -25% | +535% | 57.0x | churn 57x vol/liq | 60 |
| [Pumpball](https://dexscreener.com/solana/BPoGkRkffMWioG33h74XxZ4e1gU5CQkoCVadNDotEBjy) | `BPoGkRkffMWioG33h74XxZ4e1gU5CQkoCVadNDotEBjy` | $17.9k | $72.6k | -38% | +197% | +197% | 30.7x | thin liq $17.9k; churn 31x vol/liq | not scored |

_Timing: total 144s (discovery 63.1s, screen 1.1s, GT prime 0.3s, scoring 79.6s for 6 coins, 6 newly scored). ~30 Helius credits (smart-money discovery 30). HTTP cache hits 6/121; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
