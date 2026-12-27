# Last scan 2026-12-27T22:56:24Z - mode: helius (box heartbeat stale (33205 min); budget 40/3000)

```
[fast_scan] 108 candidate mints from 9 source tags; 104 with pair data; 26 >= $50,000 liq; 8 pass survivor pre-gates (64s)
[fast_scan] scored pippin in 67s
[fast_scan] scored U.S.CUBA in 76s
[fast_scan] scored TROLL in 76s
[fast_scan] scored ZEC in 84s
# Market scan 2026-12-27 22:56 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,472 (+0.6% 24h), ETH $1,583 (+0.6% 24h), SOL $60.00 (+0.2% 24h)
- Fear & Greed: 16 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.8% (mcap $1.73B, vol $162.79M), pump-fun +5.1% (mcap $703.08M, vol $83.04M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [U.S.CUBA](https://dexscreener.com/solana/H5TiwHdDsGDGniFHUpfpDDiYqnim2xzeAWcL6BmksUxL) | `H5TiwHdDsGDGniFHUpfpDDiYqnim2xzeAWcL6BmksUxL` | $151.2k | $91.9k | 2.5 h | h24 +184% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.47M | $10.63M | 778.1 d | h24 +10% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 183,157) |
| 55* | SKIP | [TROLL](https://dexscreener.com/solana/5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2) | `5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2` | $1.94M | $24.69M | 877.5 d | h24 +13% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: rug-funder link; holders +0.4% in 548h (now 220,397) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.71M | $19.9k | 438.3 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.0% in 4h (now 453,652) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [RUSHPAD](https://dexscreener.com/solana/F82FiXMAq1xdQcvTexxc63f1727RBUCaYNihf6GBXhmE) | `F82FiXMAq1xdQcvTexxc63f1727RBUCaYNihf6GBXhmE` | $60.9k | $596.7k | +50% | +2271% | +2271% | 16.7x | spike (+50% 1h, +2271% 6h) | not scored |
| [GAL](https://dexscreener.com/solana/J2pH9Uz5P4qQF3uUPR8d2tazxRDh3iJHKWos9ZVKNVwa) | `J2pH9Uz5P4qQF3uUPR8d2tazxRDh3iJHKWos9ZVKNVwa` | $19.1k | $49.5k | +10% | +1919% | +2302% | 2.5x | thin liq $19.1k; spike (+10% 1h, +1919% 6h) | not scored |
| [MEOWZILLA](https://pump.fun/coin/7c7ztKGreYR7fYyQQDeK2EHFNmyJjydqeZBtcymSpump) | `7c7ztKGreYR7fYyQQDeK2EHFNmyJjydqeZBtcymSpump` | $69.5k | $1.07M | +160% | +973% | +973% | 16.0x | spike (+160% 1h, +973% 6h) | not scored |
| [Fuggler](https://pump.fun/coin/FsYxEjwm1FFKntt1YCe9Z1sDNL36bJoLudeSoNqYpump) | `FsYxEjwm1FFKntt1YCe9Z1sDNL36bJoLudeSoNqYpump` | $10.5k | $22.5k | +101% | +871% | +871% | 4.8x | thin liq $10.5k; spike (+101% 1h, +871% 6h) | not scored |
| [Hedwig](https://pump.fun/coin/Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump) | `Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump` | $42.0k | $323.5k | +14% | -57% | +1242% | 60.4x | thin liq $42.0k; churn 60x vol/liq | not scored |
| [PERC](https://dexscreener.com/solana/2egvfkeDNvEShcRkRCyWitcm7eR5pRxJaarHyyXRperc) | `2egvfkeDNvEShcRkRCyWitcm7eR5pRxJaarHyyXRperc` | $21.7k | $91.8k | +132% | +269% | +269% | 31.4x | thin liq $21.7k; churn 31x vol/liq; spike (+132% 1h, +269% 6h) | not scored |

_Timing: total 149s (discovery 63.2s, screen 1.1s, GT prime 0.3s, scoring 84.1s for 4 coins, 4 newly scored). ~30 Helius credits (smart-money discovery 20). HTTP cache hits 4/91; Helius 429s 51; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
