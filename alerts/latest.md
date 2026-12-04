# Last scan 2026-12-04T05:46:33Z - mode: helius (box heartbeat stale (105 min); budget 20/3000)

```
[fast_scan] 116 candidate mints from 9 source tags; 99 with pair data; 24 >= $50,000 liq; 6 pass survivor pre-gates (73s)
[fast_scan] scored SPCX in 68s
[fast_scan] scored MTC in 77s
[fast_scan] scored QTC in 77s
[fast_scan] scored ZEC in 78s
[fast_scan] scored Warren in 78s
# Market scan 2026-12-04 05:46 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,683 (-9.9% 24h), ETH $1,567 (-2.6% 24h), SOL $67.14 (-2.0% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.3% (mcap $1.80B, vol $654.49M), pump-fun -3.1% (mcap $726.74M, vol $151.40M)

## Cleanest on real liquidity (younger than 3 days)
Top 2 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $90.3k | $353.4k | 2.3 d | h24 -28% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 53* | SKIP | [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $174.6k | $103.7k | 1.5 h | h24 +100% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 69* | SKIP | [QTC](https://dexscreener.com/solana/Bn9oW3GVKQdgNJG5w5P53dbuZfUtAehwFAniZYry68T8) | `Bn9oW3GVKQdgNJG5w5P53dbuZfUtAehwFAniZYry68T8` | $1.34M | $16.31M | 53.6 d | h24 +33% | #2 Authorities / extensions FAIL (+40); #3 Liquidity vs market cap WARN (+7); #7 unknown (+3); GATES FAILED: authorities, rug-funder link; holders 6,667 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.95M | $22.2k | 414.5 d | h24 +20% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 402,614 (growth n/a: first sighting) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $5.02M | $14.49M | 190.9 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders 418,787 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $89.8k | $1.57M | -14% | +1448% | +1448% | 16.5x | spike (-14% 1h, +1448% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/G3oWm3GDTw6HVzcyV2sGXsuB4NhdD1bZ4cndh7JfTe2w) | `G3oWm3GDTw6HVzcyV2sGXsuB4NhdD1bZ4cndh7JfTe2w` | $204.0k | $538.9k | +39% | +1012% | +1012% | 106.6x | churn 107x vol/liq; spike (+39% 1h, +1012% 6h) | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $28.6k | $133.7k | -12% | +370% | +370% | 94.4x | thin liq $28.6k; churn 94x vol/liq; spike (-12% 1h, +370% 6h) | not scored |
| [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $174.6k | $103.7k | +25% | +100% | +100% | 65.2x | churn 65x vol/liq | 53 |
| [MOOSUZY](https://pump.fun/coin/GzheoRy2WDYmQpGeUmzAueawfJ6JxYuShh6yCaEopump) | `GzheoRy2WDYmQpGeUmzAueawfJ6JxYuShh6yCaEopump` | $11.1k | $29.9k | -82% | +3% | +3% | 37.3x | thin liq $11.1k; churn 37x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $26.5k | $151.6k | +1% | -26% | +351% | 16.8x | thin liq $26.5k | not scored |

_Timing: total 151s (discovery 71.6s, screen 1.1s, GT prime 0.4s, scoring 77.8s for 5 coins, 5 newly scored). ~0 Helius credits (smart-money discovery 0). HTTP cache hits 5/110; Helius 429s 70; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
