---
status: emergent
scope: company
description: "Computis voice evidence from 34 public sources"
last-reviewed: 2026-11-27
tags: [research, onboarding]
related: []
---

# Computis, voice from public sources

Fetched 2026-11-27, 34 sources. Site copy is Italian only, every quote is in the original Italian. LinkedIn posts were read through search results that return the post text, the first comments and the reaction counts as of 2026-11-27, the publication date is the one the result carried. No ad library was read: the `narrative` evidence file does not exist yet, so no ad copy is quoted. No press kit was found, see the brand section.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md
Sections: Logo, Colours, Typefaces, Do and do not, Voice principles, Checklist before publishing.

### Logo
- Wordmark "Computis" drawn as an SVG, viewBox 632 x 81, `aria-label="Computis"`, filled white (`var(--color-white)`) on the dark navigation bar; a second SVG, the mark alone, viewBox 159 x 81, replaces it on small screens (`nav-logo-mark`) · observed · https://www.computis.it/ (raw HTML)
- Capital C only, the name is never written in capitals or lower case in the site copy ("Computis") · observed · https://www.computis.it/index.md
- Favicon `/favicon.svg?v=2`: a 310 x 310 black rounded square (rx 32) holding a letter C mark; `/favicon-32.png?v=2` and `/apple-touch-icon.png?v=2` beside it · observed · https://www.computis.it/favicon.svg
- Logo file URL, the one the page's structured data points to: https://www.computis.it/logo.png (HTTP 200) · observed · https://www.computis.it/ (raw HTML, headers)
- Social card: `og-default.Dt43wBXX_Z1ByJH8.png`, 1200 x 630 · observed · https://www.computis.it/_astro/og-default.Dt43wBXX_Z1ByJH8.png
- The three founders' job-post graphic was made in house: "(Mi sembra evidente dalle grafiche che non abbiamo ancora qualcuno che gestisca i social, si fa quel che si può.)" · said · https://it.linkedin.com/posts/enriconicosia_questo-%C3%A8-un-annuncio-di-lavoro-il-lancio-activity-7512782052270993408-WoyH

### Colours
Read from the three compiled stylesheets (`/_astro/BaseLayout.BfCW6OVM.css`, `/_astro/index.DFpB8hEG.css`, `/_astro/FinanzaPillar.D_tpqMcq.css`), a Tailwind 4 `@theme` block with named tokens. The count is how many times `var(--color-*)` is used across the three files; the raw HTML was counted as well.
- `--color-black` #1e1e1e, 43 uses, also `theme-color` of the site and the text colour on the green button · observed · https://www.computis.it/_astro/BaseLayout.BfCW6OVM.css
- `--color-accent` #80ef80 (green), 35 uses, the brand colour; `bg-accent` 33 times and `bg-accent/50` 10 times in the home HTML · observed · https://www.computis.it/_astro/BaseLayout.BfCW6OVM.css, https://www.computis.it/ (raw HTML)
- `--color-white` #fff, 20 uses, `bg-white` 67 times in the home HTML · observed · same files
- `--color-highlight` #faff99 (pale yellow), 16 uses, `bg-highlight` 17 times · observed · same files
- `--color-secondary` #9b7ede (violet), 11 uses, `bg-secondary` 8 times; its text variant `--color-secondary-text` is the green #80ef80 · observed · same files
- `--color-grey` #e5e5e5 (8), `--color-grey-dark` #5b5b5b (7), `--color-grey-line` #d8d8d8 (4), `--color-muted` #9a9a9a (3), `--color-beige` #ececea (3, `bg-beige` 5 times) · observed · same files
- Used once or twice: `--color-success` #2f9e5b, `--color-success-soft` #e8f4ec, `--color-footer-pill` #2a2a2a, `--color-footer-text` #d6d6d6, `--color-scene-text` #c9c3db, `--color-scene-muted` #8e88a3, `--color-soon-border` #c8c6c2, `--color-soon-shadow` #d8d6d2, scrims `#1e1e1e8c` and `#1e1e1e59` · observed · same files
- A second block in `index.DFpB8hEG.css` styles the product mock-up on the home page: `--app-ink` #001a01, `--app-muted` #5b5b5a, `--app-faint` #9f9f9d, `--app-rule` #ebebea, `--app-canvas` #f7f8fb · observed · https://www.computis.it/_astro/index.DFpB8hEG.css
- Hex values in the raw home HTML by frequency: #1e1e1e 62, #191919 52, #d8d8d8 31, #ededed 26, #303030 10, #e6e6e6 5; #191919, #ededed, #303030 and #e6e6e6 are in no token · observed · https://www.computis.it/ (raw HTML)
- The brand names no colour in words on any surface read; the colour name "verde" appears in a comment by the company page: "Grazie per la fiducia 💚" and a marketer's "il nostro accento verde lo ha convinto!" · said · https://it.linkedin.com/posts/leonardo-drici_sono-felice-di-annunciare-che-dopo-un-giro-activity-7526677257835188224-D7WG
- Design system: Tailwind with a custom theme, no public UI kit defaults; the brand colour is a token (`--color-accent`) used through `bg-accent` and `var(--color-accent)`, so it can be handed to a designer as is · observed · https://www.computis.it/_astro/BaseLayout.BfCW6OVM.css
- Buttons: green fill, 1.5px #1e1e1e border, radius 24px (`--radius-btn:24px`), offset hard shadow `rgb(30, 30, 30) -3px 3px 0px 0px`; the secondary button is white with the same border and a green offset shadow on the home page · observed · branding format of https://www.computis.it/ and https://www.computis.it/contabilita/
- Cross-check, the scraper's branding format as returned, never the source. Home: primary #80EF80, secondary #001A01, accent #80EF80, background #FFFFFF, textPrimary #5B5B5B, link #80EF80, framework tailwind. Inner page `/contabilita/`: primary #80EF80, secondary #8E88A3, accent #80EF80, background #FFFFFF, textPrimary #1E1E1E · observed · https://www.computis.it/, https://www.computis.it/contabilita/

### Typefaces
- Headings `--font-heading`: "Clash Grotesk", one variable file `/_astro/fonts/29125b6fd792aceb.woff2` (47,224 bytes), `@font-face` weight range 200 to 700, normal style, `font-display: swap` · observed · https://www.computis.it/ (inline `@font-face`)
- Body `--font-body`/`--font-sans`: "Google Sans" with fallback "Google Sans Flex", one file `/_astro/fonts/050541dc97e6bf9e.woff2` (70,752 bytes), weight range 400 to 700, Latin unicode-range, `font-display: swap` · observed · https://www.computis.it/ (inline `@font-face`)
- Sizes: `--text-body` 16px, `--text-caption` 14px, `--text-lede` 18px, `--text-h3` 24px, `--text-label` 12px · observed · https://www.computis.it/_astro/BaseLayout.BfCW6OVM.css
- The fonts are bundled by Astro under hashed names, the font loader carries no query string with a family name beyond the `@font-face` declarations above · observed · https://www.computis.it/

### Do and do not
- Not stated by the company anywhere read; rows are read from the Logo, Colours and Typefaces facts above, never from a company statement · Not found

### Voice principles
- Second person singular "tu" and short imperatives and negations: "Niente registrazioni a mano, niente Excel, niente documenti da mandare allo studio" (H2 of the accounting page) · said · https://www.computis.it/contabilita.md
- A division of labour stated in the same three-verb rhythm everywhere: "l'AI la prepara, un contabile la controlla, un commercialista partner ti consiglia" · said · https://www.computis.it/index.md
- The company says what it is not: "Computis non è uno studio professionale e non è iscritta all'Albo dei commercialisti" · said · https://www.computis.it/chi-siamo.md
- Admits limits in public: "Computis attualmente non ha la gestione del magazzino, quindi non è la scelta" · said · https://www.computis.it/blog/migliori-software-contabilita/ (read through the company file)
- Humour on LinkedIn through self-mockery and the founders' own jobs: "Sto cercando un/a Founder Associate perché Riccardo Donatelli continua a vendere, Leonardo Drici continua a shippare e quindi mi manca qualcuno con cui giocare a fare startup." · said · https://it.linkedin.com/posts/enriconicosia_sto-cercando-una-founder-associate-perch%C3%A9-activity-7518938179274612736-Y2n3
- The company page copy is more formal than the founders' and carries a number and its source: "Secondo il rapporto Istat «Imprese e ICT 2025», tra le imprese che la usano: ..." · said · https://it.linkedin.com/posts/computiss_computis-pmi-intelligenzaartificiale-activity-7519300162599415808-DRbY
- Swearing and slang appear in the founders' own words, not on the site or the company page: "Chi cazzo me l'ha fatto fare?" · said · https://it.linkedin.com/posts/riccardo-donatelli_la-scorsa-settimana-abbiamo-annunciato-il-activity-7513134517117956096-AW7a
- Emoji: the green heart 💚 is the company page's sign in comments; the party and pin emoji open the launch post · observed · https://it.linkedin.com/posts/computiss_inumerilidiamonoi-computis-activity-7511335527690903552-0qCq
- Wordplay in the campaign line, numbers spelled with digits: "Da oggi, i num3r1 li diamo noi." · said · same URL

### Checklist before publishing
- Ships written on the brain page, no target for the research. One observation about how the company handles numbers: each quantified claim on LinkedIn names where the number comes from ("Secondo il rapporto Istat", "Questo mese: 37 abbonamenti. 37 fatture estere.") · observed · https://it.linkedin.com/posts/enriconicosia_edit-al-post-la-faida-pare-essere-finita-activity-7526211543903051776-D57S

Press kit: looked once. `/press/`, `/media/`, `/brand/`, `/stampa/` and the same four without the trailing slash, plus `/media-kit` and `/brand-kit`, return 404 or a redirect to a 404; the sitemap of 70 URLs lists no press, media or brand page; the footer and the navigation link none. No brand zip, no brand site. Downloads: 0 · observed · https://www.computis.it/press/, https://www.computis.it/sitemap-0.xml

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md
Sections: Main tagline, Public phrase, Website headlines (Page, Headline, Under the headline).

- Main tagline: "Computis. Tu pensi a crescere, ai numeri pensiamo noi." (H1 of the home page Markdown) · said · https://www.computis.it/index.md
- Home `<title>`: "Computis: Contabilità e Commercialista partner per PMI e SRL" · said · https://www.computis.it/ (raw HTML)
- Home, line under the headline: "Con Computis la contabilità della tua SRL è aggiornata ogni giorno: l'AI la prepara, un contabile la controlla, un commercialista partner ti consiglia." · said · https://www.computis.it/index.md
- Public phrase, LinkedIn: "Computis elimina il lavoro manuale della contabilità e mette l'imprenditore e un commercialista partner sugli stessi numeri, aggiornati ogni giorno." and "I numeri li diamo noi. Le decisioni le prendi tu." · said · https://www.linkedin.com/company/computiss/ (read in the company file)
- Public phrase, footer: "© Computis" with no strapline · observed · https://www.computis.it/index.md
- Campaign line and hashtag, launch day: "Da oggi, i num3r1 li diamo noi." and `#INumeriLiDiamoNoi` on the company page and on all three founders' launch posts and on the marketer's and the engineer's posts of 2026-10-01 · said · https://it.linkedin.com/posts/computiss_inumerilidiamonoi-computis-activity-7511335527690903552-0qCq
- Home, section headers: "Software e commercialista. Non uno o l'altro." · "Ci occupiamo noi dell'operatività, tu pensi alla tua azienda." · "Un commercialista partner che gioca d'anticipo." · "Le tue domande, risposte." · "Vediamo insieme se Computis risponde alle esigenze della tua azienda" · said · https://www.computis.it/index.md
- Home, line under "Software e commercialista. Non uno o l'altro.": "Il software di contabilità tiene i numeri in ordine, un commercialista partner li legge con te. Stessa piattaforma, stessi dati." · said · https://www.computis.it/index.md
- Home, call to action: "Ti scriviamo in giornata per fissare mezz'ora insieme. Ci racconti come lavori oggi e ti mostriamo come lo faresti con Computis." Button: "Richiedi una demo" · said · https://www.computis.it/index.md
- Home, feature blocks (headline, lead): "Intelligenza artificiale per la contabilità aziendale" / "Chiedi all'AI quanto hai in cassa, cosa scade o quanta IVA accantonare: la risposta arriva dai dati reali della tua azienda." · "Fatturazione elettronica: SdI, conservazione e autofatture" · "Contabilità ordinaria con la prima nota che si compila da sola" · "Riconciliazione bancaria automatica con open banking" · "Cash flow e reportistica aziendale in una vista sola" · said · https://www.computis.it/index.md
- Contabilità (menu name "Contabilità"): headline "Il software di contabilità aziendale pensato per PMI e SRL"; under it "Con Computis la contabilità della tua SRL è automatica e sempre aggiornata: l'AI registra la prima nota dai movimenti riconciliati, un contabile la controlla." · said · https://www.computis.it/contabilita.md
- Fatturazione: headline "Il software di fatturazione elettronica pensato per PMI e SRL"; under it "Con Computis emetti e ricevi fatture elettroniche: invio allo SdI automatico, conservazione digitale inclusa e fatture estere già pronte per l'autofattura." · said · https://www.computis.it/fatturazione.md
- Gestione finanziaria: headline "La gestione finanziaria aziendale pensata per PMI e SRL"; under it "Con Computis vedi il saldo di tutti i conti, il flusso di cassa mese per mese e l'IVA in arrivo: la gestione finanziaria della tua SRL in una vista sola." · said · https://www.computis.it/gestione-finanziaria.md
- Commercialista: headline "Un commercialista partner per la tua SRL, online e sui numeri di oggi"; under it "Su Computis lavori con un commercialista partner iscritto all'Albo: consulenza fiscale, dichiarazioni e bilancio della tua SRL, sugli stessi numeri che vedi tu." · said · https://www.computis.it/commercialista.md
- About ("Chi siamo"): headline "Chi è oggi Computis e dove vuole arrivare."; under it "Abbiamo fondato Computis nel 2026, dopo anni passati a lavorare insieme con startup e PMI. Vogliamo arrivare al punto in cui chi guida una PMI sa ogni giorno come sta andando la sua azienda, e usa quei numeri per decidere." Section "Tre imprenditori, un problema sentito mille volte." · said · https://www.computis.it/chi-siamo.md
- Inner product pages repeat one section pattern: a "Come passare a Computis dal tuo ..." section, "Domande frequenti sul ..." and a closing "Vediamo come ... con Computis" · observed · https://www.computis.it/contabilita.md, https://www.computis.it/fatturazione.md, https://www.computis.it/gestione-finanziaria.md
- Pricing page: the site has none, "Prezzi" is not in the sitemap or the navigation read; Careers: not on the site, the jobs are posts on LinkedIn · observed · https://www.computis.it/sitemap-0.xml

Not found: pricing headline, careers headline

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md
Sections: pillar table (P1 problem, P2 offer, P3 people), one section per pillar (Objective, What we expect, Viewpoints), Founder viewpoints.

The subjects that recur, with dates, group by group. Posts read: 10 by Enrico Nicosia, 7 by Riccardo Donatelli, 3 by Leonardo Drici, 6 by the company page, 3 by other employees, between 2026-09-28 and 2026-11-18.

**Problem (numbers arrive late, manual work)**
- "i numeri arrivano tardi, a fine mese, a fine trimestre o addirittura a fine anno" · said · company page 2026-10-01 · https://it.linkedin.com/posts/computiss_inumerilidiamonoi-computis-activity-7511335527690903552-0qCq
- "Ci siamo resi conto che c'è un gap enorme tra come le imprese italiane gestiscono i propri numeri e come si fa nel resto del mondo. Dati fiscali in ritardo, contabilità sbagliata, agevolazioni non applicate, poca visibilità sulla propria finanza, scadenze mancate" · said · Leonardo Drici 2026-10-01 · https://it.linkedin.com/posts/leonardo-drici_inumerilidiamonoi-computis-activity-7511335634448465922-eF86
- Demo quotes as a post: "«Recuperare le fatture dai portali dei fornitori è una caccia al tesoro.»", "«Le scadenze me le segno in agenda. Qualcosa si perde, e possono essere migliaia di euro» (ristorazione)", "«Riconciliazione e autofatture: una persona ci passa due giorni a settimana» (affitti brevi)"; conclusion "Non è un problema di persone. È il processo." · said · company page 2026-10-13 · https://it.linkedin.com/posts/computiss_cosa-ci-dicono-gli-imprenditori-nelle-demo-activity-7515780980905889792-kRVj
- Market data post: "dall'8,2% al 16,4% delle imprese con almeno 10 addetti" using AI, accounting at "10,2%"; "meno di 2 su 100 usano l'AI per i conti" · said · company page 2026-10-23 · https://it.linkedin.com/posts/computiss_computis-pmi-intelligenzaartificiale-activity-7519300162599415808-DRbY
- Joke post on the old way: "Rockstar ci ha messo 13 anni per passare da GTA V a GTA VI. Tu da quanti anni tieni i conti allo stesso modo?" · said · company page 2026-11-18 · https://it.linkedin.com/posts/computiss_rockstar-ci-ha-messo-13-anni-per-passare-activity-7528734932823601152-GMW6
- The foreign-invoice chore told as a founder grievance, the same day by two founders and the first sales hire: "NON SOPPORTO PIÙ I MIEI DIPENDENTI!!!" (Leonardo Drici, "62 abbonamenti. 62 fatture estere."), "Non sopporto più nessuno dei miei dipendenti. Di già.." (Riccardo Donatelli, "37 abbonamenti e 37 fatture estere."), Enrico Nicosia's version "37 abbonamenti. 37 fatture estere.", Federico Zerbini's "I MIEI FOUNDER NON MI POSSONO PIÙ VEDERE…" · said · 2026-11-11 · https://it.linkedin.com/posts/leonardo-drici_non-sopporto-pi%C3%B9-i-miei-dipendenti-activity-7526208878557188096-Kzwn, https://it.linkedin.com/posts/riccardo-donatelli_non-sopporto-pi%C3%B9-nessuno-dei-miei-dipendenti-activity-7526209279003881473-ivLQ, https://it.linkedin.com/posts/enriconicosia_edit-al-post-la-faida-pare-essere-finita-activity-7526211543903051776-D57S, https://it.linkedin.com/posts/federico-zerbini-0b4b8a142_edit-i-miei-founder-mi-hanno-appena-scritto-activity-7526214937954934784-i5k2

**Offer (AI prepares, accountant checks, partner advises)**
- "Con Computis l'AI prepara la contabilità, un team interno di contabili la controlla e un commercialista partner consiglia l'imprenditore guardando gli stessi numeri, aggiornati ogni giorno." · said · company page 2026-10-13 and, with "il team di contabili Computis", 2026-10-23 · same URLs as above
- The autofattura launch: "EDIT AL POST: la faida pare essere finita. Computis lancia il modulo per le autofatture e la pace è tornata in azienda." · said · Enrico Nicosia 2026-11-11, link to the product "nel primo commento" · https://it.linkedin.com/posts/enriconicosia_edit-al-post-la-faida-pare-essere-finita-activity-7526211543903051776-D57S
- Third party on the same launch: "l'agente AI avrebbe raggiunto il 98% di corrispondenza sui singoli dati estratti rispetto al lavoro dei commercialisti" · reported · Finanzadigitale 2026-11-11 · https://it.linkedin.com/posts/finanzadigitale_computis-lancia-un-agente-ai-per-automatizzare-activity-7526207511742509056-KYGb
- Roadmap told in public: "bilancio in tempo reale e un AI agent che legge i dati della tua azienda e ti dice dove intervenire" · said · company page 2026-10-01 · https://it.linkedin.com/posts/computiss_inumerilidiamonoi-computis-activity-7511335527690903552-0qCq

**People (founders, hires, the video series)**
- Resignation and stealth: "Mi sono dimesso cinque mesi fa e da allora non c'è stato un attimo di pausa." · said · Enrico Nicosia 2026-09-28 · https://it.linkedin.com/posts/enriconicosia_mi-sono-dimesso-cinque-mesi-fa-e-da-allora-activity-7510246248868835328-trZw
- The founder trio: "Qual è il numero giusto di founder per una startup?" · said · Enrico Nicosia 2026-11-03 · https://it.linkedin.com/posts/enriconicosia_qual-%C3%A8-il-numero-giusto-di-founder-per-una-activity-7523341344753205248-vYqi
- Money after the round: "Dopo aver raccolto 2 milioni ci siamo chiesti: come li spendiamo? ... La maggior parte del budget l'abbiamo allocata alle persone ... Il resto lo stiamo regalando a Meta e sperperando in gong vari" · said · Riccardo Donatelli 2026-11-06 · https://it.linkedin.com/posts/riccardo-donatelli_dopo-aver-raccolto-2-milioni-ci-siamo-chiesti-activity-7524386793958621184-l_X6
- Hires announced as posts: founding AI engineer "dopo un giro di trattative molto difficile" (2026-11-12, Leonardo Drici), first get-together where a developer cold-called ("vedere un tech, Fabion Rabushja, gasatissimo nel fare cold calling", 2026-10-20, Riccardo Donatelli) · said · https://it.linkedin.com/posts/leonardo-drici_sono-felice-di-annunciare-che-dopo-un-giro-activity-7526677257835188224-D7WG, https://it.linkedin.com/posts/riccardo-donatelli_primo-gettogether-computis-tosta-tutto-activity-7518209249471209472-Nvvq
- Employees write about joining: "Tre mesi fa sono entrato in una startup che non aveva ancora lanciato niente." (Founding Software Engineer, 2026-10-01); "Da settembre è iniziata per me una nuova avventura: sono entrato in Computis come Founding Marketer." (2026-10-01) · said · https://it.linkedin.com/posts/riccardo-romoli-rr_inumerilidiamonoi-computis-activity-7511337671592607745-BIcK, https://it.linkedin.com/posts/riccardodonati16_inumerilidiamonoi-computis-activity-7511336135541960704-dYi5

Recurrence count of the subjects over the 26 posts above: the team and its hiring (job posts and hire announcements) 9 posts; the pre-seed round and what follows 8 posts; the monthly video 5 posts; the foreign invoices and tool sprawl 5 posts; accounting problem and data posts 4 posts (some posts count in two groups) · observed · the URLs listed in this section

Founder viewpoints, what each person publishes:
- Enrico Nicosia, CEO, speaks as himself: the founders' relationship, job ads written as posts and in his own voice ("Questo è un annuncio di lavoro.", "Far parte di un sales team nelle fasi iniziali di una startup è un figata pazzesca."), stealth-period gratitude · said · https://it.linkedin.com/posts/enriconicosia_far-parte-di-un-sales-team-nelle-fasi-iniziali-activity-7520755432068374529-nIhH
- Riccardo Donatelli, CRO, speaks as himself: selling and the sales hire profile ("Se hai almeno 3 di queste caratteristiche, scrivimi!": "Ha fame", "È molto smart", "Piace alle persone"), the cost of leaving a manager role, the video posts · said · https://it.linkedin.com/posts/riccardo-donatelli_se-hai-almeno-3-di-queste-caratteristiche-activity-7520764975955595264-HoP7
- Leonardo Drici, CPTO, speaks as himself: building and shipping ("non vedo l'ora di mostrarvi le cose fighe che stiamo costruendo lato tech"), the engineering hire, the invoice chore as the tech buyer of tools; he is the one quoted for the product by the press: "«Le autofatture sono uno dei lavori che i nostri clienti sopportano di meno ...»" · said and reported · https://it.linkedin.com/posts/leonardo-drici_inumerilidiamonoi-computis-activity-7511335634448465922-eF86, https://it.linkedin.com/posts/finanzadigitale_computis-lancia-un-agente-ai-per-automatizzare-activity-7526207511742509056-KYGb
- The company page speaks for the company: the announcement, the demo quotes, the Istat data post, the GTA joke; it comments under founders' posts with "Correte a guardarlooo!!! 💚" and "Nessun è stato maltrattato per fare questo video 😁"; it is the author of 6 posts read, no pure reshare was seen in the results · observed · https://it.linkedin.com/posts/riccardo-donatelli_come-nasce-davvero-una-startup-come-si-raccolgono-activity-7522933116508725249-leaU
- Roles the company's own record names, for the proposal half: founders CEO, CRO, CPTO; Founding Software Engineer, Founding Marketer, Founding AE, founding AI engineer, Accounting Expert posts · said · https://www.computis.it/chi-siamo.md, https://it.linkedin.com/posts/riccardo-romoli-rr_inumerilidiamonoi-computis-activity-7511337671592607745-BIcK
- Background the viewpoints come from: "Prima di Computis abbiamo lavorato insieme in Jet HR, dopo esperienze in Spendesk, Amazon, Deliveroo ed Eurostar." · said · https://www.computis.it/chi-siamo.md; Enrico Nicosia: Account Executive Team Lead at Jet HR, earlier Spendesk, Nibol (acquired by TeamSystem), MioDottore; Riccardo Donatelli: Team Lead BDR and Account Executive at Jet HR, Financial Analyst at Amazon, Bocconi MSc Accounting · reported · https://linkedin.com/in/enriconicosia, https://linkedin.com/in/riccardo-donatelli (profile records via Exa)

Not found: a founder's own statement of the pillars; Leonardo Drici's posts beyond three, the search returned no more

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md
Sections: one section per pillar, one per subtopic (claim and angles), three per pillar.

Angles that recur, quoted from the posts above, with the claim each argues:
- Claim "the numbers come late and the process, not the people, is to blame": "Non è un problema di persone. È il processo." (company page 2026-10-13), "Non era un problema di persone, era il modello: azienda e commercialista lavorano su numeri diversi" (site) · said · https://www.computis.it/chi-siamo.md
- Claim "an SME's cash is hit by dates nobody tracks": the demo quote on the agenda ("possono essere migliaia di euro") and the cash-in-the-morning line "la mattina apri Computis e sai già quanta cassa hai, quale fattura sollecitare e quando scade l'IVA" · said · https://it.linkedin.com/posts/computiss_rockstar-ci-ha-messo-13-anni-per-passare-activity-7528734932823601152-GMW6
- Claim "small companies run on too many tools, and each tool is an invoice": the 37 and 62 subscription posts of 2026-11-11 · said · URLs under pillars
- Claim "AI does the repetitive work only if a person checks it": "È il lavoro in cui l'AI rende di più, a patto che qualcuno ne controlli il risultato." · said · https://it.linkedin.com/posts/computiss_computis-pmi-intelligenzaartificiale-activity-7519300162599415808-DRbY
- Claim "three founders beat two": the decision-making vote and "almeno un founder esperto di ogni materia" · said · https://it.linkedin.com/posts/enriconicosia_qual-%C3%A8-il-numero-giusto-di-founder-per-una-activity-7523341344753205248-vYqi
- Claim "an early sales seat is a good seat": "Quel disagio del non avere ancora la struttura, misto all'adrenalina di poter misurare concretamente l'operato del proprio impatto" · said · https://it.linkedin.com/posts/enriconicosia_far-parte-di-un-sales-team-nelle-fasi-iniziali-activity-7520755432068374529-nIhH
- Claim "what happens after a round": videos titled "Cosa Succede dopo il Lancio in una Startup che ha Raccolto 2M€" · said · https://www.youtube.com/watch?v=PfTA44m5TeQ
- A series: the monthly founder video on the YouTube channel "Life at Computis": "Benvenuti nel secondo mese di Computis ... Contabilizziamo il digitale!" (video of the October month); month one posted 2026-10-06 by Riccardo Donatelli ("La scorsa settimana abbiamo annunciato il nostro round da €2Milioni. Oggi raccontiamo com'è andato il primo mese in Computis."), Leonardo Drici ("Ormai è passato un mese dall'inizio di Computis"), Riccardo Donati ("IL VIDEO DEL 1° MESE DI COMPUTIS 📹"); month two posted 2026-11-05 and 2026-11-06 by Enrico Nicosia and Riccardo Donatelli · said · https://www.youtube.com/watch?v=PfTA44m5TeQ, https://it.linkedin.com/posts/enriconicosia_%C3%A8uscito-il-video-che-racconta-il-mese-di-activity-7524101369197305856-qCJD

Not found: the three subtopics per pillar as the company states them; the company does not publish a pillar or a subtopic list

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md
Sections: Funnel stages, Weekly schedule, Giveaways, Other giveaways.

What each surface asks the reader to do at the end:
- Almost every founder post ends on "link nel primo commento" and puts the destination in the first comment, never in the text: "Link nel primo commento.", "Se volete saperne di più c'è sempre il primo commento.", "Link al video nel primo commento" · said · https://it.linkedin.com/posts/enriconicosia_%C3%A8uscito-il-video-che-racconta-il-mese-di-activity-7524101369197305856-qCJD, https://it.linkedin.com/posts/enriconicosia_edit-al-post-la-faida-pare-essere-finita-activity-7526211543903051776-D57S
- The company page asks for a demo: "Se una di queste l'hai detta anche tu, richiedi una demo su computis.it" (2026-10-13); "Vuoi vedere Computis in azione? 🔗 Link nel primo commento." (2026-11-18) · said · https://it.linkedin.com/posts/computiss_cosa-ci-dicono-gli-imprenditori-nelle-demo-activity-7515780980905889792-kRVj, https://it.linkedin.com/posts/computiss_rockstar-ci-ha-messo-13-anni-per-passare-activity-7528734932823601152-GMW6
- Two verbs for the same ask: the site says "Richiedi una demo" and "Ti scriviamo in giornata per fissare mezz'ora insieme"; the posts say "richiedi una demo su computis.it" and "Vuoi vedere Computis in azione?" · said · https://www.computis.it/index.md
- Job posts ask for a message or an application: "Se ti interessa o conosci qualcuno in fit trovate nel primo commento il link per applicare!", "Scrivimi se hai domande, altrimenti job post nei commenti!:)", "scrivimi o applica al link nei commenti" · said · https://it.linkedin.com/posts/enriconicosia_questo-%C3%A8-un-annuncio-di-lavoro-il-lancio-activity-7512782052270993408-WoyH, https://it.linkedin.com/posts/riccardo-donatelli_se-hai-almeno-3-di-queste-caratteristiche-activity-7520764975955595264-HoP7
- Launch posts ask nothing: "E adesso, team, si torna al lavoro, sempre con il sorriso." The product post of the autofattura asks the reader to open the first comment · said · https://it.linkedin.com/posts/enriconicosia_inumerilidiamonoi-computis-activity-7511335535051730944-F_zP
- Founder questions to the reader exist on the humour posts: "Sei d'accordo?" (Riccardo Donatelli, 2026-10-27), "Qual è il numero giusto di founder per una startup?" (Enrico Nicosia, 2026-11-03), "Tu da quanti anni tieni i conti allo stesso modo?" (company page, 2026-11-18) · said · URLs above
- Site, bottom of each product page: "Vediamo come terresti la contabilità della tua azienda con Computis" / "Vediamo come gestiresti la fatturazione elettronica con Computis" with a demo form · said · https://www.computis.it/contabilita.md, https://www.computis.it/fatturazione.md

What the company gives away, on the site and on LinkedIn:
- The monthly video, free on YouTube, announced by a post with the link in the comment · observed · https://www.youtube.com/watch?v=PfTA44m5TeQ
- Cost and comparison guides on the blog: "Migliori software di contabilità 2026 per SRL e PMI", "Quanto costa un commercialista nel 2026" with ANC fees, 30 posts and a glossary of 18 entries · said · https://www.computis.it/blog/ (read in the company file)
- Reference data on LinkedIn: the Istat and CNA figures in a company post of 2026-10-23, with sources named at the bottom · said · https://it.linkedin.com/posts/computiss_computis-pmi-intelligenzaartificiale-activity-7519300162599415808-DRbY
- No template, checklist or download offered in exchange for a keyword or an email was found on the site or in the posts read · Not found

The rhythm, dates as published:
- Company page, 6 posts seen: 2026-10-01 (round), 2026-10-13 (demo quotes), 2026-10-23 (Istat data), 2026-11-18 (GTA joke), plus the Rookiess post and the Rockstar one counted in the company file; roughly one post every one to two weeks, comments under founders' posts in between · observed · URLs above
- Enrico Nicosia, 10 posts seen: 2026-09-28, 2026-10-01, 2026-10-05, 2026-10-22, 2026-10-27, 2026-11-03, 2026-11-05, 2026-11-11 and the 2026-11-12 comment; Riccardo Donatelli: 2026-10-01, 2026-10-06, 2026-10-20, 2026-10-27, 2026-11-02, 2026-11-06, 2026-11-11; Leonardo Drici: 2026-10-01, 2026-10-06, 2026-11-11, 2026-11-12 · observed · URLs above
- Series: the monthly video (2026-10-06, 2026-11-05 and 2026-11-06), the job post written as a post (2026-10-05, 2026-10-22, 2026-10-27 twice), the `EDIT AL POST` joke format on 2026-11-11, the hashtag #INumeriLiDiamoNoi on 2026-10-01 only · observed · URLs above
- The company says it is not yet staffed for social: "non abbiamo ancora qualcuno che gestisca i social" (2026-10-05), and the Founding Marketer joined in September 2026 · said · https://it.linkedin.com/posts/enriconicosia_questo-%C3%A8-un-annuncio-di-lavoro-il-lancio-activity-7512782052270993408-WoyH

Not found: a weekly posting day pattern; a customer case post; the Instagram feed, no post read

## Conflicts
- Main claim, two wordings: "Tu pensi a crescere, ai numeri pensiamo noi." (https://www.computis.it/index.md) against "I numeri li diamo noi. Le decisioni le prendi tu." (https://www.linkedin.com/company/computiss/) and "i num3r1 li diamo noi" with `#INumeriLiDiamoNoi` (https://it.linkedin.com/posts/computiss_inumerilidiamonoi-computis-activity-7511335527690903552-0qCq)
- The monthly video, two labels: "il video che racconta il mese di ottobre di Computis" (https://it.linkedin.com/posts/enriconicosia_%C3%A8uscito-il-video-che-racconta-il-mese-di-activity-7524101369197305856-qCJD) against the channel name "Life at Computis" and the title "Cosa Succede dopo il Lancio in una Startup che ha Raccolto 2M€" (https://www.youtube.com/watch?v=PfTA44m5TeQ)
- Secondary colour, two derived reads of the same site: #001A01 on the home page and #8E88A3 on /contabilita/ (branding format, https://www.computis.it/ and https://www.computis.it/contabilita/) against the stylesheet, where `--color-secondary` is #9b7ede; #001a01 exists only as `--app-ink` of the product mock-up and #8e88a3 only as `--color-scene-muted` (https://www.computis.it/_astro/BaseLayout.BfCW6OVM.css, https://www.computis.it/_astro/index.DFpB8hEG.css). The files win
- Text colour, two derived reads: #5B5B5B on the home page and #1E1E1E on /contabilita/ (branding format), against the stylesheet where #1e1e1e is `--color-black` with 43 uses and #5b5b5b is `--color-grey-dark` with 7
- Subscriptions in the 2026-11-11 grievance posts: "37 abbonamenti. 37 fatture estere." (Enrico Nicosia and Riccardo Donatelli) against "62 abbonamenti. 62 fatture estere." (Leonardo Drici), https://it.linkedin.com/posts/leonardo-drici_non-sopporto-pi%C3%B9-i-miei-dipendenti-activity-7526208878557188096-Kzwn

## Outside the checklist
- The tone of the site and of the company page differ: the site is formal "tu", second person and procedural, the company page on LinkedIn borrows the founders' humour from 2026-11-18 (GTA) · observed · https://www.computis.it/index.md, https://it.linkedin.com/posts/computiss_rockstar-ci-ha-messo-13-anni-per-passare-activity-7528734932823601152-GMW6 · brand-guidelines Voice principles
- Founders and employees comment under each other's posts as a running gag (the "gong", "Giulia left the chat", "Ho più autofatture che deal chiusi...") and the company page joins in with 💚 · observed · https://it.linkedin.com/posts/enriconicosia_%C3%A8uscito-il-video-che-racconta-il-mese-di-activity-7524101369197305856-qCJD · pillars, People
- The "EDIT AL POST" device: a grievance post edited into a product announcement by a comment, used by four people the same day · observed · https://it.linkedin.com/posts/riccardo-donatelli_non-sopporto-pi%C3%B9-nessuno-dei-miei-dipendenti-activity-7526209279003881473-ivLQ · formats and hooks (no target of this variant)
- Product claims in the posts: "da oggi le autofatture le fa Computis in automatico" (2026-11-11), "bilancio in tempo reale e un AI agent" (2026-10-01, roadmap) · said · https://it.linkedin.com/posts/riccardo-donatelli_non-sopporto-pi%C3%B9-nessuno-dei-miei-dipendenti-activity-7526209279003881473-ivLQ · narrative
- Third-party YouTube interview: Andrea Trecate's channel video "He left AMAZON and JET HR. Today he has raised 2 MILLION with his startup", where Riccardo Donatelli says "It's actually two-fold: software plus professionals." · reported · https://www.youtube.com/watch?v=CDBM5iWSB6M · narrative
- Cookie banner copy on the site, a voice sample: "Cookie, decidi tu" and "Puoi cambiare idea quando vuoi." · said · https://www.computis.it/ (raw HTML) · brand-guidelines Voice principles
- The site's buttons carry a "key-press" interaction with a 3px offset shadow, a neo-brutalist touch the brand guidelines page has no row for · observed · https://www.computis.it/ (raw HTML) · brand-guidelines Do and do not
- Analytics and consent tooling named on the site: Google Analytics, PostHog, Meta, HubSpot, Clay, Google Ads · said · https://www.computis.it/ (raw HTML) · none
- Hiring tone: job ads as posts list requirements in plain bullets and add a self-deprecating line each time (the graphics, the pirletta video) · observed · https://it.linkedin.com/posts/enriconicosia_sto-cercando-una-founder-associate-perch%C3%A9-activity-7518938179274612736-Y2n3 · pillars, People
- A colleague's comment records the green accent as a hiring argument: "il nostro accento verde lo ha convinto!" · said · https://it.linkedin.com/posts/leonardo-drici_sono-felice-di-annunciare-che-dopo-un-giro-activity-7526677257835188224-D7WG · brand-guidelines Colours

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.computis.it/ (raw HTML) | curl | 342247 | yes |
| https://www.computis.it/_astro/BaseLayout.BfCW6OVM.css | curl | 80856 | yes |
| https://www.computis.it/_astro/index.DFpB8hEG.css | curl | 9426 | yes |
| https://www.computis.it/_astro/FinanzaPillar.D_tpqMcq.css | curl | 4365 | yes |
| https://www.computis.it/_astro/fonts/29125b6fd792aceb.woff2 | curl | 47224 bytes | yes |
| https://www.computis.it/_astro/fonts/050541dc97e6bf9e.woff2 | curl | 70752 bytes | yes |
| https://www.computis.it/favicon.svg | curl | partial, head read | yes |
| https://www.computis.it/logo.png | curl | headers only, 200 | yes |
| https://www.computis.it/press, /media, /brand, /stampa, /media-kit, /brand-kit and the slash forms | curl | status only, 404 | no page |
| https://www.computis.it/sitemap-0.xml | curl | 70 URLs, grepped for press, media, brand | yes |
| https://www.computis.it/index.md | curl | read twice, 2 calls | yes |
| https://www.computis.it/chi-siamo.md | curl | 3925 | yes |
| https://www.computis.it/contabilita.md, /fatturazione.md, /gestione-finanziaria.md, /commercialista.md | curl | headings and first lines, 2 calls each | yes |
| https://www.computis.it/ | firecrawl branding | 1 credit | yes |
| https://www.computis.it/contabilita/ | firecrawl branding | 1 credit | yes |
| https://it.linkedin.com/posts/enriconicosia_* (9 posts) | exa search | post text, 1800 cap | yes |
| https://it.linkedin.com/posts/riccardo-donatelli_* (6 posts) | exa search | post text, 1800 cap | yes |
| https://it.linkedin.com/posts/leonardo-drici_* (3 posts) | exa search | post text, 1800 cap | yes |
| https://it.linkedin.com/posts/computiss_* (4 posts) | exa search | post text, 1800 cap | yes |
| https://it.linkedin.com/posts/riccardodonati16_*, riccardo-romoli-rr_*, federico-zerbini-*, finanzadigitale_* | exa search | post text | yes |
| https://linkedin.com/in/riccardo-donatelli, https://linkedin.com/in/enriconicosia | exa search | profile record | yes |
| https://www.youtube.com/watch?v=PfTA44m5TeQ, https://www.youtube.com/watch?v=CDBM5iWSB6M | exa search | auto-caption excerpt | partial |
| https://www.instagram.com/computiss/ | exa search | 0 results | no |
| https://www.youtube.com/@computiss (channel page) | exa search | not returned, only two videos | no |
