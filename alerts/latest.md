# Last scan 2026-12-05T19:36:36Z - mode: helius (box heartbeat stale (1326 min); budget 10/3000)

```
[fast_scan] 110 candidate mints from 10 source tags; 104 with pair data; 23 >= $50,000 liq; 12 pass survivor pre-gates (72s)
[fast_scan] scored QAURA in 71s
[fast_scan] scored QI in 79s
[fast_scan] scored SPCX in 80s
[fast_scan] scored OTF in 80s
[fast_scan] scored P=NIS in 81s
[fast_scan] scored VINE in 81s
[fast_scan] scored pippin in 81s
# Market scan 2026-12-05 19:36 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $43,356 (-12.3% 24h), ETH $1,318 (-15.2% 24h), SOL $55.95 (-11.1% 24h)
- Fear & Greed: 9 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -11.1% (mcap $1.53B, vol $628.49M), pump-fun -12.3% (mcap $598.01M, vol $198.37M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [OTF](https://dexscreener.com/solana/2WvyHFDp5nfFoHXBym2Dxb7f6QGjoRzVqMEc75XoCW3o) | `2WvyHFDp5nfFoHXBym2Dxb7f6QGjoRzVqMEc75XoCW3o` | $162.2k | $113.8k | 3.0 h | h24 +191% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 54* | SKIP | [P=NIS](https://pump.fun/coin/8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump) | `8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump` | $127.2k | $662.6k | 19.1 h | h24 +2609% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 55* | SKIP | [QI](https://pump.fun/coin/9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump) | `9xtn8md2dUVnbweTHaVGAD2TyNUayHDKHugv6H9npump` | $94.1k | $1.96M | 1.7 d | h24 -29% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 4.8% (+6.2); #8 Turnover / bot pattern WARN (+4) |
| 66* | SKIP | [QAURA](https://pump.fun/coin/DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump) | `DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump` | $97.8k | $1.99M | 16.9 h | h24 +2589% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 4.9% (+6.1) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 51* | SKIP | [VINE](https://pump.fun/coin/6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump) | `6AJcP7wuLwmRYLBNbi825wgguaPsWzPBEHcHndpRpump` | $1.16M | $7.00M | 681.8 d | h24 -10% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders -0.0% in 8h (now 345,238) |
| 52* | SKIP | [pippin](https://pump.fun/coin/Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump) | `Dfh5DzRgSvvCFDoYc2ciTkMrbDfRKybA4SoFbPmApump` | $2.11M | $8.71M | 756.0 d | h24 -23% | #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #8 Turnover / bot pattern WARN (+4); GATES FAILED: rug-funder link; holders +0.0% in 31h (now 182,557) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.50M | $13.91M | 192.5 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.4% in 16h (now 423,881) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [QUANTONK](https://pump.fun/coin/2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump) | `2z2dXiCVk4e6Y7zE7bNZhTBQK66AsUF2SqXqVko9pump` | $49.6k | $601.8k | +824% | +2419% | +2419% | 8.8x | thin liq $49.6k; spike (+824% 1h, +2419% 6h) | not scored |
| [P=NIS](https://pump.fun/coin/8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump) | `8qaUqpEvLPLL7Yy8Qrh9U3Bm2XfQgaHRRSc3iDe7pump` | $64.3k | $662.6k | +11% | -38% | +2609% | 105.3x | churn 105x vol/liq | 54 |
| [QAURA](https://pump.fun/coin/DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump) | `DCgFwoVGQjDLHYvbwUSNar1t31RJMLk6RLzuHFW9pump` | $97.8k | $1.99M | -10% | -22% | +2589% | 37.3x | liq/mcap 4.9%; churn 37x vol/liq | 66 |
| [P=U55Y](https://pump.fun/coin/4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump) | `4wTwrFaVzQbDPbnb3W68G9dA4YZBCURbt2QHEGPQpump` | $43.4k | $471.6k | +30% | +883% | +883% | 9.3x | thin liq $43.4k; spike (+30% 1h, +883% 6h); lopsided buys/sells 4.32 | not scored |
| [Trev](https://dexscreener.com/solana/B2yn4v4CEHnAjp6MMncyZ4LUNdxXBsmARn8bB3D1WaLs) | `B2yn4v4CEHnAjp6MMncyZ4LUNdxXBsmARn8bB3D1WaLs` | $24.7k | $150.8k | +222% | +520% | +520% | 15.4x | thin liq $24.7k; spike (+222% 1h, +520% 6h) | not scored |
| [P=syop](https://pump.fun/coin/Gg3xyiEuM6HiAU94utUcVCPFowF5R4Q5fsffJMzApump) | `Gg3xyiEuM6HiAU94utUcVCPFowF5R4Q5fsffJMzApump` | $25.3k | $167.7k | +76% | +496% | +496% | 8.1x | thin liq $25.3k; spike (+76% 1h, +496% 6h); lopsided buys/sells 4.90 | not scored |

_Timing: total 154s (discovery 71.1s, screen 1.2s, GT prime 0.3s, scoring 81.3s for 7 coins, 7 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 7/137; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
