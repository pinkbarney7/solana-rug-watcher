# Last scan 2026-12-06T01:14:19Z - mode: helius (box heartbeat stale (1663 min); budget 30/3000)

```
[fast_scan] 125 candidate mints from 10 source tags; 121 with pair data; 22 >= $50,000 liq; 6 pass survivor pre-gates (73s)
[fast_scan] scored ACT in 72s
[fast_scan] scored QAURA in 80s
[fast_scan] scored EET in 81s
[fast_scan] scored ZEREBRO in 82s
[fast_scan] scored QTC in 82s
[fast_scan] scored QI in 83s
[fast_scan] scored QI in 83s
[fast_scan] scored P=NIS in 83s
# Market scan 2026-12-06 01:14 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $42,951 (-3.7% 24h), ETH $1,331 (-4.6% 24h), SOL $57.28 (+1.2% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +4.4% (mcap $1.58B, vol $488.37M), pump-fun +2.1% (mcap $617.45M, vol $150.94M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 39* | CAUTION | [P=NIS](https://pump.fun/coin/8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump) | `8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump` | $113.9k | $549.5k | 1.0 d | h24 -2% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 53* | SKIP | [EET](https://dexscreener.com/solana/ASneGHA32cJH4qPjbGeW1rSyfJdzxbHkbfkj7xHYznn4) | `ASneGHA32cJH4qPjbGeW1rSyfJdzxbHkbfkj7xHYznn4` | $136.8k | $80.8k | 1.2 h | h24 +84% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [QI](https://pump.fun/coin/9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump) | `9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump` | $106.0k | $2.40M | 1.9 d | h24 -27% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 4.4% (+6.7); #8 Turnover / bot pattern WARN (+4) |
| 57* | SKIP | [QAURA](https://pump.fun/coin/DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump) | `DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump` | $53.9k | $582.0k | 22.6 h | h24 +686% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 64* | SKIP | [QI](https://dexscreener.com/solana/6S1K9drmangp1ZQ3y4dUvNRR9M21TE2diamUSWkgxq1X) | `6S1K9drmangp1ZQ3y4dUvNRR9M21TE2diamUSWkgxq1X` | $154.9k | $359.7k | 11.7 h | h24 +845% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [ACT](https://pump.fun/coin/GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump) | `GJAFwWjJ3vnTsrQVabjBVK2TYB1YtRCQXRDfDgUnpump` | $1.06M | $8.97M | 777.6 d | h24 +16% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.4% in 36h (now 136,776) |
| 56* | SKIP | [ZEREBRO](https://dexscreener.com/solana/8x5VqbHA8D7NkD52uNuS5nnt3PwA8pLD34ymskeSo2Wn) | `8x5VqbHA8D7NkD52uNuS5nnt3PwA8pLD34ymskeSo2Wn` | $2.04M | $23.16M | 771.8 d | h24 +33% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: rug-funder link; holders 183,776 (growth n/a: first sighting) |
| 69* | SKIP | [QTC](https://dexscreener.com/solana/Bn9oW3GVKQdgNJG5w5P53dbuZfUtAehwFAniZYry68T8) | `Bn9oW3GVKQdgNJG5w5P53dbuZfUtAehwFAniZYry68T8` | $1.64M | $21.50M | 55.4 d | h24 +8% | #2 Authorities / extensions FAIL (+40); #3 Liquidity vs market cap WARN (+7); #7 unknown (+3); GATES FAILED: authorities, rug-funder link; holders +25.6% in 43h (now 8,371) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [MEMESTONK](https://pump.fun/coin/CqsfiKuJmC3TFFgM4uN3frQ6cphP2TMP5yXUbHpipump) | `CqsfiKuJmC3TFFgM4uN3frQ6cphP2TMP5yXUbHpipump` | $111.8k | $2.75M | +4% | +3687% | +3687% | 15.0x | liq/mcap 4.1%; spike (+4% 1h, +3687% 6h) | not scored |
| [TENDIES](https://dexscreener.com/solana/7xJyitSgMkx9uM9Wxsc5bukhXaeRah7W4LwkL3nWkbH5) | `7xJyitSgMkx9uM9Wxsc5bukhXaeRah7W4LwkL3nWkbH5` | $32.2k | $254.8k | +132% | +470% | +752% | 8.5x | thin liq $32.2k; spike (+132% 1h, +470% 6h) | not scored |
| [Blep](https://pump.fun/coin/5xpFkGq6bQ7YdBu55UNcqv75XUH3KMA5FqqtMgSupump) | `5xpFkGq6bQ7YdBu55UNcqv75XUH3KMA5FqqtMgSupump` | $29.2k | $172.9k | +87% | -32% | +646% | 51.7x | thin liq $29.2k; churn 52x vol/liq | not scored |
| [QI](https://dexscreener.com/solana/6S1K9drmangp1ZQ3y4dUvNRR9M21TE2diamUSWkgxq1X) | `6S1K9drmangp1ZQ3y4dUvNRR9M21TE2diamUSWkgxq1X` | $154.9k | $359.7k | +16% | +70% | +845% | 111.0x | churn 111x vol/liq | 64 |
| [FEPE](https://dexscreener.com/solana/ECCnNemjboxjtztfA938sjXNuWPfVdezFHXKpj4c6NxN) | `ECCnNemjboxjtztfA938sjXNuWPfVdezFHXKpj4c6NxN` | $135.6k | $253.9k | +19% | +304% | +304% | 209.2x | churn 209x vol/liq; spike (+19% 1h, +304% 6h) | not scored |
| [QAURA](https://pump.fun/coin/DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump) | `DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump` | $54.1k | $586.6k | +9% | -69% | +692% | 77.9x | churn 78x vol/liq | 57 |

_Timing: total 156s (discovery 71.2s, screen 1.4s, GT prime 0.4s, scoring 82.9s for 8 coins, 8 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 8/159; Helius 429s 90; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
