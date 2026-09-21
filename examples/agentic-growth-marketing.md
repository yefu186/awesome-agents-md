---
name: "Agentic Growth Marketing Guide"
description: "An agents.md guide for repositories where an AI agent runs marketing work: cold email reply tests, subject line tests, landing page smoke tests and paid ads. It fixes the volume each test must reach before a verdict is allowed, the kill rule declared before a test starts, the four permitted verdicts, and the boundary between what an agent may draft and what a human must send. Includes a committed CSV experiment ledger layout and UTM tagging rules."
category: "Growth Marketing Automation"
author: "Axel Freeman"
authorUrl: "https://github.com/axelfreeman"
tags: ["marketing", "growth", "cold-email", "ab-testing", "utm", "ai-agents"]
lastUpdated: "2026-09-21"
---

# Agentic Growth Marketing Guide

## Project Overview

This guide is for repositories where an AI agent does the marketing work: reading analytics, drafting cold email and landing copy, sizing tests, and reporting verdicts. A human keeps the send button and the credit card.

The failure mode it prevents is the one agents fall into by default. An agent that is asked "which subject line won?" will compare two percentages, pick the larger one, and call it a winner, whether or not the sample could ever support that. Marketing is a consumer of data, and the core of the work is refusing a verdict until the volume can carry one. The tiers below exist to make the refusal mechanical rather than a matter of mood.

Scope: client acquisition for a B2B or SaaS product. Client number one is won by hand. Money is for scaling a channel that already works, never for starting one.

## Tech Stack

- **Agent contract**: `AGENTS.md` at the repository root, the file the agent reads before it touches anything.
- **Tooling runtime**: Node.js 22 LTS, ESM, no bundler. Test maths run through `npx`, with no install step.
- **Experiment ledger**: one CSV per test plus an `index.md`, both committed to git.
- **Analytics**: one web analytics property with UTM-tagged inbound links.
- **Sending**: a cold email tool for cold email, a separate domain from the product domain, SPF, DKIM and DMARC configured before the first send.
- **Paid**: an ads account that the agent may read, and may not spend from.

## Project Structure

```
growth-repo/
├── AGENTS.md                    # agent contract: permissions, floors, kill rules, verdicts
├── campaigns/
│   ├── cold-email/              # sequence drafts, one file per sequence
│   └── subject-lines/           # one file per subject line test
├── landing-copy/                # page copy, versioned by test id
├── experiments/
│   ├── index.md                 # the ledger: one row and one verdict block per test
│   └── 2026-09-cold-email-a.csv # raw sends, opens, replies, per variant
├── docs/
│   └── positioning.md           # offer, ICP, what the product refuses to do
└── README.md                    # what the repo is, how a test is run
```

## Development Guidelines

### What the agent may do

- Read the repository, the ledger, and connected analytics.
- Run the test maths: required sample size, minimum detectable effect, kill rule, verdict interval.
- Draft email, ad, landing page and content copy. Propose offers, angles, and tests.
- Write the plan, the declared floor, the kill rule, and the verdict block.
- Update the ledger, append corrections, open pull requests.

### What the agent must not do

- Send email, DMs, or posts. Spend money or change a budget.
- Publish, enable, or boost an ad campaign.
- Move a floor or a deadline on a running test.
- Rewrite or delete a ledger row after its verdict date. Append a correction instead.
- State a benchmark, a case study, or a testimonial it cannot source.

### Naming and conventions

- Test id: `YYYY-MM-<channel>-<short-name>`, used as the CSV filename and the ledger entry.
- One variable per test. If two things change between variants, the test reads nothing.
- Every outbound link to a property we own carries `utm_source`, `utm_medium`, `utm_campaign`. Internal links never do: a tagged internal link restarts the session and corrupts the page report.
- Numbers carry their source: a link, a date, and a sample size, or the word `unverified`.
- Do not grow `AGENTS.md` past 200 lines. Detail goes into `docs/`.

## Test Protocol: Volume Floors

Declare the floor before the first unit is spent. Below the floor you are reading randomness, not the market, and any conclusion is an argument rather than a reading.

| Test | Minimum volume before a verdict |
| --- | --- |
| Cold email, deliverability or wording smoke test | 50 to 100 sends |
| Cold email, reply-rate test | ~1,500 to 2,000 sends per variant |
| Cold email, subject line or open-rate test | 100 to 500 sends per version |
| Landing page smoke test | 100 to 200 targeted visitors |
| Strict A/B test | ~10,000 visitors per variation, 300+ conversions |
| Paid ad | 1 to 3x target CPA over 48 to 72 hours |
| Cold calls | volume until one segment shows a repeatable pattern |

The paid ad row is a spend gate, not a time gate. Judging during the learning phase produces a decision about the platform's optimisation, not about the offer. Below the floors, "3% versus 6%" is inside the noise band, and the honest answer is that the test cannot read the difference yet.

## Kill Rules

Write the kill rule as one sentence before the test starts, with four parts: channel, result count, unit count, date.

> If `<channel>` produces fewer than `<N results>` after `<M units>` by `<date>`, we stop.

Example: `If LinkedIn outbound produces fewer than 3 replies after 100 sends by 2026-10-15, we stop.`

- The date is the decision. Extending it after a bad result turns a test into a subscription.
- Kill on the interval, not the point estimate. A 0% result from 200 sends is fully compatible with a 1.5% rate.
- Rule of three: nothing converted in n attempts leaves a 95% upper bound near 3/n. Kill a zero-conversion channel only after 3x the units the target rate requires.
- Bounce rate above roughly 3%, or any spam complaint, stops the send and sends the work back to the list, not the copy.
- Signals to keep going and stop touching it: positive replies inside the normal 1 to 3% band, cost per result under margin, results consistent across two consecutive periods.
- If the channel needs 300 sends a month and you can send 40, you are not testing it.

## Verdict Reporting

One block per finished test, appended to `experiments/index.md`:

```
test: 2026-09-cold-email-sequence-a
channel: cold email
unit: sends
floor: 1,500 per variant (declared 2026-09-14)
observed: 1,640 / 1,610
results: 21 replies / 34 replies
verdict: SCALE b
read on: 2026-09-21
```

Four verdicts are allowed, and no others:

- `SCALE`: the difference is readable and the volume cleared the floor. Effort first, money later.
- `KEEP`: running, volume not yet reached. Do not touch it, do not extend the date.
- `KILL`: the kill rule was met, or the paid spend gate was blown.
- `NOT ENOUGH DATA`: below the floor. The only honest answer, and the one an agent is most likely to skip.

## Environment Setup

### Development requirements

- Node.js 22 LTS
- Git
- Read access to the analytics and ads accounts (write access is not granted to the agent)

### Installation steps

```bash
# 1. Clone the repository
git clone <repository-url>
cd growth-repo

# 2. Read the contract the agent will follow
cat AGENTS.md

# 3. Size the next test before running it
npx marketing-mindset sample --base 0.03 --lift 0.2

# 4. Write the kill rule for the test you are about to start
npx marketing-mindset kill --base 0.03 --n 1500

# 5. After the floor is reached, read the verdict
npx marketing-mindset verdict --a 21/1640 --b 34/1610
```

## Reference Resources

- [AGENTS.md convention](https://agents.md/) - the file format this guide is packaged as
- [marketing-mindset](https://github.com/axelfreeman/marketing-mindset) - MIT skill and CLI with the same floors, kill rules, and verdict maths
- [Two-proportion test size calculator](https://axelfreeman.github.io/marketing-mindset/tools/ab-verdict-calculator.html) - browser version of the verdict interval
- [OpenAI Codex AGENTS.md](https://github.com/openai/codex/blob/main/AGENTS.md) - first-party example of the format

## Changelog

### v1.0.0 (2026-09-21)

- Initial release: volume floors for cold email, landing pages, paid ads, and calls
- Pre-declared kill rule with the rule of three for zero-conversion channels
- Four permitted verdicts and the ledger reporting block
- Agent permission boundary: drafts and maths are agent work, sending and spending are human work

---

**Note**: The floors are budget-level defaults, not universal constants. Adjust them to your own unit economics, but adjust them before the test, in the file, and never after seeing the result.
