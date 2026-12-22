# Last scan 2026-12-22T04:02:57Z - mode: helius (box heartbeat stale (24872 min); budget 40/3000)

```
[fast_scan] 122 candidate mints from 10 source tags; 118 with pair data; 21 >= $50,000 liq; 11 pass survivor pre-gates (73s)
[fast_scan] scored Cheese in 70s
[fast_scan] scored BANTHROPIC in 78s
[fast_scan] scored BIRB in 79s
[fast_scan] scored ZEC in 79s
[fast_scan] scored GRIFFAIN in 79s
[fast_scan] scored SOLC in 80s
# Market scan 2026-12-22 04:02 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,779 (+0.5% 24h), ETH $1,506 (+0.2% 24h), SOL $58.05 (-1.5% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -3.3% (mcap $1.66B, vol $207.49M), pump-fun -2.2% (mcap $615.61M, vol $97.18M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [Cheese](https://pump.fun/coin/5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump) | `5kMez1eEsZ8FVTaukwrn2vyuGLEXGBCpfK5SRkqPpump` | $136.2k | $698.2k | 1.9 d | h24 +7% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 52* | SKIP | [SOLC](https://dexscreener.com/solana/9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC) | `9Dhqtqn6CbMobNBcEZVDD6MUNJjsxdx4RNrtKWAUSoLC` | $387.5k | $1.86M | 1.2 d | h24 +504% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 57* | SKIP | [BANTHROPIC](https://pump.fun/coin/A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump) | `A18VntAwxRJnEoa4mgwoBxFrLcnBmL3WHZcpB5Zspump` | $93.0k | $1.80M | 1.2 d | h24 +548% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.2% (+5.8) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | SKIP | [GRIFFAIN](https://dexscreener.com/solana/KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP) | `KENJSUYLASHUMfHyy5o4Hp2FdNqZg1AsUPhfH2kYvEP` | $1.22M | $9.96M | 779.2 d | h24 +14% | #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 5h (now 178,478) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.64M | $23.29M | 332.2 d | h24 -5% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 33h (now 74,915) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.84M | $15.2k | 432.5 d | h24 -6% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 55h (now 416,761) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [Pilly](https://pump.fun/coin/5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump) | `5b5prUum7FHfEhbsAkv2Y5SLxNu8xsg9p6PNhJ2kpump` | $82.1k | $665.9k | -2% | +1400% | +1400% | 45.6x | churn 46x vol/liq; spike (-2% 1h, +1400% 6h) | not scored |
| [CLANKER](https://pump.fun/coin/BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump) | `BvGMfvBGvrRp27FGy8fRKZSom8gVXx5zT3c6v6Dwpump` | $55.2k | $688.8k | -9% | +941% | +941% | 18.6x | spike (-9% 1h, +941% 6h) | not scored |
| [J*B](https://pump.fun/coin/9692Tcj1wgpH7uz1V4djBLHRQXb31BfbkWjdt8X4pump) | `9692Tcj1wgpH7uz1V4djBLHRQXb31BfbkWjdt8X4pump` | $40.2k | $212.0k | +227% | +368% | +368% | 11.2x | thin liq $40.2k; spike (+227% 1h, +368% 6h) | not scored |
| [SPILLY](https://pump.fun/coin/47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump) | `47qrS2LT6Xf5EhXxxCTphJzudjp3fYzMkCAut4UApump` | $37.3k | $359.8k | +280% | +280% | +280% | 0.4x | thin liq $37.3k; spike (+280% 1h, +280% 6h); < 1h old | not scored |
| [OBLIT](https://dexscreener.com/solana/6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR) | `6tnF34oy1V414TLG5ESR7k1JpfVVgtUe2BgCVFh2rKgR` | $25.4k | $131.2k | -11% | +410% | +410% | 54.1x | thin liq $25.4k; churn 54x vol/liq; spike (-11% 1h, +410% 6h) | not scored |
| [ZOL](https://dexscreener.com/solana/UQLWvkwiSsnViuVBy7oArMtzb5RAZyrdJ79amQFrzoL) | `UQLWvkwiSsnViuVBy7oArMtzb5RAZyrdJ79amQFrzoL` | $20.5k | $70.1k | +24% | -80% | +880% | 40.5x | thin liq $20.5k; churn 41x vol/liq | not scored |

_Timing: total 153s (discovery 71.4s, screen 1.5s, GT prime 0.4s, scoring 79.7s for 6 coins, 6 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/122; Helius 429s 75; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
