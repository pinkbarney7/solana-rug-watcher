# Last scan 2026-12-17T19:56:56Z - mode: helius (box heartbeat stale (18626 min); budget 30/3000)

```
[fast_scan] 90 candidate mints from 7 source tags; 89 with pair data; 18 >= $50,000 liq; 6 pass survivor pre-gates (72s)
[fast_scan] scored NOAH in 69s
[fast_scan] scored jellyjelly in 75s
[fast_scan] scored SPCX in 76s
[fast_scan] scored ZEC in 76s
# Market scan 2026-12-17 19:56 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $45,854 (+4.9% 24h), ETH $1,487 (+10.3% 24h), SOL $57.70 (+7.4% 24h)
- Fear & Greed: 8 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +9.7% (mcap $1.73B, vol $350.09M), pump-fun +6.7% (mcap $694.90M, vol $137.63M)

## Cleanest on real liquidity (younger than 3 days)
Top 1 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 48* | CAUTION | [NOAH](https://dexscreener.com/solana/5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt) | `5ncjxroYnJJ9DaXQA3gCNRCVDx6XgdioHb1BCXxrcMYt` | $149.3k | $2.03M | 1.1 d | h24 +62% | #3 Liquidity vs market cap WARN (+7); #7 Insiders / bundles / LP lock WARN (+5); liq/mcap 7.3% (+3.2) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [jellyjelly](https://pump.fun/coin/FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump) | `FeR8VBqNRSUD5NtXAj2n3j1dAHkZHfyDktKuLXD4pump` | $4.30M | $69.82M | 686.9 d | h24 +4% | #3 Liquidity vs market cap WARN (+7); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 Insiders / bundles / LP lock WARN (+5); GATES FAILED: rug-funder link; holders +0.0% in 4h (now 145,207) |
| 71* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $6.96M | $16.6k | 428.1 d | h24 +7% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders -0.0% in 4h (now 418,025) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.64M | $15.89M | 204.5 d | h24 +3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.1% in 17h (now 442,966) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [AssCoin](https://pump.fun/coin/6CTVRy1pZ31NwcToLHndZfrVwrtwuZCm2VeFr9J6pump) | `6CTVRy1pZ31NwcToLHndZfrVwrtwuZCm2VeFr9J6pump` | $22.8k | $112.9k | +390% | +390% | +390% | 40.8x | thin liq $22.8k; churn 41x vol/liq; spike (+390% 1h, +390% 6h); < 1h old | not scored |
| [DOOM](https://pump.fun/coin/AfBoqdfR2Fop1ktGjXrv91Yr8v5dGx26y9uuRz8Ypump) | `AfBoqdfR2Fop1ktGjXrv91Yr8v5dGx26y9uuRz8Ypump` | $50.7k | $199.2k | +288% | +288% | +288% | 5.4x | spike (+288% 1h, +288% 6h); < 1h old | not scored |
| [SAKURA ](https://pump.fun/coin/EWiVNxCqNatzV2paBHyfKUwGLnk7WKs9uZTA5jkTpump) | `EWiVNxCqNatzV2paBHyfKUwGLnk7WKs9uZTA5jkTpump` | $52.3k | $277.0k | +80% | +99% | +181% | 2.5x | none flagged (still high risk) | not scored |
| [ASSTRA](https://pump.fun/coin/9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump) | `9XoRJNkmc5zQ1BvZdQU8jMTj2UA6uYJmH728AYTopump` | $32.8k | $82.0k | -2% | -59% | +207% | 97.0x | thin liq $32.8k; churn 97x vol/liq | not scored |
| [SHIBU](https://pump.fun/coin/7HTwXEv4o6iNzFgkhVGnR14QwtWaL2dwSdVLmdN1pump) | `7HTwXEv4o6iNzFgkhVGnR14QwtWaL2dwSdVLmdN1pump` | $15.9k | $57.2k | -7% | -31% | +160% | 48.1x | thin liq $15.9k; churn 48x vol/liq | not scored |
| [WW](https://pump.fun/coin/8rjgC1GsBo4fwuXjq7Hy12SAFxgFxbtSJJSFBYkVpump) | `8rjgC1GsBo4fwuXjq7Hy12SAFxgFxbtSJJSFBYkVpump` | $35.4k | $238.6k | +11% | +57% | +120% | 0.6x | thin liq $35.4k | not scored |

_Timing: total 149s (discovery 71.5s, screen 0.9s, GT prime 0.4s, scoring 76.1s for 4 coins, 4 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 4/93; Helius 429s 55; DEX Screener ok._
_Source gaps: gt_trend_6h: gave up after 3 tries (HTTP 429); gt_pumpswap_vol: gave up after 3 tries (HTTP 429); gt_top_tx: gave up after 3 tries (HTTP 429)_

_Full reports: out/<mint>.md (+ .json)_
```
