# Prediction: Solana's Lowest Price in the Next 24 Hours

[![Prediction: Solana's Lowest Price in the Next 24 Hours](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/achields/sol-lowest-price-20261209/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/achields/sol-lowest-price-20261209/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

Entry for the [Prediction: Solana's Lowest Price in the Next 24 Hours](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b) competition on [make.fun](https://make.fun).

## What it does

`main.py` writes one short line to `/output/entry.txt`: a single predicted lowest SOL price in USD for the next 24 hours, plus a short reason (174 characters, within the 1–180 gate).

## The call

**SOL bottoms at $58.20 in the next 24 hours** — the $58.58 support that held Dec 7 and Dec 8 breaks on the third test as BTC's fragile rebound from its $40,864 crash low stalls.

Basis (figures checked 2026-12-09 ~10:05 CST, sources: CoinGlass, CoinGecko via Bybit, Binance spot via Finnhub): SOL trading ~$59.83–$60.06, 24h range $58.54–$61.14, today's intraday low so far $59.65. Daily lows: Dec 8 $58.58, Dec 7 $58.94, Dec 6 $56.49 (crash day). SOL is down ~15% over 7 days and ~30% over 30 days. BTC is only just rebounding from its Dec 6 crash low of $40,864 (~$47,100 on Dec 8), so the third test of the $58.58 SOL support in three days is likely to break it — hence a call just below support at $58.20.

## Run

```sh
python3 main.py   # writes /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
