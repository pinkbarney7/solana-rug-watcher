# Last scan 2026-12-27T19:13:44Z - mode: helius (box heartbeat stale (32983 min); budget 30/3000)

```
[fast_scan] 111 candidate mints from 9 source tags; 108 with pair data; 24 >= $50,000 liq; 9 pass survivor pre-gates (72s)
[fast_scan] scored RUSH in 66s
[fast_scan] scored pippin in 74s
[fast_scan] scored ZEC in 74s
# Market scan 2026-12-27 19:13 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $50,161 (+1.6% 24h), ETH $1,609 (+2.2% 24h), SOL $61.14 (+1.7% 24h)
- Fear & Greed: 16 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +1.0% (mcap $1.74B, vol $162.24M), pump-fun +2.0% (mcap $686.52M, vol $85.42M)

## Cleanest on real liquidity (younger than 3 days)
Top 0 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| - | - | none this run | - | - | - | - | - | - |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.50M | $10.79M | 778.0 d | h24 +11% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 183,144) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.84M | $20.4k | 438.1 d | h24 +3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.0% in 4h (now 453,871) |
| 83* | SKIP | [RUSH](https://dexscreener.com/solana/SATqS9DYpLQsM2z51P4QCoqJRHa5wboV4qjJerJRUSH) | `SATqS9DYpLQsM2z51P4QCoqJRHa5wboV4qjJerJRUSH` | $25.85M | $23.33B | 108.1 d | h24 +1340032% | #2 Authorities / extensions FAIL (+40); #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); GATES FAILED: authorities, rug-funder link; holders 19,180 (growth n/a: first sighting) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [USFF](https://dexscreener.com/solana/F7qQ4EVqrkF9rgELKgTogecf2n3jRLRvQeugSMFteXT9) | `F7qQ4EVqrkF9rgELKgTogecf2n3jRLRvQeugSMFteXT9` | $26.3k | $1.89M | +15263% | +15263% | +15263% | 0.6x | thin liq $26.3k; liq/mcap 1.4%; spike (+15263% 1h, +15263% 6h); lopsided buys/sells 5.71; < 1h old | not scored |
| [Hedwig](https://pump.fun/coin/Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump) | `Hu7o93UsaRNPFR6VYwBTZKbthdd9Yw3GgcWwZbCtpump` | $47.6k | $416.6k | +3% | -10% | +1628% | 49.0x | thin liq $47.6k; churn 49x vol/liq | not scored |
| [PERC](https://dexscreener.com/solana/2egvfkeDNvEShcRkRCyWitcm7eR5pRxJaarHyyXRperc) | `2egvfkeDNvEShcRkRCyWitcm7eR5pRxJaarHyyXRperc` | $35.4k | $107.9k | +16% | +333% | +333% | 14.6x | thin liq $35.4k; spike (+16% 1h, +333% 6h) | not scored |
| [CONK](https://dexscreener.com/solana/FUQZ1EdEe3o651p71hkjK7Vsf9PWMbs6h71ATXH5hCT5) | `FUQZ1EdEe3o651p71hkjK7Vsf9PWMbs6h71ATXH5hCT5` | $19.9k | $92.2k | +23% | +260% | +260% | 6.0x | thin liq $19.9k | not scored |
| [Inufinite](https://pump.fun/coin/CM3nFbScDa7b8BrAFPE246RBf31ZRn61nQf1mG4ipump) | `CM3nFbScDa7b8BrAFPE246RBf31ZRn61nQf1mG4ipump` | $17.3k | $72.0k | -51% | +186% | +186% | 22.4x | thin liq $17.3k | not scored |
| [clark](https://pump.fun/coin/DRxutXhkKTa36F2Et6utGBDWA41zydb7pxQhPbhDpump) | `DRxutXhkKTa36F2Et6utGBDWA41zydb7pxQhPbhDpump` | $17.6k | $74.1k | -44% | +193% | +193% | 21.9x | thin liq $17.6k | not scored |

_Timing: total 147s (discovery 71.3s, screen 1.2s, GT prime 0.4s, scoring 74.5s for 3 coins, 3 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 3/73; Helius 429s 45; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
