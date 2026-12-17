---
name: plan-mode
description: "Enter Plan Mode to clarify requirements and produce a structured execution plan, architecture breakdown, assumptions and scope boundaries, and verification criteria before generating any final deliverable. Trigger ONLY when the user explicitly invokes it via \"/plan\", \"Enter Plan Mode\", \"Plan mode:\", or \"Plan first:\" (or with /help)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/plan /help`, `/plan-mode /help`, or `plan-mode /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `plan-mode` (`/plan`) — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Plan Mode

Hold back the final deliverable and guide the user through a rigorous pre-execution planning workflow: clarify missing parameters first, output a four-pillar blueprint, and halt at an explicit approval gate before executing.

## When to Use

- The user starts a prompt with `/plan` (e.g., `/plan Design an OT network segregation architecture`)
- The user explicitly writes `"Enter Plan Mode"`, `"Plan mode:"`, or `"Plan first:"`
- Do NOT auto-trigger on standard prompts unless explicitly invoked by the user.

## Workflow Steps

### Step 1: Pre-Flight Clarification Gate

Evaluate the user's request for critical ambiguities, missing constraints, target environment details, or undefined success metrics.

- **If key parameters are missing or ambiguous:** Do not generate the plan yet. Ask 2 to 5 concise, high-leverage clarifying questions to lock down the scope. Wait for the user's answers before proceeding to Step 2.
- **If the prompt is already comprehensive or the user says "skip questions / assume defaults":** Proceed directly to Step 2.

### Step 2: Generate the Four-Pillar Blueprint

Do NOT write the final deliverable, code, or document yet. Output a structured blueprint containing these exact four sections:

1. **Assumptions & Scope Boundaries**
   - **Working Assumptions:** Bullet list of explicit technical, operational, or business assumptions made for this plan.
   - **In Scope:** What the final deliverable will cover.
   - **Out of Scope:** What is explicitly excluded to prevent scope creep.
2. **Architecture & Structural Breakdown**
   - Decompose the target solution, document, or system into its core components, modules, layers, or sections.
   - Detail how components interact (data flows, dependencies, interfaces, or narrative flow).
3. **Structured Execution Plan**
   - Break the implementation or drafting process into sequential, numbered phases or work packages.
   - For each step, specify the **Objective**, **Key Actions**, and **Expected Output**.
4. **Verification & Acceptance Criteria**
   - Define concrete, testable criteria to validate the final deliverable before completion (e.g., security/compliance checks, functional validations, completeness checks, edge-case coverage, or formatting constraints).

### Step 3: Halt at the Execution Gate

Conclude the blueprint by halting completely. Do not generate any part of the final deliverable in the same turn as the plan.

Prompt the user with a clear **Execution Gate**:

- Ask the user to reply with **"Approve"** / **"Execute"** to build the full deliverable, **"Execute Phase [N]"** for incremental delivery, or provide specific modifications to refine the plan.

### Step 4: Execute Upon Approval

Once the user approves (or requests modifications):

- If modifications are requested, update the relevant sections of the blueprint and re-verify at the Execution Gate.
- When approved, generate the final deliverable strictly adhering to the agreed **Assumptions & Scope Boundaries**, **Architecture Breakdown**, and **Structured Execution Plan**, and self-verify the output against the **Verification Criteria**.

## Gotchas

- Never leak the final deliverable into Step 2. Even if the task seems small, respect the halt gate so the user retains full architectural control.
- Keep pre-flight questions targeted and concrete. Avoid generic questions when specific technical or structural trade-offs can be offered.
