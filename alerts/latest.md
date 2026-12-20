# Last scan 2026-12-20T14:45:21Z - mode: helius (box heartbeat stale (22634 min); budget 20/3000)

```
[fast_scan] 121 candidate mints from 10 source tags; 118 with pair data; 24 >= $50,000 liq; 11 pass survivor pre-gates (73s)
[fast_scan] scored INSTAR in 71s
[fast_scan] scored Pnut  in 79s
[fast_scan] scored SPCX in 80s
[fast_scan] scored BIRB in 80s
[fast_scan] scored PEPEMAS in 81s
[fast_scan] scored GUNGUN in 81s
[fast_scan] scored CSM in 81s
# Market scan 2026-12-20 14:45 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,253 (-2.2% 24h), ETH $1,528 (-2.1% 24h), SOL $60.08 (-0.3% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -0.8% (mcap $1.75B, vol $226.27M), pump-fun -7.5% (mcap $645.69M, vol $122.57M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [GUNGUN](https://dexscreener.com/solana/CBzR3WMCkKdChVQn7pJKWRXZFJrSCWy7aenpBQrzgrLJ) | `CBzR3WMCkKdChVQn7pJKWRXZFJrSCWy7aenpBQrzgrLJ` | $202.7k | $117.6k | 2.6 h | h24 +76% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [CSM](https://dexscreener.com/solana/Gs8Vv2qjGBNV5tb75ZZA8y8JrtoXrTdbEJaAZmsJfBaP) | `Gs8Vv2qjGBNV5tb75ZZA8y8JrtoXrTdbEJaAZmsJfBaP` | $114.9k | $70.4k | 1.3 h | h24 +117% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $156.4k | $813.1k | 20.0 h | h24 +2691% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 64* | SKIP | [PEPEMAS](https://pump.fun/coin/BWJoHnBQd4d9fiP7jbAa1EeJiyssU6CdmjaqcmmYpump) | `BWJoHnBQd4d9fiP7jbAa1EeJiyssU6CdmjaqcmmYpump` | $55.2k | $682.0k | 2.1 d | h24 +768% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Pnut ](https://pump.fun/coin/2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump) | `2qEHjDLDLbuBgRYvsxhc5D6uDWAivNFZGan56P1tpump` | $967.6k | $6.84M | 780.0 d | h24 +92% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.0% in 6h (now 273,583) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.66M | $24.38M | 330.6 d | h24 -2% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 6h (now 74,917) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.15M | $16.27M | 207.3 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.3% in 21h (now 447,715) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [INSTAR](https://pump.fun/coin/9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump) | `9pxxZhzPLxn8ANm5oYd5zeMMBnW6K6uLWqHTTwGCpump` | $69.4k | $811.5k | +1% | -3% | +2686% | 51.3x | churn 51x vol/liq | 55 |
| [KIN3TIQ](https://dexscreener.com/solana/9r9r5KD6ZzsN3adKoX29eaDv3hKypaTJxnPpQL6qPHpY) | `9r9r5KD6ZzsN3adKoX29eaDv3hKypaTJxnPpQL6qPHpY` | $21.5k | $105.3k | +331% | +331% | +331% | 10.6x | thin liq $21.5k; spike (+331% 1h, +331% 6h); < 1h old | not scored |
| [FASTERMP](https://pump.fun/coin/T9P5KPHPgg27pMrSQ1Vy4GmhqmKRJhgPmYoR2U6pump) | `T9P5KPHPgg27pMrSQ1Vy4GmhqmKRJhgPmYoR2U6pump` | $12.7k | $41.3k | -10% | -45% | +2123% | 21.0x | thin liq $12.7k | not scored |
| [INSTAR](https://dexscreener.com/solana/8j44hMVXVmyT5fgNd1aohY5jKifJ6w4wAPYh62EFofNr) | `8j44hMVXVmyT5fgNd1aohY5jKifJ6w4wAPYh62EFofNr` | $166.5k | $297.5k | +33% | +608% | +608% | 87.6x | churn 88x vol/liq; spike (+33% 1h, +608% 6h) | not scored |
| [PEPEMAS](https://pump.fun/coin/BWJoHnBQd4d9fiP7jbAa1EeJiyssU6CdmjaqcmmYpump) | `BWJoHnBQd4d9fiP7jbAa1EeJiyssU6CdmjaqcmmYpump` | $54.7k | $669.7k | +20% | +193% | +752% | 9.9x | none flagged (still high risk) | 64 |
| [LAMPORT](https://dexscreener.com/solana/D4CzGsZgusVj2K8R1its5H8WWdo9mazbDwBc6qvsmfun) | `D4CzGsZgusVj2K8R1its5H8WWdo9mazbDwBc6qvsmfun` | $72.5k | $862.7k | +5% | -27% | +1071% | 22.4x | none flagged (still high risk) | not scored |

_Timing: total 154s (discovery 71.3s, screen 1.3s, GT prime 0.3s, scoring 81.4s for 7 coins, 7 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 7/138; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
