# Moriz: which message sells an AI agent to SMB owners?

Three landing pages, one product, one question: which hero message makes a small-business owner want to buy? I designed a message test, recruited 124 people from the target audience and found that the clearest message wasn’t the one that sold.

**Live pages:** https://ohsezim.github.io/B2B-landing-message-test/

**The survey:** https://ohsezim.github.io/B2B-landing-message-test/survey.html?by=portfolio

| | |
|---|---|
| **Product** | Moriz, an AI agent that pulls data from a company’s CRM, email, spreadsheets and accounting exports and shows where the business is leaking time and money |
| **Market** | CIS, small and mid-sized businesses |
| **Audience** | Business owners and department heads |
| **Price point** | From $89 per month |
| **My role** | Test design and respondent recruitment |
| **Sample** | 124 responses, analysed qualitatively |

## The question

Moriz could be pitched three ways: as **order** (fewer things falling through the cracks), as **growth** (scale without hiring a second you) or as a **dashboard** (one place to see the whole business). Each framing points to a different first impression, a different landing page and eventually a different ad. Picking one by gut feeling before spending on traffic was the risk.

## Three versions

Only the hero and the pain-point block change. Everything below them is identical, so any difference in reaction comes from the framing.

| | Hero | Pain point |
|---|---|---|
| **1 · Order** | Your business, in order. And it stays that way. | Your competitors are buried in busywork too. The question is who digs out first. |
| **2 · Growth** | Your company grows. The chaos doesn’t. | To keep growing, you’d need a clone of yourself. Or Moriz. |
| **3 · Dashboard** | One smart dashboard built to grow with your business | Money leaks through the small stuff: an unpaid invoice, a quote sent three days late, a forgotten document. |

<img src="docs/version-1-order.png" width="32%" alt="Version 1, Order"> <img src="docs/version-2-growth.png" width="32%" alt="Version 2, Growth"> <img src="docs/version-3-dashboard.png" width="32%" alt="Version 3, Dashboard">

## How the test works

Each respondent sees one version at random and goes through a ~10-minute survey:

1. **Screening.** Owner, team lead or neither, and which routine tasks their team does every week.
2. **Scenario.** A short brief that puts them in an owner’s or manager’s shoes, so people outside the audience still answer from the right perspective.
3. **5-second test.** The hero is shown for 5 seconds and disappears. Then: what does the company offer, what stuck, do you want to know more?
4. **Full page.** They scroll at their own pace, then say what interested them, where they got bored and how likely they are to book a free review (1–5).
5. **Side by side.** All three heroes and all three pain-point blocks together: which is clearest, which grabs them most, which situation they’d most like to solve.
6. **Open feedback.** What to change first and what worked.

Steps 3 and 5 measure two different things on purpose: what a version communicates on its own, and how it ranks once people can compare.

## What I found

**Version 3, “Dashboard”, won.**

- **Clear isn’t the same as convincing.** Respondents rated version 1, “Order”, the easiest to understand. But version 3 was the one they called appealing and the one that made them want to buy.
- **Positive framing beat pain.** Respondents described version 3 as more positive. Owners already worry about their business, so a message about growth and control landed better than one that adds to the worry.
- **Implication for positioning:** lead with what the owner gains, not with what goes wrong. Pain belongs further down the page, as proof, not in the first line.

## Tech

Static HTML with inline CSS and JS, hosted on GitHub Pages. No build step.

- The version is set with `?v=1`, `?v=2` or `?v=3`, otherwise it’s random and kept on reload.
- `?by=` tags where a respondent came from, so each recruitment channel can be analysed separately.
- Answers go to a Google Form (`ENDPOINT` in `survey.html`). With `ENDPOINT` empty, the survey runs as a demo and shows answers on screen.

Product screens use demo data. Contact forms on the landing pages don’t send anything.
