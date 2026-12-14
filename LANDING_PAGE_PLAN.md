# datafortress.cloud: landing page plan (Hormozi review)

Reviewed live on 2026-12-14 with Playwright (desktop 1366x768, mobile 390x844): `/`, `/landing/`,
`/private-ai-checklist/`, the Cal.com `audit` page, the Meta ads that point at the site.

## Status, 2026-12-14 (commit 0d856e9ea, live)

Done: item 1 (logo row), item 4 (scarcity line), item 9 (button above the fold; popup kept), item 7
(checklist jump button), item 12 on the site (Cal.com already used the name). Offer line added.
Decided: old-brand videos stay; unsourced numbers stay.
Also done (f650ee9c8): item 10 (no nav on ad pages), item 11 (one action plus one short form), cost-led
`/landing/` headline with the Atruvia case first. Open: everything else.

## Where the traffic goes (decides the order)

| Source | Lands on | Status |
|---|---|---|
| Meta retargeting, EUR5/day (`rt-renewal-video`, `rt-intro-video`) | `/landing/` | active; EUR12, 13 clicks, 0 leads |
| Meta checklist ads | `/private-ai-checklist/` | campaign paused; EUR54, 24 clicks, 2 signups |
| Meta audit lead form | Meta instant form | the site is not in this funnel |
| Cold email, directories, Upwork | mostly `/` (assumed, check GA4 `G-TQJWDVKV9N`) | |

Traffic is small. These fixes raise the share of visitors who convert; they do not add visitors.

## Scorecard

| Hormozi point | `/` | `/landing/` |
|---|---|---|
| One goal, no nav | fail | fail |
| Names the buyer | weak | partial |
| Outcome headline | fail (job title) | good |
| Simple words | fail | partial |
| CTA on first screen | fail | pass |
| Proof visual | weak | fail (wrong brand on video) |
| Logos | pass | fail (invisible) |
| Before/after with numbers | weak | weak, partly unsourced |
| 3-step process | pass, but generic | missing |
| Risk reversal | line only, nothing at stake | missing |
| FAQ on real objections | partial | partial |
| Real scarcity | none | fake |
| Short form | n/a | fail |
| Give value first (free artifact) | fail | fail |

## P0: broken or damaging trust (no input needed unless marked)

| # | Page | Change | File | Effort |
|---|---|---|---|---|
| 1 | `/landing/` | Logo strip renders empty. Cause: `.swiper-wrapper { overflow:hidden }` clips the carousel. Replace with a static logo row. | `layouts/landing/single.html:73`, theme `style.scss:76-83` | S |
| 2 | `/landing/` | Videos have no preview image and are WebM only. Add a poster image and an MP4 fallback. | `layouts/landing/single.html`, video files | S |
| 3 | `/landing/`, live ads | See P3 question 0 (old brand in the videos). | | **you** |
| 4 | `/landing/` | "Limited slots available this week" (twice). The calendar shows open slots most weekdays. Delete. | `layouts/landing/single.html:32,537` | S |
| 5 | `/`, `/landing/` | The VW page says sampling **time** fell 64%. `/` says "faster time-to-market", `/landing/` says "+64% acceleration": both reword it wrongly. "60%+ faster" has no source: remove. | `layouts/index.html:251`, `case-studies.md:33`, `landing.md:46,113` | S |

## P1: friction

| # | Page | Change | Lever | Effort |
|---|---|---|---|---|
| 7 | `/private-ai-checklist/` | First mobile screen has no button or form (form starts ~940px, submit ~1540px). Add a button on top that jumps to the form. | effort | S |
| 8 | `/private-ai-checklist/` | 6 fields, 5 required. Step 1: work email. Step 2: company, industry, project stage (role dropped). Needs a matching funnel API change so step 1 is saved. | effort | M |
| 9 | `/` | Primary button is at ~963px, below the fold on desktop and mobile. Order: headline, subhead, button, then guarantee and stats. Remove the popup that covers content. | first 5 seconds | S |
| 10 | `/landing/`, checklist | Remove header nav and the footer product links (PsychDiary, Tiledom, AI Investing Bots...). Keep logo, one button, privacy and imprint. Not on `/`: that would hurt SEO. | one goal | M |
| 11 | `/landing/` | One main action (book the audit) and one fallback for visitors not ready to talk: the checklist (recommended) or a 4-field form. Remove the other form and the extra button bands. **Your choice**, numbers below. | one goal, give value first | M |
| 12 | all | One offer name everywhere: **Free 30-min Data & Compliance Audit** (already the Cal title). Today: "Architecture Review", "AI & Data Audit", "Strategy Call", "Discovery". | clarity | S |
| 13 | Cal.com | The booking page has no description. Say what the visitor gets and how to prepare. | certainty | S |
| 14 | `/landing/` mobile | Headline underline collides with the subhead; gradient headline is hard to read on navy. Use solid white. | readability | S |

Numbers for item 11: 2024 free-PDF lead form about EUR2.51 per lead; 2024 free-consultation campaign about
EUR80 per lead; 2026 checklist 2 signups from 24 clicks; call-first `/landing/` 0 leads from 13 clicks.
Small samples, and the quality of the PDF leads is unknown.

## P2: offer and copy

**First, before editing the homepage hero:** `/de/` shows the English hero because the strings are
hardcoded in `layouts/index.html`, which every language uses. Move the hero copy to
`content/*/_index.md`, so the rewrite does not overwrite other languages.

**`/landing/` hero (proposed)**
- Pre-headline: For tech and data leads in healthcare, life science, finance and law
- H1: Get your AI project past legal. Your data never leaves your servers.
- Subhead: We build private AI and data platforms inside your own systems. We sign BAAs. Fixed-price sprints.
- Second line (matches the renewal ad, which now lands on an AI-pilot headline): Facing another costly Hadoop renewal? We replaced it with open-source Trino for Atruvia.
- Button: Book my free 30-min audit
- Under button (**needs your OK, it is a promise**): No slides. You leave with your top 3 risks and next steps.

**`/` hero (proposed)**
- Pre-headline: Freelance data engineer for regulated companies (keeps the search phrase)
- H1 (live): Cut your data and cloud costs without risking downtime. Not AI on sensitive data: that is the konforme-ki pitch (user, 2026-12-14)
- Subhead: Private AI, data warehouses and Kubernetes. Built for Atruvia, and via HPE for VW and BMW.
- Keep the page `<title>` as is. Changing the H1 can still move rankings.
- Keep the EUR100K line (your decision of 2026-12-14), below the button.

**Rest of both pages**
- Case cards as Problem, Built, Result. Show only numbers you can back up (see below).
- 3 steps with what the client has to do: Audit (30 min, you describe the stack), Fixed-price sprint (we build, your team reviews), Handover (code and runbooks are yours). No durations until you confirm them.
- FAQ: Will this disrupt production? How is this different from a big agency or a junior freelancer? How much access to our data do you need? What happens after the project? (**you** confirm the answers)
- Replace "Legacy Systems vs DataFortress" table and "Petabyte-scale"/"BAA" stat tiles with the case cards.
- `/`: cut the "Three pillars" jargon block, the vague intro video heading and "End-to-End Services".
- `/`: one currency for US visitors (now EUR15K, EUR100K and $250/h).

## P3: needs you

0. **Old brand in the videos.** The three `/landing/` case videos and the VW ad video show
   "DATAPROFIT EXPERT". Is that fine, or should it go? Options: re-export without the logo, re-record,
   or lead `/landing/` with the 58 s DataFortress intro video already in the ad account
   ("DataFortress.cloud Intro Video EN subtitled"; I only saw its thumbnail). Recommended: the 58 s video
   on top, case videos lower down until re-exported.
   Also: the Atruvia video shows a **Sparkasse** logo next to Volksbank. Was Sparkasse a client?
1. **Numbers without a source on the portfolio pages.** Confirm or I remove them: 45% (`/`) vs 40% (`/landing/`) Atruvia cost cut; 100 PB+; "60%+ faster"; "ROI in 90-120 days". `case-studies.md` says Atruvia left DB2/Teradata, the portfolio page says Hadoop: which is right?
2. **"120+ German banks"**: Germany has several hundred cooperative banks, so a banking buyer may find this odd. Check the figure.
3. **Later: a new 60-90 s video**: who you help, one result, what the audit gives. The case videos are 3-7 min and 50-82 MB.
4. **Guarantee on the paid work** (Hormozi's risk reversal). Example: final milestone due only after the agreed load test passes. Adds to the EUR100K line, does not replace it.
5. **EUR100K line on `/landing/` too?**
6. **Real capacity cap**, only if true ("2 new clients per quarter").
7. **A US or healthcare result with a number.**

## Order of work

1. P0 (1, 2, 4, 5) and P1 (7, 9, 12, 14): small, no input.
2. P1 (8, 10, 13), language fix, P2 copy.
3. P3 as answers arrive.

Measure: bookings and form leads per 100 visitors per page (GA4 + pixel). With this traffic, A/B tests
will not reach a usable sample; change, then watch the monthly rate.

Not checked: whether the pixel and Lead events fire. The test browser blocked `fbevents.js`.
Send one test lead before relying on those numbers.
