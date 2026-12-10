# Last scan 2026-12-10T20:31:19Z - mode: helius (box heartbeat stale (8579 min); budget 0/3000)

```
[fast_scan] 135 candidate mints from 10 source tags; 134 with pair data; 28 >= $50,000 liq; 11 pass survivor pre-gates (73s)
[fast_scan] scored ZETA in 79s
[fast_scan] scored PUMPCHAN in 87s
[fast_scan] scored ZOGE in 88s
[fast_scan] scored CASH in 88s
[fast_scan] scored TWO in 88s
[fast_scan] scored ZEC in 89s
[fast_scan] scored QEPE in 89s
[fast_scan] scored qrBTC in 91s
[fast_scan] scored SPCX in 72s
# Market scan 2026-12-10 20:31 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $47,448 (-4.3% 24h), ETH $1,471 (-1.0% 24h), SOL $59.21 (-3.1% 24h)
- Fear & Greed: 5 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.0% (mcap $1.65B, vol $273.83M), pump-fun -0.3% (mcap $692.56M, vol $96.42M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 49* | CAUTION | [qrBTC](https://pump.fun/coin/8Pxu2hGvvpfrDkCMYor4Psa2iWzQJMLvH3TGXQbupump) | `8Pxu2hGvvpfrDkCMYor4Psa2iWzQJMLvH3TGXQbupump` | $60.1k | $355.5k | 2.6 h | h24 +292% | #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5); #9 Price momentum WARN (+5) |
| 53* | SKIP | [ZETA](https://dexscreener.com/solana/EepSkaYpuzLqV6eT21GvqVqfZZGq6bPtghnuRXrsNhoB) | `EepSkaYpuzLqV6eT21GvqVqfZZGq6bPtghnuRXrsNhoB` | $200.6k | $116.9k | 3.4 h | h24 +95% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [PUMPCHAN](https://dexscreener.com/solana/CZkCS3eBLJQDFyHTQ4bZceF8GQkx16tTrA44x4amtkfU) | `CZkCS3eBLJQDFyHTQ4bZceF8GQkx16tTrA44x4amtkfU` | $168.1k | $146.1k | 2.9 h | h24 +122% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 55* | SKIP | [QEPE](https://dexscreener.com/solana/A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL) | `A5uLjxNRJEJeR7gUGYGJJePXkFC6Wijq7neJnh3s5AaL` | $110.0k | $386.8k | 21.2 h | h24 +825% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 68* | SKIP | [TWO](https://pump.fun/coin/7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump) | `7jHGjfwer6d7eMjvPuHJdxpRxsQk7TDZ7BxVyHEFpump` | $2.41M | $7.11B | 1.4 d | h24 +404690% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.0% (+12) |
| 73* | SKIP | [ZOGE](https://dexscreener.com/solana/61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4) | `61ZExsqwkQdbSBDjkPYya4UFHGvCtDCTAzz34iYuf4A4` | $58.1k | $790.2k | 2.9 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #3 Liquidity vs market cap WARN (+7); #16 Exit liquidity (Jupiter quotes) WARN (+7) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.71M | $104.5k | 467.8 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.2% in 16h (now 1,721,027) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.93M | $14.89M | 197.5 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 16h (now 435,998) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.97M | $18.8k | 421.2 d | h24 +3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 16h (now 411,558) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [UBF](https://pump.fun/coin/3hynB9UCvNEgTv6sba83Jrk27Hhp8yo2YD57HFM1pump) | `3hynB9UCvNEgTv6sba83Jrk27Hhp8yo2YD57HFM1pump` | $658.4k | $104.24M | +2% | +10% | +411054% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 504.13 | not scored |
| [QLAUDIA](https://pump.fun/coin/5EvEufqrXMHktjVvsZEG1RJPq13tTJvrxvCqRATgpump) | `5EvEufqrXMHktjVvsZEG1RJPq13tTJvrxvCqRATgpump` | $49.7k | $573.4k | -20% | +1826% | +1826% | 12.1x | thin liq $49.7k; spike (-20% 1h, +1826% 6h) | not scored |
| [BITPE](https://pump.fun/coin/4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump) | `4y9vKsAbgB4nZNQ8s2QxWm5BVN4hPexvhAFK56UPpump` | $69.6k | $1.07M | +75% | +1200% | +1200% | 17.6x | spike (+75% 1h, +1200% 6h) | not scored |
| [bob](https://dexscreener.com/solana/A3H3i6NApqJhuW17dXV6jdfKcJPmrRdz9dyAufWBXqnD) | `A3H3i6NApqJhuW17dXV6jdfKcJPmrRdz9dyAufWBXqnD` | $48.2k | $292.9k | +17% | +1062% | +1062% | 34.2x | thin liq $48.2k; churn 34x vol/liq; spike (+17% 1h, +1062% 6h) | not scored |
| [Caesar](https://pump.fun/coin/DUZ1mbz7Z3bofEjmwkjAvj7prEsDwmZTcLzFabq2pump) | `DUZ1mbz7Z3bofEjmwkjAvj7prEsDwmZTcLzFabq2pump` | $20.8k | $106.5k | +118% | +330% | +330% | 14.1x | thin liq $20.8k; spike (+118% 1h, +330% 6h) | not scored |
| [NOVA](https://pump.fun/coin/CDkCZXKBotDXhUPZT6U9q47m25rzTEkbAESpyZxipump) | `CDkCZXKBotDXhUPZT6U9q47m25rzTEkbAESpyZxipump` | $18.2k | $73.1k | +206% | +206% | +206% | 9.5x | thin liq $18.2k; spike (+206% 1h, +206% 6h); < 1h old | not scored |

_Timing: total 225s (discovery 71.7s, screen 1.4s, GT prime 0.8s, scoring 150.7s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 9/175; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
