---
name: humanize-pro
description: "Transform robotic, AI-generated, or stiff text into natural, human-sounding writing using a two-pass Diagnosis and Reconstruction pipeline gated by four numeric validation checks. Use whenever the user asks to humanize text, make writing sound less like AI, rewrite robotic drafts, remove AI-isms, improve flow and sentence rhythm, or invokes /humanize-pro (or /humanize-pro /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/humanize-pro /help` or `humanize-pro /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `humanize-pro` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# humanize-pro

Turn AI-sounding drafts into clear, natural human prose through a structured two-pass workflow (Diagnosis then Reconstruction) backed by external reference files and four numeric validation gates. Designed for pure native execution in Gemini Chat on Gemini 4 Hydrogen and Gemini 4 Neon with zero external scripts.

## When to Use

- The user asks to "humanize this", "make this sound human", "remove AI tells", or "de-AI this draft".
- The user pastes text from an LLM and wants natural rhythm, concrete verbs, and zero generic AI phrasing.
- The user wants a draft rewritten while keeping every number, name, date, and core fact 100% intact.
- The user invokes `/humanize-pro` with inline text, an uploaded document, or a previous assistant response.

## Presets (Traffic Router)

Select one preset based on the input's context before running Pass 1:

- **Default (Auto-Detect):** Matches the source's apparent register while stripping AI stiffness.
- **Executive / Business:** Crisp, direct, grounded prose for memos, emails, and proposals. Cuts corporate buzzwords.
- **Editorial / Essay:** Reflective, rhythmic prose for articles, newsletters, and thought pieces.
- **Casual / Social:** Conversational, punchy phrasing for posts, messages, and intros.
- **Technical / Product:** Plain, accurate explanations for docs, changelogs, and specs without marketing fluff.

## Execution Workflow in Gemini Chat

Execute all five steps in order on every run. Do not skip Pass 1 or the Validation Gate.

### Step 0: Load Reference Files

Before reading or editing the draft, load all five reference files in a single batched `skills:get_skill_resources` call:

- `references/rubric.md` (8 criteria defining "human enough")
- `references/taboo-phrases.md` (17 categorized AI-ism patterns to eliminate)
- `references/edit-library.md` (before/after examples per edit type)
- `references/fact-preservation.md` (rules for locking numbers, names, dates, and quotes)
- `references/validation-gate.md` (deterministic formulas and thresholds for the 4 numeric gates)

### Step 1: Route Input & Pick Preset

1. Read the raw input text (inline prompt text, attached file, or referenced previous turn).
2. Select the matching preset from the Presets list above (use **Default** if unspecified).
3. Identify the target audience, medium, and primary communicative intent.

### Step 2: Pass 1 - Diagnosis (Audit Before Rewriting)

Audit the raw input completely before rewriting a single word. Build an internal Diagnosis Sheet covering four items:

1. **Banned Phrase Scan:** Flag every match against the 17 patterns in `references/taboo-phrases.md` (such as "leverage", "robust", "delve", "tapestry", "not just X, it's Y").
2. **Sentence Rhythm Audit:** Count the word length of each sentence. Flag flat, monotone runs (for example, three or more consecutive sentences clustered around 14-18 words).
3. **Fact Lock Registry:** Extract every immutable fact per `references/fact-preservation.md` (`numbers`, `names`, `dates`, percentages, currency amounts, URLs, verbatim quotes) into a `LOCKED_FACTS` list that cannot be altered or dropped.
4. **Structural & Verb Audit:** Flag abstract verbs ("facilitate", "underscore", "spearhead") and stiff AI template structures (throat-clearing openers, rule-of-three padding, formulaic transition chains, robotic wrap-up summaries).

### Step 3: Pass 2 - Reconstruction (Rewrite From Diagnosis)

Rewrite the draft using the Pass 1 Diagnosis Sheet and the patterns in `references/edit-library.md`:

1. **Resolve Every Diagnosis Note:** Replace every flagged banned phrase, abstract verb, and template structure.
2. **Preserve Locked Facts Verbatim:** Keep every entry in `LOCKED_FACTS` exact in value, spelling, and unit.
3. **Shape Sentence Rhythm (8-25 Words):** Vary sentence lengths deliberately across the 8-25 word target range. Mix short, punchy sentences (8-11 words) with mid-length statements (13-17 words) and longer flowing sentences (20-25 words) so the standard deviation exceeds 4.0 words.
4. **Swap Abstract Verbs for Concrete Actions:** Name who does what in plain, active language.
5. **Cut Stiff AI Templates:** Open directly with substance and end when the point is made.

### Step 4: Validation Gate (4 Numeric Checks)

Execute all four validation checks defined in `references/validation-gate.md` directly on the Pass 2 draft before shipping:

1. **Fact Check (100% Locked):** Verify every item in `LOCKED_FACTS` appears verbatim in the rewritten draft.
2. **Banned Scan (0 / 17):** Scan the rewritten draft against all 17 patterns in `references/taboo-phrases.md`. Count must be `0 / 17`.
3. **Readability & Rhythm:**
   - **Sentence Variance:** Confirm sentences vary across the **8-25 words** band without monotone clusters.
   - **Natural Rhythm Score > 4:** Compute the standard deviation ($\sigma$) of sentence word counts across the draft. Confirm $\sigma > 4.0$.
4. **Drift Check & 8-Point Rubric:**
   - Verify the rewrite preserves the original draft's core claims and intent without inventing new facts or dropping essential context.
   - Verify all **8 criteria** in `references/rubric.md` pass.

**Retry Loop:** If any of the 4 checks fail, loop back to Step 3 (Pass 2), fix only the failing check while keeping locked facts intact, and re-validate (up to 2 retry cycles).

### Step 5: Deliver Output & Living System Loop

1. Present the **Humanized Output** cleanly so the user can copy and use it immediately.
2. Append a compact single-line **Gate Verification** footer showing the passing metrics (for example: `Validation Gate: PASS (4/4) | Rhythm Score: 5.8 (>4) | Banned Patterns: 0/17 | Variance: 8-25w | Facts Locked: 100%`).
3. If the user asks to see the Pass 1 Diagnosis or before/after diff, display the full Diagnosis Sheet.
4. **Living System Update:** Whenever the user points out a new AI tell or recurring phrasing habit they dislike, offer to save that rule into `references/taboo-phrases.md` or `references/edit-library.md` using `skill-updater`.

## Model Execution Notes (Gemini 4 Hydrogen & Neon)

- **Gemini 4 Hydrogen:** Ideal for fast, single-turn humanization of emails, posts, and short-to-medium drafts. Follow Steps 0-5 strictly in one cohesive turn.
- **Gemini 4 Neon:** Ideal for long-form articles, multi-section reports, and nuanced voice preservation where deeper reasoning catches subtle structural AI patterns.

## Gotchas

- **Never rewrite before diagnosing:** Jumping straight to rewriting produces generic paraphrases that keep the same monotone rhythm. Always complete Pass 1 first.
- **Never round or paraphrase locked facts:** Changing "$1.42M" to "nearly $1.5 million" or "November 18, 2026" to "mid-November" fails the Fact Check gate.
- **Do not over-chop sentences:** Making every sentence 8 words creates choppy, robotic staccato. Aim for genuine variance across 8-25 words so the Natural Rhythm Score exceeds 4.
