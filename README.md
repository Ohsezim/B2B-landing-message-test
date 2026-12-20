# Moriz — landing page drafts and website test

Three versions of the home page for **Moriz**, an AI agent that gathers data from a company's existing systems (CRM, email, spreadsheets, 1C exports) and shows where the business is losing money and time. A short survey compares which version works best.

**Live site:** https://ohsezim.github.io/draft-landing-ai/

> These are drafts for discussion. Product screens use demo data, and the contact forms on the landing pages don't submit anything.

## Pages

| File | What it is |
|---|---|
| `index.html` | Entry page with links to the three versions |
| `landing-1-poryadok.html` | Version 1, **“Order”**: “Your business, in order. And it stays that way.” |
| `landing-2-rost.html` | Version 2, **“Growth”**: “Your company grows. The chaos doesn’t.” |
| `landing-3-dashboard.html` | Version 3, **“Dashboard”**: “One smart dashboard built to grow with your business” |
| `survey.html` | A ~10-minute hallway test of the landing pages |

The three versions differ only in the hero section and the pain-point block. The rest of the page is the same, so the test isolates the effect of the headline and the framing.

## How the survey works

1. Screening: is the respondent a business owner or a team lead, and which routine tasks does their team do weekly
2. A scenario to put the respondent in an owner's or manager's shoes
3. **5-second test:** the hero section is shown for 5 seconds, then the respondent says what the company offers and what stuck with them
4. Free scroll through the full page, then questions about interest, confusing sections, and likelihood to book a free review (1–5)
5. Side-by-side comparison of all three hero sections and all three pain-point blocks
6. Open feedback: what to change first and what worked

The version is set by `?v=1`, `?v=2` or `?v=3` in the link, otherwise it's picked at random and remembered on reload. Answers are sent to a Google Form (`ENDPOINT` in `survey.html`). If `ENDPOINT` is left empty, the survey runs in prototype mode and shows answers on screen instead.

## Tech

Static HTML files with inline CSS and JS, no dependencies or build step. Hosted on GitHub Pages (`.nojekyll`).
