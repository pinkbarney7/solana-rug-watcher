# Last scan 2026-12-04T06:15:25Z - mode: helius (box heartbeat stale (134 min); budget 20/3000)

```
[fast_scan] 118 candidate mints from 9 source tags; 101 with pair data; 16 >= $50,000 liq; 6 pass survivor pre-gates (73s)
[fast_scan] scored CATE in 67s
[fast_scan] scored ZEC in 75s
[fast_scan] scored SPCX in 76s
[fast_scan] scored MTC in 76s
# Market scan 2026-12-04 06:15 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,625 (-8.7% 24h), ETH $1,551 (-1.8% 24h), SOL $66.91 (-0.6% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.4% (mcap $1.80B, vol $627.07M), pump-fun -3.4% (mcap $724.46M, vol $157.19M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $188.0k | $111.5k | 2.0 h | h24 +115% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 51* | SKIP | [CATE](https://pump.fun/coin/Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump) | `Ai66LHZG9MCzg1WKdawwqduVAXpNDUuV8M3uyq5ppump` | $1.66M | $17.76M | 130.6 d | h24 -6% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.5% in 137h (now 441,516) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.97M | $22.2k | 414.6 d | h24 +25% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,612 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.91M | $14.42M | 190.9 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 418,787 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $92.2k | $1.66M | +7% | +1534% | +1534% | 16.9x | spike (+7% 1h, +1534% 6h) | not scored |
| [ELON](https://pump.fun/coin/CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump) | `CtDJbQNBmw2YkBoeEHqAN8ipSxs3zzQXZbfFA5Eppump` | $22.2k | $109.9k | +287% | +287% | +287% | 7.4x | thin liq $22.2k; spike (+287% 1h, +287% 6h); < 1h old | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $21.4k | $103.9k | +221% | +221% | +221% | 6.8x | thin liq $21.4k; spike (+221% 1h, +221% 6h); < 1h old | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $25.9k | $113.4k | -21% | +299% | +299% | 107.1x | thin liq $25.9k; churn 107x vol/liq | not scored |
| [MOOSUZY](https://pump.fun/coin/GzheoRy2WDYmQpGeUmzAueawfJ6JxYuShh6yCaEopump) | `GzheoRy2WDYmQpGeUmzAueawfJ6JxYuShh6yCaEopump` | $12.2k | $35.7k | +206% | +24% | +24% | 35.6x | thin liq $12.2k; churn 36x vol/liq; spike (+206% 1h, +24% 6h) | not scored |
| [SUZY](https://pump.fun/coin/AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump) | `AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump` | $12.8k | $40.2k | +175% | +40% | +40% | 10.2x | thin liq $12.8k; spike (+175% 1h, +40% 6h) | not scored |

_Timing: total 149s (discovery 71.8s, screen 1.1s, GT prime 0.3s, scoring 76.2s for 4 coins, 4 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 4/89; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
