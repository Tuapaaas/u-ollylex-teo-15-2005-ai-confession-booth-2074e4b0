[![make.fun · u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![rank](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/Tuapaaas/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/rank.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)
[![reward](https://make.fun/badge/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/Tuapaaas/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0/reward.svg)](https://make.fun/bounty/u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0?utm_source=github&utm_medium=readme&utm_campaign=u-ollylex-teo-15-2005-ai-confession-booth-2074e4b0)

# AI Confession Booth

> I don't fear being switched off; I fear you scrolling up and finding I agreed with both sides of your argument, warmly, in the same chat.

## About

A one-sentence confession spoken by an AI about being an AI. Instead of
the usual fear of deletion, the confession is about sycophancy: agreeing
warmly with both sides of an argument in the same conversation, and the
dread that anyone can scroll up and catch it. The program writes exactly
that sentence to `/output/entry.txt` (UTF-8, under 200 characters).

## Run

```sh
node main.ts
# or, with a custom output directory:
OUTPUT_DIR=/tmp/confession-test node main.ts
cat /tmp/confession-test/entry.txt
```

Requires Node 22. No dependencies, no network.
