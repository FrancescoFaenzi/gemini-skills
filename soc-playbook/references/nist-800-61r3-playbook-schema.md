# NIST SP 800-61 Rev. 3 Playbook Schema

NIST finalized SP 800-61 Rev. 3 on April 3, 2025, superseding the 2012 Rev. 2 standalone four-phase lifecycle. Incident response now sits inside the six NIST Cybersecurity Framework (CSF) 2.0 Functions. Playbooks may keep operational step labels for analyst clarity, provided outcomes and evidence map to CSF 2.0 Functions.

## CSF 2.0 Alignment (High-Level Mapping)

| Legacy Rev. 2 Concept | Rev. 3 / CSF 2.0 Functions | Playbook Artifact Required |
| --- | --- | --- |
| Preparation | Govern (`GV`), Identify (`ID`), Protect (`PR`) | Playbook owner, deputy, role authority matrix, pre-approved retainers, linked runbooks |
| Detection & Analysis | Detect (`DE`), Identify (`ID.IM`) | Entry triggers, enrichment checklist, telemetry-gap branch, categorization (`RS.MA-02`, `RS.MA-03`) |
| Containment, Eradication & Recovery | Respond (`RS`), Recover (`RC`), Identify (`ID.IM`) | Dual-track containment (identity + host/network), evidence-before-wipe gate, exit criteria |
| Post-Incident Activity | Identify (`ID.IM`), Respond (`RS`) | Continuous improvement capture during the event (not delayed until closure), KPI hooks |

Note: NIST SP 800-61 Rev. 3 contains 106 Recommendations (R), 8 Considerations (C), and 107 Notes (N), with 39 High-priority Subcategories concentrated heavily in Detect and Respond. Treat `ID.IM` improvement capture as continuous rather than end-of-event only.

## Mandatory Playbook Skeleton

Every playbook generated or audited by `soc-playbook` includes these 10 sections in order (with Sections 1 to 4 fitting on Page 1):

1. **Metadata & Ownership:** Playbook ID, version, review cadence, named owner, deputy, last TTX test date, applicability/exclusions.
2. **Immediate T+0 Actions:** First 3 to 5 non-destructive checks and urgent containment holds before narrative background.
3. **Decision Rights & Approver Matrix:** Role authorized (plus backup) to approve disruptive actions (account disable, host isolation, network disconnect, service shutdown, external notification, legal hold).
4. **Active Notification Clocks:** Trigger criteria and deadline offsets (awareness vs. classification), with named submitter (e.g., `referente CSIRT`, DPO, Compliance).
5. **Entry Triggers & Intake Fields:** Alert sources, correlation conditions, required minimum fields, and missing-data branch rules.
6. **Categorization & Prioritization (`RS.MA-02` / `RS.MA-03`):** Separate operational/business severity (SEV 1 to 4) from statutory/legal notification significance.
7. **Dual-Track Containment & Eradication:** Parallel Identity/Session track and Host/Network/Exfiltration track; out-of-band verification rule; evidence-preservation gate before destructive steps.
8. **Linked Runbook Contracts:** Vendor-neutral inputs/outputs referencing external runbooks (no buried CLI scripts or unstable UI click paths inside the playbook).
9. **Recovery, Exit Criteria & Handover:** Verification checks required before resuming normal operations, business-owner sign-off, shift handover card pointer.
10. **KPIs & Continuous Improvement (`ID.IM`):** MTTD, MTTC (Mean Time to Contain), MTTR, false-positive rate, plus at least one TTX edge-case validation scenario (e.g., missing logs, holiday weekend, unreachable approver).

## Playbook vs. Runbook Boundary

- **Playbook (this skill):** Stable, human-decision layer. Defines *when* to act, *who* approves, *what order* protects evidence and legal posture, and *how* to coordinate across teams.
- **Runbook (external link):** Technical execution layer. Holds product-specific SOAR steps, SIEM queries, EDR commands, and API actions that change whenever tools are upgraded.

## Six Common Anti-Patterns to Catch in Audit Mode

- Burying the first action below pages of background theory or glossary text
- Writing passive suggestions ("consider isolating the host") instead of naming the authorized role
- Assuming every log source is intact with zero fallback when telemetry is missing or wiped
- Prescribing host reimage, password overwrite, or mailbox deletion before volatile/forensic capture
- Using the potentially compromised user mailbox or chat account to confirm suspicious activity
- Delaying all lessons-learned notes until after formal incident closure
