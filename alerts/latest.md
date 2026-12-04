# Last scan 2026-12-04T05:34:19Z - mode: helius (box heartbeat stale (93 min); budget 0/3000)

```
[fast_scan] 121 candidate mints from 10 source tags; 105 with pair data; 21 >= $50,000 liq; 6 pass survivor pre-gates (72s)
[fast_scan] scored MTC in 70s
[fast_scan] scored QTC in 78s
[fast_scan] scored ZEC in 79s
[fast_scan] scored SPCX in 79s
[fast_scan] scored MEEBO in 79s
[fast_scan] scored Warren in 80s
# Market scan 2026-12-04 05:34 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $51,647 (-10.1% 24h), ETH $1,573 (-2.5% 24h), SOL $67.17 (-2.5% 24h)
- Fear & Greed: 6 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -6.1% (mcap $1.80B, vol $632.14M), pump-fun -6.8% (mcap $727.35M, vol $152.58M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Warren](https://dexscreener.com/solana/F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4) | `F48FcVZSX7yj17mN8ig4GQKY6gM4QK3gzRgxTrTegam4` | $85.4k | $322.4k | 2.3 d | h24 -30% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3) |
| 53* | SKIP | [MEEBO](https://dexscreener.com/solana/bX6mnrkRnNYC4RxezvfzyXnHpNQXGGxCrVmvfVnPhSK) | `bX6mnrkRnNYC4RxezvfzyXnHpNQXGGxCrVmvfVnPhSK` | $196.5k | $109.9k | 1.4 h | h24 +45% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $166.5k | $98.8k | 1.3 h | h24 +91% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 69* | SKIP | [QTC](https://dexscreener.com/solana/Bn9oW3GVKQdgNJG5w5P53dbuZfUtAehwFAniZYry68T8) | `Bn9oW3GVKQdgNJG5w5P53dbuZfUtAehwFAniZYry68T8` | $1.31M | $15.85M | 53.6 d | h24 +30% | #2 Authorities / extensions FAIL (+40); #3 Liquidity vs market cap WARN (+7); #7 unknown (+3); GATES FAILED: authorities, rug-funder link; holders 6,680 (growth n/a: first sighting) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.97M | $22.1k | 414.5 d | h24 +20% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +1.4% in 142h (now 402,633) |
| 73* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $5.03M | $14.46M | 190.9 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +1.9% in 126h (now 418,787) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Emmy](https://pump.fun/coin/4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump) | `4CZuQ8DbAf7abPwuXCRA6gJxsQEyCHJrw3vhDahGpump` | $88.0k | $1.52M | -29% | +1390% | +1390% | 16.5x | spike (-29% 1h, +1390% 6h) | not scored |
| [VAULT](https://dexscreener.com/solana/G3oWm3GDTw6HVzcyV2sGXsuB4NhdD1bZ4cndh7JfTe2w) | `G3oWm3GDTw6HVzcyV2sGXsuB4NhdD1bZ4cndh7JfTe2w` | $195.3k | $503.4k | +44% | +938% | +938% | 107.0x | churn 107x vol/liq; spike (+44% 1h, +938% 6h) | not scored |
| [Jordglob](https://pump.fun/coin/AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump) | `AwkjRLtSeoJ3mjdxATSpkG2z9oW4JP9L9dheqTp2pump` | $26.4k | $117.8k | -35% | +314% | +314% | 99.2x | thin liq $26.4k; churn 99x vol/liq; spike (-35% 1h, +314% 6h) | not scored |
| [MTC](https://dexscreener.com/solana/9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP) | `9mJKkqGuvcJTVRefberQnAdWKntRQ6Lw4QQcHpEC7mxP` | $167.4k | $99.4k | +26% | +92% | +92% | 59.1x | churn 59x vol/liq | 53 |
| [HILLHOUSE](https://pump.fun/coin/GyLuCXcH18a2D44cfXZs1GUghxxbktLUnEzXTFdRpump) | `GyLuCXcH18a2D44cfXZs1GUghxxbktLUnEzXTFdRpump` | $13.5k | $39.6k | -10% | +118% | +41% | 48.1x | thin liq $13.5k; churn 48x vol/liq | not scored |
| [SQI](https://pump.fun/coin/9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump) | `9NrYqxtu8iunrtYABoKnYvqX3zxKziVrkBquCmm8pump` | $26.6k | $153.1k | -5% | -22% | +356% | 16.7x | thin liq $26.6k | not scored |

_Timing: total 152s (discovery 71.0s, screen 1.3s, GT prime 0.2s, scoring 79.6s for 6 coins, 6 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 6/127; Helius 429s 70; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
