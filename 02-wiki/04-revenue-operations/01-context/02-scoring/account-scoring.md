---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-27
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-27 | status: active | trust: trusted | weight: 0.75 | source: 01-foundations/02-audience/01-icp/icp.md · https://www.computis.it/blog/migliori-software-contabilita/ · 05-projects/complete-your-brain/history.md -->

**[HYPOTHESIS] How well an Italian company fits Computis, from 0 to 100, read from the business register, its site, LinkedIn, the ad libraries and the job boards.** The weights were built on 2026-11-27 from the ICP and Computis's public pages, with no closed deal behind them; they are re-derived after the first 20 closed deals, won and lost.

## The rows

| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | [HYPOTHESIS] a company registered in Italy, **10** | an Italian branch of a foreign group, **5** | no Italian VAT number, **0** |
| 2 | Industry | [HYPOTHESIS] services, digital and tech, hospitality and short-term rentals, **5** | trade or construction without stock, **3** | a sector with stock, counter sales or production, **0** |
| 3 | Size | [HYPOTHESIS] 3 to 50 people, or €300,000 to €5M of revenue, **25** | 1 to 2 people, or 51 to 100, **13** | a company past 100 people with its own finance office, **0** |
| 4 | Legal form and books | an SRL in ordinary accounting, **10** | an SNC, an SAS or a sole trader in ordinary or simplified accounting, **5** | any other form, **0** |
| 5 | The role that opens the door | [HYPOTHESIS] an administrative employee or a finance manager hired in the last six months, **10** | an administrative employee in place, **5** | nobody but the owner, **0** |
| 6 | The technographic tell | [HYPOTHESIS] foreign platforms on the invoices: ads in the Meta or Google libraries, Shopify, Stripe or a SaaS stack on the site, **20** | a site with online payments, **10** | none, **0** |
| 7 | Funding or momentum | [HYPOTHESIS] an SRL incorporated, converted from a sole trader or funded in the last six months, **10** | in the last twelve, **5** | older or none, **0** |
| 8 | Hiring into the function | [HYPOTHESIS] an ad for an administrative or accounting role open, **10** | one closed in the last six months, **5** | none, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | the business register and the VAT number on the site's footer |
| Industry | the ATECO code in the business register, the LinkedIn industry |
| Size | the LinkedIn headcount, the revenue of the last filed accounts in the business register |
| Legal form and books | the company name's suffix and the business register |
| The role that opens the door | a LinkedIn people search on the company for administrative and finance titles |
| The technographic tell | the Meta Ad Library and the Google Ads Transparency Center by domain, the site's HTML for Shopify, Stripe and SaaS tags |
| Funding or momentum | the incorporation date in the business register, the funding press |
| Hiring into the function | LinkedIn Jobs, Indeed and InfoJobs by company name |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
