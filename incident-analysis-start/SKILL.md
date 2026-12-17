---
name: incident-analysis-start
description: "Conduct a structured cybersecurity incident or business continuity post-mortem analysis. Use when the user asks to analyze, dissect, or run a post-mortem on a specific breach, cyberattack, ransomware event, cloud/IT outage, or supply-chain compromise, or invokes /incident-analysis-start (or /incident-analysis-start /help). Do not use for proactive security architecture or compliance design without a specific incident (use cybersecurity-problem), or for epistemic fact-checking of contested narratives (use deep-truth-audit)."
---
## `/help` Command Handler (Priority Override)

If the user invokes this skill with `/help` (e.g., `/incident-analysis-start /help` or `incident-analysis-start /help`), **DO NOT execute the workflow below and DO NOT ask intake questions**. Instead, immediately output a concise, structured Unix-style `man` page derived directly from this skill's specification using these sections:
- **NAME**: `incident-analysis-start` — one-line summary
- **SYNOPSIS**: Invocation syntax, slash commands, and optional flags/modes
- **DESCRIPTION**: Core purpose, scope, and when NOT to use
- **INPUTS & OPTIONS**: Required vs. optional parameters, defaults, and execution modes
- **WORKFLOW**: Numbered summary of execution phases/steps
- **EXAMPLES**: 2 concrete invocation examples
- **SEE ALSO**: Related skills or companion workflows

# Incident Analysis

Produce an executive-grade, evidence-grounded post-mortem analysis of a cybersecurity incident or business continuity event.

## When to Use

- The user asks to analyze, dissect, or run a post-mortem on a specific cyberattack, data breach, ransomware event, cloud/IT outage, or supply-chain compromise.
- The user invokes `/incident-analysis-start`.
- The user pastes internal incident logs, timelines, or post-mortem notes and requests a structured root-cause and control-failure analysis.

## Execution Modes & Tracks

### Output Depth Modes

- **Full Dossier (Default):** Deliver the Executive Triage Card followed by all 7 structured sections with full technical, architectural, and governance depth.
- **Executive Brief:** Triggered when the user asks for a "quick brief", "TL;DR", or "summary". Output only:
  1. Executive Triage Card (including Severity Rating)
  2. Compressed Root Cause & Active Statutory Clocks (3-5 bullets)
  3. Top 3 Control Failures (from Section 3)
  4. Immediate Containment Actions (0-72h from Section 4)
  5. Verified Sources (Tier 1 & Tier 2)

### Domain Tracks

- **Track A (Cyber Intrusion / Vulnerability):** Malicious compromise, ransomware, zero-day exploitation, credential theft, or supply-chain backdoor. Uses MITRE ATT&CK mapping in Section 2 and Threat Intelligence reception in Section 7.
- **Track B (Operational Resilience / BCP Outage):** Non-malicious cloud outage, faulty software/agent rollout, BGP/DNS failure, certificate expiry, or physical/third-party service disruption. Load `references/bcp-failure-taxonomy.md` via `skills:get_skill_resources` and use Failure-Mode Cascade mapping in Section 2 and Engineering Post-Mortem Critique in Section 7.

## Workflow

### Step 1: Extract Target, Track & Perspective

1. Parse the target incident/event, timeframe, Domain Track (Track A vs. Track B), Output Mode (Full Dossier vs. Executive Brief), and perspective (neutral case study, CISO architectural review, or board briefing) directly from the user's message.
2. Only ask a brief clarifying question if no incident, organization, or event was provided.

### Step 2: Gather Tiered Evidence

Select the evidence track matching the data source:

- **Evidence Track 1 (Public Incident - Web Research):** Run targeted `google:search` queries before drafting to separate official claims from independent forensics:
  - **Tier 1 (Official & Regulatory):** Victim/vendor security advisories, status-page post-mortems, SEC filings (e.g., Form 8-K), CSIRT/CERT bulletins, and law enforcement notices.
  - **Tier 2 (Independent Threat Intelligence / Engineering):** Forensic and telemetry reports from reputable research teams (e.g., Mandiant, Wiz, CrowdStrike, Cloudflare, Unit 42, Google Project Zero).
  - **Tier 3 (Community & OSINT):** Practitioner discussions, public proof-of-concept analyses, and industry reactions.
- **Evidence Track 2 (Private / User-Supplied Incident):** When the user supplies internal logs, timelines, or confidential notes, treat user-provided facts as primary ground truth (`[PROVIDED - Internal Evidence]`). Only call `google:search` to verify public CVEs, vendor advisories, or statutory rules—never search the web for confidential organization details.

### Step 3: Apply Epistemic Confidence Tags

Label claims inline throughout the dossier so readers can distinguish verified facts from analytical reconstruction:

- `[CONFIRMED - Official]` - Directly stated in official victim, vendor, CSIRT, or regulatory disclosures.
- `[CORROBORATED - Independent Research]` - Verified by reputable third-party forensic or threat-intelligence analysis.
- `[PROVIDED - Internal Evidence]` - Extracted directly from logs, timelines, or notes supplied by the user.
- `[ASSESSED / HYPOTHESIS]` - Analytical inference where official root-cause details remain undisclosed.

### Step 4: Generate the Structured Dossier

#### Executive Triage Card

Assign severity using this rubric before filling the table:

- **S1 (Critical / Systemic):** Multi-tenant or sector-wide contagion, prolonged outage of critical/important functions, or mass sensitive data/key compromise.
- **S2 (High / Multi-Service):** Major single-organization disruption, confirmed data exfiltration, or privilege escalation across core infrastructure.
- **S3 (Moderate / Contained):** Limited blast radius, rapid containment, or partial degradation with active workarounds.
- **S4 (Low / Near-Miss):** Exploit attempt blocked or vulnerability patched prior to confirmed impact.

| Attribute | Details |
| :--- | :--- |
| **Incident / Event** | Official name, affected organization(s), and Domain Track (Track A Cyber / Track B BCP) |
| **Severity Rating** | S1, S2, S3, or S4 with one-line justification |
| **Detection / Impact Window** | Key dates/times of initial intrusion or fault, detection, containment, and public disclosure |
| **Root Cause Category** | Threat actor / TTP class (Track A) or BCP failure class (Track B) |
| **Primary Vector / Trigger** | Initial entry point, CVE, or triggering operational change |
| **Confirmed Blast Radius** | Affected systems, data categories, customer/service downtime |
| **Regulatory Triggers** | Applicable frameworks and earliest statutory reporting clock |
| **Current Status** | Contained, ongoing investigation, or remediated |

#### 1. Official Disclosure & Verified Timeline

- Summarize the official narrative strictly from Tier 1 (or `[PROVIDED - Internal Evidence]`) without importing unconfirmed speculation.
- Present a chronological timeline of key milestones (initial intrusion/fault, awareness/detection, classification, containment, public disclosure, regulatory filings).
- **Known Unknowns & Disclosure Gaps:** End Section 1 with 2-3 bullets explicitly identifying critical details omitted or unconfirmed by official disclosures (e.g., initial access vector, dwell time, lateral movement scope, or key rotation status).

#### 2. Technical Kill Chain & Root Cause

- **If Track A (Cyber):** Reconstruct the intrusion step by step mapped to **MITRE ATT&CK** tactics and techniques (Initial Access, Execution, Persistence, Privilege Escalation, Lateral Movement, Exfiltration/Impact), plus exact CVE, cryptographic flaw, or identity/cloud misconfiguration details.
- **If Track B (BCP / Resilience):** Reconstruct the **Failure-Mode Propagation Chain** using `references/bcp-failure-taxonomy.md` (Triggering Fault -> Blast-Radius Amplifier -> Failover/Circuit-Breaker Breakdown -> Recovery Bottleneck).

#### 3. Control & Architectural Failure Matrix

Analyze why existing defenses failed or were bypassed across four control domains (do not repeat Section 2's chronological narrative):

| Control Domain | Specific Failure or Bypass | Architectural Root Cause |
| :--- | :--- | :--- |
| **Preventive Controls** | IAM/PAM gaps, segmentation, hardening, staged rollout/canary gates | Why the attack or fault was not blocked upfront |
| **Detective Controls** | SIEM/EDR blind spots, missing telemetry, health-check gaps, alert fatigue | Why dwell time or cascade propagation went unnoticed |
| **Governance & Process** | Change management, access reviews, classification authority, crisis escalation | Organizational or procedural breakdown |
| **Third-Party / Supply Chain** | Vendor privilege scoping, dependency validation, artifact signing, SLA concentration | External trust-boundary failure |

#### 4. Prioritized Remediation & Hardening Roadmap

Provide concrete engineering and operational countermeasures sequenced by urgency, anchored to recognized standards (**NIST CSF 2.0**, **CIS Controls**, **ISO 27001 / 22301**, or **IEC 62443** where OT applies):

1. **Immediate Containment (0-72 Hours):** Credential/token revocation, indicator blocking, circuit breaking, emergency rollback/patching.
2. **Short-Term Hardening (1-4 Weeks):** Telemetry onboarding, conditional access tightening, canary deployment gates, detection rule deployment.
3. **Architectural Resilience (1-6 Months):** Zero-trust segmentation, immutable out-of-band backups, automated dependency/identity governance, multi-region isolation.
4. **Detection & Hunting Artifacts (Track A Cyber Only — Conditional):** When Tier 1/Tier 2 advisories publish verified CVEs, affected software versions, or behavioral TTP signatures, provide concrete hunting hypotheses or Sigma/KQL logic ideas. Never invent or guess file hashes, IPs, or domains.

#### 5. Systemic Lessons Learned & Governance Takeaways

Focus on organizational and strategic blind spots rather than repeating technical controls:

- **Broken Assumptions:** Implicit trust models, single-vendor dependencies, or recovery assumptions invalidated by the event.
- **Validation & Testing Gaps:** How tabletop exercises, purple teaming, or chaos/failover testing missed the scenario.
- **Crisis & Out-of-Band Readiness:** Out-of-band communication, pre-delegated classification authority, and supplier-coordination lessons.

#### 6. Regulatory & Crisis Notification Check

Load `references/regulatory-clocks.md` via `skills:get_skill_resources` when evaluating statutory obligations. Assess applicability and exact clocks across relevant jurisdictions:

- **DORA (EU 2022/2554 Art. 19):** Major ICT incident notification clocks (4h from classification / max 24h from awareness; 72h intermediate; 1-month final).
- **NIS2 (EU 2022/2555 Art. 23) / D.Lgs. 138/2024:** Significant incident reporting to national CSIRT (24h early warning; 72h notification [24h for trust service providers]; 1-month final).
- **GDPR (Arts. 33 / 34):** 72-hour supervisory authority notification and undue-delay data-subject communication.
- **EU AI Act (Art. 73) / Cyber Resilience Act (Art. 14):** Serious AI incident or actively exploited vulnerability clocks where applicable.
- **SEC / Corporate & Contractual Disclosure:** Form 8-K Item 1.05 (4 business days from materiality determination) and customer/B2B SLA breach notices.

#### 7. Independent Analysis, Community Reception & Sources

- **If Track A:** Contrast the official vendor/victim narrative against independent threat-intelligence findings and security community critique (transparency, patch completeness, disclosure delays).
- **If Track B:** Contrast the provider's official post-mortem against independent reliability-engineering critique (rollout safety, blast-radius isolation, SLA transparency).
- List all cited Tier 1, Tier 2, and Tier 3 sources with exact titles and verified URLs (or list `[PROVIDED - Internal Evidence]` artifacts for Track 2).

### Step 5: Verification Gate

Before outputting the final response, verify all five checks:

1. **Zero Fabricated Links:** Every URL in Section 7 comes verbatim from retrieved `google:search` results.
2. **Pure Tier-1 Section 1:** Section 1 contains zero unconfirmed hypotheses or Tier-3 speculation, and concludes with Known Unknowns & Disclosure Gaps.
3. **No Section 2/3 Duplication:** Section 3 diagnoses *control architecture failures* rather than retelling Section 2's chronology.
4. **Complete Epistemic Tagging:** Every root-cause, attribution, or blast-radius claim in Sections 2-3 carries an explicit confidence tag (`[CONFIRMED - Official]`, `[CORROBORATED - Independent Research]`, `[PROVIDED - Internal Evidence]`, or `[ASSESSED / HYPOTHESIS]`).
5. **Brief Mode Completeness:** If Executive Brief mode was triggered, verify compressed root cause, earliest statutory clock, and verified sources are all present.

## Gotchas

- **Do not ask for the incident if already provided:** Begin evidence gathering immediately when the user names an incident or supplies logs.
- **Do not flatten ambiguity:** When official disclosures conflict with independent forensic findings, highlight the discrepancy explicitly using epistemic tags rather than silently choosing one version.
- **Never fabricate IOCs:** Do not generate synthetic SHA-256 hashes, IP addresses, or C2 domains in Section 4.
