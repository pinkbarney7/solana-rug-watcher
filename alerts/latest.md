# Last scan 2026-12-26T22:05:36Z - mode: helius (box heartbeat stale (31714 min); budget 70/3000)

```
[fast_scan] 123 candidate mints from 11 source tags; 117 with pair data; 19 >= $50,000 liq; 6 pass survivor pre-gates (72s)
[fast_scan] scored TAPP in 71s
[fast_scan] scored BIRB in 79s
[fast_scan] scored ZEC in 79s
[fast_scan] scored HELP in 80s
[fast_scan] scored UGR in 80s
[fast_scan] scored $1 in 81s
[fast_scan] scored GTFS in 81s
# Market scan 2026-12-26 22:05 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,190 (-1.2% 24h), ETH $1,573 (-0.8% 24h), SOL $59.93 (-2.1% 24h)
- Fear & Greed: 15 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.2% (mcap $1.72B, vol $167.50M), pump-fun -0.8% (mcap $671.95M, vol $90.49M)

## Cleanest on real liquidity (younger than 3 days)
Top 4 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 48* | SKIP | [TAPP](https://pump.fun/coin/2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump) | `2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump` | $186.0k | $705.2k | 1.2 d | h24 -9% | #7 Insiders / bundles / LP lock FAIL (+14); #8 Turnover / bot pattern WARN (+4); #11 not checked (+3) |
| 62* | SKIP | [GTFS](https://pump.fun/coin/Hn459m2vcCEgofdS5HfsCNSpMuJmwj7RkZdZSQ3Kpump) | `Hn459m2vcCEgofdS5HfsCNSpMuJmwj7RkZdZSQ3Kpump` | $1.22M | $223.85M | 1.7 d | h24 +48% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.5% (+11.3); #7 Insiders / bundles / LP lock WARN (+5) |
| 69* | SKIP | [UGR](https://pump.fun/coin/7XgKeax3riJM36uhdyZgmGd6HL1PjVpz6Eoj2DKspump) | `7XgKeax3riJM36uhdyZgmGd6HL1PjVpz6Eoj2DKspump` | $1.30M | $263.06M | 15.2 h | h24 +1051140% | #3 Liquidity vs market cap FAIL (+18); #9 Price momentum FAIL (+14); liq/mcap 0.5% (+11.4) |
| 75* | SKIP | [HELP](https://dexscreener.com/solana/FYXEJgKPg1FByQ6nkbsbfL9ePgZWqzkfeRjguFzBHQbZ) | `FYXEJgKPg1FByQ6nkbsbfL9ePgZWqzkfeRjguFzBHQbZ` | $130.7k | $5.98M | 18.5 h | h24 +14584% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 49* | SKIP | [$1](https://pump.fun/coin/GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump) | `GHichsGq8aPnqJyz6Jp1ASTK4PNLpB5KrD6XrfDjpump` | $374.0k | $1.52M | 762.4 d | h24 +201% | #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum WARN (+5); #11 not checked (+3); GATES FAILED: rug-funder link; holders +0.9% in 4h (now 200,019) |
| 57* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.72M | $27.96M | 336.9 d | h24 -8% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 6.1% (+4.6); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 75,087) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.68M | $19.8k | 437.2 d | h24 -3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 4h (now 454,391) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [UGR](https://pump.fun/coin/7XgKeax3riJM36uhdyZgmGd6HL1PjVpz6Eoj2DKspump) | `7XgKeax3riJM36uhdyZgmGd6HL1PjVpz6Eoj2DKspump` | $1.05M | $263.06M | +2% | +18% | +1051138% | 0.6x | liq/mcap 0.4%; lopsided buys/sells 3.82 | 69 |
| [HELP](https://dexscreener.com/solana/FYXEJgKPg1FByQ6nkbsbfL9ePgZWqzkfeRjguFzBHQbZ) | `FYXEJgKPg1FByQ6nkbsbfL9ePgZWqzkfeRjguFzBHQbZ` | $130.7k | $5.98M | -0% | +276% | +14584% | 339.8x | liq/mcap 2.2%; churn 340x vol/liq | 75 |
| [$1PILLY](https://pump.fun/coin/2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump) | `2qTro7ZyghAV1mGFVfboxtjBjSDwd32U6Pf69ThEpump` | $37.0k | $327.9k | +1098% | +1098% | +1098% | 9.2x | thin liq $37.0k; spike (+1098% 1h, +1098% 6h); lopsided buys/sells 21.78; < 1h old | not scored |
| [ZAPP](https://pump.fun/coin/BgHCnHmCWa9hsC9s9LaBuVCoLv36wNp2FRp57V3vpump) | `BgHCnHmCWa9hsC9s9LaBuVCoLv36wNp2FRp57V3vpump` | $38.1k | $344.5k | +510% | +510% | +510% | 9.8x | thin liq $38.1k; spike (+510% 1h, +510% 6h); lopsided buys/sells 6.41; < 1h old | not scored |
| [ZANT](https://pump.fun/coin/dtnW33eVqxCNvt3cFTHe6hYWmBwPyHtjnwdQ6Cjpump) | `dtnW33eVqxCNvt3cFTHe6hYWmBwPyHtjnwdQ6Cjpump` | $77.9k | $516.9k | +21% | +1118% | +1118% | 12.0x | spike (+21% 1h, +1118% 6h) | not scored |
| [$250](https://pump.fun/coin/8HtdQkDMbWP9TkwsYpTjnCymRmGvdWUXNu67Xpyjpump) | `8HtdQkDMbWP9TkwsYpTjnCymRmGvdWUXNu67Xpyjpump` | $32.1k | $242.8k | +307% | +307% | +307% | 10.7x | thin liq $32.1k; spike (+307% 1h, +307% 6h); < 1h old | not scored |

_Timing: total 153s (discovery 70.8s, screen 1.3s, GT prime 0.3s, scoring 80.8s for 7 coins, 7 newly scored). ~20 Helius credits (smart-money discovery 20). HTTP cache hits 7/138; Helius 429s 80; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
