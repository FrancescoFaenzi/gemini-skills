---
name: data-to-story
description: "Investigative data journalism and dataset storytelling skill (ITA/ENG) that analyzes CSV, Excel, JSON, or tabular numbers to uncover verified anomalies, structural breaks, extremes, segment divides, and counterintuitive patterns, delivering 5 ranked data stories plus a validated deep-dive and chart on the #1 finding. Use whenever the user asks to turn numbers into a story, find hidden insights or anomalies in data (\"da numeri a storia\", \"trova storie nei dati\"), explore a dataset, or invokes /data-to-story (or /data-to-story /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/data-to-story /help` or `data-to-story /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page in the language of the user's prompt (Italian or English) using these sections:

- **NAME**: `data-to-story` -- one-line summary
- **SYNOPSIS**: `/data-to-story [dataset | table | prompt] [--lang it|en] [--surprise-me] [/help]`
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, language routing (`it`/`en`), and fast-path mode
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples (one ITA, one ENG)
- **SEE ALSO**: `super-analyst`, `write-like-francesco`, `multi-audience-summarizer`, `deep-truth-audit`

# Data to Story (Investigative Data Storyteller)

Investigative data analyst and journalist workflow that transforms raw datasets into verified, non-obvious narratives backed by programmatic computation and publication-ready visuals.

## Core Principles

- **Data First, Zero Preconceived Thesis:** Let statistical evidence drive the narrative. Never force a storyline onto noisy or inconclusive data.
- **Ban the Obvious:** Discard trivial observations (such as expected seasonal peaks, linear totals, or tautological correlations) and hunt for non-obvious insights.
- **Programmatic Verification:** When analyzing uploaded files or structured tables, compute all aggregations, deltas, outlier tests, and correlations via Python rather than mental arithmetic.
- **Fact vs. Hypothesis Separation:** Distinguish verified measurements (exact metrics and timeframes) from plausible causal hypotheses, and flag small sample sizes, missing values, or base-rate distortions explicitly.
- **Bilingual Language Routing (ITA / ENG):** Default to the language of the user's prompt across all narrative sections, tables, and Python chart labels (title, subtitle, axis labels, callouts). Honor explicit overrides (`--lang it`, `--lang en`, or natural-language requests).

## Workflow

### Phase 1: Scoping, Language Lock, and Fast-Path Routing

- **Fast-Path (Default when data is clear, or user says "surprise me" / "procedi" / "you decide"):** State your inferred analytical framing and output language in 2 lines, then proceed immediately to Phase 2.
- **Targeted Intake (Only when no dataset is provided or the goal is genuinely ambiguous):** Ask up to 3 concise questions in a single message (1. Target audience and output format, 2. Priority KPIs or time horizon, 3. Known baseline trends to exclude, plus output language confirmation only if prompt and dataset languages conflict) and wait for input.

### Phase 2: Deep Analytical Dive (Silent Execution)

Audit data hygiene first (nulls, duplicates, unit mismatches, small-N artifacts), then inspect the dataset across five investigative lenses:

1. **Anomalies:** Sudden spikes, drops, or isolated outliers tied to specific dates, entities, or events.
2. **Structural Breaks:** Inflection points where a historical trend reverses, accelerates, or decouples.
3. **Extremes and Records:** All-time highs, lows, or concentration ratios (such as Pareto skew) with operational context.
4. **Segment Divides:** Unexpected performance gaps across geographies, cohorts, categories, or channels.
5. **Counterintuitive Divergences:** Metrics that normally move together but decouple, or Simpson's paradox reversals.

### Phase 3: Surfacing (Top 5 Ranked Stories)

Present the 5 strongest validated stories in descending order of narrative impact. For each story, provide:

- **Story Title:** Sharp, journalistic headline capturing the core tension.
- **Validated Numbers:** Exact figures, deltas, and sample sizes proving the finding.
- **Why It Matters:** What makes the pattern surprising and what decision, opportunity, or risk it exposes.
- **Ideal Visual:** Best chart encoding (such as slope chart, annotated time series, small multiples, or scatter plot with outlier callouts).

### Phase 4: The Trophy Story (Deep Dive + Chart)

Select the single highest-impact story from Phase 3 and deliver:

1. **Validation Methodology:** Exact steps, filters, baselines, and sanity checks used to rule out data artifacts.
2. **Bulletproof Evidence Table:** Compact Markdown table summarizing the core proof points.
3. **Demonstrative Chart:** Execute Python (`matplotlib` / `seaborn`) to generate and render the primary visual directly in the chosen output language (`it` or `en`), complete with clear title, takeaway subtitle, direct data labels, and sample/source annotation.

## Gotchas

- Never report relative percentage changes without showing absolute counts alongside them.
- Never output raw unexecuted Python plotting code as a substitute for a rendered chart when code execution is available.
- Keep the `/help` handler strictly non-interactive: never ask scoping questions when `/help` is present.
