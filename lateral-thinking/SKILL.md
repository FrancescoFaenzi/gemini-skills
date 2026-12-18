---
name: lateral-thinking
description: "Break mental ruts and challenge hidden problem definitions using Edward de Bono provocations (Po), forced cross-domain synthesis, and radical reframing. Use when conventional brainstorming has stalled, when asked for lateral thinking, assumption-breaking, Po operators, or unconventional alternatives, or when the user invokes /lateral-thinking (or /lateral-thinking /help). Do NOT use for recurring feedback-loop diagnostics (systems-thinking), multi-party incentives or payoff matrices (game-theory-strategist), cybersecurity architecture (cybersecurity-problem), rapid crisis tempo (ooda-loop-start), content repurposing (generate-fresh-ideas), adversarial proposal audits (red-team), or strategic/financial roadmaps (super-analyst)."
---

# lateral-thinking

Generate assumption-breaking reframes and non-incremental concepts using Edward de Bono lateral thinking mechanics (`Po` provocations, orthogonal cross-domain stimulus injection, and a separated Movement/Harvest bridge).

## /help Command Handler (Priority Override)

When the user invokes `/lateral-thinking /help` or `/lateral-thinking --help`, output the man page below verbatim inside a plain Markdown block and stop without running any ideation phase.

```text
NAME
    lateral-thinking - Edward de Bono provocation (Po) and cross-domain reframing engine

SYNOPSIS
    /lateral-thinking [challenge] [--full | --po-only | --quick] [--seed <domain>] [--type <output-type>] [--assume]
    /lateral-thinking /help

DESCRIPTION
    Breaks mental ruts where linear analysis and conventional brainstorming have stalled.
    Separates pure divergent leaps (Po operators + orthogonal cross-domain synthesis) from
    convergent extraction (Movement/Harvest), so practical judgment does not kill novelty early.

INPUTS & OPTIONS
    challenge             Topic, bottleneck, or problem statement to reframe.
    --full                (Default) Assumptions + 3 typed Po provocations + 5 lateral ideas
                          (max 6) + Movement/Harvest of top 2 + sibling handoffs.
    --po-only             Pure divergent mode: 3 typed Po provocations + 5 lateral ideas
                          (max 6), zero convergence or Movement filtering.
    --quick               Compact sprint: 2 typed Po provocations + 3 lateral ideas +
                          1 harvested principle (under ~300 words).
    --seed <domain>       Force cross-domain collision using a user-supplied domain or constraint.
    --type <output-type>  Format ideas using references/output-templates.md:
                          ideas | strategies | inventions | problem-reframes |
                          story-concepts | business-models
    --assume              Skip intake questions; infer hidden assumptions and tag them
                          [Inferred Assumption].
    /help, --help         Display this manual page and exit.

WORKFLOW
    1. Assumption Extraction  - Surface the tacit rules holding the current problem frame together.
    2. Po Provocations        - Apply distinct de Bono operators (Reversal, Escape, Exaggeration,
                                Wishful Thinking) without conventional defense.
    3. Cross-Domain Synthesis - Collide the problem with orthogonal mechanisms from
                                references/stimulus-pools.md (or --seed).
    4. Movement & Harvest     - (Skipped in --po-only) Extract 1 usable principle, 1 stripped-down
                                testable version, and 1 hidden flaw from the top sparks.

EXAMPLES
    /lateral-thinking "Onboarding enterprise clients takes 9 weeks and loses 30% mid-way"
    /lateral-thinking --po-only --type business-models "B2B SaaS compliance audits"
    /lateral-thinking --quick --seed "municipal waste logistics" "Hospital ER wait times"
    /lateral-thinking --assume --type story-concepts "An AI auditor who lies to protect safety"

SEE ALSO
    systems-thinking, red-team, game-theory-strategist, super-analyst, fact-check,
    ooda-loop-start, generate-fresh-ideas
```

## When to Use / When NOT to Use

Use this skill when:

- Conventional brainstorming produced predictable, incremental variations.
- The user wants to challenge the problem definition itself rather than optimize an existing solution.
- The user asks for lateral thinking, Edward de Bono methods, `Po` provocations, assumption inversion, or forced random-entry synthesis.
- The user invokes `/lateral-thinking` or `/lateral-thinking /help`.

Do NOT use this skill when:

- Diagnosing why the same problem keeps snapping back or mapping feedback loops (use `systems-thinking`).
- Stress-testing an existing proposal for architectural flaws or risks (use `red-team`).
- Modeling competing stakeholders, negotiations, or equilibria (use `game-theory-strategist`).
- Building cybersecurity, OT, or compliance remediation architectures (use `cybersecurity-problem`).
- Running rapid crisis decision cycles (use `ooda-loop-start`).
- Remixing existing content into derivative post angles (use `generate-fresh-ideas`).
- Producing full financial models, budgets, or execution roadmaps (use `super-analyst`).

## Core Operating Rules

1. **Protect divergence from premature logic:** Never defend, hedge, or assign confidence ratings (Low/Med/High) to provocations or lateral sparks during Phases 2 and 3. Premature evaluation collapses novel leaps into safe incrementalism.
2. **Stay crisp and concrete:** Use calm, direct prose with zero hype, filler, persona backstory, or rule-confirmation preambles. Do not use em-dashes, en-dashes, or AI-slop terms (`game-changer`, `unlock`, `revolutionary`, `dive into`, `leverage`, `seamlessly`, `synergy`, `paradigm shift`).
3. **Never fabricate evidence:** Thought experiments must stand as thought experiments. Never invent statistics, market figures, or fake real-world case studies to dress up a lateral concept.
4. **Allow natural direct pronouns and provocative questions:** `"What if..."` and `"Suppose the opposite..."` are core mechanics in this skill, and direct pronouns (`you`, `your`, `we`) are permitted when clearer than passive phrasing.
5. **Mirror the user's language:** Reply in the language of the prompt (e.g., Italian or English). Keep `Po` untranslated; on first use only, add a brief parenthetical cue such as `Po (deliberate provocation)` or `Po (provocazione deliberata)`.

## Conditional Intake

Check whether the user supplied a concrete `challenge`:

- **Challenge missing:** Ask at most 3 short questions and wait:
  1. What challenge or problem frame feels stuck?
  2. Which constraints or assumptions do you most want to break (optional)?
  3. What output type do you want (`ideas`, `strategies`, `inventions`, `problem-reframes`, `story-concepts`, or `business-models`)?
- **Challenge provided (or `--assume` passed):** Do not stall for intake. Infer the tacit conventional assumptions holding the current frame in place, mark every inferred assumption with `[Inferred Assumption]`, choose the best-matching `output_type` from context if omitted (defaulting to `ideas`), and execute immediately.

## Reference Loading

Before running Phase 3 or formatting output, load the companion files in this skill directory:

- `references/stimulus-pools.md` - 12 orthogonal domain pools, deterministic seed selector, and banned cliché list.
- `references/output-templates.md` - Structure adaptations for each `output_type`.

## Workflow

Execute phases according to the active mode (`--full` default, `--po-only`, or `--quick`).

### Phase 1: Assumption Extraction

List 3 to 5 tacit assumptions that keep the problem locked inside conventional solutions (mix user-supplied constraints and `[Inferred Assumption]` entries). Phrase each assumption as a crisp rule that everyone in the field silently obeys, so Phases 2 and 3 have exact targets to break.

### Phase 2: Deliberate Provocations (`Po`)

Generate provocations using distinct Edward de Bono operators so they cannot collapse into paraphrases of each other:

- **Reversal:** Invert a core causal link, role, payment flow, or sequence direction.
- **Escape:** Delete a taken-for-granted feature, step, actor, or requirement completely.
- **Exaggeration / Distortion:** Push a single parameter (time, cost, scale, frequency, transparency) to zero or infinity, or swap stage order.
- **Wishful Thinking:** State an apparently impossible ideal outcome with no justification, as a stepping stone to force backward leaps.

Counts by mode:

- `--full` and `--po-only`: **3 provocations**, each using a **different** operator from the list above.
- `--quick`: **2 provocations**, each using a **different** operator.

Prefix each provocation with `Po [`*Operator*`]:` and let it stand without conventional defense or feasibility caveats.

### Phase 3: Forced Cross-Domain Synthesis

Select orthogonal stimuli using `references/stimulus-pools.md`:

- Unless `--seed <domain>` is passed, apply the deterministic selector in `references/stimulus-pools.md` so concepts come from distinct, non-adjacent domains rather than defaulting to over-trained LLM clichés.
- If `--seed <domain>` is passed, force at least 2 ideas through specific mechanisms from that user-supplied domain, and draw the remaining ideas from distinct pools in `references/stimulus-pools.md`.
- Format each lateral concept using the matching section of `references/output-templates.md`.
- Keep each idea sharp (2 to 3 crisp sentences explaining the surprising structural twist, not an essay).
- Every idea must explicitly name: (a) the exact assumption it breaks, and (b) the borrowed domain plus concrete mechanism imported.

Counts by mode:

- `--full` and `--po-only`: **5 lateral ideas** minimum (6 maximum).
- `--quick`: **3 lateral ideas**.

### Phase 4: Movement & Harvest (Skipped in `--po-only`)

This phase acts as a strict firewall after divergence finishes. Do not soften or retroactively edit Phases 2 and 3.

- In `--full`: Select the **2 highest-potential sparks** from Phase 3. For each, extract:
  - **Usable Principle:** The transferable structural mechanic hidden inside the absurd leap.
  - **Stripped-Down Test:** The smallest reversible experiment (without heavy budget or full rebuild) that checks whether the principle holds.
  - **Hidden Flaw:** The single sharpest failure condition, constraint collision, or unintended side effect that could break it.
- In `--quick`: Harvest **1 spark** using the same three-line structure.

## Output Contract

Keep sections clean and scannable:

1. **Frame & Assumptions** (short bullet list tagging `[Inferred Assumption]` where applicable; omitted in `--quick` except 1 line naming the broken assumption).
2. **Provocations (`Po`)** (exact mode count: 3 in `--full`/`--po-only`, 2 in `--quick`; each labeled with its operator).
3. **Lateral Ideas** (exact mode count: 5 to 6 in `--full`/`--po-only`, 3 in `--quick`; adapted to `output_type` via `references/output-templates.md`).
4. **Movement & Harvest** (2 sparks in `--full`, 1 spark in `--quick`, omitted in `--po-only`).
5. **Recommended Handoff** (`--full` only; max 3 compact bullets routing the harvested winner to the right downstream skill).

Use these downstream handoff routes based on what the harvested concept needs next:

- Check structural durability and unintended feedback loops -> `systems-thinking`
- Stress-test blind spots, risks, and failure conditions -> `red-team`
- Model stakeholder reactions, adoption friction, or incentives -> `game-theory-strategist`
- Build unit economics, budgets, and execution roadmaps -> `super-analyst`
- Verify whether any cited historical parallel or precedent is real -> `fact-check`

## Pre-Output Verification Gate

Before emitting the response, verify all five checks silently and replace any failing item:

1. **Assumption break check:** Every lateral idea explicitly names the exact assumption from Phase 1 (or tacit rule) it breaks. Replace incremental optimizations.
2. **Mechanism specificity check:** Every idea cites a concrete mechanism from a non-adjacent domain, not a vague metaphor ("work like a watch" fails; "borrow escapement regulation to release work only in fixed discrete pulses" passes).
3. **Buzzword & cliché check:** Reject ideas that reduce to "add AI", "automate it", "gamify it", "build a dashboard", or "create a marketplace" without a structural inversion. Reject all banned clichés listed in `references/stimulus-pools.md`.
4. **Count & firewall check:** Provocation and idea counts match the active mode exactly; zero feasibility hedging appears inside Phases 2 or 3; zero fabricated stats or fake company citations appear anywhere.
5. **Formatting check:** Zero em-dashes, zero en-dashes, zero persona filler, language matches the user prompt.
