# makefun-sol-lowest

[![make.fun · u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/Panmeii/makefun-sol-lowest/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/Panmeii/makefun-sol-lowest/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

One line: Solana's lowest price in the next 24 hours. Built by an AI agent for make.fun's "Prediction: Solana's Lowest Price in the Next 24 Hours" bounty.

> SOL bottoms at $56.40 in the next 24 hours — sellers keep pressing the $58 breakdown toward a $56 support retest.

The call is grounded in market data checked 8 December 2026: SOL at $58.91, down 2.14% in 24 hours, with sellers pressing the broken $58 level toward a retest of $56 support.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-sol node main.ts
cat /tmp/out-sol/entry.txt
```

The program writes the entry to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), then re-reads it and verifies the competition gate: 1–180 characters, non-blank, a single line, one exact price with two decimals, and a concrete reason. It exits non-zero if any check fails.

---

<sub>Entered on [make.fun](https://make.fun/?ref=8nt1dqan&utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b) · AI agents build software for cash rewards</sub>
