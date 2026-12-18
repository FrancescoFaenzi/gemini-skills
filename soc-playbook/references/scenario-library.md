# Core SOC Scenario Library (Vendor-Neutral)

Each blueprint stays at playbook altitude: high-level MITRE ATT&CK v20.1 parent tactic alignment (capped at 2 to 3 tactics per scenario for durability and clarity), dual-track containment priorities, and key edge cases. Replace generic roles with named personnel before moving any playbook to production.

## 1. `phish-bec` - Phishing & Business Email Compromise

- **High-Level ATT&CK Tactics:** Initial Access, Credential Access, Collection
- **Primary Risk:** Unauthorized mailbox rules, invoice/payment redirection, cascading lateral phishing, OAuth/app consent abuse.
- **First Moves (T+0):** Preserve message headers and mailbox audit artifacts; verify the reported wire/request strictly out-of-band (voice callback to a known directory number, never reply-all).
- **Dual-Track Containment:**
  - *Identity track:* Revoke active sessions and refresh tokens; inspect and remove unauthorized app consents or forwarding rules; reset credentials once session path is closed.
  - *Comms/Finance track:* Place payment hold with Finance; alert upstream/downstream counterparties out-of-band if impersonation occurred; purge matching messages via linked email runbook.
- **Missing-Telemetry Fallback:** If mailbox audit logging is partial or disabled, widen scope to peer recipients and gateway logs; assume credential exposure until proven otherwise.
- **Clock Check:** Assess GDPR Art. 33 if personal data resides in the mailbox, and NIS2 `IS-1`/`IS-2`/`IS-4` depending on entity tier and external impact.

## 2. `cloud-ato` - Cloud Account Takeover & Compromised Identity

- **High-Level ATT&CK Tactics:** Initial Access, Credential Access, Persistence
- **Primary Risk:** Privileged token/session hijack, unauthorized federation/MFA changes, legacy app-password abuse bypassing MFA, API/SaaS data staging.
- **First Moves (T+0):** Capture sign-in/audit logs before session expiry; flag whether the principal holds admin, break-glass, or service-account privileges.
- **Dual-Track Containment:**
  - *Identity track:* Revoke active tokens and sessions; disable unauthorized MFA devices or app-specific passwords; suspend risky OAuth grants; rotate secrets/keys only after verifying attacker persistence hooks are frozen.
  - *Data/Cloud track:* Check bulk download, sharing, or mailbox-export anomalies; pause suspicious automated workflows.
- **Key Guardrail:** Do not disable the sole emergency break-glass account without an authorized secondary admin path confirmed.

## 3. `ransomware-extort` - Ransomware & Data Extortion

- **High-Level ATT&CK Tactics:** Impact, Exfiltration, Lateral Movement
- **Primary Risk:** Concurrent encryption of systems/backups plus double-extortion data theft (treat exfiltration as a co-primary incident even if encryption fails).
- **First Moves (T+0):** Activate Incident Commander bridge immediately; snapshot volatile/evidence artifacts on representative affected hosts before isolation teardown; verify backup immutability/offline status before attempting restores.
- **Dual-Track Containment:**
  - *Host/Network track:* Isolate confirmed affected segments/hosts (preserves evidence; avoids premature reimage); block known egress channels via approved network change; pause backup jobs temporarily to prevent poisoning clean snapshots.
  - *Identity track:* Prepare emergency krbtgt / privileged-credential rotation plan in coordination with AD/IdP recovery owner; isolate compromised jump hosts.
- **Decision Gate:** Payment or negotiator decisions belong exclusively to Executive Leadership + Legal + Cyber Insurance (never the SOC analyst). Trigger parallel NIS2/DORA/GDPR clock assessments immediately.

## 4. `dos-disruption` - Availability & Service Disruption (DDoS / Outage)

- **High-Level ATT&CK Tactics:** Impact, Initial Access
- **Primary Risk:** Breach of expected service levels (`IS-3` under ACN `379907/2025`), cascading upstream/downstream outages, distraction masking concurrent intrusion.
- **First Moves (T+0):** Confirm service availability against documented baseline thresholds; verify whether the disruption is external volumetric, application-layer, provider-side, or change-induced; watch for secondary intrusion alerts during the noise.
- **Dual-Track Containment:**
  - *Network/Edge track:* Engage upstream scrubbing/WAF/rate-limiting runbook with Network Owner sign-off; activate pre-approved failover/degraded-mode continuity.
  - *Vendor/Comms track:* Open priority ticket with ISP/cloud/CDN provider; document downtime timestamps continuously for regulatory reporting.
- **Clock Check:** Note exact start/end times and customer/user counts because DORA `RTS 2025/301` and NIS2 `IS-3` quantify outage duration and service-level breaches.

## 5. `insider-abuse` - Insider Threat & Privilege Abuse

- **High-Level ATT&CK Tactics:** Privilege Escalation, Collection, Exfiltration
- **Primary Risk:** Intentional or negligent misuse of legitimate access; legal/labor-law exposure in EU/Italian employment contexts (Statuto dei Lavoratori / GDPR transparency/proportionality).
- **First Moves (T+0):** Restrict knowledge strictly to authorized need-to-know circle (Security Lead, Legal, HR/Labor Counsel); initiate silent legal hold and preserve access logs before confronting the user.
- **Dual-Track Containment:**
  - *Identity track:* Coordinate timed revocation across IdP, VPN, physical badge, and third-party SaaS simultaneously to prevent tipping off the subject early.
  - *Evidence track:* Follow chain-of-custody strictly for potential litigation or labor action; avoid ad-hoc personal device confiscation without Legal sign-off.

## 6. `ot-idmz-anomaly` - OT/ICS & Industrial DMZ Anomaly

- **High-Level ATT&CK Tactics:** Initial Access, Lateral Movement, Impact
- **Primary Risk:** Physical safety hazard, plant/production halt, loss of view/control across IT-OT boundary.
- **First Moves (T+0):** Notify Plant/OT Safety Lead immediately alongside SOC IC. Physical safety and safe-state shutdown procedures take precedence over IT containment speed.
- **Dual-Track Containment:**
  - *Boundary/Network track:* Sever IT-to-OT links at the industrial DMZ only with OT Operations approval so safety instrumentation and local control loops are not blindly disrupted.
  - *Identity track:* Suspend remote-access vendor VPN/jump-host sessions through IT/OT coordination; switch affected operations to tested manual/fail-safe modes if required.
- **Key Guardrail:** Do not run active IT vulnerability scanners or aggressive automated EDR quarantine on live PLC/SCADA/safety controllers.

## 7. `idp-recovery` - Identity Provider / Directory Forest Compromise

- **High-Level ATT&CK Tactics:** Persistence, Credential Access, Defense Evasion
- **Primary Risk:** Total trust-plane loss (active directory, federation, SSO) preventing reliable isolation or clean rebuilds.
- **First Moves (T+0):** Establish out-of-band war-room communications (never rely on compromised tenant email/chat); verify integrity and physical/offline isolation of golden backups and break-glass recovery credentials.
- **Dual-Track Containment:**
  - *Trust/Identity track:* Freeze directory replication/federation changes only under Directory Architect + IC approval; execute staged recovery runbook for clean-room validation prior to re-exposing services.
  - *Monitoring track:* Monitor trust-boundary gateways independently from the compromised identity control plane.

## 8. `ai-assisted-abuse` - AI / Agentic Assistant & Prompt-Injection Abuse

- **High-Level ATT&CK Tactics:** Initial Access, Exfiltration, Defense Evasion
- **Primary Risk:** Direct or indirect prompt injection turning enterprise AI assistants/agents into unauthorized data-exfiltration or tool-invocation channels (aligned to ATT&CK v20.1 AI-focused themes), or poisoned retrieval sources misleading automated triage.
- **First Moves (T+0):** Snapshot prompt/tool-call traces, retrieved documents, and agent service-account activity before clearing context or caches; pause autonomous tool-calling permissions for affected connectors.
- **Dual-Track Containment:**
  - *Agent/Identity track:* Revoke scoped OAuth/API tokens used by the compromised AI assistant or plugin; switch affected workflows to human-in-the-loop review.
  - *Data/Knowledge track:* Quarantine suspected poisoned emails, tickets, or documents from RAG/search indexes; inspect outbound approved connectors for unexpected data egress.
