# Last scan 2026-12-12T03:44:47Z - mode: helius (box heartbeat stale (10453 min); budget 20/3000)

```
[fast_scan] 120 candidate mints from 10 source tags; 118 with pair data; 26 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored CALYPSO in 72s
[fast_scan] scored CALYPSO in 80s
[fast_scan] scored CALYPSO in 81s
[fast_scan] scored TWO in 82s
[fast_scan] scored QEPE in 82s
[fast_scan] scored PONKE in 82s
[fast_scan] scored Optimus in 82s
[fast_scan] scored hyUSD in 83s
[fast_scan] scored OPENAI in 72s
# Market scan 2026-12-12 03:44 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,461 (+1.5% 24h), ETH $1,457 (+0.3% 24h), SOL $57.64 (-0.4% 24h)
- Fear & Greed: 7 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.9% (mcap $1.66B, vol $235.67M), pump-fun +1.1% (mcap $682.82M, vol $113.99M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 41* | CAUTION | [QEPE](https://dexscreener.com/solana/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL) | `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL` | $55.2k | $228.1k | 2.2 d | h24 +28% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 50* | SKIP | [TWO](https://pump.fun/coin/7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump) | `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump` | $178.5k | $1.14M | 2.7 d | h24 -19% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [CALYPSO](https://dexscreener.com/solana/CcTAxaMxRAC9h7ubdCacE3k476oJNPKRERcrJYu85zEf) | `CcTAxaMxRAC9h7ubdCacE3k476oJNPKRERcrJYu85zEf` | $167.3k | $168.8k | 4.6 h | h24 +166% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [CALYPSO](https://dexscreener.com/solana/N3q49nHGPHJn1sA2vWGRMjxDaZMAjYKdYg7Bonfb4A8) | `N3q49nHGPHJn1sA2vWGRMjxDaZMAjYKdYg7Bonfb4A8` | $106.5k | $65.0k | 1.5 h | h24 +112% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [CALYPSO](https://pump.fun/coin/FecKHJGmYN5MsvmSxoue8ri4VeJWMCfyiz8jrtgSpump) | `FecKHJGmYN5MsvmSxoue8ri4VeJWMCfyiz8jrtgSpump` | $69.1k | $588.7k | 6.7 h | h24 +544% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 56* | SKIP | [Optimus](https://dexscreener.com/solana/5CZMsvv7t34dJkqKmomq5yExi8q7skFxZ12kjq4Xj31) | `5CZMsvv7t34dJkqKmomq5yExi8q7skFxZ12kjq4Xj31` | $189.8k | $134.6k | 2.5 h | h24 +228% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 67* | SKIP | [OPENAI](https://dexscreener.com/solana/PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF) | `PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF` | $476.0k | $1.79M | 451.9 d | h24 +16% | #2 Authorities / extensions FAIL (+40); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 unknown (+3); GATES FAILED: authorities, rug-funder link; holders 144,678 (growth n/a: first sighting) |
| 68* | SKIP | [hyUSD](https://dexscreener.com/solana/5YMkXAYccHSGnHn9nob9xEvv6Pvka9DZWH7nTbotTu9E) | `5YMkXAYccHSGnHn9nob9xEvv6Pvka9DZWH7nTbotTu9E` | $1.05M | $7.41M | 589.7 d | h24 -14% | #2 Authorities / extensions FAIL (+40); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: authorities, rug-funder link; holders 1,000,000 (growth n/a: first sighting) |
| 71* | SKIP | [PONKE](https://dexscreener.com/solana/5z3EqYQo9HiCEs3R84RCDMu2n7anpDMxRhdK8PSWmrRC) | `5z3EqYQo9HiCEs3R84RCDMu2n7anpDMxRhdK8PSWmrRC` | $933.3k | $8.61M | 1084.1 d | h24 +41% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders 243,128 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [NBR](https://pump.fun/coin/rqgDwbp1yoipKSekUqxYupe7XFLTZkRwRUXwJoSpump) | `rqgDwbp1yoipKSekUqxYupe7XFLTZkRwRUXwJoSpump` | $672.8k | $111.64M | +2% | +14% | +465671% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 428.19 | not scored |
| [PREDICT](https://dexscreener.com/solana/7x7gRqz2khJiixmJHwo5VhrKZ3CRHRfLhY9DXrWg17RS) | `7x7gRqz2khJiixmJHwo5VhrKZ3CRHRfLhY9DXrWg17RS` | $182.8k | $1.13M | +18% | +111% | +2458% | 148.7x | churn 149x vol/liq | not scored |
| [TA](https://dexscreener.com/solana/Hmonn6V5txqdG5sgjQs4nWLRFhqT3oySh1iC4j78urPU) | `Hmonn6V5txqdG5sgjQs4nWLRFhqT3oySh1iC4j78urPU` | $50.5k | $442.9k | -12% | +43% | +1837% | 63.7x | churn 64x vol/liq | not scored |
| [doge64](https://pump.fun/coin/rk7F8kcTm8A1fMjvRJkCfCoxrk9WCgBYsEfYuuGpump) | `rk7F8kcTm8A1fMjvRJkCfCoxrk9WCgBYsEfYuuGpump` | $19.5k | $94.2k | +299% | +299% | +299% | 12.3x | thin liq $19.5k; spike (+299% 1h, +299% 6h); < 1h old | not scored |
| [Calypsius](https://pump.fun/coin/GnMvvqet8JCJKfdx9TqFkCd6HEyAmVBUqcsYsFvgpump) | `GnMvvqet8JCJKfdx9TqFkCd6HEyAmVBUqcsYsFvgpump` | $37.2k | $340.4k | +57% | +569% | +569% | 9.6x | thin liq $37.2k; spike (+57% 1h, +569% 6h); lopsided buys/sells 6.02 | not scored |
| [bnbxrpsolanatronhyperliquidzcashbchchainlinkcardanostellarnearandallstablecoins](https://dexscreener.com/solana/9CGcXbNM1sLHxbZSbNHaDL58MafBrYBySbTCmWWHMi7V) | `9CGcXbNM1sLHxbZSbNHaDL58MafBrYBySbTCmWWHMi7V` | $25.3k | $142.9k | +1% | +549% | +549% | 16.0x | thin liq $25.3k; spike (+1% 1h, +549% 6h) | not scored |

_Timing: total 216s (discovery 71.2s, screen 1.2s, GT prime 0.3s, scoring 143.7s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 10/174; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
