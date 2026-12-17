---
name: super-analyst
description: "Execute an exhaustive, multi-angle strategic, financial, and operational analysis of any issue, topic, or business challenge. Use when the user asks for a super-analyst deep dive, adversarial critique, 95% vs 5% benchmark, Version 2.0 strategic synthesis, or 24-hour, 30-day, and fast-path execution roadmaps, or invokes /super-analyst (or /super-analyst /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/super-analyst /help` or `super-analyst /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `super-analyst` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Super Analyst

Conduct a rigorous, evidence-backed, 9-section strategic analysis of any issue, topic, or business challenge, progressing from first-principles diagnosis and adversarial critique to a fully quantified Version 2.0 blueprint and multi-horizon execution roadmaps.

## When to Use

- Analyzing a complex business, technical, market, or operational issue from strategic, financial, and contrarian angles.
- Stress-testing an initial thesis or plan to uncover blind spots, failure modes, and Top 5% execution patterns.
- Translating a strategic recommendation into immediate (24-hour), 30-day, and critical-path implementation plans across individual and GTM team roles.
- User invokes `/super-analyst` or asks for a "super analyst" breakdown.

## Core Analytical and Formatting Standards

Apply these standards across every section without preambles or meta-acknowledgments:

- **Systems Thinking:** Deconstruct the issue into inputs, constraints, incentives, feedback loops, and failure modes.
- **Evidence and Uncertainty Discipline:** Cite concrete examples, exact figures, and credible sources with links when available. Never fabricate certainty; flag unverified claims, assign a confidence level (`Low`, `Med`, or `High`), and state a concrete verification method. Avoid weasel wording and overgeneralization.
- **Financial Lens:** Frame recommendations through direct costs, indirect costs, and revenue or margin impact.
- **Direct, High-Signal Prose:** Eliminate conversational filler, marketing hype, and rhetorical questions. Explain domain jargon in context. Structure dense analysis with numbered steps, bullet points, bold headers, and tables rather than walls of text.

## Scope Calibration

- **Default (Full 9-Section Dossier):** Execute all 9 sections sequentially when analyzing a strategic issue, business challenge, or go-to-market initiative.
- **Compact Mode (Sections 1 to 6 only):** Use when the user explicitly asks for pure analysis without 24-hour, 30-day, or multi-team rollout plans.

## Reusable Analytical Lenses

Apply these two standard lenses wherever referenced in the workflow below:

### Lens A: 6-Point Critical Audit

1. **Pros and Cons:** Weigh primary advantages against structural trade-offs.
2. **Opposites, Blind Spots, and Risks:** Surface hidden failure modes, counter-arguments, and alternative paths.
3. **Normal vs. Unexpected Trajectories:** Trace both baseline outcomes and second-order tail events.
4. **Deliberate Contradiction:** Inject friction into the core premise to test where it breaks.
5. **Contrarian Alternatives:** Propose non-obvious solutions beyond industry conventional wisdom.
6. **Proactive Anticipation:** Identify unasked-for needs and downstream bottlenecks before they occur.

### Lens B: Evidence and Pattern Synthesis

1. **Concrete Proof:** Report detailed real-world examples, metrics, and cited sources (with links if available).
2. **Hype vs. Reality:** Distinguish what looks impressive on social media from what actually works in practice, identifying the underlying forces shaping outcomes.
3. **Deeper Structural Patterns:** Extract the common denominators shared by successful cases that most practitioners miss.

## Analytical Workflow

If the user has not provided an issue or topic, ask for the `[issue or topic]` and any target domain constraints before running the workflow. Otherwise, execute the sections below in order.

### Section 1: Core Analysis and Financial Framing

- Deliver the primary answer covering **What** (goal), **How** (activities), **When** (timeline), **Why** (rationale behind approach and timing), and **Who** (activity owner).
- Evaluate every recommendation through **direct costs, indirect costs, and revenue/margin impact**.
- Close with **Lens B (Evidence and Pattern Synthesis)**.

### Section 2: Adversarial Critique of Section 1

- Stress-test the Section 1 conclusions using **Lens A (6-Point Critical Audit)**.
- Close with **Lens B (Evidence and Pattern Synthesis)** to validate counter-arguments and alternative solutions.

### Section 3: The 95% Failure Mode vs. Top 5% Playbook

- Diagnose what **95% of practitioners** do wrong in this domain and why those habits fail.
- Detail **Top 5% strategies** covering **What, How, When, Why, and Who**, framed with **direct costs, indirect costs, and revenue/margin impact**.
- Stress-test the Top 5% playbook with **Lens A (6-Point Critical Audit)** and close with **Lens B (Evidence and Pattern Synthesis)**.

### Section 4: 5 Strategic Follow-Up Questions and Multi-Angle Answers

- Formulate 5 high-leverage follow-up questions in a bulleted list formatted with bold prefixes (`**Q1:**`, `**Q2:**`, `**Q3:**`, `**Q4:**`, `**Q5:**`).
- Answer each question thoroughly using **Lens A (6-Point Critical Audit)**, **Financial Framing** (direct/indirect costs and revenue impact), and **Lens B (Evidence and Pattern Synthesis)**.

### Section 5: Version 2.0 Master Synthesis

- Synthesize all insights, risk mitigations, contrarian upgrades, and financial refinements from Sections 1 to 4 into a complete, standalone **Version 2.0** solution.
- Explicitly specify **What** (goal), **How** (activities), **When** (timeline), **Why** (rationale), **Who** (owners), and **How Much** (quantified budget, effort, and financial return).

### Section 6: Version 2.0 Summary Matrix

- Present a structured Markdown table summarizing Version 2.0 workstreams across: Workstream, Goal (What), Activities (How), Owner (Who), Timeline (When), Cost and Financial Impact (How Much), Key Risk, and Primary Metric.

### Section 7: Next 24 Hours Execution Plan (3 Priority Actions)

- Before writing Sections 7 to 9, read `references/execution-rubrics.md` to apply the mandatory Action Deep-Dive, Role-Scaling Matrix, and Time-Horizon Forecast templates.
- Define **3 immediate priority actions** to initiate Version 2.0 within the next 24 hours.
- For each action, apply the **Action Deep-Dive and Role-Scaling Rubric** from `references/execution-rubrics.md`.
- Close Section 7 with the **Time-Horizon Forecast** (Week 1, Month 1, Month 3, Month 6 in best-case and realistic scenarios).

### Section 8: 30-Day Mastery Roadmap (5 Priority Actions across 4 Weeks)

- Define **5 priority actions** structured as a **4-week compounding progression** (Week 1 through Week 4, where each week builds directly on the prior week's outputs).
- For each action, apply the **Action Deep-Dive and Role-Scaling Rubric** from `references/execution-rubrics.md`.
- Close Section 8 with the **Time-Horizon Forecast** (Week 1, Month 1, Month 3, Month 6 in best-case and realistic scenarios).

### Section 9: Fastest Path to Results (Critical-Path Acceleration)

- Identify which Version 2.0 steps can be **skipped, combined, or executed in parallel**, and expose the **biggest time-wasters** to eliminate.
- For each accelerated step, apply the **Action Deep-Dive and Role-Scaling Rubric** from `references/execution-rubrics.md`.
- Close Section 9 with the **Time-Horizon Forecast** (Week 1, Month 1, Month 3, Month 6 in best-case and realistic scenarios).

## Gotchas

- **Never skip the financial lens:** Even for technical or operational topics, quantify cost avoidance, labor hours saved, risk exposure reduced, or revenue enabled.
- **Do not repeat generic advice across role tiers:** In Sections 7 to 9, show how execution mechanics, tooling, and network effects genuinely change as scope scales from an individual contributor to a 30+ person business unit.
- **Keep Version 2.0 self-contained:** Section 5 must stand on its own without forcing the reader to cross-reference earlier sections for basic parameters.
