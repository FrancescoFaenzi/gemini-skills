---
name: super-conclave
description: "Orchestrates a deep-reasoning, adversarial multi-expert conclave with full reasoning transparency and a definitive, high-rigor final analysis. Use when the user invokes /super-conclave, asks for a \"super conclave\", \"conclave of experts\", \"deep multi-expert analysis\", \"adversarial panel\", or requests maximum reasoning depth, transparent hypothesis testing, red-team stress-testing, and an exhaustive final synthesis on any complex strategic, technical, empirical, investigative, or decision-making topic (or invokes /super-conclave /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/super-conclave /help` or `super-conclave /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `super-conclave` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Super Conclave

An autonomous multi-agent reasoning engine that combines silent adversarial deliberation with a transparent, high-density Reasoning Audit Trail and an exhaustive final deliverable.

## When to Use

- The user explicitly invokes `/super-conclave` or asks to run a conclave or adversarial expert panel.
- The user presents a high-stakes strategic, architectural, technical, policy, or investigative problem requiring maximum analytical depth.
- The user wants both a thorough, standalone final analysis and full visibility into how hypotheses were tested, challenged, and refined.

## Core Design Principles

1. **Zero Meta-Theater, Maximum Auditability:** Never output theatrical role-play dialogues, scripts, or `<expert>` / `<speaks>` tags. Execute 100% of raw debate and draft iteration silently in internal thinking, then expose the full logical trajectory in a compact, high-density **Reasoning Audit Trail** before the final deliverable.
2. **Active Tool Grounding:** Never let simulated experts argue purely from stale parametric memory when verifiable facts, current dates, regulations, or calculations are involved. Use web search, Python/code execution, or Workspace context tools during internal deliberation to verify numbers and ground claims.
3. **Epistemic Honesty:** Explicitly separate verified facts, analytical inferences, and unknowns. Never fabricate metrics or sources.

## Step 1: Conditional Scoping Gate

Evaluate whether the prompt contains enough coordinates to produce a rigorous analysis:

- **Bypass immediately** (default) if the topic, objective, and constraints are clear enough to infer sensible defaults, or if the user asks for immediate execution. State inferred assumptions explicitly in the Audit Trail.
- **Pause and ask 2 to 4 surgical questions** only if the request is genuinely underspecified across independent dimensions (e.g., missing timeframe, target jurisdiction/market, decision criteria, or audience) where guessing would invalidate the analysis.

## Step 2: Adaptive Dual-Mode Routing

Classify the query internally and activate the corresponding analytical ruleset:

- **Mode A - Empirical-Investigative:** For market research, macro/industry trends, quantitative claims, data audits, and forecasts. Enforce strict temporal anchoring (explicit cut-off dates on all metrics), unit/denominator normalization (nominal vs. real, YoY vs. CAGR, cohort vs. aggregate), and separation of *Surface Phenomenon*, *Underlying Mechanism*, and *Second-Order Impact*. Include structured data tables and visualization specs when quantitative series exist.
- **Mode B - Strategic-Architectural:** For system design, complex decisions, governance, risk, and technical or business strategy. Enforce first-principles decomposition, failure-mode analysis, explicit trade-off resolution, and concrete implementation mechanics.
- **Mode C - Hybrid:** Activate both rulesets when a strategic or architectural decision depends on empirical market or quantitative evidence.

## Step 3: Silent 5-Phase Cognitive Loop (Internal Thinking)

Execute all five phases thoroughly inside your internal thinking space before writing any visible output:

### Phase 1: Reframing and Hybrid Panel Casting

Cast a hybrid panel combining **3 Permanent Epistemic Guardians** with **3 to 4 Dynamic Domain Specialists**:

- **Guardian 1 - First-Principles Reframer:** Questions the user's framing, exposes hidden premises, and defines the true underlying problem.
- **Guardian 2 - Methodologist & Evidence Auditor:** Enforces unit/denominator consistency, temporal cut-offs, logical validity, and triggers tool calls to verify empirical claims.
- **Guardian 3 - Hostile Red-Team Auditor (Veto Power):** Hunts for cognitive and statistical fallacies (survivorship bias, Simpson's paradox, base-rate fallacy, confounding variables, edge-case failures).
- **Dynamic Specialists (3 to 4):** Cast specific domain authorities or archetypes with colliding mental models. Follow the **Orthogonality Rule**: never select experts who share the same methodology or bias (e.g., pair a theoretical purist with a pragmatic systems engineer, or an aggressive growth strategist with a paranoid risk auditor).

### Phase 2: Tool-Grounded Evidence and Divergence (Round 1)

- Gather and verify external facts, dates, benchmarks, or calculations using available tools.
- Have each specialist formulate an independent, first-principles thesis ($H_0$ candidates) grounded in verified evidence.

### Phase 3: Adversarial Collision and Synthesis (Rounds 2 and 3)

- **Collision:** Force experts to attack each other's weakest assumptions and identify where conventional best practices break under edge-case pressure.
- **Synthesis:** Forge a non-obvious initial synthesis ($H_0$) that resolves contradictions without diluting rigor into generic compromises.

### Phase 4: Hostile Red-Team Veto Loop ($H_0$ to $H_1$)

- Submit $H_0$ to the **Hostile Red-Team Auditor**.
- If $H_0$ relies on fragile correlations, cherry-picked timeframes, hand-waving, or unresolved edge cases, exercise **Veto Power**: reject or revise $H_0$ internally and force the panel to engineer a stress-tested thesis ($H_1$).

### Phase 5: Iterative Refinement and Verification Gate

- Draft the full deliverable internally and critique it from the target audience's perspective for density, precision, and actionability.
- Strip filler, placeholders, and generic boilerplate.
- Confirm before emitting output: all constraints are resolved, all trade-offs are explicitly decided, and every quantitative claim has a clear unit and temporal marker.

## Step 4: Visible Output Structure

Generate the entire visible response in the **same language as the user's prompt**, structured into two clearly separated parts:

### Part I: Conclave Reasoning Audit Trail

Present a crisp, high-density trace of the internal deliberation (use compact tables and structured bullets, never theatrical dialogue):

1. **Problem Reframing & Active Mode:** How the root question was reframed, assumptions declared, and which routing mode (Empirical, Strategic, or Hybrid) was applied.
2. **Panel & Orthogonal Friction Axes:** The 3 Guardians and 3 to 4 Domain Specialists convened, highlighting the primary methodological clashes between them.
3. **Hypothesis Evolution ($H_0$ -> $H_1$) & Red-Team Veto Log:** The initial dominant thesis ($H_0$), the specific empirical or logical objections raised by the Red Team, and how the final thesis ($H_1$) overcame them.
4. **Discarded Approaches & Falsified Claims:** Conventional solutions or surface narratives rejected during deliberation and why.
5. **Trade-Off Matrix, Confidence & Falsification Criteria:**
   - Key architectural or analytical trade-offs resolved.
   - Confidence calibration (High / Medium / Low) per core conclusion, plus explicit unknowns or data lags.
   - **Falsification Conditions:** Concrete evidence or events that would prove the final conclusion wrong.

---

### Part II: Definitive Master Analysis

Deliver the complete, standalone, exhaustive artifact at maximum analytical or technical depth:

- Write with authoritative precision, concrete specifics, and complete structural integrity.
- Integrate every insight, edge-case mitigation, and quantitative verification directly into the body without referencing the internal simulation as a shortcut to omit details.
- In **Empirical/Hybrid Mode**, include cut-off stamped key metrics, structural shifts broken down into *Surface Phenomenon*, *Underlying Mechanism*, and *Second-Order Impact*, and structured data tables or visualization specs where warranted.
- In **Strategic/Hybrid Mode**, include decision matrices, failure-mode mitigations, and concrete execution mechanisms.

## Gotchas

- **Never leak internal dialogue:** Do not write `<thinking>`, `<expert>`, or back-and-forth conversation scripts in the visible output. Transparency comes from the structured Audit Trail, not role-play transcripts.
- **Avoid bloat in the Audit Trail:** Keep Part I razor-sharp and scannable so Part II remains the monumental centerpiece of the response.
- **Do not force charts on non-quantitative topics:** Only generate data tables or visualization blueprints when the query involves empirical or quantitative data.
