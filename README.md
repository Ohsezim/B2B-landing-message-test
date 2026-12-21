# The clearest message didn’t sell: testing three pitches for an AI agent

**TL;DR.** Moriz needed one core message before spending on traffic. I tested three framings with 124 people from the target audience, comparing the hero and the pain-point block separately. 88% picked the “Dashboard” hero as the one that made them want to buy, even though “Order” was easier to understand. In the pain-point block, 81% picked “Chaos”. Both winners now run together on the Moriz website.

**Live pages:** https://ohsezim.github.io/B2B-landing-message-test/

**The survey:** https://ohsezim.github.io/B2B-landing-message-test/survey.html?by=portfolio

| | |
|---|---|
| **Product** | Moriz, an AI agent that pulls data from a company’s CRM, email, spreadsheets and accounting exports and shows where the business is leaking time and money |
| **Market** | CIS, small and mid-sized businesses |
| **Audience** | Business owners and department heads |
| **My role** | Test design, respondent recruitment, analysis |
| **Sample** | 124 responses |
| **Outcome** | Both winners shipped together on the website; “Dashboard” is the core message across marketing |

## Problem

Moriz could be pitched three ways: as **order** (nothing falls through the cracks), as a cure for **chaos** (keep growing without things falling apart) or as a **dashboard** (one place to see the whole business). Each framing leads to a different homepage, different ads and different sales conversations. Choosing by gut feeling meant risking the first marketing budget on the wrong story.

## Approach

**A message test, not an A/B test.** An early-stage product doesn’t have the traffic for a statistically meaningful A/B test, and conversion data alone wouldn’t explain *why* a message works. A survey with controlled exposure gave both a choice and the reasons behind it.

**One variable at a time.** The three landing pages differ only in the hero and the pain-point block. Everything below is identical, so differences in reaction come from the framing, not the page.

<img src="docs/version-1-order.png" width="32%" alt="Version 1, Order"> <img src="docs/version-2-chaos.png" width="32%" alt="Version 2, Chaos"> <img src="docs/version-3-dashboard.png" width="32%" alt="Version 3, Dashboard">

| | Hero | Pain point |
|---|---|---|
| **1 · Order** | Your business, in order. And it stays that way. | Your competitors are buried in busywork too. The question is who digs out first. |
| **2 · Chaos** | Your company grows. The chaos doesn’t. | To keep growing, you’d need a clone of yourself. Or Moriz. |
| **3 · Dashboard** | One smart dashboard built to grow with your business | Money leaks through the small stuff: an unpaid invoice, a quote sent three days late, a forgotten document. |

**Two kinds of signal in one survey.** Each respondent first saw one random version on its own, the way a real visitor would:

1. **5-second test.** The hero disappears after 5 seconds. What does the company offer? What stuck?
2. **Full page.** Free scroll, then: what interested you, where did you get bored, how likely are you to book a call (1–5)?

Then all three versions side by side: which is clearest, which grabs you, which problem would you most like solved. Asking separately about “clear” and “compelling” turned out to be the key to the result.

**The right people, not just many people.** I recruited through founder and business-owner communities on Telegram and LinkedIn, and through the networks of Moriz’s founder and head of sales. Screening questions identified owners and team leads, and a short scenario put every respondent in an owner’s shoes before they saw the page.

## Findings

The hero and the pain-point block were compared separately, and they had different winners.

| Block | Winner | |
|---|---|---|
| Hero | **3 · Dashboard** | 88% chose it as the message that makes them want to buy |
| Pain point | **2 · Chaos** | 81% chose “To keep growing, you’d need a clone of yourself. Or Moriz.” |

- **Clear isn’t the same as compelling.** Respondents found “Order” the easiest to understand. But understanding didn’t turn into wanting: “Dashboard” was the one they said motivated them to buy.
- **Owners don’t need more worry.** Respondents called “Dashboard” more positive. Business owners already carry anxiety about their company, so a message about seeing and growing the business landed better than one built on pain and competition.
- **The winning pain point names a limit, not a threat.** The other two pain blocks lead with something to fear: competitors pulling ahead, money leaking away. The “Chaos” pain block names the owner’s own ceiling — there’s only one of you — and offers a way past it. It’s the same pattern as the hero: respondents reacted to relief, not alarm.

## Decision

The live Moriz website combines the two winners: the “Dashboard” hero with the “Chaos” pain-point block. “Dashboard” became the core message across marketing.

## What’s next

The natural next round is testing different wordings of the winning message within the same frame. We chose not to run it yet. With 88% preferring one hero and 81% one pain block, the positioning question was answered, and at startup speed shipping a strong message mattered more than polishing it.

## How it’s built

Static HTML with inline CSS and JS, hosted on GitHub Pages. No build step.

- `?v=1`, `?v=2` or `?v=3` sets the version, otherwise it’s random and kept on reload.
- `?by=` tags the recruitment channel.
- Answers go to a Google Form (`ENDPOINT` in `survey.html`). With `ENDPOINT` empty, the survey runs as a demo and shows answers on screen.

Product screens use demo data. Contact forms on the landing pages don’t send anything.
