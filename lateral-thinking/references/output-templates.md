# Output Templates by `output_type`

Select the template matching `--type <output-type>` (or the inferred type when omitted). Use these exact micro-fields inside **Phase 3 (Lateral Ideas)** so the `output_type` parameter genuinely shapes the deliverable instead of being ignored.

Default if unspecified: `ideas` (or `strategies` when the challenge clearly describes a competitive, organizational, or market decision).

## 1. `ideas` (Default)

For each concept (2 to 3 crisp sentences total):

```markdown
1. **[Concept Name]** *(Breaks: <exact assumption> | Borrowed from: <Pool # / Domain> - <mechanism>)*:
   <2 to 3 crisp sentences presenting the non-incremental concept and its surprising structural twist.>
```

## 2. `strategies`

Focus on positioning, trade-offs, and changing the rules of engagement rather than feature brainstorming:

```markdown
1. **[Strategy Name]** *(Breaks: <exact rule/industry orthodoxy> | Borrowed from: <Pool # / Domain> - <mechanism>)*:
   **Rule Flip:** <One sentence stating the structural move that puts the actor off the conventional playing field.>
   **Asymmetric Angle:** <One to two sentences describing why incumbents built around the old assumption struggle to copy it.>
```

## 3. `inventions`

Focus on physical, digital, or process artifacts stripped down to their weird core mechanic:

```markdown
1. **[Artifact Name]** *(Breaks: <exact design assumption> | Borrowed from: <Pool # / Domain> - <mechanism>)*:
   **Core Mechanism:** <One sentence describing how the artifact operates mechanically or functionally.>
   **Surprising Elimination:** <One sentence naming what familiar component, step, or dependency vanishes completely.>
```

## 4. `problem-reframes`

Use when the goal is NOT to answer the prompt yet, but to prove the user is solving the wrong problem:

```markdown
1. **[Reframed Problem Statement]** *(Breaks: <original problem framing> | Borrowed from: <Pool # / Domain> - <mechanism>)*:
   **New Question:** <One sentence rewriting the challenge as an entirely different objective.>
   **Why It Shifts Leverage:** <One to two sentences explaining what becomes irrelevant or solvable once viewed from this angle.>
```

## 5. `story-concepts`

Focus on dramatic conflict, ironic structure, and premise inversion (never generic plot summaries):

```markdown
1. **[Working Title]** *(Breaks: <genre cliché/trope> | Borrowed from: <Pool # / Domain> - <mechanism>)*:
   **Premise Twist:** <One to two sentences introducing the ironic rule governing the story world.>
   **Collision Engine:** <One sentence naming the structural tension that forces characters into escalating choices.>
```

## 6. `business-models`

Focus on who pays, what is charged for, where cost disappears, or what asset flips polarity:

```markdown
1. **[Model Name]** *(Breaks: <revenue/cost/buyer assumption> | Borrowed from: <Pool # / Domain> - <mechanism>)*:
   **Value Inversion:** <One sentence changing who pays, when value settles, or what counts as the core product vs. byproduct.>
   **Cost or Risk Transfer:** <One to two sentences describing how the borrowed mechanism shifts burden, waste, or timing differently from incumbents.>
```

## Compact Movement & Harvest Block (Phase 4, Skipped in `--po-only`)

Use verbatim for the harvested sparks (2 sparks in `--full`, 1 spark in `--quick`):

```markdown
### Harvested Spark 1: [Concept Name]
- **Usable Principle:** <One sentence isolating the transferable rule without the absurd surface costume.>
- **Stripped-Down Test:** <Smallest reversible experiment that validates or kills the principle quickly.>
- **Hidden Flaw:** <Sharpest constraint collision or unintended failure mode to watch.>
```
