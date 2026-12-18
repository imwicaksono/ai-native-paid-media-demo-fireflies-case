# AI-native paid media: a working system

**[Open the live dashboard](https://imwicaksono.github.io/ai-native-paid-media-demo-fireflies-case/)**  (or download `index.html` and open it: one file, no internet needed)

> **Unofficial concept · not affiliated with Fireflies.ai.** A concept project showing how paid media can be run as a system.
> **Every campaign number is simulated.** The system is real. The results are not.
>
> **Fireflies logo:** The Fireflies name and logo belong to Fireflies.ai. The logo was taken from a public image search, not from an official brand kit. No licence is granted or implied. It is shown for this concept only and will be removed on request.

![Dashboard preview](preview.png)

## What it is
A paid-media system for one product across Google Search, Bing, Meta and YouTube, built with Claude Code. The page is its "client report":
8 simulated weeks run through a results loop, with a verdict and a plain-English reason for every ad, ad group and video cut, the message
the loop would send the team, next week's plan, and the creative tied to its results.

## A two-minute tour
1. **Overview:** cost per paying customer against a payback target worked out from price and margin, not typed in.
2. **Click any week** in a chart: the whole page switches to that week.
3. **Scoreboard:** every ad with its verdict (scale, fix, pause, hold, too small to read) and why.
4. **What the system says to do:** the team message and the budget plan, with a +30% a week cap.
5. **Before anything is launched:** a launch check across all the tools, with what a person must still finish listed, not hidden.

## How it was checked
- **354 automated checks pass** across 5 tools. Each tool checks its input first and writes nothing if something is wrong.
- The numbers on the page are **recounted from the raw data by separate code**, and a tampering test proves that comparison can fail.
- A **launch check** compares what the tools made: 21 checks pass, 0 blocked, 8 items still open for a person.

## Honest limits
- A simulation cannot prove a system works. The improvement is partly built in, because the simulated marketer follows the loop's rules.
  What it shows is how results are read, decided and communicated.
- Video cuts are made from still ads (no footage or sound). Nothing was launched. No ad accounts were connected.
- Not built: Meta bulk upload, retargeting and awareness, a second product.

Built by [Imam Wicaksono](https://www.linkedin.com/in/mohamad-imam-wicaksono/).

Page built 2026-12-18. How each step works is on the page, under "How it is built".
