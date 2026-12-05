# Last scan 2026-12-05T03:10:53Z - mode: helius (box heartbeat stale (340 min); budget 380/3000)

```
[fast_scan] 125 candidate mints from 10 source tags; 123 with pair data; 25 >= $50,000 liq; 7 pass survivor pre-gates (72s)
[fast_scan] scored FURTIVE in 71s
[fast_scan] scored ACR in 79s
[fast_scan] scored TROLL in 79s
[fast_scan] scored Jesus in 80s
[fast_scan] scored QI in 80s
[fast_scan] scored Fartcoin  in 81s
[fast_scan] scored SPCX in 81s
# Market scan 2026-12-05 03:10 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $43,888 (-16.2% 24h), ETH $1,384 (-13.4% 24h), SOL $56.05 (-18.3% 24h)
- Fear & Greed: 9 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -15.4% (mcap $1.54B, vol $536.24M), pump-fun -16.3% (mcap $612.10M, vol $169.92M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [Jesus](https://pump.fun/coin/4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump) | `4nudep46jxo3zfFX17dtVGDSrw2PGGHuVioxXLbypump` | $79.0k | $504.8k | 1.1 d | h24 +1457% | #9 Price momentum FAIL (+14); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 56* | SKIP | [FURTIVE](https://dexscreener.com/solana/CyKoddiEPYvB76a2qnwyvwLD8pnXN6cN1QUJ5FH1MLgJ) | `CyKoddiEPYvB76a2qnwyvwLD8pnXN6cN1QUJ5FH1MLgJ` | $165.0k | $245.8k | 7.3 h | h24 +254% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 56* | SKIP | [QI](https://pump.fun/coin/9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump) | `9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump` | $122.8k | $3.38M | 1.0 d | h24 +29% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 3.6% (+7.6); #8 Turnover / bot pattern WARN (+4) |
| 75* | SKIP | [ACR](https://pump.fun/coin/rZrkKKCCb7EV9LJp4adyrTyDuhzeobNucicwBkPpump) | `rZrkKKCCb7EV9LJp4adyrTyDuhzeobNucicwBkPpump` | $635.1k | $102.78M | 20.9 h | h24 +369708% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 54* | SKIP | [TROLL](https://dexscreener.com/solana/5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2) | `5UUH9RTDiSpq6HKS6bp4NdU9PNJpXRXuiw6ShBTBhgH2` | $1.64M | $18.67M | 854.7 d | h24 -14% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: rug-funder link; holders +0.2% in 182h (now 219,489) |
| 55* | SKIP | [Fartcoin ](https://pump.fun/coin/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump) | `9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump` | $4.16M | $58.25M | 777.9 d | h24 -27% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 148h (now 588,421) |
| 70* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.06M | $14.13M | 191.8 d | h24 -5% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #11 not checked (+3); GATES FAILED: authorities, rug-funder link; holders +0.5% in 16h (now 422,370) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [ACR](https://pump.fun/coin/rZrkKKCCb7EV9LJp4adyrTyDuhzeobNucicwBkPpump) | `rZrkKKCCb7EV9LJp4adyrTyDuhzeobNucicwBkPpump` | $635.1k | $102.78M | +2% | -0% | +369708% | 0.6x | liq/mcap 0.6%; lopsided buys/sells 416.07 | 75 |
| [P=NIS](https://pump.fun/coin/8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump) | `8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump` | $55.8k | $580.9k | -50% | +2275% | +2275% | 79.7x | churn 80x vol/liq; spike (-50% 1h, +2275% 6h) | not scored |
| [QESUS](https://pump.fun/coin/P9RUpqaJiWdNbev9u7dHhajxtWFuqdLfg8vc7kmpump) | `P9RUpqaJiWdNbev9u7dHhajxtWFuqdLfg8vc7kmpump` | $50.5k | $617.7k | +766% | +766% | +766% | 12.5x | spike (+766% 1h, +766% 6h); < 1h old | not scored |
| [QAURA](https://pump.fun/coin/DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump) | `DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump` | $49.7k | $598.4k | +708% | +708% | +708% | 14.3x | thin liq $49.7k; spike (+708% 1h, +708% 6h); < 1h old | not scored |
| [Potatude](https://pump.fun/coin/572jdVsax5m14p3Y3MpPPBTBFMsUPfbYGv4L3R5ppump) | `572jdVsax5m14p3Y3MpPPBTBFMsUPfbYGv4L3R5ppump` | $21.3k | $121.2k | +417% | +417% | +417% | 6.3x | thin liq $21.3k; spike (+417% 1h, +417% 6h); < 1h old | not scored |
| [bro](https://dexscreener.com/solana/AX9XjCfx5kTGRnketPWYCGjZ1BPFNowv7vXTpLNL9Dgz) | `AX9XjCfx5kTGRnketPWYCGjZ1BPFNowv7vXTpLNL9Dgz` | $36.8k | $173.5k | +391% | +391% | +391% | 75.8x | thin liq $36.8k; churn 76x vol/liq; spike (+391% 1h, +391% 6h); < 1h old | not scored |

_Timing: total 153s (discovery 70.8s, screen 1.4s, GT prime 0.4s, scoring 80.9s for 7 coins, 7 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 7/138; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
