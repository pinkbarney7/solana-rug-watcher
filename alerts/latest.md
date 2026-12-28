# Last scan 2026-12-28T02:34:32Z - mode: helius (box heartbeat stale (33424 min); budget 70/3000)

```
[fast_scan] 101 candidate mints from 10 source tags; 94 with pair data; 23 >= $50,000 liq; 7 pass survivor pre-gates (72s)
[fast_scan] scored SPCX in 66s
[fast_scan] scored TROLL in 74s
[fast_scan] scored pippin in 75s
# Market scan 2026-12-28 02:34 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $48,722 (-0.9% 24h), ETH $1,564 (-0.7% 24h), SOL $59.48 (+0.0% 24h)
- Fear & Greed: 13 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.2% (mcap $1.70B, vol $172.18M), pump-fun +0.6% (mcap $668.50M, vol $83.18M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.45M | $10.57M | 778.3 d | h24 +10% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 183,193) |
| 55* | SKIP | [TROLL](https://dexscreener.com/solana/5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2) | `5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2` | $2.02M | $26.99M | 877.6 d | h24 +22% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 220,481) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.64M | $16.41M | 214.8 d | h24 -1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.6% in 50h (now 460,864) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [∅](https://pump.fun/coin/GWMNRrVvApffoz4uao3sykWKaaTiugvYX9aGinFSpump) | `GWMNRrVvApffoz4uao3sykWKaaTiugvYX9aGinFSpump` | $19.9k | $71.1k | +1778% | +2289% | +2245% | 19.1x | thin liq $19.9k; spike (+1778% 1h, +2289% 6h) | not scored |
| [PCT](https://pump.fun/coin/5kaXfQUep7LDEueG5emg2EwFyD6PaBCh2PRq3vcTpump) | `5kaXfQUep7LDEueG5emg2EwFyD6PaBCh2PRq3vcTpump` | $39.5k | $304.6k | +33% | +1126% | +1126% | 38.4x | thin liq $39.5k; churn 38x vol/liq; spike (+33% 1h, +1126% 6h) | not scored |
| [CLAVICULAR](https://pump.fun/coin/Gz2GAi6dPxRTqCz6AEHJkTS2Ddohp4s4JAKtEgPwpump) | `Gz2GAi6dPxRTqCz6AEHJkTS2Ddohp4s4JAKtEgPwpump` | $59.3k | $792.1k | +54% | +1061% | +1061% | 15.9x | spike (+54% 1h, +1061% 6h) | not scored |
| [RUSHPAD](https://dexscreener.com/solana/F82FiXMAq1xdQcvTexxc63f1727RBUCaYNihf6GBXhmE) | `F82FiXMAq1xdQcvTexxc63f1727RBUCaYNihf6GBXhmE` | $40.0k | $243.9k | -17% | +956% | +869% | 41.1x | thin liq $40.0k; churn 41x vol/liq; spike (-17% 1h, +956% 6h) | not scored |
| [RUSHMINE](https://pump.fun/coin/CPgNjbH6tEYMUVBBKYWm8KJgfJct8A4baGWVLWZvpump) | `CPgNjbH6tEYMUVBBKYWm8KJgfJct8A4baGWVLWZvpump` | $48.0k | $533.0k | +96% | +735% | +735% | 12.3x | thin liq $48.0k; spike (+96% 1h, +735% 6h) | not scored |
| [POTTER](https://pump.fun/coin/F9fuJwk8dTJwKB8FoMrhcunFiHp2wrYeqZnTJuCipump) | `F9fuJwk8dTJwKB8FoMrhcunFiHp2wrYeqZnTJuCipump` | $43.0k | $422.3k | +182% | +610% | +610% | 14.3x | thin liq $43.0k; spike (+182% 1h, +610% 6h); lopsided buys/sells 3.49 | not scored |

_Timing: total 147s (discovery 71.3s, screen 1.1s, GT prime 0.3s, scoring 74.6s for 3 coins, 3 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 3/73; Helius 429s 40; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
