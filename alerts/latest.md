# Last scan 2026-12-04T06:06:26Z - mode: helius (box heartbeat stale (125 min); budget 20/3000)

```
[fast_scan] 119 candidate mints from 9 source tags; 102 with pair data; 19 >= $50,000 liq; 5 pass survivor pre-gates (73s)
[fast_scan] scored MTC in 67s
[fast_scan] scored SPCX in 75s
[fast_scan] scored ZEC in 76s
[fast_scan] scored CLAUDIA in 78s
# Market scan 2026-12-04 06:06 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,435 (-9.4% 24h), ETH $1,544 (-2.5% 24h), SOL $66.70 (-1.7% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.2% (mcap $1.80B, vol $657.35M), pump-fun -3.0% (mcap $726.80M, vol $157.30M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $183.2k | $108.6k | 1.9 h | h24 +110% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $919.9k | $9.16M | 58.2 d | h24 -5% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders 69,786 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.97M | $22.2k | 414.6 d | h24 +23% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,614 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $5.00M | $14.42M | 190.9 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 418,787 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $93.5k | $1.71M | +15% | +1585% | +1585% | 16.4x | spike (+15% 1h, +1585% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/G3oWm3GDTw6HVzcyV2sGXsuB4NhdD1bZ4cndh7JfTe2w) | `G3oWm3GDTw6HVzcyV2sGXsuB4NhdD1bZ4cndh7JfTe2w` | $214.3k | $582.6k | +35% | +1102% | +1102% | 106.9x | churn 107x vol/liq; spike (+35% 1h, +1102% 6h) | not scored |
| [SUZY](https://pump.fun/coin/AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump) | `AUjM4bZpYBCSzsT4gLJUHfh61PJ4HnJXhCTenc15pump` | $14.8k | $52.5k | +256% | +82% | +82% | 8.1x | thin liq $14.8k; spike (+256% 1h, +82% 6h) | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $26.8k | $121.2k | -24% | +326% | +326% | 103.0x | thin liq $26.8k; churn 103x vol/liq; spike (-24% 1h, +326% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $19.6k | $84.1k | +159% | +159% | +159% | 6.1x | thin liq $19.6k; spike (+159% 1h, +159% 6h); < 1h old | not scored |
| [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $183.2k | $108.6k | +22% | +110% | +110% | 73.5x | churn 73x vol/liq | 53 |

_Timing: total 151s (discovery 71.9s, screen 1.1s, GT prime 0.3s, scoring 77.6s for 4 coins, 4 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 6/94; Helius 429s 60; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
