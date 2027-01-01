# Fleet Safety Notes: content plan and run log

This folder is not published (GitHub Pages ignores folders that start with `_`).

## Site rules (never break these)
- Brand-only site. No personal names, biographies, employers, education or personal experience anywhere. Byline is always "By the Fleet Safety Notes editorial team".
- Global English audience (US, UK, Canada, Australia, EU). When rules differ by country, say so and link the official regulator page for each.
- Accuracy first: research every factual claim on the web, link primary sources in a "Sources" section at the end of each article. No invented statistics, quotes, testimonials, prices or experiences.
- Original, genuinely useful content written for readers, not for search engines. Each article ~1,200–1,800 words, with a table, checklist or worked example where useful. Max 2 new evergreen articles + 1 weekly roundup per week (avoid "scaled content").
- No affiliate links or ads code until the owner sets those up.

## How to add a page
1. Write the page body to `_build/src/<slug>.html`, copying the structure of `_build/src/what-is-fleet-telematics.html` (header band, meta line, toc, prose, Sources).
2. Add it to `PAGES` in `_build/build.py`, and add a card to `_build/src/index.html` (newest first in the Guides grid).
3. From the repo root run `python3 _build/build.py _build/src .` to rebuild all pages, sitemap.xml and robots.txt.
4. Mark the topic done below and add a line to the run log.

## Topic backlog (pick the first unchecked item in priority order)
### Telematics & tracking
- [x] What is fleet telematics? A beginner's guide
- [x] GPS fleet tracking: costs, contracts and hidden fees explained
- [x] OBD-II plug-in vs hard-wired trackers: which is right for you?
- [x] Electronic logging devices (ELDs) explained for small US carriers
- [x] Tachographs explained for UK and EU operators
### Dash cams & video
- [x] How to choose a dash cam for a small fleet
- [x] Forward-facing vs dual-facing dash cams: privacy, cost and benefits
- [x] How to use dash cam footage in an insurance claim
- [x] Dash cam installation checklist for vans and trucks
- [x] AI dash cam alerts explained: what they detect and how accurate they are
### Driver safety
- [x] Driver risk scores explained
- [x] How to run a driver coaching programme that drivers accept
- [ ] Driver fatigue: warning signs, rules and prevention for fleets
- [ ] Distracted driving and phone use: policies that work
- [ ] Writing a fleet driver safety policy (with free template)
- [ ] Reducing reversing and low-speed collisions in delivery fleets
### Fuel & costs
- [x] Fleet fuel cost calculator (tool)
- [ ] 10 proven ways to cut fleet fuel costs
- [ ] Idling: what it really costs and how to reduce it
- [ ] Total cost of ownership for fleet vehicles explained
- [ ] Tool: cost-per-mile / cost-per-km calculator
- [ ] Fuel cards: how they work and what to look for
### Fleet management & EVs
- [ ] Preventive maintenance schedules for small fleets
- [ ] Tool: vehicle maintenance interval planner
- [ ] Switching a small fleet to electric vans: a practical checklist
- [ ] Fleet vehicle inspection (walkaround) checklist
- [ ] How to choose fleet management software

## Weekly roundup
- Every Monday: "Fleet Weekly Roundup – <date>": 4–6 genuinely notable items from the past week (regulation changes, recalls, safety research, technology launches) across US/UK/EU/AU, each summarised in our own words with a link to the original source. Never copy text. Slug: `fleet-weekly-roundup-YYYY-MM-DD.html`. Add a "Roundups" card only once there are 2+ roundups.

## Run log
- 2026-11-24: Site made brand-only and global. Added telematics guide, editorial standards page, global fuel calculator.
- 2026-11-25: gps-fleet-tracking-costs.html, GPS fleet tracking costs: contracts and hidden fees explained (logged retrospectively).
- 2026-11-27: obd-vs-hardwired-trackers.html, OBD-II plug-in vs hard-wired trackers: which is right for your fleet?
- 2026-12-03: eld-guide-small-carriers.html, Electronic logging devices (ELDs) explained for small US carriers (root page went live; source, build.py entry, card and plan were restored on 2026-12-08).
- 2026-12-08: tachographs-uk-eu-guide.html, Tachographs explained for UK and EU operators. Owner-decision reminder sent (next due ~2027-01-05). Growth idea mentioned: Google Search Console (free) + note that canonical/sitemap DOMAIN in build.py points to fleetsafetynotes.co.uk, which did not resolve.
- 2026-12-11: forward-vs-dual-facing-dash-cams.html, Forward-facing vs dual-facing dash cams: privacy, cost and benefits. No new growth idea this run.
- 2026-12-18: dash-cam-footage-insurance-claims.html, How to use dash cam footage in an insurance claim. Growth idea mentioned: Bing Webmaster Tools (free; can import site + sitemap from Google Search Console).
- 2026-12-20: dash-cam-installation-checklist.html, Dash cam installation checklist for vans and trucks (manual Sunday run; next backlog topic used). No new growth idea this run.
- 2026-12-22: fleet-weekly-roundup-2026-12-22.html, Fleet Weekly Roundup – 22 December 2026 (first roundup; Monday run fired a day late, so the roundup was published Tuesday and the Tuesday backlog run follows). No new growth idea this run.
- 2026-12-29: ai-dash-cam-alerts-explained.html, AI dash cam alerts explained: what they detect and how accurate they are (Tuesday backlog run; the Monday 2026-12-28 roundup did not run). No new growth idea this run.
- 2027-01-01: driver-coaching-programme.html, How to run a driver coaching programme that drivers accept (Friday backlog run). Owner-decision reminder not sent (next due ~2027-01-05). No new growth idea this run.
