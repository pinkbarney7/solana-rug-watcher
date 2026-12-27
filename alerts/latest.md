# Last scan 2026-12-27T14:47:05Z - mode: helius (box heartbeat stale (32716 min); budget 20/3000)

```
[fast_scan] 107 candidate mints from 9 source tags; 99 with pair data; 21 >= $50,000 liq; 7 pass survivor pre-gates (73s)
[fast_scan] scored Hedwig in 70s
[fast_scan] scored FCR in 78s
[fast_scan] scored $1 in 78s
[fast_scan] scored OLANO in 79s
[fast_scan] scored ZEC in 79s
[fast_scan] scored pippin in 79s
# Market scan 2026-12-27 14:46 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,945 (+1.1% 24h), ETH $1,597 (+1.3% 24h), SOL $60.60 (+0.7% 24h)
- Fear & Greed: 16 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.0% (mcap $1.74B, vol $161.12M), pump-fun +1.6% (mcap $679.67M, vol $85.15M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [OLANO](https://dexscreener.com/solana/3zY7aStHxT3t3CJoCqxZC2s34LzSSAEaY3wrD32dXRqM) | `3zY7aStHxT3t3CJoCqxZC2s34LzSSAEaY3wrD32dXRqM` | $165.9k | $127.7k | 3.2 h | h24 +90% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [FCR](https://pump.fun/coin/RZDqcYLUczpgmwdespxtXr4RcpS3zddMFHh1dQkpump) | `RZDqcYLUczpgmwdespxtXr4RcpS3zddMFHh1dQkpump` | $991.8k | $228.69M | 2.9 d | h24 -3% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.4% (+11.5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [Hedwig](https://pump.fun/coin/Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump) | `Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump` | $177.9k | $645.9k | 20.8 h | h24 +2578% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [$1](https://pump.fun/coin/GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump) | `GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump` | $351.0k | $1.31M | 763.1 d | h24 +95% | #7 Insiders / bundles / LP lock FAIL (+14); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +0.2% in 7h (now 201,922) |
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.70M | $12.31M | 777.8 d | h24 +27% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.3% in 523h (now 183,082) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.79M | $20.1k | 437.9 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 17h (now 454,082) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Hedwig](https://pump.fun/coin/Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump) | `Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump` | $58.2k | $649.4k | +53% | +272% | +2593% | 28.0x | churn 28x vol/liq | 60 |
| [TESTNET](https://pump.fun/coin/DSenzxKkwWvsV1AFCmTuLVs6M5oiv1KUBkfvrmogpump) | `DSenzxKkwWvsV1AFCmTuLVs6M5oiv1KUBkfvrmogpump` | $24.6k | $134.1k | +66% | +69% | +458% | 21.0x | thin liq $24.6k; spike (+66% 1h, +69% 6h) | not scored |
| [GenZ](https://pump.fun/coin/BmCQNYLzEchs5KEdeT7eEe3gYEqoBAx3N5LmGvGYpump) | `BmCQNYLzEchs5KEdeT7eEe3gYEqoBAx3N5LmGvGYpump` | $14.5k | $53.4k | +111% | +111% | +111% | 9.6x | thin liq $14.5k; spike (+111% 1h, +111% 6h); < 1h old | not scored |
| [UASF](https://dexscreener.com/solana/BxTE4rUXAZa57ku6Kid4MYAh1YpgSyRZGoTiQsEsuasf) | `BxTE4rUXAZa57ku6Kid4MYAh1YpgSyRZGoTiQsEsuasf` | $15.0k | $50.1k | +112% | +112% | +112% | 6.5x | thin liq $15.0k; spike (+112% 1h, +112% 6h); < 1h old | not scored |
| [POPCZ](https://dexscreener.com/solana/DfuNckwSLMT82inM9svxeMNMNbJenvBLSf8zGPgyabH) | `DfuNckwSLMT82inM9svxeMNMNbJenvBLSf8zGPgyabH` | $108.6k | $62.7k | +79% | +79% | +79% | 51.3x | churn 51x vol/liq; < 1h old | not scored |
| [OLANO](https://dexscreener.com/solana/3zY7aStHxT3t3CJoCqxZC2s34LzSSAEaY3wrD32dXRqM) | `3zY7aStHxT3t3CJoCqxZC2s34LzSSAEaY3wrD32dXRqM` | $166.3k | $128.2k | +18% | +91% | +91% | 67.4x | churn 67x vol/liq | 53 |

_Timing: total 152s (discovery 71.4s, screen 1.2s, GT prime 0.5s, scoring 79.4s for 6 coins, 6 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/121; Helius 429s 75; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
