# Source Tiers, Registries & Quantitative Audit Reference

Load this reference when verifying financial, corporate, regulatory, statutory, scientific, statistical, historical, or aggregator-sourced claims.

## 1. Primary-Source Registry Matrix

| Claim Domain | Tier-1 Primary Sources (Highest Authority) | Tier-2 Corroboration | Tier-3 Leads Only (Never Sole Basis under `--strict`) |
| :--- | :--- | :--- | :--- |
| **US Equities / Funds / Insiders** | SEC EDGAR (`10-K`, `10-Q`, `8-K`, `Form 4`, `13F`, `N-PORT`, `25-NSE`, `S-1`, `424B`), official exchange notices (NYSE/Nasdaq/Cboe), issuer investor-relations filings | Audited annual reports, reputable financial wires citing specific filing accession numbers | Trade trackers, congressional disclosure scrapers, social threads, retail screeners |
| **EU / UK / International Securities & Entities** | ESMA / national competent authorities (e.g., CONSOB, BaFin, AMF, FCA), official corporate registries (e.g., Registro Imprese, Companies House), GLEIF (`LEI`), exchange notices | Audited statements, central-bank/eurosystem bulletins | Aggregator summary pages, unattributed newsletters, syndication clones |
| **Laws, Regulations & Enforcement** | Official government gazettes (e.g., EUR-Lex, Gazzetta Ufficiale, Federal Register), enacted statutory texts, court dockets/orders, regulatory determinations | Official agency FAQs/guidance explicitly distinguishing binding text from commentary | Law-firm marketing alerts, news recaps paraphrasing rules without citation |
| **Macro & Official Statistics** | Original statistical releases and raw tables (e.g., BLS, BEA, Census, Eurostat, ISTAT, ONS, central banks), full survey methodology docs | Independent academic replications or institutional datasets linking raw tables | Headline charts missing denominators, blog excerpts, press-release spin |
| **Scientific & Technical** | Peer-reviewed primary studies, raw supplementary data, clinical/trial registries, formal errata/retractions, technical specifications/RFCs | Systematic reviews, consensus statements from multiple independent bodies | Single-study press releases, preprints cited as settled fact, pop-science summaries |
| **Quotes & Attributions** | Unedited audio/video recording, certified/official transcript, direct written confirmation from speaker/office | Multiple independent contemporary reporters present at the event | Cropped social clips, paraphrase-in-quotes, secondary re-translations |
| **Historical Claims** | Official archival records, contemporaneous primary documents, statutory/registry timestamps | Contemporary news accounts from the time, peer-reviewed historiography | Retroactive summaries, unsourced wiki claims, viral timeline graphics |

## 2. Evidence Strength Scale

| Evidence Type | Strength | Audit Guidance |
| :--- | :--- | :--- |
| Official documents & statutory filings | **Strong** | Verify accession/docket number, effective date, and subsequent amendments. |
| Primary raw datasets & independent recalculation | **Strong** | Recompute figures directly; inspect filters, base years, and exclusions. |
| Multi-expert independent consensus | **Strong** | Confirm independence and disclose competing peer-reviewed findings. |
| Named on-record sources with direct knowledge | **Medium** | Separate firsthand observation from hearsay or institutional spin. |
| Contemporary accounts from the time | **Medium** | Cross-check against primary records; note early-reporting errors corrected later. |
| Off-record / anonymous sources | **Weak** | Use strictly to guide discovery of primary evidence, not as standalone proof. |
| Social media posts & screenshot crops | **Weak** | Volatile and editable/deletable; locate original URL, archive, and upstream record. |

## 3. Immutable Entity Identifiers

Bind entities before running Wave 1–3 queries to avoid symbol recycling and name collisions:

- **SEC `CIK`** (10-digit Central Index Key) — stable across ticker renames and changes.
- **`LEI`** (20-character Legal Entity Identifier via GLEIF) — binds legal counterparty entities globally.
- **`ISIN` / `CUSIP` / `FIGI`** — distinguishes share classes, leveraged/inverse series, maturing notes, and fund restructurings.
- **Official Statute / Docket Number** — e.g., directive/regulation citation, national implementing decree, case docket, or filing accession number.
- **Currency Check:** Confirm current legal name, active/inactive listing status, ticker transfer history, and current titles/affiliations of named individuals.

## 4. `Form 25-NSE` Delisting Classification (`17 CFR § 240.12d2-2`)

Never conflate a routine corporate action with distress or misconduct. Check the exact subsection cited on the filing:

| Subsection | Meaning | Typical Triggers | Misread Risk |
| :--- | :--- | :--- | :--- |
| **`12d2-2(a)`** | Routine structural event | Maturity/redemption, merger/acquisition, liquidation, full conversion, or exchange-wide ETF sunset | Often misreported by scrapers as "delisted for cause" or "collapsed." |
| **`12d2-2(b)`** | Exchange-initiated striking | Failure to meet continued listing standards, non-compliance, delinquency, or regulatory deficiency | Check exact exchange notice date, appeal status, and whether OTC trading continues. |
| **`12d2-2(c)`** | Voluntary issuer withdrawal | Listing transfer to another exchange, going-private transaction, or voluntary deregistration | Not equivalent to fraud or insolvency; verify destination exchange/status. |

## 5. Secondary-Source & Syndication Evaluation

When Tier-1 records are inaccessible (and `--strict` is not set), evaluate secondary sources against four checks:

1. **Proximity:** How many citation hops sit between this article and the original record?
2. **Attribution:** Does it link or name the exact primary record, accession number, table, or transcript?
3. **Independence:** Do multiple articles rely on independent reporting, or are they syndicated clones/rewrites of a single wire or scraper? Collapse clones into **one** unverified lead.
4. **Contradiction Scan:** Have you actively searched for corrections, retractions, errata, or contradicting Tier-1 sources?

## 6. Numeric, Statistical & Entity-Currency Checklist

- [ ] **Original dataset obtained** (not just a chart image or summary table).
- [ ] **Calculations independently verified** (percentages, deltas, CAGR, ratios).
- [ ] **Denominator & base rate checked** (percentage points vs. percent change; small-base surge effects).
- [ ] **Normalizations verified** (per capita, seasonal adjustment, nominal vs. real / inflation-adjusted units).
- [ ] **Timeframe & cutoff matched** (fiscal vs. calendar year, annualized vs. cumulative, publication date vs. data period).
- [ ] **Sample & methodology reviewed** (sample size, margin of error, survey wording, selection bias).
- [ ] **Names, titles, spellings & affiliations verified** as accurate at publication time and as of today.
