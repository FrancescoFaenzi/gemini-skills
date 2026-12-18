# Active Incident Shift Handover Card

| Field | Value |
| --- | --- |
| **Incident ID / Severity** | `[INC-YYYY-XXXX]` / `[SEV 1-4]` |
| **Playbook / Owner** | `[PB-ID]` / `[Outgoing Lead]` -> `[Incoming Lead]` |
| **Handover Time (UTC)** | `[YYYY-MM-DD HH:MM UTC]` |
| **Awareness Time (UTC)** | `[YYYY-MM-DD HH:MM UTC]` (anchor for clocks) |
| **Classification Status** | `[Unverified / Confirmed / Major / Legal TBD]` |

## 1. Confirmed Facts vs. Open Hypotheses

- **Confirmed:** `[Timestamped observations backed by logs/artifacts]`
- **Pending / Unverified:** `[Items awaiting logs, vendor reply, or user callback]`
- **Telemetry Gaps:** `[Missing sources, retention limits, suspected tampering]`

## 2. Containment State (Dual-Track)

| Track | Action Completed | Action Pending / Blocked | Approver / Ticket |
| --- | --- | --- | --- |
| Identity & Sessions | `[e.g., tokens revoked]` | `[e.g., service key rotation]` | `[Role / ID]` |
| Host / Network / Exfil | `[e.g., segment isolated]` | `[e.g., ISP ticket awaiting]` | `[Role / ID]` |
| Backups / Safety / OT | `[e.g., snapshots locked]` | `[e.g., clean-room test]` | `[Role / ID]` |

## 3. Running Notification Clocks

| Regime | Next Due Timestamp (UTC) | Status (`Not Started / Draft / Filed`) | Missing Info Flagged |
| --- | --- | --- | --- |
| NIS2 / ACN (24h / 72h / 1m) | `[UTC]` | `[Status]` | `[Items]` |
| DORA RTS 2025/301 (4h-24h / 72h / 1m) | `[UTC]` | `[Status]` | `[Items]` |
| GDPR Art. 33 (72h) | `[UTC]` | `[Status]` | `[Items]` |
| Internal / Exec / Insurance / Customer | `[UTC]` | `[Status]` | `[Items]` |

## 4. Evidence Chain-of-Custody Snapshot

- **Storage Location & Access Control:** `[Immutable bucket / vault path]`
- **Collected Artifacts & Hashes Logged:** `[List / reference]`
- **Legal Hold Active:** `[Yes / No - Confirm before any wipe/reimage]`

## 5. First 3 Actions for Incoming Shift + `ID.IM` Capture

1. `[Next highest-priority action + owner]`
2. `[Next regulatory or comms deadline action]`
3. `[Pending telemetry check or vendor escalation]`

- **Continuous Improvement Note (`ID.IM`):** `[One friction point observed this shift so it is captured now, not forgotten post-closure]`
- **Sign-off:** Outgoing `[Initials/Time]` | Incoming verbal read-back confirmed `[Initials/Time]`
