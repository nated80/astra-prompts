# Astra Prompts

**A 90% win rate can still lose $60.** Try this with any AI chat.

```text
Check this win rate. Show total P&L, average per trade, and what’s missing.
Show the arithmetic. Separate observed results from any prediction.
Hypothetical sample, before fees: 9 trades gained $10 each. One lost $150.
```

Nine wins bring in $90. One loss takes out $150. That leaves **−$60 total, or −$6 per trade**, before fees. Ten trades tell us very little about future performance.

[Open the full win-rate check](prompts/win-rate.md) · [Find the catch in an AI side hustle](prompts/side-hustle.md) · [Write a better launch post](prompts/launch-post.md)

## Pick a prompt

Open a title and copy the code block. Each one has a fictional example and a way to check the answer. Replace the example with your own material.

| # | Prompt | When to use it |
|---|---|---|
| 01 | [Check a 90% win rate](prompts/win-rate.md) | See how one loss can wipe out nine wins. |
| 02 | [Count wallets, then people](prompts/wallet-count.md) | Check an adoption chart after an airdrop. |
| 03 | [Put an unlock in context](prompts/unlock.md) | Find the denominator behind a big token number. |
| 04 | [Trace a yield headline](prompts/yield.md) | Separate fees from incentives and annualization. |
| 05 | [Audit a side hustle](prompts/side-hustle.md) | Turn a revenue screenshot into an hourly estimate. |
| 06 | [Judge an AI agent race](prompts/agent-race.md) | Find the hidden difference between two bot tests. |
| 07 | [Price the time saved](prompts/time-saved.md) | Include setup, review and the cost of fixing mistakes. |
| 08 | [Catch a recycled source](prompts/source-check.md) | Tell three links from three independent tests. |
| 09 | [Write a launch post](prompts/launch-post.md) | Give someone a reason to try the prompt today. |
| 10 | [Translate a project pitch](prompts/jargon.md) | Get one concrete use case out of a buzzword pile. |
| 11 | [Storyboard a silent demo](prompts/clip.md) | Make a result understandable with the sound off. |
| 12 | [Ask a sharper question](prompts/reply.md) | Challenge the math without starting a fight. |

## Use the interactive version

Download [index.html](index.html) with GitHub’s **Download raw file** button and open it in a browser. Search, edit the examples, adjust the sample loss and copy a finished prompt. Everything runs locally. No account, package installation, API key, wallet connection or analytics. The page prepares text for you to paste into your preferred AI service.

Keep seed phrases, keys, account details, private chats and identifying information out of your inputs. AI can invent details. Check original sources, calculations and dates. This collection is for education and content creation. It offers no trading signals.

## Suggest a test

Send [@nated80](https://x.com/nated80) a public claim or a redacted example with the detail you want checked. A good test includes one question that could change the conclusion.

## Maintain the collection

Edit `prompts.json` and the templates in `scripts/`. Run `python3 scripts/build.py` from the repository root with Python 3.9 or newer. The generated Markdown pages and standalone HTML need no server.
