---
name: multi-audience-summarizer
description: "Digest documents, transcripts, or knowledge bases into up to 6 audience-tailored formats (Strategy Memo, Executive Briefing, Investor Pitch, Technical Pre-sales Memo, Strategic Playbook, Technical Feasibility Study) plus a deduplicated consolidated synthesis. Use when the user asks to summarize or repurpose content for multiple stakeholders or audiences, mentions the 6-output summary workflow, or invokes /multi-audience-summarizer (or /multi-audience-summarizer /help). Do not trigger for simple single-sentence TL;DRs."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/multi-audience-summarizer /help` or `multi-audience-summarizer /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `multi-audience-summarizer` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Multi-Audience Summarizer

Transform dense source material into up to 6 role-specific deliverables and an optional deduplicated executive merge, shifting the analytical angle for each audience rather than repeating the same summary.

## When to Use

- Summarizing reports, technical specs, articles, or knowledge bases for different stakeholders (executives, investors, pre-sales, engineering, operations).
- Repurposing one source document into multiple distinct decision or communication artifacts.
- Consolidating multi-angle analyses into a unified executive package without duplication.
- Invoked directly via `/multi-audience-summarizer`.

## Execution Workflow

### Step 1: Preflight Check

Verify you have both the **source material** (pasted text, file, or reference) and the **core topic or objective**.

- If either is missing, ask one concise question requesting the source content, topic focus, and whether they want a specific format or the full 6-output sequence (give 2-3 brief examples of valid inputs). Pause until they reply.

### Step 2: Deep Structural Extraction

Before writing any output, silently extract the underlying architecture of the source material across three lenses:

1. **Central Questions and Narrative Flow:** Identify the core questions the author is solving and map the logical progression of the argument so the reader grasps the mental structure immediately.
2. **Argument Hierarchy and Leverage:** Isolate the primary claims, evidence, and themes, showing how they build on each other and where each target audience gains practical leverage.
3. **Timeless Principles and Mental Models:** Extract the foundational principles or mental models underneath the specifics and explain how they connect.

### Step 3: Route Execution Mode

Load `references/output-matrix.md` to retrieve exact audience contracts, structural layouts, and merge rules, then select the matching mode:

- **Selective Mode (Default when specific outputs are named):** Generate only the 1 to 5 requested formats in a single response.
- **Sequential Full-Matrix Mode (Default when no subset is specified):** Walk through all 6 outputs **one at a time** in order (1 through 6) to preserve maximum analytical depth and avoid context dilution. After each output, ask the user to confirm before generating the next one, unless they explicitly ask for `all at once`.
- **Consolidated Merge Mode (Triggered after the 6 outputs or on explicit `merge` request):** Combine the deliverables into a unified, zero-duplication 3-part master document using the Merge Blueprint in `references/output-matrix.md`.

### Step 4: Enforce Angle-Shifting Quality

When generating each output:

- **Lead with audience stakes:** Open with what matters most to that specific persona (e.g., risk and EBITDA for executives, architecture and integration specs for pre-sales) rather than reusing the same generic intro.
- **Ground in specifics:** Cite concrete metrics, constraints, trade-offs, and mechanisms from the source; flag any unstated assumptions explicitly.
- **Eliminate filler:** Cut conversational preambles, self-referential announcements, and generic platitudes.

## Gotchas

- **Do not dump all 6 outputs unprompted:** Generating all 6 lengthy deliverables in one turn degrades depth and overwhelms the user. Default to Sequential Mode (one output per turn) for full-matrix runs unless the user explicitly specifies `all at once` or selects specific formats.
- **Do not repeat facts verbatim across outputs:** Each format must reframe the source through its target audience's decision criteria, not reword the exact same bullet list 6 times.
- **Deduplicate aggressively during the Merge step:** When running the final merge, strip overlapping points so each risk, recommendation, and technical finding appears once in its highest-impact section.
