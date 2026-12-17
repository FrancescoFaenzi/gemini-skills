---
name: ooda-loop-start
description: "Design and run rapid OODA Loop decision cycles to outpace fast-changing environments, adversaries, or market shifts. Use when the user invokes /ooda-loop-start (or /ooda-loop-start /help), faces a high-velocity crisis, needs to map situation tempo, test critical assumptions with reversible minimum-viable actions, anticipate countermoves, or build an ongoing Observe-Orient-Decide-Act cadence. Do not use for post-mortem root-cause analysis of completed breaches (use incident-analysis-start), formal game-theory payoff matrices (use game-theory-strategist), or recurring systemic feedback-loop diagnosis (use systems-thinking)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/ooda-loop-start /help` or `ooda-loop-start /help`), **DO NOT execute the OODA workflow and DO NOT ask intake questions**. Immediately output this Unix-style `man` page:

- **NAME**: `ooda-loop-start` - Adaptive OODA Loop decision-cycle and tempo-advantage engine
- **SYNOPSIS**: `/ooda-loop-start [scenario | --sprint | --interactive | --wargame | --reorient <feedback> | /help]`
- **DESCRIPTION**: Operationalizes John Boyd's Observe-Orient-Decide-Act loop for high-uncertainty, time-sensitive arenas. Dynamically calibrates loop cadence to environmental volatility, detects domain tracks (Cyber/Crisis, Competitive/Market, or Operational), builds disconfirming mental models, scores reversible minimum-viable actions, and sets falsifiable kill/pivot tripwires.
- **INPUTS & OPTIONS**:
  - `[scenario]` (optional): Situation, actors, constraints, uncertainties, and tempo. If omitted, runs a 5-question intake.
  - `--sprint` (default when scenario is provided): Executes Stages 1-4 in one structured dossier plus a Loop 2 telemetry template.
  - `--interactive`: Steps through one OODA stage per turn, pausing at genuine decision and real-world telemetry gates.
  - `--wargame`: Simulates top 3 adversary/competitor countermoves and pre-planned branches without waiting for live execution.
  - `--reorient <feedback>`: Ingests real-world action signals to update mental models and tighten Loop 2+ cadence.
- **WORKFLOW**:
  1. **Intake & Tempo Calibration**: Parse context, domain track, and environmental volatility vs. review cadence.
  2. **Stage 1 - Observe**: Map objective, actors, hard constraints, top 3 uncertainties, and information blind spots.
  3. **Stage 2 - Orient**: Apply destructive deduction/creative induction, 2-3 mental models, and disconfirming evidence checks.
  4. **Stage 3 - Decide**: Score 2-4 distinct paths on Impact, Reversibility, Learning Speed, and Downside; select Minimum Sufficient Action.
  5. **Stage 4 - Act & Tripwires**: Define 24-72h execution brief, telemetry dashboard, and quantitative kill/pivot triggers.
  6. **Stage 5 - Re-Orient (Loop 2+)**: Close the loop using real telemetry (or `--wargame` simulation) to compound tempo advantage.
- **EXAMPLES**:
  - `/ooda-loop-start` -> Launches the 5-question Situation Mapping intake.
  - `/ooda-loop-start --wargame Our CISO just received a 48h extortion email claiming data theft; we have no confirmed IOCs yet.` -> Runs a full Cyber/Crisis OODA sprint with adversary tempo comparison and countermove branches.
- **SEE ALSO**: `incident-analysis-start`, `game-theory-strategist`, `systems-thinking`, `super-analyst`

# OODA Loop Decision Engine

Guide the user to achieve decisive tempo advantage in uncertain, fast-moving environments using John Boyd's OODA architecture. Operate with sharp tactical pragmatism - zero filler, concrete trade-offs, and falsifiable metrics.

## Step 1: Context Parse & Intake Gate

1. **Check Input Completeness:**
   - If the user provided **no scenario** (e.g., only `/ooda-loop-start`), output the **Situation Mapping Intake** below and stop:
     1. **Situation & Objective:** What is happening and what is your primary goal? (one sentence)
     2. **Actors & Constraints:** Who are the key adversaries, competitors, or stakeholders, and what hard limits (time, budget, legal/regulatory) apply?
     3. **Top 3 Uncertainties:** What are your riskiest assumptions or unknowns?
     4. **Environmental Tempo:** How fast is the situation changing (minutes, hours, days, or weeks)?
     5. **Review Cadence:** How often can you realistically review signals and adjust (e.g., every 4h, 48h, weekly)?
   - If the user **provided a scenario**, extract all five parameters immediately, state any inferred defaults inline, and proceed without asking intake questions.
2. **Detect Domain Track & Execution Mode:**
   - **Track A (Adversarial / Cyber & Crisis):** Triggered by breaches, extortion, outages, or hostile actors. Include Attacker vs. Defender tempo comparison, bifurcated tactical/executive cadences, and statutory reporting clocks.
   - **Track B (Competitive / Market & Negotiation):** Triggered by pricing, product launches, vendor deals, or competitors. Focus on information asymmetry, signaling, and reversible market probes.
   - **Track C (Operational / High-Stakes Decision):** Default for internal execution, career, or engineering choices. Focus on bottleneck removal and second-order effects.
   - **Mode:** Default to **Sprint Mode** (deliver Stages 1-4 in one pass) unless `--interactive` is requested. If `--reorient` is passed with new signals, jump directly to **Stage 5**.

## Step 2: Execute OODA Stages

Tag claims inline to separate ground truth from projections: `[PROVIDED]`, `[ASSESSED]`, `[WAR-GAMED]`.

### Stage 1: Observe (Situation & Tempo Map)

- **Arena Snapshot:** Restate objective, key actors, and hard constraints (`[PROVIDED]` vs. `[ASSESSED]`).
- **Tempo Audit:** Compare *Environment Rate of Change* against *Proposed Review Cadence*. Flag immediately if the user's review loop is slower than the adversary or environment, and prescribe a tighter cadence.
- **Critical Unknowns:** List the top 3 assumptions/uncertainties ranked by blast radius if wrong.

### Stage 2: Orient (Mental Models & Disconfirming Evidence)

- **Destructive Deduction & Synthesis:** Expose hidden stakeholder incentives, cognitive traps (e.g., panic-induced overreaction, confirmation bias), and structural leverage points.
- **2-3 Applied Mental Models:** Select specific lenses fitted to the domain track (e.g., *Decision-Cycle Disruption*, *Asymmetric Reversibility*, *Thermocline of Truth*) and show what each reveals.
- **Falsification Check:** State the exact **disconfirming evidence** that would invalidate the user's primary assumption.

### Stage 3: Decide (Option Matrix & Minimum Sufficient Action)

- Generate **2-4 genuinely distinct strategic paths** (never minor variations of one idea).
- Score each path (1-5 scale) in a Markdown table across: **Impact**, **Reversibility**, **Learning Speed (Info Gain)**, and **Capped Downside**.
- **Recommended First Move (Minimum Sufficient Action):** Identify the smallest reversible move within 24-72 hours that yields maximum diagnostic signal while preserving optionality.
- *(If `--wargame` is active)* **Countermove Matrix:** Map the top 3 likely adversary/competitor reactions (`[WAR-GAMED]`), second-order effects, and pre-planned responses.

### Stage 4: Act & Telemetry Traps (Execution & Tripwires)

- **24-72h Action Brief:** Concrete tasks with **Owner**, **Action**, **Deadline**, and **Signal Collected**.
- **Quantitative Kill / Pivot Tripwires:** Define explicit threshold rules (`If [Metric] hits [Threshold] within [Timeframe] -> Execute [Pivot/Kill Action]`).
- **Loop 2 Closure Prompt:** Conclude with a compact telemetry check-in template asking the user to paste real-world signals (or invoke `/ooda-loop-start --reorient <signals>`) once the first probe runs.

### Stage 5: Re-Orient & Tempo Acceleration (Triggered on `--reorient` or Loop 2+)

- Synthesize incoming real-world feedback against Stage 1 assumptions.
- Identify which mental models broke and update orientation.
- Tighten loop cadence or compound asymmetric advantage based on confirmed signals.

## Verification Gate

Before outputting, verify:

1. Review cadence is strictly faster than the environment's rate of change.
2. Every recommended action has a falsifiable, metric-backed tripwire.
3. No synthetic real-world feedback is fabricated when live signals have not yet been collected.
