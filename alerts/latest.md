# Last scan 2026-12-04T06:01:21Z - mode: helius (box heartbeat stale (120 min); budget 20/3000)

```
[fast_scan] 118 candidate mints from 9 source tags; 101 with pair data; 18 >= $50,000 liq; 5 pass survivor pre-gates (73s)
[fast_scan] scored Warren in 70s
[fast_scan] scored SPCX in 76s
[fast_scan] scored MTC in 77s
[fast_scan] scored ZEC in 77s
[fast_scan] scored CLAUDIA in 79s
# Market scan 2026-12-04 06:01 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,448 (-9.7% 24h), ETH $1,549 (-2.4% 24h), SOL $66.77 (-1.7% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.2% (mcap $1.80B, vol $657.35M), pump-fun -3.0% (mcap $726.80M, vol $157.30M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $92.5k | $372.9k | 2.3 d | h24 -18% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 53* | SKIP | [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $180.6k | $107.0k | 1.8 h | h24 +107% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [CLAUDIA](https://dexscreener.com/solana/2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM) | `2j5SaS7xy776qCBpyPQbZjyQSAtKiFgrwjfErthnW2ZM` | $921.2k | $9.11M | 58.2 d | h24 -8% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +11.9% in 162h (now 69,783) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.92M | $22.0k | 414.6 d | h24 +21% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,614 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $5.01M | $14.39M | 190.9 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 418,787 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [VAULT](https://dexscreener.com/solana/G3oWm3GDTw6HVzcyV2sGXsuB4NhdD1bZ4cndh7JfTe2w) | `G3oWm3GDTw6HVzcyV2sGXsuB4NhdD1bZ4cndh7JfTe2w` | $212.0k | $573.8k | +35% | +1084% | +1084% | 106.8x | churn 107x vol/liq; spike (+35% 1h, +1084% 6h) | not scored |
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $79.9k | $1.26M | -23% | +1136% | +1136% | 18.9x | spike (-23% 1h, +1136% 6h) | not scored |
| [MOOSUZY](https://pump.fun/coin/GzheoRy2WDYmQpGeUmzAueawfJ6JxYuShh6yCaEopump) | `GzheoRy2WDYmQpGeUmzAueawfJ6JxYuShh6yCaEopump` | $16.2k | $60.5k | +268% | +109% | +109% | 26.3x | thin liq $16.2k; churn 26x vol/liq; spike (+268% 1h, +109% 6h) | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $26.8k | $121.7k | -24% | +328% | +328% | 102.8x | thin liq $26.8k; churn 103x vol/liq; spike (-24% 1h, +328% 6h) | not scored |
| [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $18.5k | $77.7k | +140% | +140% | +140% | 5.2x | thin liq $18.5k; spike (+140% 1h, +140% 6h); < 1h old | not scored |
| [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $180.6k | $107.0k | +22% | +107% | +107% | 71.7x | churn 72x vol/liq | 53 |

_Timing: total 152s (discovery 71.6s, screen 1.2s, GT prime 0.4s, scoring 78.9s for 5 coins, 5 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 5/115; Helius 429s 70; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
