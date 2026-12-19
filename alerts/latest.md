# Last scan 2026-12-19T02:07:16Z - mode: helius (box heartbeat stale (20435 min); budget 81/3000)

```
[fast_scan] 130 candidate mints from 10 source tags; 126 with pair data; 29 >= $50,000 liq; 9 pass survivor pre-gates (73s)
[fast_scan] scored USFF in 72s
[fast_scan] scored P27 in 80s
[fast_scan] scored GEN in 81s
[fast_scan] scored SI in 81s
[fast_scan] scored DOF in 82s
[fast_scan] scored ZEC in 82s
[fast_scan] scored SPCX in 83s
[fast_scan] scored CLANKER in 83s
[fast_scan] scored OPENAI in 72s
# Market scan 2026-12-19 02:07 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $46,966 (+4.0% 24h), ETH $1,562 (+7.9% 24h), SOL $59.53 (+6.2% 24h)
- Fear & Greed: 12 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins +4.1% (mcap $1.76B, vol $281.98M), pump-fun +5.1% (mcap $699.82M, vol $118.17M)

## Cleanest on real liquidity (younger than 3 days)
Top 6 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 45* | CAUTION | [CLANKER](https://pump.fun/coin/G67iqh2mqFcJw8ARqiD1rWEd2oR4WTkh4Cqwc94qpump) | `G67iqh2mqFcJw8ARqiD1rWEd2oR4WTkh4Cqwc94qpump` | $52.6k | $165.2k | 5.6 h | h24 +108% | #5 Token / pool age WARN (+5); #7 Insiders / bundles / LP lock WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 53* | SKIP | [GEN](https://dexscreener.com/solana/3pphucRRMansPJAfaj181yE6uLynJDqCb5eumSnbmceY) | `3pphucRRMansPJAfaj181yE6uLynJDqCb5eumSnbmceY` | $173.9k | $97.8k | 1.5 h | h24 +49% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 59* | SKIP | [SI](https://pump.fun/coin/6RmDL8XbpvLvG8sraFDD4ugnRNPVkbyUtW5QNN5ipump) | `6RmDL8XbpvLvG8sraFDD4ugnRNPVkbyUtW5QNN5ipump` | $77.9k | $1.30M | 8.6 h | h24 +1558% | #9 Price momentum FAIL (+14); #3 Liquidity vs market cap WARN (+7); #5 Token / pool age WARN (+5) |
| 62* | SKIP | [P27](https://pump.fun/coin/FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump) | `FqMvLEgsfrorTsjYa73AZG3nQBBjyPfsnWyBG4npump` | $256.6k | $15.67M | 1.1 d | h24 +31% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 1.6% (+10); #7 Insiders / bundles / LP lock WARN (+5) |
| 67* | SKIP | [DOF](https://pump.fun/coin/HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump) | `HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump` | $721.1k | $124.17M | 2.4 d | h24 +26% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |
| 75* | SKIP | [USFF](https://pump.fun/coin/4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump) | `4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump` | $666.9k | $106.35M | 20.5 h | h24 +462420% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); #9 Price momentum FAIL (+14) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 67* | SKIP | [OPENAI](https://dexscreener.com/solana/PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF) | `PreweJYECqtQwBtpxHL171nL2K6umo692gTm7Q3rpgF` | $568.5k | $2.07M | 458.9 d | h24 +6% | #2 Authorities / extensions FAIL (+40); #6 Top-10 holders (excl. pools/programs) FAIL (+5); #7 unknown (+3); GATES FAILED: authorities, rug-funder link; holders -0.0% in 3h (now 165,985) |
| 72* | SKIP | [SPCX](https://dexscreener.com/solana/SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb) | `SPCXxcqXj6e5dJDVNovHN8744zkbhM2bYudU45BimGb` | $4.58M | $16.30M | 205.8 d | h24 +3% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.2% in 6h (now 445,337) |
| 73* | SKIP | [ZEC](https://dexscreener.com/solana/A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS) | `A7bdiYdS5GjqGFtxf17ppRHtDKPkkRqbKtR27dxvQXaS` | $7.16M | $16.9k | 429.4 d | h24 +4% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) WARN (+4); GATES FAILED: authorities, rug-funder link; holders +0.0% in 3h (now 417,041) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [USFF](https://pump.fun/coin/4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump) | `4zbwsvuVvWmPxDS86AdiGZYzffM7TwZ4KhhJ1Eu5pump` | $666.8k | $106.33M | +2% | +8% | +462345% | 0.5x | liq/mcap 0.6%; lopsided buys/sells 371.93 | 75 |
| [USFF](https://pump.fun/coin/d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump) | `d5uta73dmjDdqSkjXKtToxDhXNA1Vnvs5N1uyyZpump` | $228.6k | $12.48M | +3% | +16% | +53796% | 2.0x | liq/mcap 1.8%; lopsided buys/sells 35.60 | not scored |
| [TRD](https://dexscreener.com/solana/GgtUuzTC5v4KbAyrARs4GeBc7WQn447XHEayyBVwkWHe) | `GgtUuzTC5v4KbAyrARs4GeBc7WQn447XHEayyBVwkWHe` | $16.4k | $50.4k | +591% | +591% | +591% | 1.0x | thin liq $16.4k; spike (+591% 1h, +591% 6h); lopsided buys/sells 5.54; < 1h old | not scored |
| [SI](https://pump.fun/coin/6RmDL8XbpvLvG8sraFDD4ugnRNPVkbyUtW5QNN5ipump) | `6RmDL8XbpvLvG8sraFDD4ugnRNPVkbyUtW5QNN5ipump` | $77.9k | $1.30M | +11% | +255% | +1558% | 19.2x | none flagged (still high risk) | 59 |
| [Claude](https://pump.fun/coin/ErpLqEnRVLYNbyNCDsbkdyh4HHyZXH9QRKHqkdXgpump) | `ErpLqEnRVLYNbyNCDsbkdyh4HHyZXH9QRKHqkdXgpump` | $63.3k | $301.0k | +32% | +490% | +490% | 9.0x | spike (+32% 1h, +490% 6h); lopsided buys/sells 3.78 | not scored |
| [ANGELS](https://pump.fun/coin/DoxqufJmcBrdXMkNPKTjdAxtcnBaogJjm4qr6Ay7pump) | `DoxqufJmcBrdXMkNPKTjdAxtcnBaogJjm4qr6Ay7pump` | $34.0k | $261.8k | +51% | +433% | +433% | 24.2x | thin liq $34.0k; spike (+51% 1h, +433% 6h) | not scored |

_Timing: total 217s (discovery 71.2s, screen 1.4s, GT prime 0.4s, scoring 143.6s for 9 coins, 9 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 9/175; Helius 429s 105; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
