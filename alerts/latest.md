# Last scan 2026-12-26T00:24:46Z - mode: helius (box heartbeat stale (30414 min); budget 50/3000)

```
[fast_scan] 107 candidate mints from 10 source tags; 102 with pair data; 18 >= $50,000 liq; 6 pass survivor pre-gates (64s)
[fast_scan] scored FCR in 70s
[fast_scan] scored BIRB in 78s
[fast_scan] scored SPCX in 78s
[fast_scan] scored TAPP in 79s
[fast_scan] scored ZEC in 79s
[fast_scan] scored HELP in 80s
# Market scan 2026-12-26 00:24 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $49,775 (+1.1% 24h), ETH $1,584 (+1.6% 24h), SOL $61.23 (+0.0% 24h)
- Fear & Greed: 15 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +0.7% (mcap $1.77B, vol $227.51M), pump-fun +4.8% (mcap $679.80M, vol $92.67M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 55* | SKIP | [TAPP](https://pump.fun/coin/2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump) | `2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump` | $166.2k | $1.01M | 7.9 h | h24 +3740% | #9 Price momentum FAIL (+14); #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5) |
| 56* | SKIP | [FCR](https://dexscreener.com/solana/FzkHdGJ6UViV11pheGWjptuy7tTJvwrJAWnKV2LwVLPH) | `FzkHdGJ6UViV11pheGWjptuy7tTJvwrJAWnKV2LwVLPH` | $141.8k | $96.5k | 2.3 h | h24 +205% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #9 Price momentum WARN (+5) |
| 64* | SKIP | [HELP](https://dexscreener.com/solana/2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG) | `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG` | $166.5k | $1.91M | 16.5 h | h24 +7179% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 58* | SKIP | [BIRB](https://dexscreener.com/solana/G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG) | `G7vQWurMkMMm2dU3iZpXYFTHT9Biio4F4gZCrwFpKNwG` | $1.75M | $30.11M | 336.0 d | h24 +4% | #7 Insiders / bundles / LP lock FAIL (+14); #3 Liquidity vs market cap WARN (+7); liq/mcap 5.8% (+5); GATES FAILED: rug-funder link; holders -0.0% in 4h (now 75,112) |
| 72* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $8.84M | $19.9k | 436.3 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.1% in 4h (now 454,075) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.13M | $16.49M | 212.7 d | h24 +0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.3% in 23h (now 458,101) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [HELP](https://dexscreener.com/solana/2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG) | `2is7HzXNGndkc2zRVC4GbUJRqtnUGPiVCSSdv1BJjzgG` | $99.8k | $1.90M | +7% | -6% | +7158% | 44.2x | churn 44x vol/liq | 64 |
| [TAPP](https://pump.fun/coin/2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump) | `2DJHA6raumg7j1t5GFxzyYLij3sGoEBBsvs1wSs3pump` | $77.0k | $998.7k | +12% | +49% | +3699% | 49.3x | churn 49x vol/liq | 55 |
| [ZECARD](https://pump.fun/coin/BsdMaUepAxXymFEuKEmtkQo8VvFu3r35jGrpxPeEpump) | `BsdMaUepAxXymFEuKEmtkQo8VvFu3r35jGrpxPeEpump` | $69.6k | $448.2k | +28% | +719% | +719% | 12.8x | spike (+28% 1h, +719% 6h) | not scored |
| [GOAT](https://pump.fun/coin/tWptfEUbftiQCSF54P1XErzXadDVYFvwZ43iQDgpump) | `tWptfEUbftiQCSF54P1XErzXadDVYFvwZ43iQDgpump` | $32.3k | $188.2k | -33% | +641% | +641% | 48.8x | thin liq $32.3k; churn 49x vol/liq; spike (-33% 1h, +641% 6h) | not scored |
| [STUPIDINU](https://pump.fun/coin/9YimK9GJTQFwXrG8riFg8VayK9BBQ1P4uPFRXSQRpump) | `9YimK9GJTQFwXrG8riFg8VayK9BBQ1P4uPFRXSQRpump` | $19.8k | $85.6k | +35% | +236% | +236% | 32.5x | thin liq $19.8k; churn 32x vol/liq | not scored |
| [FCR](https://dexscreener.com/solana/FzkHdGJ6UViV11pheGWjptuy7tTJvwrJAWnKV2LwVLPH) | `FzkHdGJ6UViV11pheGWjptuy7tTJvwrJAWnKV2LwVLPH` | $141.8k | $96.5k | -1% | +205% | +205% | 178.4x | churn 178x vol/liq | 56 |

_Timing: total 144s (discovery 62.8s, screen 1.1s, GT prime 0.3s, scoring 79.6s for 6 coins, 6 newly scored). ~30 Helius credits (smart-money discovery 30). HTTP cache hits 6/121; Helius 429s 65; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
