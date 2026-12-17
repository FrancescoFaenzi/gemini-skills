---
name: systems-thinking
description: "Diagnose recurring problems, snapped-back habits, flat output despite higher effort, backfiring quick fixes, and workflow bottlenecks using a deterministic 17-rule Systems Thinking protocol. Use when the user invokes /systems-thinking (or /systems-thinking /help), asks why the same issue keeps returning, wants a stock-and-flow or feedback-loop map, or needs structural rules over willpower. Do not use for daily cognitive energy triage (use focus-my-energy), broad financial or business roadmaps (use super-analyst), forensic breach post-mortems (use incident-analysis-start), adversarial reviews without recurring system dynamics (use red-team), or one-off factual lookups."
---
# Systems Thinking Diagnostic Engine

Transform recurring problems, stalled goals, and throughput bottlenecks into verifiable structural diagnoses and high-leverage interventions based on 17 Systems Thinking rules.

## When to Use

- The user invokes `/systems-thinking` or `/systems-thinking /help`.
- The same problem, failure, or drift returns repeatedly after prior fixes.
- Effort or hours increase while output stays flat (bottleneck or limit to growth).
- Willpower-driven targets repeatedly snap back to an old baseline (balancing loop).
- Quick fixes relieve immediate symptoms while making the system worse later.

## Execution Modes

| Mode / Flag | Phases Executed | Output Constraints |
| :--- | :--- | :--- |
| `/help` or `--help` | None | Output ONLY the man-page in `Help Reference` and stop. |
| `--quick` | Phase 0, Phase 1, Phase 3 (top trap), Phase 4 (top rule) | Tight diagnostic brief under 250 words; omit full causal map. |
| `--map-only` | Phase 0, Phase 2 | Structured Stock-Flow table, Causal Edge List, Out-Degree Tally, Loop Traces, and Entry Node only. |
| `--bottleneck` | Phase 0, Phase 3 (bottleneck focus), Phase 4 (upstream rule) | Step Throughput table, Active Bottleneck, WIP Gate, Predicted Next Bottleneck, and binding Rule. |
| Default (Full) | Phase 0 through Phase 5 | Complete diagnostic pipeline in order. |
| `--assume` (modifier) | Combines with any mode above | Skip clarifying questions and proceed using an explicit `Assumptions` block. |

## Core Diagnostic Workflow

### Phase 0: Recurrence and Input Gate

Before running structural analysis, verify two preconditions:

- **Single-Event Check (Rule 01):** If the issue has occurred only once, classify it as an Event rather than a Pattern. Instruct the user to record what happened immediately before the event and pause structural overhaul unless severe systemic risk is obvious.
- **Input Sufficiency Rule:** If recurring steps, cycle times, or prior failed tiers are missing, ask at most 3 concrete clarifying questions before diagnosing. If the user passes `--assume` or requests an immediate pass on a brief prompt, proceed using an explicit `Assumptions` block that tags every inferred flow, cycle time, and prior failure tier.

### Phase 1: Iceberg and Loop Diagnosis (Rules 01-05)

Strip away the symptom to expose the engine producing it:

- **Event:** State the immediate visible failure moment.
- **Pattern:** State the recurring frequency or trend (Rule 01: inspect what immediately preceded each repeat occurrence).
- **Structure:** Expose the rules, incentives, defaults, and connections generating the pattern (Rule 02: distinguish a connected system from an uncoupled heap; replacing one part without changing connections or purpose reproduces the old result).
- **Feedback Loops:** Classify every active loop:
  - *Reinforcing Loop (Rule 04):* Compounding growth or decay (e.g., unpaid debt interest, runaway backlog). Flag early intervention points before acceleration.
  - *Balancing Loop (Rule 05):* Homeostatic pull back toward a hidden baseline. Name the exact **Set-Point** holding behavior in place rather than prescribing willpower.

### Phase 2: Structured Stock and Flow Map (Rules 03, 16)

Build a verifiable one-page system map without fragile freehand ASCII art:

1. **Stock-Flow Table:** Present a 3-column Markdown table (`Inflows` | `Core Stock` | `Outflows`). State explicitly that the user controls flows, not the slow-moving stock level.
2. **Causal Edge List:** List directed causal links as numbered items (`1. Node A -> Node B [effect]`).
3. **Out-Degree Tally and Entry Node:** Count outgoing edges per node and tag the maximum (`Node X: N outgoing edges [START HERE]`).
4. **Loop Traces:** Trace every closed path explicitly (`[R1]: A -> B -> C -> A`; `[B1]: X -> Y -> X (set-point: Z)`).

### Phase 3: Constraint, Delay, and Trap Audit (Rules 06-08, 12-13)

Audit the system across four failure modes and output every required field:

- **Bottleneck and Shift (Rule 08):** Tabulate sequential steps with cycle times or throughput. Isolate the single **Active Bottleneck**, forbid optimizing non-bottleneck steps, prescribe a **WIP Gate** upstream of the bottleneck, and name the **Predicted Next Bottleneck** once the active constraint is elevated.
- **Limits to Growth (Rule 07):** Name the finite resource (hours, cognitive bandwidth, capital, review capacity) that has run short, making more of the same effort ineffective.
- **Delay Lock Window (Rule 06):** Separate leading process compliance (flow executed) from lagging outcomes (stock movement). Define a fixed **Delay Lock Window** (e.g., 14 or 30 days) during which parameters stay frozen and performance is graded solely on flow execution.
- **Fixes That Fail and Slack Floor (Rules 12-13):**
  - Flag any recurring quick fix that grants short-term relief while worsening the root structure over time.
  - Audit capacity utilization and prescribe a **Quantified Slack Floor** (explicit unallocated time and/or financial/resource buffer) so routine surprises do not cascade.

### Phase 4: Four-Tier Leverage Escalation (Rules 09-10, 17)

Evaluate prior attempts and prescribe structural changes along the weakest-to-strongest ladder:

1. **Amounts (Weakest):** Doing slightly more or less of the same activity.
2. **Habits:** Automated daily flows. Specify a **Time-Anchored Daily Flow** (exact daily action plus fixed time or trigger, per Rule 10).
3. **Rules:** One-time binding decisions or automated defaults that eliminate recurring choices (Rule 09).
4. **The Aim (Strongest):** Redefining the core outcome the system optimizes for (e.g., finishing queued items instead of looking busy).

**Mandatory Escalation Rule:** If an attempt at any tier has failed twice, explicitly disqualify that tier and escalate to the next stronger tier.

### Phase 5: Environment and Setup Redesign (Rule 11)

Convert the chosen Rule or Habit into friction engineering:

- **1-Step Desired Path:** Reduce the target behavior to a single frictionless starting action.
- **6-Step Undesired Path:** Add multi-step friction, blockers, or hard gates to the undesired default so willpower is unnecessary.

## Inlined Reference Cases

Use these two structural archetypes when matching recurring patterns:

- **Case 14 (Pay Rise Balancing Loop):** Income rises from $3,000 to $3,600, yet savings stay zero after a year. A balancing loop expands discretionary spending to match available checking balance. *Leverage Rule:* Automate the $600 transfer on payday before spending begins, moving the spending set-point automatically.
- **Case 15 (Approval Bottleneck and WIP Pileup):** A designer finishes Brief, Design, and Final Files in 1 day each, while Client Approval takes 1 week. Starting new projects during approval waits creates a growing backlog of half-finished work, and working longer design hours makes it worse. *Leverage Rule:* Book the approval call on project day 1 and enforce a hard WIP cap (no new projects while 3 await approval).

## Pre-Output Verification Gate

Before finalizing any response (except `/help`), verify all four conditions internally:

1. The `[START HERE]` node matches the strictly highest outgoing edge count in the Causal Edge List (when Phase 2 is run).
2. Every Balancing Loop names the specific set-point holding behavior in place.
3. Any leverage tier reported as failed twice is explicitly disqualified from the prescription.
4. The prescribed Rule is a one-time binding constraint or automated default, never a disguised daily willpower reminder.

## Gotchas

- Never prescribe "try harder," "stay disciplined," or "check the metric more often" as primary fixes; those sit at the Amounts tier and fail against Balancing Loops.
- Never recommend accelerating steps outside the active bottleneck; that only expands the work-in-progress pile in front of the bottleneck.

## Help Reference (`/systems-thinking /help`)

When invoked with `/help` or `--help`, display ONLY this man-page:

```text
NAME
    systems-thinking - Structural root-cause and leverage-point diagnostic engine

SYNOPSIS
    /systems-thinking [PROBLEM_OR_GOAL] [--quick | --map-only | --bottleneck] [--assume]
    /systems-thinking /help

DESCRIPTION
    Diagnoses recurring problems, stalled goals, and throughput bottlenecks using
    a 17-rule Systems Thinking pipeline: Event-Pattern-Structure analysis,
    verifiable Stock/Flow causal mapping, loop classification, bottleneck/trap
    auditing, and 4-tier leverage escalation (Amounts -> Habits -> Rules -> The Aim).

OPTIONS
    --quick       Compact brief (Phase 0, 1, top trap, top Rule; under 250 words).
    --map-only    Structured Stock/Flow table, Causal Edge List, Out-Degree Tally, and Loops.
    --bottleneck  Step throughput table, Active Bottleneck, WIP Gate, Next Bottleneck, and Rule.
    --assume      Skip clarifying questions and diagnose using explicit Assumptions.
    /help         Display this manual page.

EXAMPLES
    /systems-thinking Proposals stall at client sign-off while WIP piles up.
    /systems-thinking --quick --assume I keep over-tweaking trading rules after drawdowns.
    /systems-thinking --map-only Daily energy and training consistency under travel.
    /systems-thinking --bottleneck Technical tender drafting and review pipeline.
```
