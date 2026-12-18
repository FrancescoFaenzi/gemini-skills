NAME
    soc-playbook - Live SOC triage guide and NIST SP 800-61r3 scenario playbook engine

SYNOPSIS
    /soc-playbook [scenario | alert-payload] [--mode build|live|audit] [--stack <siem/edr/idp>]
                  [--jurisdiction nis2-it|dora|gdpr|global] [--tier L1|L2|L3|ic] [--format md|json|soar-yaml]
    /soc-playbook /help

DESCRIPTION
    Produces decision-ready, one-page-first SOC response playbooks, audits existing
    playbooks/SOPs for operational gaps, or guides live alert triage from detection
    through dual-track containment, evidence preservation, and shift handover.

    Anchors playbooks to NIST SP 800-61 Rev. 3 (April 2025, CSF 2.0 Functions),
    high-level MITRE ATT&CK v20.1 tactic families, and active staged notification
    clocks (NIS2/D.Lgs. 138/2024 and ACN determinations including 379907/2025,
    127434/2026, and 314287/2026; DORA RTS (EU) 2025/301; GDPR Art. 33). Strictly
    separates decision playbooks from vendor-specific technical runbooks.

    Does NOT perform post-incident root-cause post-mortems (use incident-analysis-start),
    broad architecture or compliance remediation programs (use cybersecurity-problem),
    DFD threat modeling (use threat-model), or FAIR risk registers (use enterprise-risk-management).

INPUTS & OPTIONS
    scenario | alert-payload
        Scenario key (phish-bec, cloud-ato, ransomware-extort, dos-disruption,
        insider-abuse, ot-idmz-anomaly, idp-recovery, ai-assisted-abuse) or raw alert context.

    --mode build | live | audit        (default: build)
        build   Generate a versioned, owner-assigned playbook, clocks, and tabletop test.
        live    Step-by-step triage queue, containment approvals, clocks, and handover card.
        audit   Evaluate an existing playbook/SOP for missing rights, evidence-order bugs,
                telemetry-gap dead ends, and outdated standards/regulatory references.

    --stack <tools>                    (default: vendor-neutral)
        Optional SIEM, EDR, IdP, or SOAR labels (e.g., sentinel, crowdstrike, entra-id).
        Without this flag, tool actions stay abstracted as runbook handoff contracts.

    --jurisdiction <regime>            (default: nis2-it,gdpr)
        Activates staged notification timers (nis2-it, dora, gdpr, sec, global).

    --tier L1 | L2 | L3 | ic           (default: L2)
        Calibrates operational depth (triage checklist vs. containment vs. IC bridge).

    --format md | json | soar-yaml     (default: md)
        Selects documentation or structured downstream orchestration output.

WORKFLOW PHASES
    Phase 1 - Scope, Trigger & Ownership Gate
              Bind entry triggers, intake fields, named owner, deputy, and playbook vs.
              runbook boundaries.

    Phase 2 - Enrichment & Telemetry-Gap Check
              Gather identity, asset, and correlation context; define explicit fallbacks
              when logs or telemetry are unavailable.

    Phase 3 - Severity, Evidence Order & Authorization
              Separate business impact from legal significance (RS.MA-03); enforce
              evidence preservation before destructive steps and name containment approvers.

    Phase 4 - Dual-Track Containment & Eradication
              Run parallel Identity/Session and Host/Network/Exfiltration tracks with
              out-of-band verification and high-level ATT&CK tactic alignment.

    Phase 5 - Active Regulatory & Stakeholder Clocks
              Start staged notification timers (24h/72h/1m NIS2-ACN; 4h/72h/1m DORA;
              72h GDPR) and internal comms with missing-data handling.

    Phase 6 - Recovery, Handover & Continuous Improvement (ID.IM)
              Confirm exit criteria, KPI hooks (MTTD, MTTC, MTTR, FPR), shift handover
              note, and continuous improvement capture plus tabletop edge-case test.

EXAMPLES
    /soc-playbook cloud-ato --mode build --stack entra-id,sentinel --jurisdiction nis2-it,gdpr
        Builds an owner-assigned cloud account-takeover playbook with Italian NIS2/GDPR timers.

    /soc-playbook "Suspected ransomware activity on finance file share, unverified" --mode live --tier ic
        Runs live Incident Commander triage: evidence hold, isolation sign-off, active clocks.

    /soc-playbook [paste existing SOP/playbook text] --mode audit --jurisdiction dora
        Flags missing approvers, destructive-before-capture errors, and RTS 2025/301 gaps.

SEE ALSO
    incident-analysis-start      Post-mortem root-cause analysis after incident closure
    cybersecurity-problem        Proactive architecture, OT resilience, and compliance plans
    threat-model                 Design-time STRIDE and OWASP LLM/Agentic DFDs
    enterprise-risk-management   FAIR/Monte Carlo risk registers and 4T treatment plans
    ooda-loop-start              Rapid non-SOC crisis decision cadence
