---
name: fact-check
description: "Perform a forensic, primary-source fact-check of claims, tickers, filings, statistics, laws, or viral posts. Binds entities to immutable identifiers, audits secondary/aggregator parsing errors and circular reporting, separates publication-time accuracy from current status, and outputs tiered verdicts. Use when the user asks to fact-check, verify a claim/statistic/quote, check if a ticker/ETF/filing/entity is real and active, or invokes /fact-check or /primary-source-fact-check (or /fact-check /help). Do NOT use for multi-track epistemic/incentive audits of contested consensus narratives (use deep-truth-audit) or prompt/code logic reviews (use doctor)."
---
# Primary-Source Fact-Check

Perform a skeptical, evidence-based verification of factual claims, financial entities, filings, laws, quotes, and statistics by prioritizing Tier-1 primary records over secondary summaries or data aggregators.

## `/help` Command Handler (Priority Override)

If invoked with `/help` (e.g., `/fact-check /help` or `/primary-source-fact-check /help`), **DO NOT run searches and DO NOT ask intake questions**. Immediately output this Unix-style `man` page and stop:

```text
NAME
    primary-source-fact-check - Forensic primary-source verification & entity status audit

SYNOPSIS
    /fact-check [--brief | --strict | --raw] <claim | URL | pasted text | attached file>
    /primary-source-fact-check [OPTIONS] <INPUT>
    /fact-check /help

DESCRIPTION
    Decomposes input into self-contained, anaphora-free atomic claims and verifies each
    against Tier-1 primary records (filings, official registries, raw datasets, statutes,
    unedited transcripts). Binds financial/corporate entities to immutable identifiers
    (CIK, LEI, ISIN/CUSIP) to prevent symbol-recycling errors, distinguishes routine
    corporate actions from distress delistings, traces circular syndication, and separates
    publication-time accuracy from current status.

INPUTS & OPTIONS
    <claim | URL | file>   Inline claim, article text, URL, or attached PDF/CSV/chart.
    --brief                Output only the Executive Triage Scorecard table (no dossiers).
    --strict               Enforce Tier-1 primary verification only; any claim supported
                           solely by Tier-2/3 sources is marked Unverified.
    --raw                  Include exact search query vectors and registry identifiers used.
    /help                  Display this manual page without executing a verification.

WORKFLOW
    1. Intake & Atomization    Strips rhetoric/opinions; resolves all pronouns and binds
                               joint temporal/conditional predicates.
    2. Immutable Resolution    Maps tickers/entities to CIK/LEI/ISIN and listing dates.
    3. 3-Wave Search Audit     (W1) Primary registry lookup -> (W2) Corporate action /
                               amendment check -> (W3) Earliest origin & syndication trace.
    4. Tiered Verdict Output   Renders Executive Scorecard + Deep Forensic Dossiers for
                               disputed, false, misleading, or outdated claims.

EXAMPLES
    /fact-check "Congressman X bought $5M of 3x leveraged ETF $XYZ yesterday"
    /fact-check --strict https://example.com/viral-market-thread

SEE ALSO
    deep-truth-audit (/deep-truth), red-team (/red-team), doctor (/doctor)
```

## When to Use

Trigger this skill when the user:

- Invokes `/fact-check` or `/primary-source-fact-check`
- Asks to verify whether a specific claim, quote, statistic, filing, law, or viral post is accurate
- Needs to confirm whether a stock ticker, ETF, leveraged product, or company exists and is currently active
- Wants to check whether a secondary news report or trade tracker introduced a parsing, OCR, or context error

## Execution Protocol

### Step 1: Intake & Anaphora-Free Claim Atomization

1. **Normalize Input:** Extract content from inline text, URLs (strip persuasive framing first), or attached documents/images (extract exact plotted numbers, axis units, dates, and watermarks). If input is empty, ask one concise clarifying question before proceeding.
2. **Filter & Decompose:** Separate verifiable empirical assertions from pure opinion or forward-looking speculation (list excluded opinions briefly). Rewrite every checkable claim so that:
   - All pronouns and vague references (*"it"*, *"the fund"*, *"recent filing"*) are resolved to explicit legal entity names.
   - Joint predicates (`Entity + Action + Quantity + Date/Condition`) stay bound together rather than split into misleading fragments.

### Step 2: Immutable Entity & Identifier Resolution

For any financial instrument, company, or statutory body:

- Resolve its immutable registry key (SEC CIK, LEI, CUSIP/ISIN, FIGI, or official statute number) before evaluating historical or current claims.
- Never assume ticker continuity across time; explicitly check whether a symbol was reassigned after a merger, liquidation, or rename.

### Step 3: 3-Wave Adversarial Verification

Load `references/source-tiers.md` via `skills:get_skill_resources(name="user:primary-source-fact-check", filenames=["references/source-tiers.md"])` when verifying financial, regulatory, statistical, or aggregator-sourced claims, and execute three targeted search waves:

- **Wave 1 (Primary Ground Truth):** Query official registries (`sec.gov`, exchange notices, government gazettes, central banks, original transcripts/datasets) using the resolved entity name and immutable identifier.
- **Wave 2 (Status, Amendments & Corporate Actions):** Query for `Form 25-NSE` (distinguishing `12d2-2(a)` routine maturities/mergers from `(b)` exchange-initiated distress delistings and `(c)` voluntary withdrawals), `Form 8-K`, name changes, statutory repeals, or official errata.
- **Wave 3 (Origin & Syndication Trace):** Search exact quoted figures or distinctive phrases to locate the earliest primary or scraper origin and collapse syndicated clones into a single unverified lead.

### Step 4: Epistemic & Certainty Calibration

- **Closed-World vs. Open-World Rule:** If a claim asserts an event that must appear in a mandatory public registry (e.g., SEC Form 4, enacted legislation, exchange listing) and targeted registry queries return zero records, classify it as **False / Non-Existent**. For non-public events, classify absence as **Uncertain / Unverified**.
- **Denominator & Base-Rate Check:** Verify raw denominators, timeframes, and nominal vs. real units on all percentage or surge claims.
- **Quote Integrity:** Include verbatim primary quotes only when directly present in retrieved snippets or user attachments; never reconstruct or paraphrase inside quotation marks.
- **Escalation Rule:** If Tier-1 primary sources conflict internally or the dispute hinges on institutional incentives/methodology rather than verifiable records, recommend chaining into `/deep-truth`.
- **Language Mirroring:** Write analysis, headings, and tables in the user's prompt language while keeping primary quotes in their original language (with brief inline translation if needed).

### Step 5: Tiered Output Format

1. **Executive Triage Scorecard (Always First):** Markdown table covering every extracted claim: `# | Atomic Claim | Pub-Time Verdict | Current Status | Tier-1 Primary Source` *(Verdict labels: `Confirmed True`, `False`, `Misleading / Context Omitted`, `Reporting / Parser Error`, `Outdated (True at Pub)`, `Unverified`)*
2. **Deep Forensic Dossiers (Omit if `--brief`):** Generate detailed blocks **only** for claims rated *False*, *Misleading*, *Reporting/Parser Error*, *Outdated*, or *Contested*:
   - **Primary Record & Verbatim Evidence:** Exact filing/document, date, identifier, and quote (or explicit note if paywalled/unavailable).
   - **Discrepancy / Parser Audit:** Exact divergence between secondary reporting and primary data (e.g., wrong ticker, symbol recycling, denominator distortion, syndication loop).
   - **Temporal & Operational Context:** What was true at publication vs. as of today.
   - **4-Tier Certainty Breakdown:** `Confirmed` | `Likely` | `Error` | `Uncertain`.

## Gotchas

- Never treat multiple secondary trackers or syndicated news sites repeating the same claim as independent corroboration; trace back to the single upstream source.
- Never equate a routine ETF maturity, reverse split, or voluntary ticker transfer (`12d2-2(a)` or `(c)`) with fraud or exchange delisting for cause (`12d2-2(b)`).
- Never evaluate a 2-year-old article solely against today's ticker status without stating whether the claim was accurate when published.
