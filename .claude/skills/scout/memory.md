---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | the site's pages through their Markdown versions and llms.txt, the press, the founders' profiles, the founders' video | curl on the .md pages, 24 reads; Exa search and fetch | a guessed economyup.it URL returned not found; the YouTube transcript is auto-captioned with no speakers |
| 2026-11-27 | competitors | competitors' homes and pricing pages, Computis's comparison posts, reviews | curl -sL raw HTML, 26 reads; Exa search; Firecrawl scrape for the TeamSystem store | teamsystem.com store pages a JS shell, read by Firecrawl; srl.taxmanapp.it a login shell, read through Exa; b-pilot.it does not answer, the site is bpilot.it; fattureincloud.it /prezzi and /imprese 404 |
| 2026-11-27 | voice | the home's stylesheet, the company's and founders' LinkedIn posts, YouTube videos | curl -sL raw HTML, 30 reads; Exa search; Firecrawl branding, 2 calls | no press kit, 404 on 12 paths; the Instagram feed and the YouTube channel page not read |
| 2026-11-27 | audience | administrative job ads mirrored on job boards, Trustpilot, Computis's guides | curl, 14 reads; Exa and Firecrawl search | Firecrawl job listings returned snippets only |
| 2026-11-27 | narrative | Meta and LinkedIn ad libraries | Chrome, Playwright refused with "Browser is already in use" | the EU transparency payer panel not opened |
| 2026-11-27 | audience, deeper pass | reviews, job ads, law and regulator pages, Reddit | Exa search 14, Firecrawl search 7 with includeDomains reddit.com for excerpts, curl 3 | Reddit threads not opened, excerpts only; one search over the 20 ceiling |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
