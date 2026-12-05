# Last scan 2026-12-05T11:52:13Z - mode: helius (box heartbeat stale (860 min); budget 0/3000)

```
[fast_scan] 115 candidate mints from 9 source tags; 114 with pair data; 27 >= $50,000 liq; 12 pass survivor pre-gates (73s)
[fast_scan] scored Jesus in 74s
[fast_scan] scored OPCAT in 80s
[fast_scan] scored QAURA in 81s
[fast_scan] scored Fartcoin  in 81s
[fast_scan] scored ACR in 82s
[fast_scan] scored QI in 82s
[fast_scan] scored BIRB in 83s
[fast_scan] scored QBTC in 83s
[fast_scan] scored VINE in 72s
# Market scan 2026-12-05 11:51 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $43,828 (-14.2% 24h), ETH $1,399 (-10.7% 24h), SOL $56.83 (-15.2% 24h)
- Fear & Greed: 9 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -12.7% (mcap $1.56B, vol $558.41M), pump-fun -14.7% (mcap $616.98M, vol $173.63M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 43* | CAUTION | [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $85.2k | $593.5k | 1.5 d | h24 +5% | #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 54* | SKIP | [OPCAT](https://dexscreener.com/solana/BJL6UgRceGFc5JVtX7EPrVQdCbertqNtyVdAFWyHETCH) | `BJL6UgRceGFc5JVtX7EPrVQdCbertqNtyVdAFWyHETCH` | $62.1k | $429.5k | 1.6 d | h24 +1245% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #6 Top-10 holders (excl. pools/programs) WARN (+4) |
| 56* | SKIP | [QI](https://pump.fun/coin/9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump) | `9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump` | $115.3k | $2.91M | 1.4 d | h24 +88% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 4.0% (+7.2); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [QBTC](https://pump.fun/coin/HuY8cSA6utZPU3LobnnbHyJFqcRSQpB5nJVoYTyRpump) | `HuY8cSA6utZPU3LobnnbHyJFqcRSQpB5nJVoYTyRpump` | $54.4k | $693.0k | 8.2 h | h24 +649% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 66* | SKIP | [QAURA](https://pump.fun/coin/DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump) | `DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump` | $111.8k | $2.72M | 9.2 h | h24 +3568% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 4.1% (+7.1) |
| 67* | SKIP | [ACR](https://pump.fun/coin/rZrkKKCCb7EV9LJp4adyrTyDuhzeobNucicwBkPpump) | `rZrkKKCCb7EV9LJp4adyrTyDuhzeobNucicwBkPpump` | $671.8k | $112.88M | 1.2 d | h24 +17% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 50* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.44M | $13.90M | 315.5 d | h24 -6% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3); GATES FAILED: rug-funder link; holders -0.2% in 463h (now 75,145) |
| 51* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.19M | $7.31M | 681.5 d | h24 +2% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 23h (now 345,250) |
| 55* | SKIP | [Fartcoin ](https://pump.fun/coin/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump) | `9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump` | $3.93M | $52.07M | 778.2 d | h24 -33% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 9h (now 588,437) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [P=NIS](https://pump.fun/coin/8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump) | `8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump` | $77.7k | $979.5k | +27% | +77% | +3905% | 78.5x | churn 79x vol/liq | not scored |
| [QAURA](https://pump.fun/coin/DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump) | `DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump` | $111.8k | $2.72M | +3% | -5% | +3568% | 21.9x | liq/mcap 4.1% | 66 |
| [OPCAT](https://dexscreener.com/solana/BJL6UgRceGFc5JVtX7EPrVQdCbertqNtyVdAFWyHETCH) | `BJL6UgRceGFc5JVtX7EPrVQdCbertqNtyVdAFWyHETCH` | $54.6k | $429.5k | -19% | +33% | +1245% | 22.8x | none flagged (still high risk) | 54 |
| [QBTC](https://pump.fun/coin/HuY8cSA6utZPU3LobnnbHyJFqcRSQpB5nJVoYTyRpump) | `HuY8cSA6utZPU3LobnnbHyJFqcRSQpB5nJVoYTyRpump` | $54.4k | $693.0k | +14% | +11% | +649% | 20.3x | none flagged (still high risk) | 60 |
| [Suzy](https://pump.fun/coin/HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump) | `HLXa8TgMpY2Q3FCHDRHuYteAgF12H2aeSeweSr72pump` | $32.7k | $222.9k | -17% | -31% | +412% | 68.7x | thin liq $32.7k; churn 69x vol/liq | not scored |
| [SAFEMOON](https://pump.fun/coin/E8YhnZMpLWLsfAzia1wKJpNs8KqXsAYwEqKacPzdpump) | `E8YhnZMpLWLsfAzia1wKJpNs8KqXsAYwEqKacPzdpump` | $22.8k | $84.9k | +15% | +53% | +125% | 20.6x | thin liq $22.8k | not scored |

_Timing: total 219s (discovery 71.4s, screen 1.4s, GT prime 0.4s, scoring 145.8s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 9/174; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
