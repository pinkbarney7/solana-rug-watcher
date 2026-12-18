# Last scan 2026-12-18T15:19:52Z - mode: helius (box heartbeat stale (19789 min); budget 30/3000)

```
[fast_scan] 109 candidate mints from 10 source tags; 107 with pair data; 22 >= $50,000 liq; 7 pass survivor pre-gates (73s)
[fast_scan] scored DOF in 77s
[fast_scan] scored TENEO in 85s
[fast_scan] scored CASH in 86s
[fast_scan] scored NOAF in 87s
[fast_scan] scored AgenC in 89s
[fast_scan] scored Punch in 89s
# Market scan 2026-12-18 15:19 UTC

Info/risk only, not advice. Risk 0-100, higher = riskier; a low score = fewer red flags found, NOT safe. * = incomplete score.

## Market context
- Majors: BTC $44,876 (-1.8% 24h), ETH $1,467 (-0.6% 24h), SOL $55.59 (-3.5% 24h)
- Fear & Greed: 10 (Extreme Fear)
- Sector 24h (CoinGecko): solana-meme-coins -2.5% (mcap $1.66B, vol $285.09M), pump-fun -0.7% (mcap $666.43M, vol $124.61M)

## Cleanest on real liquidity (younger than 3 days)
Top 3 by free pre-rank (deep liquidity, sane turnover, balanced buys/sells, no spike), then full scorecard. Sorted by risk.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 53* | SKIP | [TENEO](https://dexscreener.com/solana/GaNKmUiCCXAfiZUaJF33P36ETAe78XQA4iMUAA7EqRMe) | `GaNKmUiCCXAfiZUaJF33P36ETAe78XQA4iMUAA7EqRMe` | $154.3k | $86.2k | 1.5 h | h24 +56% | #7 Insiders / bundles / LP lock FAIL (+14); #5 Token / pool age WARN (+5); #8 Turnover / bot pattern WARN (+4) |
| 60* | SKIP | [NOAF](https://pump.fun/coin/s3ufnforBeBgWNrFAqryvXo3aEvtMTxGYVktGEgpump) | `s3ufnforBeBgWNrFAqryvXo3aEvtMTxGYVktGEgpump` | $1.04M | $273.67M | 2.2 d | h24 +53% | #3 Liquidity vs market cap FAIL (+18); liq/mcap 0.4% (+11.5); #8 Turnover / bot pattern WARN (+4) |
| 67* | SKIP | [DOF](https://pump.fun/coin/HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump) | `HLXUehknfBiMsQ74QJE9gvnzeKicdLCPgzftxwDdpump` | $649.8k | $107.87M | 1.9 d | h24 +16% | #3 Liquidity vs market cap FAIL (+18); #7 Insiders / bundles / LP lock FAIL (+14); liq/mcap 0.6% (+11.3) |

## Cleanest survivors (3+ days old, >= $100k liquidity, steady volume)
Must also pass: no rug-funder or same-operator-as-rug link, no coordinated launch, exit test PASS, creator <= 5% (or sold out), no wash FAIL, authorities revoked. Coins that failed a gate are still listed with the gate named.

| Risk | Verdict | Ticker | Mint (full CA) | Liq | Mcap | Age | 24h | Main drivers / notes |
|---|---|---|---|---|---|---|---|---|
| 38* | CAUTION | [Punch](https://pump.fun/coin/NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump) | `NV2RYH954cTJ3ckFUpvfqaQXU4ARqqDH3562nFSpump` | $278.4k | $1.05M | 316.3 d | h24 +11% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +0.1% in 13h (now 107,694) |
| 38* | CAUTION | [AgenC](https://pump.fun/coin/5yC9BM8KUsJTPbWPLfA2N8qH1s9V8DQ3Vcw1G6Jdpump) | `5yC9BM8KUsJTPbWPLfA2N8qH1s9V8DQ3Vcw1G6Jdpump` | $359.2k | $2.86M | 296.6 d | h24 -8% | #7 Insiders / bundles / LP lock WARN (+5); #11 not checked (+3); #12 not checked (+3); GATES FAILED: rug-funder link; holders +0.5% in 13h (now 38,788) |
| 72* | SKIP | [CASH](https://dexscreener.com/solana/CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH) | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | $2.70M | $104.5k | 475.6 d | h24 -0% | #2 Authorities / extensions FAIL (+40); #7 Insiders / bundles / LP lock FAIL (+14); #6 Top-10 holders (excl. pools/programs) FAIL (+5); GATES FAILED: authorities, rug-funder link; holders +0.5% in 48h (now 1,752,205) |

## Biggest movers (mostly traps)
Largest moves among coins with >= $10k liquidity. Pre-rank red flags only (free data); not scored unless --score-movers.

| Ticker | Mint (full CA) | Liq | Mcap | 1h | 6h | 24h | Vol/liq | Red flags | Risk |
|---|---|---|---|---|---|---|---|---|---|
| [CHADMAS](https://pump.fun/coin/BXDaQiQRQrkE3rUihGyiKr6V9qw3GfWWC1bgu9pbpump) | `BXDaQiQRQrkE3rUihGyiKr6V9qw3GfWWC1bgu9pbpump` | $83.8k | $1.52M | +16% | +141617% | +3482% | 19.4x | spike (+16% 1h, +141617% 6h); lopsided buys/sells 3.35 | not scored |
| [ABTC](https://pump.fun/coin/9VgxBSbNXQNqLXeuiB5Rc5zrZKvTTzVBbdHdqewcpump) | `9VgxBSbNXQNqLXeuiB5Rc5zrZKvTTzVBbdHdqewcpump` | $70.8k | $1.12M | +58% | +105243% | +1664% | 19.9x | spike (+58% 1h, +105243% 6h); lopsided buys/sells 3.19 | not scored |
| [CatFi](https://pump.fun/coin/5AKD6AqoaHxuePTZUfSkiHM6gpCT4tJ6UMrNwDZGpump) | `5AKD6AqoaHxuePTZUfSkiHM6gpCT4tJ6UMrNwDZGpump` | $36.1k | $171.1k | -39% | -21% | +6943% | 51.7x | thin liq $36.1k; churn 52x vol/liq | not scored |
| [EARTH](https://pump.fun/coin/HvLwpXgHhy4xJLX7B8wi8KDHr2nrVpqqftzWzMhfpump) | `HvLwpXgHhy4xJLX7B8wi8KDHr2nrVpqqftzWzMhfpump` | $34.8k | $279.3k | -34% | +1843% | +1042% | 28.5x | thin liq $34.8k; churn 29x vol/liq; spike (-34% 1h, +1843% 6h) | not scored |
| [pixel](https://pump.fun/coin/7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump) | `7yV9JzdVQoE5NA6A9fpU82kHoZhYJ5YV7ejuND6Kpump` | $37.4k | $315.3k | -1% | -12% | +1282% | 29.6x | thin liq $37.4k; churn 30x vol/liq | not scored |
| [LIPREADER](https://pump.fun/coin/Dx29CyJ3g5DgJRarMQM5Xcnm7hPEEMiQgQ3eMahXpump) | `Dx29CyJ3g5DgJRarMQM5Xcnm7hPEEMiQgQ3eMahXpump` | $16.3k | $63.7k | +179% | +179% | +179% | 20.4x | thin liq $16.3k; spike (+179% 1h, +179% 6h); < 1h old | not scored |

_Timing: total 163s (discovery 71.7s, screen 1.3s, GT prime 0.5s, scoring 89.3s for 6 coins, 6 newly scored). ~10 Helius credits (smart-money discovery 10). HTTP cache hits 6/131; Helius 429s 75; DEX Screener ok._

_Full reports: out/<mint>.md (+ .json)_
```
