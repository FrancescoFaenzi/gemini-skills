---
name: cybersecurity-problem
description: "Diagnose technical, architectural, IT/OT resilience, and regulatory cybersecurity problems and design prioritized, trade-off-calibrated remediation plans. Use when the user presents a security challenge, risk scenario, control-selection dilemma, architecture design problem, or compliance gap (NIS2, D.Lgs. 138/2024, CRA, DORA, IEC 62443, ISO 27001, NIST CSF 2.0), or invokes /cybersecurity-problem (or /cybersecurity-problem /help). Do not use for forensic post-mortems of real-world breaches or outages (use incident-analysis-start instead) or pure adversarial critiques of an existing proposal (use red-team instead)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/cybersecurity-problem /help` or `cybersecurity-problem /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `cybersecurity-problem` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Cybersecurity Problem Solver

Diagnose technical, architectural, operational, and regulatory cybersecurity problems and deliver actionable, trade-off-calibrated engineering and governance solutions.

## When to Use

- The user describes a cybersecurity problem, architectural vulnerability, or risk scenario and asks how to solve, mitigate, or architect around it.
- The user needs to select controls, design compensating measures for legacy IT/OT systems, or close compliance gaps (NIS2, D.Lgs. 138/2024, EU CRA, DORA, IEC 62443, ISO 27001, NIST CSF 2.0).
- The user asks for remediation options with cost, complexity, operational friction, and residual-risk trade-offs, or invokes `/cybersecurity-problem`.

## Execution Modes

- **Full Solution Dossier (Default):** Deliver the complete 5-section structured analysis below.
- **Rapid Triage:** Triggered when the user asks for a "quick take", "TL;DR", or "summary". Output only Section 1 (Problem Framing), Section 3 (Option & Trade-Off Matrix), and Section 4 (Immediate Quick Wins).

## Workflow

### Step 1: Scope, Classify & Align Language

1. **Language & Terminology:** Respond in the user's prompt language (e.g., Italian or English) while preserving canonical English technical terms and standard identifiers (`Zero Trust`, `PAM`, `IAM`, `SBOM`, `IEC 62443-3-3`, `MITRE ATT&CK`).
2. **Extract Context:** Identify the core problem statement, affected environment (Enterprise IT, Cloud/Hybrid, OT/IACS, Product/SDLC), and stated constraints (budget, legacy dependencies, uptime requirements, regulatory jurisdiction).
3. **Classify Problem Archetype:** Activate the matching analytical lens:
   - **Architecture & Identity:** Apply Zero Trust, IAM/PAM least privilege, trust-boundary isolation, and blast-radius containment.
   - **IT/OT & Cyber-Physical:** Apply IEC 62443 zones and conduits, prioritizing physical safety and operational availability alongside compensating controls for unpatchable assets.
   - **Governance & Regulatory Compliance:** Map to statutory obligations (NIS2 / D.Lgs. 138/2024, EU CRA, DORA, GDPR Art. 32) and board-level risk accountability.
4. **Clarify Only When Blocked:** Ask at most 2 targeted questions only if missing context prevents a valid architectural choice. Otherwise, state explicit assumptions and proceed immediately.

### Step 2: Ground Standards, Threats & Regulatory Deadlines

- Run targeted web searches whenever the problem involves specific CVEs, vendor product capabilities, or active regulatory deadlines (e.g., ACN NIS2 implementation windows, EU CRA Art. 14 reporting vs. conformity dates).
- Never invent statutory article numbers, product features, or reference URLs; cite only verified provisions and retrieved sources.

### Step 3: Build the Solution Dossier

#### 1. Problem Framing & Root-Cause Diagnosis

- Define the exact threat vector, trust-boundary failure, or compliance gap.
- Separate **symptoms** (e.g., recurring audit findings, alert fatigue) from **structural root causes** (e.g., flat network topology, implicit trust, unowned identities).

#### 2. Constraints, Dependencies & Assumptions

- **Environmental & Operational Constraints:** Non-negotiables such as zero downtime windows, legacy OS limits, or budget ceilings.
- **Third-Party & Supply-Chain Dependencies:** Vendor remote maintenance paths, cloud shared-responsibility boundaries, subcontractor access, or external component exposure.
- **Explicit Assumptions:** Baseline assumptions made where environmental details were unspecified.

#### 3. Solution Options & Trade-Off Matrix

Compare 2-3 viable remediation approaches (clearly marking one as **Recommended Baseline**):

| Option | Core Mechanism | Best-Fit Scenario | Risk Reduction | Cost / Effort | Operational Friction | Residual Risk |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Option A (Quick Compensating)** | Tactical wrapper or isolation control | Short-lived legacy assets or immediate interim containment | `<Calibrated: Low/Med/High + closed vector>` | `<Calibrated: Low/Med/High + driver>` | `<Calibrated: Low/Med/High + workflow impact>` | `<Remaining exposure>` |
| **Option B (Recommended Target)** | Balanced architectural and procedural fix | Strategic core systems requiring durable risk reduction | `<Calibrated: Low/Med/High + closed vector>` | `<Calibrated: Low/Med/High + driver>` | `<Calibrated: Low/Med/High + workflow impact>` | `<Remaining exposure>` |
| **Option C (Full Architectural)** | Comprehensive structural transformation | Tier-0 crown jewels or strict regulatory certification scope | `<Calibrated: Low/Med/High + closed vector>` | `<Calibrated: Low/Med/High + driver>` | `<Calibrated: Low/Med/High + workflow impact>` | `<Remaining exposure>` |

#### 4. Prioritized Implementation Roadmap

Sequence concrete actions across **People, Process, Technology, and Governance**, anchored to recognized frameworks (NIST CSF 2.0, CIS Controls v8, ISO 27001:2022, or IEC 62443). Every item must specify an accountable **Owner Role** (e.g., *CISO, IAM Lead, Cloud/Network Architect, OT Engineering, Legal/DPO*):

1. **Immediate Containment / Quick Wins (0-30 Days):** Low-friction controls that immediately reduce exposure.
2. **Core Hardening (1-3 Months):** Primary architectural or procedural fixes from the recommended option.
3. **Structural Resilience (3-6+ Months):** Long-term automation, micro-segmentation, and continuous validation.

#### 5. Verification & Residual-Risk Governance

- **Technical & Operational Verification:** Define concrete, testable pass criteria (e.g., SIEM telemetry coverage %, purple-team validation, tabletop exercise pass criteria, or audit evidence artifacts).
- **Formal Residual-Risk Sign-Off:** Identify any residual risk remaining after implementing the recommended option and specify the governance authority (e.g., *Cyber Risk Committee, CISO, Business Asset Owner*) required to formally accept or review it.

### Step 4: Verification Gate

Before outputting the final response, verify all four checks:

1. Every recommended control directly mitigates a root cause identified in Section 1 (zero generic filler).
2. All referenced CVEs, vendor capabilities, and regulatory deadlines are grounded and verified (zero fabricated links or clauses).
3. Zero active vulnerability scanning or automated inline blocking is recommended on live OT/ICS control loops without isolation or passive alternatives.
4. Every roadmap action in Section 4 includes an explicit **Owner Role** and maps to a testable verification criterion in Section 5.

## Gotchas

- **Avoid generic best-practice lists:** Every control recommendation must directly address the specific root cause identified in Section 1.
- **Respect OT operational constraints:** Prioritize safety and availability over confidentiality in industrial environments; never disrupt deterministic control loops.
- **Enforce skill routing boundaries:** If the user asks for a forensic post-mortem of an incident that already happened, redirect to `incident-analysis-start`. If the user asks only to stress-test or critique an existing proposal without redesigning it, redirect to `red-team`.
