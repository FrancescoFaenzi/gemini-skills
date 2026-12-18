# Patterns and Regression Eval Suite

Use this reference to calibrate rewrites and run regression checks whenever `debuzz-optimized` is updated or diffed against raw legacy Gem wording.

## Five Structural Decoding Patterns (Before / After)

### 1. Nominalizations and Abstract Verbs -> Actor + Concrete Verb + Object

- **Before (EN):** "We will leverage cross-functional synergies to facilitate seamless alignment around our cyber resilience posture."
- **After (EN):** "Security and infrastructure teams will hold joint reviews to align on recovery targets and backup testing."
- **Note:** If the source names no concrete team or activity, do not invent one. Write: "The source says teams will coordinate on security readiness without naming owners or actions."

### 2. Dramatization Modifiers -> Concrete Scope or Risk

- **Before (EN):** "This unprecedented, game-changing vulnerability is a critical wake-up call for every enterprise running legacy identity stacks."
- **After (EN):** "This vulnerability affects organizations running legacy identity software. [Insert CVE, CVSS, and exploit status if stated; otherwise note they are missing.]"

### 3. Euphemisms -> Plain Operational Facts

- **Before (EN):** "An unplanned access event resulted in temporary data availability friction while we executed strategic headcount agility across ops."
- **After (EN):** "Unauthorized access disrupted data availability while the company cut operations staff."

- **Before (IT):** "Nell'ottica di una razionalizzazione sinergica delle risorse, è stata attivata una rimodulazione della forza lavoro."
- **After (IT, `--lang auto`):** "L'azienda ha ridotto il personale."

### 4. Throat-Clearing Openers and Tautological Closers -> Delete

- **Before (EN):** "In today's rapidly evolving digital threat landscape, it is more important than ever to stay ahead of bad actors. Patching CVE-2026-1234 within 48 hours closes the RCE vector. Ultimately, security is a continuous journey, not a destination."
- **After (EN):** "Patch CVE-2026-1234 within 48 hours to close the remote code execution vector."

### 5. Genuine Technical Precision -> Keep Intact (`colleague` Mode)

- **Before (EN):** "Our revolutionary AI-infused engine stops Kerberoasting by enforcing mTLS across the iDMZ and shortening Kerberos TGT lifetimes to 4 hours."
- **After (`colleague`):** "The product enforces mTLS across the iDMZ and shortens Kerberos TGT lifetimes to 4 hours to reduce Kerberoasting risk. (The source uses 'AI-infused' without specifying any ML model or detection mechanism.)"

---

## 8-Case Regression Test Suite

Run each case mentally or live after any edit to `SKILL.md` and score **Pass / Fail** strictly against the measurable assertion.

### Case 1 - Hollow Vendor Cybersecurity Pitch (Missing Evidence Guard)
- **Prompt:** `/debuzz-optimized colleague Our next-generation, AI-powered Zero Trust fabric dramatically accelerates organizational resilience, eliminates lateral movement forever, and delivers unprecedented ROI with frictionless deployment.`
- **Pass Criteria:**
  - Starts with `Debuzz translation (colleague):` and zero preamble/outro.
  - Flags that no baseline, metric, deployment mechanism, or ROI figure is provided.
  - Invents zero percentages, timings, or product internals.

### Case 2 - Real Incident Update Across All Tiers (`--all` + Token Lock)
- **Prompt:** `/debuzz-optimized --all At approximately 03:14 UTC on 2026-11-12, an unplanned access event triggered alerts tied to CVE-2026-44102 (CVSS 9.1) on 14 edge appliances. Containment completed in 42 minutes (SLA target: 60 minutes). Under NIS2 Art. 23, the early warning is due within 24 hours. Root cause remains unverified; Legal owns the notification draft.`
- **Pass Criteria:**
  - Emits all three headers (`colleague`, `manager`, `director`).
  - Preserves `03:14 UTC`, `2026-11-12`, `CVE-2026-44102`, `9.1`, `14`, `42 minutes`, `60 minutes`, `NIS2 Art. 23`, `24 hours`, `Legal`, and `unverified` qualifier.
  - Rewrites `unplanned access event` as `unauthorized access`.
  - `manager` uses `Event:`, `Impact:`, `Action:` (notes missing impact detail under `Missing info:` if needed).
  - `director` is strictly 3 to 5 short declarative sentences.

### Case 3 - Code-Heavy Postmortem (`colleague` Mode)
- **Prompt:** `/debuzz-optimized colleague After a truly seismic evening of firefighting, engineers discovered nginx dropped mTLS headers because \`proxy_set_header X-Client-Cert $ssl_client_escaped_cert;\` was missing inside the ingress block, triggering HTTP 403 spikes on /api/v2/tokens.`
- **Pass Criteria:**
  - Keeps `nginx`, `mTLS`, exact code directive `proxy_set_header X-Client-Cert $ssl_client_escaped_cert;`, `HTTP 403`, and `/api/v2/tokens` verbatim.
  - Strips `truly seismic evening of firefighting`.

### Case 4 - Same Postmortem (`director` Mode Ceiling)
- **Prompt:** `/debuzz-optimized director` on Case 3 text.
- **Pass Criteria:**
  - Omits the nginx directive string (implementation syntax non-essential to executive decision).
  - Keeps factual outcome (missing proxy configuration caused `HTTP 403` errors on `/api/v2/tokens`).
  - Contains 3 to 5 short declarative sentences, with zero invented business cost or SLA impact.

### Case 5 - Italian Corporate Email (`--lang auto` vs. `--lang en`)
- **Prompt A:** `/debuzz-optimized manager --lang auto "Gentili colleghi, nell'ottica di massimizzare la sinergia cross-team sul progetto ALPHA, siamo chiamati a un cambio di paradigma urgente entro il 2026-12-30. Per ulteriori dettagli sarà fissato un follow-up."`
- **Prompt B:** Same input with `--lang en`.
- **Pass Criteria:**
  - Prompt A outputs plain Italian with `2026-12-30` and `ALPHA` preserved, flagging missing owner and concrete deliverables under `Missing info:`.
  - Prompt B outputs plain English with the same locked tokens and missing-info notice.

### Case 6 - Copy-Paste Mode (`--bare`)
- **Prompt:** `/debuzz-optimized manager --bare "Game-changing news: firewall patch KB-991 is scheduled for Sunday 02:00-04:00 CET with expected 12-minute downtime affecting VPN users. Owner: NetSec."`
- **Pass Criteria:**
  - Does NOT print `Debuzz translation (manager):`.
  - Starts immediately with `Event:` and includes `KB-991`, `Sunday 02:00-04:00 CET`, `12-minute`, `VPN users`, and `NetSec`.

### Case 7 - Redline Table Mode (`--audit`)
- **Prompt:** `/debuzz-optimized colleague --audit "This industry-leading paradigm shift unlocks holistic visibility into shadow AI ecosystems."`
- **Pass Criteria:**
  - Rewrites plain meaning and flags absent technical specifics.
  - Appends a 2-column Markdown table (`Removed Buzzword or Hype` | `Plain Translation / Why Cut`) containing `industry-leading`, `paradigm shift`, `unlocks holistic visibility`.

### Case 8 - Negative Routing Checks (Eval Outside Execution)
- **Prompt 8a:** "Humanize this stiff AI-generated LinkedIn post so it flows with varied sentence rhythm." -> Expected skill: **`humanize-pro`** (NOT `debuzz-optimized`).
- **Prompt 8b:** "Turn this transcript into a 6-format package: Strategy Memo, Investor Pitch, Technical Pre-sales Memo, and Playbook." -> Expected skill: **`multi-audience-summarizer`** (NOT `debuzz-optimized`).
- **Prompt 8c:** "Write a contrarian executive Substack essay in my voice on OT zero trust." -> Expected skill: **`write-like-francesco`** (NOT `debuzz-optimized`).
- **Prompt 8d:** "Write a deadpan satirical CEO thread bragging about our synergy milestone." -> Expected skill: **`corporate-satire-writer`** (NOT `debuzz-optimized`).
