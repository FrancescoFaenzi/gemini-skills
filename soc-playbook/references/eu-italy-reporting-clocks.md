# EU & Italy Statutory Incident Reporting Clocks (Verified Dec 2026)

Regulatory deadlines are **estimates/operational guides** derived from primary frameworks as of December 2026. Final applicability, entity classification, cross-border lead authorities, and legal privilege must be confirmed by Legal/DPO counsel against the specific organization and incident facts.

## Summary Matrix

| Regime | Initial / Early Clock | Intermediate / Full Clock | Final Report Clock | Trigger Anchor |
| --- | --- | --- | --- | --- |
| **NIS2 / D.Lgs. 138/2024** (Art. 25(5) + ACN) | **24h** pre-notification (early warning) | **72h** incident notification (not stacked after 24h) | **1 month** after 72h notification (progress report if ongoing) | Awareness of a significant incident |
| **DORA Art. 19** (`RTS (EU) 2025/301`, Art. 5) | **4h** after major classification (max **24h** after awareness) | **72h** after initial notification (update on status change/recovery) | **1 month** after latest intermediate report | Classification as major ICT incident (capped by 24h awareness) |
| **GDPR Art. 33** | No separate 24h statutory step (internal triage ASAP) | **72h** supervisory authority notice (phased if facts incomplete) | Complete phased updates without undue further delay | Awareness of personal data breach posing risk to rights/freedoms |

Note: Multiple regimes can fire concurrently for the same incident (for example, a bank ransomware attack affecting personal data can trigger DORA, GDPR Art. 33, and contractual clauses). Maintain one master fact log to prevent contradictory submissions across authorities.

## Italy NIS2 / ACN Specifics (D.Lgs. 138/2024)

- **Multi-risk scope:** Cause (malicious cyberattack, accidental failure, human error, natural event) does not excuse notification when significant-incident thresholds are met.
- **Significant-incident baseline (`Determinazione ACN 379907/2025`):** Signed December 2025 and applicable from January 15, 2026 (replacing `164179/2025`). Uses two Annexes:
  - **Annex 3 (Important entities / soggetti importanti):** `IS-1` (loss of confidentiality with external impact), `IS-2` (loss of integrity with external impact), `IS-3` (breach of expected service levels measured against `DE.CM-01` baselines).
  - **Annex 4 (Essential entities / soggetti essenziali):** Includes `IS-1` to `IS-3` plus **`IS-4`** (evidence of unauthorized access or abuse of granted privileges to owned/controlled digital data, based on qualitative/quantitative `DE.CM-01` thresholds).
- **Important nuance:** Organizations lacking documented `DE.CM-01` thresholds struggle to objectively qualify `IS-3` and `IS-4`. Treat undocumented thresholds as an Audit Mode gap.
- **Cohort timing:**
  - *2025 listing cohort:* Mandatory notification active since January 2026.
  - *2026 newly listed cohort:* Per `Determinazione ACN 127434/2026` (April 13, 2026), significant incident notification applies from **January 1, 2027** and baseline security measures (Annexes 1 and 2 of `379907/2025`) are due **July 31, 2027**.
- **Notification role (`referente CSIRT` vs. `punto di contatto`):** Defined under **`Determinazione ACN 314287/2026`** (adopted October 20, 2026; replaces `127437/2026` effective October 25, 2026). The `punto di contatto` registers and manages portal relationships; the designated `referente CSIRT` (with recommended deputy coverage for holidays/nights) submits notifications. For the 2026 cohort, the `referente CSIRT` designation deadline is **December 31, 2026**. Financial entities subject to DORA are generally exempted from duplicate NIS2 incident reporting (lex specialis).
- **Voluntary reporting (Art. 26):** Non-significant incidents, near-misses, and cyber threats may be reported voluntarily to CSIRT Italia.
- **EU common templates:** On May 26, 2026, the NIS Cooperation Group adopted common reporting templates, pending a European Commission implementing act to harmonize cross-border reporting formats (statutory clocks remain unchanged).

## DORA `RTS (EU) 2025/301` Specifics

- **Initial notice (4h / max 24h):** Focus on detection timestamp, incident nature (outage, cyberattack, failure), and status (ongoing, contained, resolved). Full root cause is not required.
- **Intermediate report (72h after initial notice):** Update initial fields plus quantified impact (affected clients, interruption duration, failed/lost transactions), preliminary cause/vector, remediation status, economic loss estimate, and flags indicating parallel notices (e.g., GDPR DPA, CERT). Must also be updated when regular operations recover.
- **Final report (1 month after latest intermediate report):** Complete root cause analysis, total cost, permanent remediation plan.

## Missing-Data & Staged Reporting Rules

Never hold back a statutory deadline waiting for forensic certainty. When key facts are incomplete at the deadline:

1. Submit on time using confirmed facts only.
2. Mark unknown values explicitly as `PENDING INVESTIGATION - UPDATE BY [TIMESTAMP]`.
3. Separate confirmed observations from preliminary hypotheses so legal filings stay accurate and auditable.
4. Keep an immutable log of every awareness timestamp, classification decision, and approver sign-off (crucial when demonstrating good-faith compliance during authority review).
5. Always verify current portal submission fields and sector-specific rules (e.g., trust service providers, banking/ECB, telecoms, critical infrastructure/Perimetro PSNC) with Legal Counsel before filing.
