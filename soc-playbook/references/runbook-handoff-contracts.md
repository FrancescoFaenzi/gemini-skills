# Playbook-to-Runbook Handoff Contract

Playbooks stay stable when tool details live behind an explicit interface contract. Whenever a playbook triggers technical execution (SIEM enrichment, EDR host isolation, IdP session revocation, email purge, firewall block, or ticket creation), emit a standardized handoff block rather than hardcoded UI paths or fragile vendor commands.

## Contract Fields

| Field | Purpose | Example Value |
| --- | --- | --- |
| `runbook_ref` | Logical ID + expected minimum version | `RB-IDP-REVOKE-SESSIONS v2.x` |
| `action_class` | `READ_ONLY`, `REVERSIBLE_CONTAINMENT`, or `DESTRUCTIVE` | `REVERSIBLE_CONTAINMENT` |
| `required_inputs` | Minimum validated inputs before execution | `principal_id`, `tenant_id`, `ticket_id` |
| `preconditions` | Evidence/safety check required first | `Sign-in logs exported; break-glass excluded` |
| `approval_gate` | Named role required (`AUTO` only for approved read-only or pre-authorized low-risk actions) | `IAM On-Call Lead (backup: SOC IC)` |
| `expected_output` | Observable verification signal proving completion | `Token invalidation timestamp + active session count = 0` |
| `rollback_hook` | How to undo safely if false positive | `Re-enable principal + notify manager out-of-band` |
| `fallback_if_unavailable` | Manual path if SOAR/API/log tool is down | `Direct admin console via hardened PAW + manual ticket stamp` |
| `version_dependencies` | Tool/API version assumptions to verify during quarterly review | `IdP admin API v1.x; validate permission scope quarterly` |

## Guardrails

- Flag `READ_ONLY` enrichment steps as safe for pre-approved SOAR automation when rate limits and audit logging exist.
- Require explicit human confirmation for `REVERSIBLE_CONTAINMENT` on Tier-0 infrastructure, executive identities, banking payment rails, or OT/ICS boundaries.
- Prohibit `DESTRUCTIVE` steps (wipe, delete, overwrite) inside automated playbooks unless an authorized IC and Legal Hold owner sign off in the incident log.
- Whenever `--stack` names a specific tool (e.g., Entra ID, CrowdStrike, Sentinel), map its logical role in `runbook_ref` while advising the team to verify exact UI menus, API endpoints, and permissions against the currently deployed tenant version.
