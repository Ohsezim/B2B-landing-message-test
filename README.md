# Moriz — landing page message test

Three versions of the home page for **Moriz**, an AI agent that pulls data from the tools a company already uses (CRM, email, spreadsheets, 1C exports) and shows where the business is leaking time and money. A short survey tests which message lands best with business owners.

**Live site:** https://ohsezim.github.io/B2B-landing-message-test/

**Survey:** https://ohsezim.github.io/B2B-landing-message-test/survey.html?by=portfolio

> Drafts for discussion. Product screens use demo data, and the contact forms on the landing pages don’t submit anything.

## Context

- **Product:** Moriz, a B2B SaaS AI agent for business operations
- **Market:** Kazakhstan, small and mid-sized businesses
- **Goal:** pick the hero message before investing in traffic. This is a message test with qualitative feedback, not an A/B test: there’s no traffic split and no conversion data
- **Language:** written in Russian for the local market. This English version is adapted, not translated word for word: headlines, CTAs and key messages were rewritten in natural English

## The three messages

| Version | Hero headline | Pain-point block |
|---|---|---|
| 1 · **Order** | Your business, in order. And it stays that way. | Your competitors are buried in busywork too. The question is who digs out first |
| 2 · **Growth** | Your company grows. The chaos doesn’t. | To keep growing, you’d need a clone of yourself. Or Moriz |
| 3 · **Dashboard** | One smart dashboard built to grow with your business | Money leaks through the small stuff: an unpaid invoice, a quote sent three days late, a forgotten document |

Everything below the hero and the pain-point block is identical, so the test isolates the effect of the headline and the framing.

## My role

- Designed the test: structure, scenarios, the 5-second first-impression test and the side-by-side comparison
- Recruited respondents from the target audience: owners of small and mid-sized businesses and department heads

## Results

**Version 3, “Dashboard”, won.**

- **Clarity and appeal split.** Respondents found version 1, “Order”, the easiest to understand. But they picked version 3 as the most appealing and the one most likely to make them buy.
- **Why version 3 won:** respondents described it as more positive. Business owners already feel anxious about their business, so a message about growth landed better than one that adds to the worry.
- **Takeaway:** for this audience, the clearest message isn’t automatically the one that sells. Framing around growth and control beat framing around order and pain.

## Pages

| File | What it is |
|---|---|
| `index.html` | Entry page with links to the three versions |
| `landing-1-poryadok.html` | Version 1, “Order” |
| `landing-2-rost.html` | Version 2, “Growth” |
| `landing-3-dashboard.html` | Version 3, “Dashboard” |
| `survey.html` | A ~10-minute hallway test of the landing pages |

## How the survey works

1. Screening: is the respondent a business owner or a team lead, and which routine tasks does their team do weekly
2. A scenario that puts the respondent in an owner’s or manager’s shoes
3. **5-second test:** the hero section is shown for 5 seconds, then the respondent says what the company offers and what stuck with them
4. Free scroll through the full page, then questions about interest, confusing sections and likelihood to book a free review (1–5)
5. Side-by-side comparison of all three hero sections and all three pain-point blocks
6. Open feedback: what to change first and what worked

The version is set by `?v=1`, `?v=2` or `?v=3` in the link, otherwise it’s picked at random and remembered on reload. Answers are sent to a Google Form (`ENDPOINT` in `survey.html`). If `ENDPOINT` is left empty, the survey runs in prototype mode and shows answers on screen instead.

> Responses collected before December 2026 were given to the Russian version. They aren’t directly comparable with responses to the English copy.

## Tech

Static HTML files with inline CSS and JS, no dependencies or build step. Hosted on GitHub Pages (`.nojekyll`).
