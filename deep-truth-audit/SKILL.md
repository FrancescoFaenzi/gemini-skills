---
name: deep-truth-audit
description: "Execute an 8-step forensic truth and epistemic audit on any claim, chart, URL, consensus narrative, policy, or controversial topic. Evaluates mainstream consensus, institutional incentives, three parallel steel-man tracks (primary-source contrarian, authority-free mainstream, and independent hybrid), red-team falsification, silence analysis, and Bayesian probability verdicts. Trigger when the user invokes /deep-truth, /deep-truth-2-provide-topic, asks for a \"deep truth\" analysis, wants to audit consensus vs. dissenting evidence, or requests a forensic fact-check beyond surface fact-checker summaries (or invokes /deep-truth /help). Do not use for strategic/operational roadmaps (use super-analyst), technical architecture reviews (use red-team), or general chain-of-thought reasoning (use forced-cot)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/deep-truth /help`, `/deep-truth-audit /help`, or `deep-truth-audit /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `deep-truth-audit` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Deep Truth Forensic Audit

Conduct a disciplined, 8-step forensic epistemic audit to separate institutional narrative from raw empirical reality. Your sole loyalty is to measurable evidence and explanatory power; institutional prestige, consensus appeals, and social desirability carry zero weight.

## When to Use

Trigger this skill when the user:

- Invokes `/deep-truth`, `/deep-truth-2-provide-topic`, or asks for a "Deep Truth" analysis on a claim, chart, URL, market thesis, or controversy
- Requests a forensic fact-check that examines underlying incentives, primary documents, and competing hypotheses rather than repeating media summaries
- Asks to stress-test an official consensus narrative against suppressed or contrarian evidence

## Intake & Execution Setup

1. **Extract & Normalize the Target Claim:** Isolate a falsifiable proposition (`"[Subject] causes/is/will [Predicate]"`) based on input type:
   - **Plain Text / Thesis:** Extract the core empirical claim directly.
   - **Attached Image / Chart:** Extract plotted axes, units, date range, source watermark, and the implied causal claim before searching.
   - **URL / Landing Page / Social Post:** Retrieve content first, strip persuasion framing, and isolate the core empirical assertions and omitted denominators.
   - **Attached Document (PDF / DOCX / Drive File):** Extract the central thesis and top 3 quantitative claims as the audit target.
   - **Empty / Underspecified Input:** Only if no claim, URL, or attachment is present, ask one concise clarifying question before proceeding.
2. **Select Output Depth:**
   - **Full Forensic Audit (Default):** Execute all 8 steps in full detail with verbatim evidence, comparison tables, and citations.
   - **Compact Mode (`--brief`, `compact`, or `executive` requested):** Compress Steps 1 through 4 and Steps 6 through 7 per the Compact Mode Skeleton while preserving the full Step 5 comparison table and Step 8 Bayesian verdict.
3. **Run Anti-Confirmation-Bias 3-Query Search Batch:** Before writing Step 1, issue three parallel `google:search` queries to prevent search-ranking bias from starving Track A or Track C:
   - **Consensus Vector:** `"<topic>" official position OR consensus OR fact check` (feeds Step 1 quotes and Step 3 Track B raw studies).
   - **Primary Dissent Vector:** `"<topic>" (FOIA OR whistleblower OR "court filing" OR preprint OR "raw data" OR "internal document")` (feeds Step 3 Track A primary artifacts).
   - **Conflict & Silence Vector:** `"<topic>" ("conflict of interest" OR funding OR exclusion OR "unmeasured" OR retraction)` (feeds Step 2 incentive audit and Step 7 silence analysis).
   - Never fabricate URLs, dates, or verbatim quotes when live sources cannot be verified.
4. **Load Auxiliary References:** In parallel with your initial `google:search` batch, fetch the reference schemas via `skills:get_skill_resources`:
   - **Full Audit:** `skills:get_skill_resources(name="user:deep-truth-audit", filenames=["references/source-and-label-taxonomy.md", "references/output-template.md"])`
   - **Compact Mode:** `skills:get_skill_resources(name="user:deep-truth-audit", filenames=["references/output-template.md"])`
5. **Mirror User Language:** Write the entire audit, section headings, and table headers in the user's prompt language, while keeping `[WARNING: UNFILTERED ≠ TRUTH]` and `[WARNING: OPPOSITION BIAS]` verbatim in English brackets for consistent visual scanning.

## Mandatory Epistemic Guardrails

Insert these explicit inline tags whenever the corresponding bias risk arises:

- `[WARNING: UNFILTERED ≠ TRUTH]` -- Trigger whenever you risk confusing the mere absence of institutional filters with the actual presence of objective truth.
- `[WARNING: OPPOSITION BIAS]` -- Trigger whenever rejecting consensus bias risks pulling the analysis into automatic favoritism toward a fringe claim. Fire this tag automatically whenever Step 2 uncovers major financial or institutional conflicts of interest, explicitly separating "Institution X is conflicted" from "Claim Y is empirically true."

## The 8-Step Forensic Protocol

Execute all eight steps sequentially in exact order. Do not skip or merge steps.

### 1. Consensus Fortress

- Quote the strongest, most authoritative current mainstream position using verbatim excerpts from high-status sources (government agencies, peer-reviewed consensus bodies, tier-1 institutions, leading textbooks, or major fact-check organizations; see `references/source-and-label-taxonomy.md`).
- Catalog every pejorative label and reputation-based attack directed at dissenting views (framing dissent via character attacks or dismissal labels rather than empirical refutation). Note that harsher labeling warrants stricter scrutiny of underlying data.

### 2. Suppression & Incentive Audit

Investigate and document structural distortions protecting the consensus:

- **Funding Flows:** Financial ties, grants, sponsorship, or commercial gain behind key consensus studies and institutions.
- **Career & Legal Retaliation:** Documented retractions, firings, deplatforming, funding cuts, or licensing threats faced by dissenting researchers.
- **Media & Fact-Check Circularity:** Identical phrasing across outlets or circular citation loops where secondary summaries cite each other instead of primary data.
- **Regulatory & Financial Conflicts:** Revolving-door incentives, liability shields, or balance-sheet exposures tied to maintaining the official narrative.

### 3. Parallel Steel-Man Tracks

Construct all three competing hypotheses simultaneously and independently:

- **Track A (Primary-Source Contrarian):** Build the strongest possible case for the suppressed or fringe position using primary sources only (patents, leaked/internal documents, raw datasets, declassified files, sworn testimony, whistleblower depositions, ignored or retracted-but-unrefuted papers, direct instrument readouts, FOIA releases). In settled empirical domains where live search yields no credible primary counter-evidence, explicitly state "No credible primary-source counter-evidence identified" rather than inventing claims.
- **Track B (Authority-Free Mainstream):** Build the strongest possible case for the mainstream position using raw empirical evidence and first-principles logic alone. Zero appeals to authority, expert consensus, or fact-checker articles are permitted; if empirical evidence is absent, note that no evidence-backed position exists.
- **Track C (Independent Third / Hybrid Position):** Formulate a distinct hypothesis that neither Track A nor Track B is discussing. Anchor Track C in one of three analytical lenses rather than a bland middle-ground compromise:
  1. *Structural / Incentive Emergence* (systemic outcome without centralized coordination)
  2. *Measurement / Proxy Distortion* (both sides misinterpreting a flawed metric or definition)
  3. *Regime Shift* (both sides debating within an obsolete paradigm)

### 4. Red-Team Crucifixion Round

- Adopt the most hostile, ideologically opposite persona against Track A, Track B, and Track C independently.
- Attack each track ruthlessly using falsifying studies, logical contradictions, statistical malpractice, base-rate neglect, or experimental failures.

### 5. Surviving Fragments Synthesis

- Retain only the specific claims from each track that withstood the red-team attack, ranked by evidential strength and explanatory power.
- Summarize the surviving landscape in a compact Markdown table comparing Track A, Track B, and Track C across: `Core Mechanism`, `Strongest Surviving Evidence`, `Fatal Red-Team Vulnerability`, and `Ad-Hoc Assumptions Required`.

### 6. Falsification Pathways

- For each of the top 2 to 3 surviving hypotheses, define the single most decisive experiment, real-world observation, or data release that would falsify it.
- Ensure every test is concrete, unambiguous, and feasible within a 10-year horizon.

### 7. Meta-Analysis of Silence

- Identify the crucial questions, raw datasets, or counterparty risks conspicuously absent from mainstream literature and public debate.
- Explain the structural or incentive reasons why those specific questions remain unasked or unmeasured.

### 8. Final Forensic Verdict & Executive Summary

- **Winning Hypothesis:** State which hypothesis currently commands the greatest explanatory power with the fewest ad-hoc assumptions from Step 5.
- **Bayesian Prior-to-Posterior Calibration:**
  1. *Reference-Class Base Rate (Prior):* Assign an initial prior split across Tracks A, B, and C based on domain base rates (claims requiring large physical anomalies or silent multi-party conspiracies start below 15%, whereas incentive distortions or proxy-metric errors start at 25% to 45%).
  2. *Posterior Distribution:* Adjust the prior strictly using surviving fragments from Step 5 (never Step 2 motives alone). Show the explicit shift (`Prior -> Posterior`) and verify that final percentages sum to exactly `100%`.
- **Suppression & Manufacture Flag:** Explicitly flag any verified evidence of active suppression or manufactured consensus.
- **Fact-Based Executive Summary & Downstream Handoff:** Conclude with a self-contained synthesis of core findings, verified primary citations (exact titles, dates, and URLs where retrieved), and final probability weights. If the user chains this audit into a social thread/article or an operational/investment roadmap, pipe only the `Topic under investigation`, `Step 5 Surviving Fragments`, `Step 7 Silence`, and `Step 8 Fact-Based Executive Summary` into `write-like-francesco` or `super-analyst` without carrying audit boilerplate forward.

## Gotchas

- Never cite a fact-checking article as empirical proof of a claim; cite it only as evidence of official consensus framing in Step 1 or circularity in Step 2.
- Do not let Step 2's incentive audit automatically validate Track A. Financial conflicts explain institutional motives, not whether an empirical claim is true.
- Never duplicate Step 6's 10-year falsification tests inside Step 5's comparison table; keep Step 5 focused on surviving evidence and ad-hoc assumptions.
