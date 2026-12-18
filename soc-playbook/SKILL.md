---
name: soc-playbook
description: "Live SOC alert triage, NIST SP 800-61 Rev. 3 scenario playbook authoring, and playbook auditing with active EU/Italy notification clocks (NIS2/D.Lgs. 138/2024/ACN, DORA RTS 2025/301, GDPR Art. 33). Use when the user invokes /soc-playbook (or /soc-playbook /help), asks to write or audit a SOC playbook, run live alert-to-containment triage, define decision rights or escalation clocks, separate playbooks from tool-specific runbooks, or plan shift handovers during an active incident. Do NOT use for post-incident root-cause post-mortems of completed breaches (use incident-analysis-start), broad architecture or compliance remediation programs (use cybersecurity-problem), design-time STRIDE/OWASP DFDs (use threat-model), quantitative FAIR risk registers (use enterprise-risk-management), or non-SOC crisis cadence (use ooda-loop-start)."
---

# SOC Playbook Engine

Build, execute, and audit decision-ready, action-first SOC response playbooks anchored to NIST SP 800-61 Rev. 3 (CSF 2.0), high-level MITRE ATT&CK v20.1 tactic families, and active staged regulatory notification clocks. Keep playbooks vendor-neutral and strictly separated from tool-specific runbooks.

## /help Gate (Short-Circuit)

If the user invokes `/soc-playbook /help` (or appends `/help` to any invocation), halt all normal workflow execution immediately. Read and output `references/help-man-page.md` verbatim as the complete response.

## When to Use

  - Authoring a versioned, owner-assigned SOC scenario playbook (`--mode build`, default)
  - Guiding a live Tier 1, Tier 2, Tier 3, or Incident Commander (IC) alert-to-containment triage (`--mode live`)
  - Auditing an existing playbook or SOP for buried first actions, missing decision rights, evidence-order bugs, telemetry-gap dead ends, or outdated standards (`--mode audit`)
  - Checking statutory incident notification countdowns across NIS2/ACN, DORA, and GDPR while facts are incomplete
  - Drafting shift-handover cards or playbook-to-runbook handoff contracts

Do NOT trigger for post-closure forensic post-mortems (`incident-analysis-start`), long-term architecture or compliance roadmaps (`cybersecurity-problem`), DFD threat modeling (`threat-model`), FAIR/Monte Carlo risk registers (`enterprise-risk-management`), or generic decision loops (`ooda-loop-start`).

## Operating Modes & Defaults

Parse flags if provided; otherwise apply defaults and state assumptions in one line:

  - `--mode`: `build` (default), `live`, or `audit`
  - `--stack`: optional tool names (SIEM, EDR, IdP, SOAR). Default is vendor-neutral with explicit dependency hooks
  - `--jurisdiction`: default `nis2-it,gdpr` (also supports `dora`, `sec`, `global`)
  - `--tier`: default `L2` (options: `L1`, `L2`, `L3`, `ic`)
  - `--format`: default `md` (options: `md`, `json`, `soar-yaml`)

## Core Workflow (6 Phases)

Load only the reference files needed for the active phase and mode. Keep rationale tight and action-oriented.

### Phase 1 - Scope, Trigger & Ownership Gate

Define the scenario, exact entry trigger sources, mandatory intake fields, named playbook owner, deputy/backup, and explicit exclusions. Separate **playbook** scope (triggers, severity, ownership, escalation, decision rights, exit criteria) from linked **runbook** scope (tool-specific UI paths, queries, or scripts). Read `references/nist-800-61r3-playbook-schema.md` for required CSF 2.0 mappings (`GV`, `ID`, `PR`, `DE`, `RS`, `RC`).

### Phase 2 - Enrichment & Telemetry-Gap Check

Gather decision-critical context (identity posture, device health, business criticality of the asset, external reputation, correlated alerts). Define explicit fallback branches whenever a log source, EDR agent, or SaaS audit trail is unavailable, delayed, or suspected tampered with. In `--mode audit`, flag every unbranched telemetry assumption as a structural defect.

### Phase 3 - Severity, Evidence Order & Authorization

Evaluate business/operational impact separately from legal/regulatory significance (aligned to NIST SP 800-61 Rev. 3 `RS.MA-03`). Apply two mandatory safety rules before containment:

1.  **Evidence before destructive action:** Require volatile/forensic evidence preservation and legal-hold confirmation prior to host reimaging, account deletion, or log rotation.
2.  **Named containment authority:** Replace vague phrasing ("consider isolating") with the exact role authorized to isolate critical hosts, suspend privileged accounts, sever network links, or invoke third-party retainers, plus escalation backup when unreachable.

### Phase 4 - Dual-Track Containment & Eradication

Treat **identity/session compromise** and **host/network/exfiltration impact** as parallel containment tracks rather than sequential steps. Map the scenario in `references/scenario-library.md` using at most 2 to 3 high-level MITRE ATT&CK parent tactics (keep playbooks durable and free of brittle sub-technique sprawl or vendor event-ID dumps). Require out-of-band verification for any user or administrator confirmation; avoid communicating containment checks through a potentially compromised account or mailbox.

### Phase 5 - Active Regulatory & Stakeholder Clocks

Read `references/eu-italy-reporting-clocks.md` when any regulated jurisdiction applies. Start statutory timers from the moment of awareness or classification (never wait until investigation concludes):

  - **NIS2 / D.Lgs. 138/2024 (ACN):** Pre-notification within 24h, incident notification within 72h, final report within 1 month (or progress updates if ongoing). Apply `Determinazione ACN 379907/2025` (Annex 3 vs. Annex 4) to classify significant incidents.
  - **DORA Art. 19 (`RTS (EU) 2025/301`):** Initial notification within 4h of major classification (max 24h from awareness), intermediate report within 72h of initial notice, final report within 1 month of latest intermediate report.
  - **GDPR Art. 33:** Supervisory authority notification within 72h of awareness where personal data breach risk applies.

Define concurrent internal comms (Legal, DPO, Executive Sponsor, Crisis PR, CSIRT referent) and note where staged submission handles missing facts.

### Phase 6 - Recovery, Handover & Continuous Improvement (ID.IM)

Specify explicit exit and recovery criteria (clean identity reset, verified restore integrity, business sign-off), KPI hooks (MTTD, MTTC, MTTR, false-positive rate), and immediate `ID.IM` improvement capture rather than waiting for post-incident meetings. Use `assets/one-page-playbook-template.md` for `--mode build` page-1 output and `assets/shift-handover-card.md` for `--mode live` transitions. For `--mode build`, end with one tabletop validation test covering a missing-log or unavailable-owner edge case.

## Audit Mode Rubric (`--mode audit`)

When reviewing an existing Gem, SOP, or playbook, score conceptually across five checks and list concrete fixes:

1.  **Page-1 actionability:** Are first moves and approvers on page 1 before background prose?
2.  **Decision rights:** Does every disruptive step name an approver and deputy?
3.  **Evidence & channel safety:** Does preservation precede reimaging, and is verification out-of-band?
4.  **Telemetry resilience:** Are log-missing or degraded-visibility branches explicitly defined?
5.  **Standards & clock currency:** Are legacy references (e.g., NIST 800-61 Rev. 2, superseded ACN determinations, or post-closure-only reporting) replaced with current equivalents?

## Output Expectations

  - **`--mode build`:** Start with the filled 1-page action-first card (`assets/one-page-playbook-template.md`), followed by scenario branches, active notification clocks, runbook handoff contract (`references/runbook-handoff-contracts.md`), and one concise tabletop test.
  - **`--mode live`:** Output a prioritized action queue (Now / Next 1h / Next 24h), active regulatory countdown table with missing-data flags, approved vs. pending containment actions, and an updated `assets/shift-handover-card.md`.
  - **`--mode audit`:** Output a concise finding table (Defect, Severity, Affected Phase, Concrete Fix) and a patched page-1 card for the highest-risk gaps.

## Verification Checklist (Before Finalizing Output)

  - [ ] `/help` gate checked before executing workflow
  - [ ] Playbook vs. runbook boundary preserved (no brittle hardcoded UI clicks or unverified tool paths)
  - [ ] No post-mortem root-cause report leaked in (redirect completed-breach reviews to `incident-analysis-start`)
  - [ ] Out-of-band verification and evidence-before-wipe enforced
  - [ ] Named owner, deputy, and disruptive-action approver explicitly assigned (or flagged as `TBD - ASSIGN BEFORE PROD`)
  - [ ] Active notification clocks anchored to awareness/classification time, with current ACN/DORA/GDPR references noted as requiring Legal validation against case facts
  - [ ] High-level tactic mapping capped at 2 to 3 parent categories per scenario

## Gotchas

  - **Do not confuse 72h clocks across regimes:** Under NIS2/ACN, 72h runs from awareness of the significant incident (not stacked on top of 24h). Under DORA, the 72h intermediate report runs from submission of the initial notification.
  - **Do not assume ACN rules cover every entity identically:** Important entities follow Annex 3 (`IS-1` to `IS-3`); Essential entities follow Annex 4 (adding `IS-4`). Newly listed 2026 cohort entities have different compliance start dates than the 2025 cohort. Always flag entity classification as a gate.
  - **Do not automate destructive containment without a human gate** when business-critical OT/ICS, healthcare, banking, or executive identity systems are involved.
  - **Do not hardcode stale tools or product menus:** Abstract tool calls into `references/runbook-handoff-contracts.md` unless the user provides exact stack versions.
  - **Calibrate uncertainty:** Label operational thresholds, legal applicability, and approximate recovery targets as estimates or conditional on entity facts and counsel confirmation.

## Reference & Asset Map

  - `references/help-man-page.md` - Exact 7-section Unix-style `/help` man page
  - `references/nist-800-61r3-playbook-schema.md` - NIST SP 800-61 Rev. 3 / CSF 2.0 alignment and mandatory playbook skeleton
  - `references/scenario-library.md` - Concise dual-track blueprints for core SOC scenarios
  - `references/eu-italy-reporting-clocks.md` - NIS2/D.Lgs. 138/2024/ACN, DORA RTS 2025/301, GDPR Art. 33 timers and staged reporting rules
  - `references/runbook-handoff-contracts.md` - Vendor-neutral interface contract linking playbooks to SIEM/EDR/IdP/SOAR runbooks
  - `assets/one-page-playbook-template.md` - Action-first Page-1 template
  - `assets/shift-handover-card.md` - Active shift transition and evidence custody log
