# Last scan 2026-12-18T19:52:31Z - mode: helius (box heartbeat stale (20061 min); budget 40/3000)

```
[fast_scan] 121 candidate mints from 10 source tags; 119 with pair data; 24 >= $50,000 liq; 8 pass survivor pre-gates (73s)
[fast_scan] scored CASH in 86s
[fast_scan] scored DOF in 87s
[fast_scan] scored GUNGUN in 87s
[fast_scan] scored Punch in 87s
[fast_scan] scored SPCX in 88s
[fast_scan] scored P27 in 88s
[fast_scan] scored USFF in 149s
# Market scan 2026-12-18 19:52 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,617 (-0.7% 24h), ETH $1,499 (+0.7% 24h), SOL $57.83 (+0.3% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -1.4% (mcap $1.70B, vol $276.96M), pump-fun +0.5% (mcap $687.68M, vol $122.31M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [GUNGUN](https://dexscreener.com/solana/7UGwacLyugSgZfqFtmzsq6rAT8SCznJHw5szNujU17ws) | `7UGwacLyugSgZfqFtmzsq6rAT8SCznJHw5szNujU17ws` | $166.8k | $128.5k | 3.4 h | h24 +105% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [DOF](https://pump.fun/coin/HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump) | `HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump` | $686.0k | $115.61M | 2.1 d | h24 +19% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |
| 68* | SKIP | [USFF](https://pump.fun/coin/d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump) | `d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump` | $209.5k | $10.79M | 16.5 h | h24 +46510% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 1.9% (+9.7) |
| 71* | SKIP | [P27](https://pump.fun/coin/FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump) | `FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump` | $240.2k | $14.13M | 19.1 h | h24 +59765% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 1.7% (+10) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Punch](https://pump.fun/coin/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | `NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump` | $303.5k | $1.21M | 316.5 d | h24 +37% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +0.3% in 5h (now 108,053) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.48M | $15.85M | 205.5 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 11h (now 444,378) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.70M | $104.5k | 475.8 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.0% in 5h (now 1,752,991) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [P27](https://pump.fun/coin/FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump) | `FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump` | $240.2k | $14.13M | +1% | +13% | +59765% | 2.7x | liq/mcap 1.7%; lopsided buys/sells 19.86 | 71 |
| [USFF](https://pump.fun/coin/d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump) | `d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump` | $209.5k | $10.79M | +2% | +19% | +46510% | 2.0x | liq/mcap 1.9%; lopsided buys/sells 31.68 | 68 |
| [CatFi](https://pump.fun/coin/5AKD6AqoaHxuePTZUfSkiHM6gpCT4tJ6UMrNwDZGpump) | `5AKD6AqoaHxuePTZUfSkiHM6gpCT4tJ6UMrNwDZGpump` | $32.0k | $127.0k | -0% | -58% | +5130% | 62.9x | thin liq $32.0k; churn 63x vol/liq | not scored |
| [CLANKER](https://pump.fun/coin/A3HidKag8V5DsFPHEfFHzr1jmx3RBzyLHV9N8G7ypump) | `A3HidKag8V5DsFPHEfFHzr1jmx3RBzyLHV9N8G7ypump` | $33.8k | $145.6k | +282% | +282% | +282% | 9.7x | thin liq $33.8k; spike (+282% 1h, +282% 6h); < 1h old | not scored |
| [pixel](https://pump.fun/coin/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump) | `7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump` | $33.7k | $245.4k | +4% | -20% | +1486% | 34.0x | thin liq $33.7k; churn 34x vol/liq | not scored |
| [2SAKURAS](https://pump.fun/coin/CPDSosiow8g8WDneQbEsp6zdsQWrM2uhLomBDi3Fpump) | `CPDSosiow8g8WDneQbEsp6zdsQWrM2uhLomBDi3Fpump` | $31.2k | $228.9k | +33% | +433% | +433% | 21.5x | thin liq $31.2k; spike (+33% 1h, +433% 6h) | not scored |

_Timing: total 222s (discovery 71.2s, screen 1.4s, GT prime 0.4s, scoring 149.5s for 7 coins, 7 newly scored). ~21 Helius credits (smart-money discovery 20). HTTP cache hits 7/147; Helius 429s 87; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
