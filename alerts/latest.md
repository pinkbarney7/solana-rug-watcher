# Last scan 2026-12-19T20:46:03Z - mode: helius (box heartbeat stale (21555 min); budget 70/3000)

```
[fast_scan] 122 candidate mints from 10 source tags; 120 with pair data; 23 >= $50,000 liq; 11 pass survivor pre-gates (80s)
[fast_scan] scored BIRB in 67s
[fast_scan] scored ZEC in 75s
[fast_scan] scored GEN in 76s
[fast_scan] scored Pnut  in 76s
# Market scan 2026-12-19 20:46 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,985 (+3.2% 24h), ETH $1,547 (+3.5% 24h), SOL $59.84 (+4.4% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +4.4% (mcap $1.76B, vol $245.08M), pump-fun -4.1% (mcap $650.53M, vol $103.20M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [GEN](https://dexscreener.com/solana/BY79DF8mCXVv2Ftga4AdbXMW9bd8VWTGUvBQ9e8HDEJk) | `BY79DF8mCXVv2Ftga4AdbXMW9bd8VWTGUvBQ9e8HDEJk` | $181.7k | $139.6k | 3.6 h | h24 +109% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $739.0k | $4.01M | 779.3 d | h24 -38% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.3% in 45h (now 273,396) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.66M | $24.71M | 329.9 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 3h (now 74,876) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.04M | $16.6k | 430.2 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 19h (now 417,213) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [PUMPTRACK](https://pump.fun/coin/4nmmAXjMDx3eVZsSAnVpdjeN9U3FFZDG7DhSy6ejpump) | `4nmmAXjMDx3eVZsSAnVpdjeN9U3FFZDG7DhSy6ejpump` | $82.9k | $1.58M | +9% | +5924% | +5924% | 10.2x | spike (+9% 1h, +5924% 6h); lopsided buys/sells 4.47 | not scored |
| [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $50.3k | $507.3k | +105% | +1642% | +1642% | 21.7x | spike (+105% 1h, +1642% 6h) | not scored |
| [Bella](https://pump.fun/coin/BxhRFAin3NykXQ8PmWsktSnLqBYo4TUKosg7byLspump) | `BxhRFAin3NykXQ8PmWsktSnLqBYo4TUKosg7byLspump` | $29.1k | $156.8k | -26% | +968% | +635% | 11.9x | thin liq $29.1k; spike (-26% 1h, +968% 6h) | not scored |
| [GEMINI HEL](https://dexscreener.com/solana/4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC) | `4EaAQNk8PJxP3YYbFYxPkMgQas6W2uGMAHAmzNb8JbcC` | $204.1k | $232.2k | +9% | +448% | +448% | 59.6x | churn 60x vol/liq; spike (+9% 1h, +448% 6h) | not scored |
| [LAMPORT](https://dexscreener.com/solana/D4CzGsZgusVj2K8R1its5H8WWdo9mazbDwBc6qvsmfun) | `D4CzGsZgusVj2K8R1its5H8WWdo9mazbDwBc6qvsmfun` | $47.6k | $330.7k | +70% | +350% | +455% | 4.0x | thin liq $47.6k; spike (+70% 1h, +350% 6h) | not scored |
| [SixM](https://pump.fun/coin/HHZ7Mq8rGp8jSeFHqAB7KeC2RY3hzWfjsueGsJ6rpump) | `HHZ7Mq8rGp8jSeFHqAB7KeC2RY3hzWfjsueGsJ6rpump` | $24.7k | $130.9k | -11% | +403% | +403% | 32.5x | thin liq $24.7k; churn 33x vol/liq; spike (-11% 1h, +403% 6h) | not scored |

_Timing: total 157s (discovery 78.9s, screen 1.3s, GT prime 0.3s, scoring 76.0s for 4 coins, 4 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 4/90; Helius 429s 50; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
