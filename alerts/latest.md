# Last scan 2026-12-18T23:12:20Z - mode: helius (box heartbeat stale (20261 min); budget 61/3000)

```
[fast_scan] 129 candidate mints from 11 source tags; 123 with pair data; 25 >= $50,000 liq; 7 pass survivor pre-gates (72s)
[fast_scan] scored P27 in 72s
[fast_scan] scored OPENAI in 80s
[fast_scan] scored DOF in 80s
[fast_scan] scored GEN in 81s
[fast_scan] scored ASTRA 6.3 in 81s
[fast_scan] scored CASH in 82s
[fast_scan] scored USFF in 82s
[fast_scan] scored ZEC in 82s
# Market scan 2026-12-18 23:12 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,669 (+0.5% 24h), ETH $1,516 (+3.5% 24h), SOL $57.60 (+1.0% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -0.2% (mcap $1.70B, vol $282.97M), pump-fun +1.1% (mcap $684.71M, vol $120.03M)

## Cleanest on real liquidity (younger than 3 days)
Top 5 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [GEN](https://dexscreener.com/solana/F2SfpjbHtKMa5CV6epzgMkcG72onVPsfyk3uyzQdbYbs) | `F2SfpjbHtKMa5CV6epzgMkcG72onVPsfyk3uyzQdbYbs` | $159.1k | $122.3k | 3.2 h | h24 +91% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 59* | SKIP | [ASTRA 6.3](https://dexscreener.com/solana/9uShinH4akNZ83hv6BrqYU1H51tf6bNct4Q68e5wdLWX) | `9uShinH4akNZ83hv6BrqYU1H51tf6bNct4Q68e5wdLWX` | $196.0k | $167.8k | 7.6 h | h24 +327% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 67* | SKIP | [DOF](https://pump.fun/coin/HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump) | `HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump` | $691.3k | $117.85M | 2.2 d | h24 +20% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |
| 68* | SKIP | [USFF](https://pump.fun/coin/d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump) | `d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump` | $215.5k | $11.46M | 19.8 h | h24 +49410% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 1.9% (+9.7) |
| 71* | SKIP | [P27](https://pump.fun/coin/FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump) | `FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump` | $243.7k | $14.60M | 22.4 h | h24 +61747% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 1.7% (+10) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 67* | SKIP | [OPENAI](https://dexscreener.com/solana/PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF) | `PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF` | $566.9k | $2.07M | 458.7 d | h24 +5% | #2 Authorities / extensions FAIL (+40); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 unknown (+3); GATES FAILED: authorities, rug-funder link; holders +1.9% in 44h (now 166,056) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.70M | $104.5k | 476.0 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.0% in 3h (now 1,753,631) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.02M | $16.6k | 429.3 d | h24 +1% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.0% in 15h (now 417,029) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [P27](https://pump.fun/coin/FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump) | `FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump` | $243.7k | $14.60M | +0% | +8% | +61749% | 2.7x | liq/mcap 1.7%; lopsided buys/sells 19.51 | 71 |
| [USFF](https://pump.fun/coin/d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump) | `d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump` | $215.5k | $11.46M | +1% | +14% | +49420% | 2.0x | liq/mcap 1.9%; lopsided buys/sells 34.65 | 68 |
| [BAWK](https://pump.fun/coin/8J1rJYZN5S3zhFqm19mMY3pB7gW3CjJ3CM6VxczGpump) | `8J1rJYZN5S3zhFqm19mMY3pB7gW3CjJ3CM6VxczGpump` | $33.1k | $252.3k | +31% | +969% | +969% | 20.4x | thin liq $33.1k; spike (+31% 1h, +969% 6h) | not scored |
| [CatFi](https://pump.fun/coin/5AKD6AqoaHxuePTZUfSkiHM6gpCT4tJ6UMrNwDZGpump) | `5AKD6AqoaHxuePTZUfSkiHM6gpCT4tJ6UMrNwDZGpump` | $23.8k | $69.7k | +3% | -53% | +2769% | 87.3x | thin liq $23.8k; churn 87x vol/liq | not scored |
| [SI](https://pump.fun/coin/6RmDL8XbpvLvG8sraFDD4ugnRNPVkbyUtW5QNN5ipump) | `6RmDL8XbpvLvG8sraFDD4ugnRNPVkbyUtW5QNN5ipump` | $59.2k | $799.4k | +14% | +916% | +916% | 18.9x | spike (+14% 1h, +916% 6h) | not scored |
| [AGI](https://pump.fun/coin/Ea8EtzJabtSZMXh5GjBqggj7xwWkpWxhncLMS4tVpump) | `Ea8EtzJabtSZMXh5GjBqggj7xwWkpWxhncLMS4tVpump` | $20.5k | $108.1k | +350% | +350% | +350% | 9.8x | thin liq $20.5k; spike (+350% 1h, +350% 6h); < 1h old | not scored |

_Timing: total 155s (discovery 70.8s, screen 1.4s, GT prime 0.3s, scoring 82.4s for 8 coins, 8 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 8/154; Helius 429s 90; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
