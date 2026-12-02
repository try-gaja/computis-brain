---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/identity.md]]

- [ ] How many people work at Computis today, and how many of them are accountants?
- [ ] How many companies keep their books on Computis, and can any of them be named?

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Do Enrico Nicosia, Riccardo Donatelli and Leonardo Drici hold the titles CEO, CRO and CPTO, as the site says?
- [ ] Who leads the team of accountants who check the entries?

### [[01-foundations/03-offer/packaging.md]]

- [ ] Which plans do you sell, and what sets them apart: the entries a year, the revenue, the modules?
- [ ] Is the partner commercialista's fee separate from Computis's, and who invoices it?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] What does an SRL of 1,200 entries a year pay, and what does the onboarding transfer cost?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Do you serve SNC, SAS and sole traders today, or SRLs only?
- [ ] Do you take a company with electronic receipts from counter sales but no stock?

### [[01-foundations/02-audience/02-segments/03-books-that-start-or-change-hands.md]]

- [ ] Do you follow a company from its incorporation, or only once the SRL exists?

### [[02-wiki/01-product-marketing/01-context/02-personas/owner-administrator/profile.md]]

- [ ] The owner-administrator is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/administrative-employee/profile.md]]

- [ ] The administrative employee is our reading of who buys: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/finance-manager/profile.md]]

- [ ] The finance manager is our reading of who buys: is it right, and what would you change?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] On how many invoices was the 98% of the self-invoice agent measured, and how many self-invoices came out fully right?
- [ ] Does the client choose the partner commercialista, or do you present one at the start?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are TeamSystem, B-Pilot and LexDo.it the competitors you meet, with no other to research by name?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
