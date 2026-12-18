# [PLAYBOOK ID] - [SCENARIO NAME] (Page 1: Action-First Card)

| Field | Value |
| --- | --- |
| **Version / Review Cycle** | `v1.0` / Quarterly + post-incident update |
| **Owner / Deputy** | `[Named Role & Person]` / `[Named Backup]` (`TBD - ASSIGN BEFORE PROD`) |
| **NIST 800-61r3 / CSF 2.0** | `DE.AE`, `RS.MA-02`, `RS.MA-03`, `RS.MI`, `RC.RP`, `ID.IM` |
| **High-Level ATT&CK Tactics** | `[Max 2 to 3 parent tactics]` |
| **Scope / Exclusions** | Playbook governs decisions & clocks. Tool steps live in linked runbooks. |
| **Last Tabletop Test** | `[YYYY-MM-DD / Edge case tested]` |

## 1. Immediate T+0 Moves (Execute First, Non-Destructive)

1. Open/link incident record; stamp **Awareness Time (UTC)** and **Detection Source**.
2. Snapshot volatile / audit evidence before any destructive change or session wipe.
3. Verify suspicious user/payment/admin confirmations **out-of-band** (never via affected account).
4. Check asset criticality, privileged access, and active backup/safety status.

## 2. Severity & Disruptive-Action Approver Matrix

| Action / Decision | Required Approver (Backup) | Evidence Prerequisite |
| --- | --- | --- |
| Host / segment isolation | `[SOC L2/L3 Lead]` (`[IC]`) | Representative forensic triage captured; OT/safety check passed |
| Privileged / break-glass account disable | `[IAM Lead]` (`[CISO / IC]`) | Secondary admin path verified |
| External regulator notification | `[Referente CSIRT / DPO / Compliance]` (`[Legal Counsel]`) | Facts vs. unknowns separated; Legal review logged |
| Wipe / reimage / permanent deletion | `[Incident Commander]` + `[Legal Hold]` | Preservation sign-off recorded |

## 3. Active Notification Clocks (Anchored to Awareness / Classification)

| Regime | Applicable? | Deadline(s) | Submitter |
| --- | --- | --- | --- |
| **NIS2 / ACN (`D.Lgs. 138/2024`)** | `[Yes / No / Legal TBD]` | 24h pre-notice / 72h full / 1m final | `[Referente CSIRT]` |
| **DORA (`RTS 2025/301`)** | `[Yes / No / Legal TBD]` | 4h post-class. (max 24h) / 72h int. / 1m final | `[Compliance / CISO]` |
| **GDPR Art. 33** | `[Yes / No / Legal TBD]` | 72h from awareness (phased if partial) | `[DPO]` |

## 4. Dual-Track Containment Summary

- **Track A - Identity & Session:** `[Revoke tokens/sessions, remove rogue MFA/OAuth, rotate privileged creds after freeze]`
- **Track B - Host / Network / Exfil:** `[Isolate affected scope, halt exfil egress, protect immutable backups]`
- **Missing-Telemetry Fallback:** `[Explicit manual check + conservative assumption when logs are absent]`

## 5. Linked Runbooks & Exit Gate

- **Runbooks:** `[RB-IDs with version hooks]` (see `references/runbook-handoff-contracts.md`)
- **Exit Criteria:** Clean identity trust verified; recovery integrity tested; business owner sign-off recorded; `ID.IM` improvement item logged; handover card completed.
