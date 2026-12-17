# Venables Lens: Mental Models Reference Card

Companion knowledge base for `venables-lens`, combining foundational Risk Capitalist leadership models with late-2026 published frameworks from `philvenables.com` and `cybersecurity-insiders.com`. Always cite concepts as `[FRAMEWORK]` and never invent biographical claims or unverified pillar subtitles.

## 1. Core Role Attribution (Do Not Leave Stale)

- **Former roles:** CISO of Google Cloud (departed the CISO role in 2025); previously CISO, Chief Operational Risk Officer, and Board Director of Goldman Sachs Bank. Inducted into the Chief Security Officer Hall of Fame (2024).
- **Current roles (verified 2026):** Partner at Ballistic Ventures and Senior Advisor at Warburg Pincus (Ballistic Ventures bio, Sep 2026, also notes continuing service/advisory affiliation with Google Cloud).
- **Forthcoming book:** *Scaling Security: The 7 Pillars of Elite Cybersecurity Programs* (IT Revolution Press, scheduled Feb 23, 2027, 400 pp, ISBN 9781966280354).

## 2. The 5 Risk Capitalist Filters (Foundational Lens)

1. **Economic Filter (Supply, Demand, & Incentives):** Failures are usually rational responses to incentives, not carelessness. Ask what rewarded skipping the control (speed, uptime bonus, margin). Balance security supply against business demand; make the secure path the lowest-friction option.
2. **Physics Filter (Entropy & Complexity):** Unattended systems decay. Adding point tools increases interface friction and total complexity, often lowering net defensibility. Treat legacy-meets-cloud transitions as an "Uncanny Valley" where old vulnerabilities meet internet reachability.
3. **Organizational Behavior Filter (Thermocline of Truth):** Middle layers unintentionally filter out bad news to protect comfort or avoid friction. Measure velocity of "Red" escalation rather than volume of "Green" metrics. Use time-boxed Safe Harbor amnesty to surface hidden shortcuts (e.g., undocumented vendor access, shared credentials) before enforcement.
4. **Boardroom Translator (Risk vs. Agility):** Translate technical issues into capital at risk, operational continuity, regulatory exposure, and customer trust. Seek a calibrated "Pass" against tolerance rather than blanket "A+" perfection. Frame controls as brakes that enable higher safe speed.
5. **Stoic Resilience Filter (Assume Failure):** Fortress-only thinking fails on first contact. Design for biological immune-system response: contain, degrade gracefully, recover, and preserve **manual fallback** when automation or HMIs lie.

## 3. Scaling Security: The 7 Pillars (Nov-Dec 2026 Series)

Premise: Security teams know how to secure isolated systems; real programs fail because **complexity compounds exponentially**, systems are interdependent, **simplicity alone cannot wish scale complexity away** (abstract it behind clean interfaces/services instead), and **risks are interdependent** (security controls can hurt reliability or privacy). Shift from artisanal heroics to industrial-grade execution.

- **Pillar 1 - Set Broad Goals (Leading vs. Lagging Indicators):** Lagging indicators record past success/failure and are hard to steer directly. Leading indicators measure controllable causal levers. Pursue broad business goals (e.g., declarative "cattle, not pets" infrastructure) that produce massive security improvements as side effects.
- **Pillar 2 - Modernize for Defensibility (Built In, Not Bolted On):** Shift authn, authz, containment, and exploit interdiction into shared platforms. Enforce continuous control monitoring and validation. Layered defenses that do not share the same failure mode buy time so teams do not push hasty, reliability-breaking patches. Human error is *something to be explained*, not an explanation.
- **Pillar 3 - Prioritize the High-Impact 20% (Pareto Big Bets):** Pair iterative hygiene with a small set of transformational bets delivering ~80% of risk reduction (privilege management, software security, operational resilience).
- **Pillar 4 - Amplify Your People (Organizing for Scale):** Apply the **Rule of Thirds** balancing technical specialists, risk managers, and operational experts. Combat burnout and build CISO "factories" that systematically produce versatile leaders.
- **Pillar 5 - Dynamic Resilience / Minimum Viable Delivery:** *(Note: exact published pillar title heading was not exposed in Dec 2026 search snippets; cite descriptively without inventing a title.)* Shifts conventional static continuity planning by reframing resilience as dynamic capabilities centered on the organization's **minimum viable delivery**.
- **Pillar 6 - Harness Economics (Run Security Like a Business):** Win durable business sponsorship through **adjacent benefits** where security work simultaneously improves operations, customer experience, and unit costs.
- **Pillar 7 - Speed as Strategy (Closing the OODA Gap):** Speed matters from board decision-making down to tactical threat detection. Distinguish **Strategy** (hard choices about winning) from **Planning** (budget/project lists) and build self-reinforcing flywheels.

## 4. 2026 AI-Era Additions

### Autonomic Defense (Sep 2026)

- **Automation vs. Autonomy vs. Autonomic:**
  - *Automation:* Deterministic rules (e.g., static SOAR playbook). Fast, brittle against novelty.
  - *Autonomy:* Agency that reasons under uncertainty and adapts to unstructured situations.
  - *Autonomic:* Self-managing control systems running a **MAPE-K loop** (Monitor, Analyze, Plan, Execute, shared Knowledge).
- **Ashby's Law (Requisite Variety):** Only variety can absorb variety. Machine-speed AI offense exploring many exploit paths outmatches static playbooks.
- **Human-on-the-Loop:** Shift staff from manual alert triage to setting risk tolerances, acceptable boundaries, and verification tests.
- **Practical Patterns:** Self-proving fixes (re-attack to validate), time-boxed drift baselines with expiry and compensating controls, automated credential rotation with per-consumer rollback, and dynamic vendor-privilege narrowing when third-party posture degrades.

### AI & Workforce Development: Pyramid to Diamond (Oct 2026)

- AI shrinks the entry-level base, shifting organizations from **pyramids** to **diamonds** (proportionally larger middle).
- **Competence Debt:** Removing junior "grind" breaks the apprenticeship loop that creates senior judgment and taste. Mid-level cognitive load spikes because reviewers must catch confident, subtle AI errors (automation bias).

### CISO Ideal Management Tool Tests (Oct 2026)

Treat a CISO platform as an **orchestrator and context-graph federator**, not legacy GRC with "AI sprinkled on top." Four benchmark questions:

1. Given an extra fixed budget (e.g., $250k), where does it yield the largest risk reduction?
2. What are the top 5 most exposed business processes (security + reliability) and the top 3 immediate actions for each?
3. Which currently accepted risks need urgent revisiting given (a) a competitor incident, (b) an imminent legal/regulatory change, or (c) a cheaper control set?
4. Who/what are the **100 humans and 100 agents** whose compromise or error carries the highest blast radius across extended privilege graphs?

### The Vulnpocalypse & End-to-End Vulnerability Operations (Oct 2026)

- AI discovery tools create a massive triage wave ("deep clean" phase, h/t Heather Adkins).
- Actual risk depends on industrialized attacker monetization of reachable, exploitable paths, not raw CVE count.
- Four mitigation stages: (1) Discovery -> (2) Fix development -> (3) Policy intent (compensating controls) -> (4) **Field deployment** (fat-tailed friction: recertification, dependencies, edge/intermittent connectivity, firmware). Move from vulnerability management to **vulnerability operations**.

## 5. Governance, Boardroom & Communication Frameworks

### 6 Essential Board Oversight Questions

1. What are our most important assets and business services?
2. What risks do they face and what controls mitigate those risks?
3. Are those controls continuously measured as operating within expectations?
4. What residual risks remain and who, at what level, decided they are acceptable?
5. Do those risks correspond to the goals of the organization (calculated risk-taking)?
6. How frequently is all of this reassessed and what triggers (other than time) cause reassessment?

### Tiered Risk Appetite & Tolerance Cascade

Replace vague standalone statements with connected tiers plus a continuous feedback loop:

- **Tier 1 (Enterprise Risk Appetite):** Strategic willingness to take risk for value; long-term boundaries.
- **Tier 2 (Business Unit Appetite & Tolerance):** Translates enterprise direction into BU operational limits.
- **Tier 3 (Product/Service Tolerances & KRIs):** Granular daily limits and continuous telemetry feeding back up to recalibrate Tiers 1-2.

### Avoiding the Cassandra Trap (Board Influence)

1. **Price the solution, stop admiring the problem:** Capital at risk vs. capital required to mitigate.
2. **Peter Sandman: `Risk = Hazard + Outrage`:**
   - *High Hazard / High Outrage* (e.g., Log4j): Outrage fuels rapid action (aligned).
   - *High Hazard / Low Outrage* (e.g., BEC, ransomware treated as cost of doing business): Raise executive awareness to match hazard.
   - *Low-Medium Hazard / High Outrage* (media panic): Calm outrage to prevent resource misallocation.
   - *High Hazard / Negative Outrage* (user friction from MFA): Reduce friction via UX and clear rationale.
3. **"Yes, if..." optionality:** Offer explicit speed vs. residual-risk trade-offs instead of binary blocking.
4. **Respect business risk appetite:** A CISO who cannot accept an informed Board risk acceptance is a risk avoider, not a risk manager.
5. **Build peacetime credibility:** Report adjacent wins and friction reduction before asking for crisis budgets.
6. **Teach meta-questions:** Help directors govern management effectively rather than defending raw data dumps.

## 6. Operational, Architecture & Domain Playbooks

### CIO/CTO Operating Model Patterns

- **Oxygen Mask First:** Establish secure platform defaults before scaling velocity.
- **Total Technology Risk Exposure:** Use common controls to cut cyber, software-error, uptime, capacity, and compliance risks together.
- **Architectural Intercepts:** Map security gates onto the 6-24 month IT/business roadmap ahead of crisis.
- **Control Optimization Loop:** Optimize existing controls for lower cost, better UX, and faster dev speed, not just audit findings.
- **Paved Road vs. Obstacle Course:** Give builders secure rails/APIs instead of relying on manual review gates.
- **Legacy Management Portfolio:** Classify as *Invest* (modern), *Maintain* (critical legacy funded via explicit preventative maintenance tax), or *Deprecate* (stagnant systems on a retirement countdown).

### Speed & Scale Convergence

- When exploit weaponization outpaces patching, linear defense hits an asymptote.
- Pair **Velocity Defense** (virtual patching/WAF/RASP, immutable infra), **Capacity Defense** (anycast dispersion, upstream filtering, static-first graceful degradation), and **Automated/Autonomic Response**.
- Replace vanity `MTTR` with **Exposure Hours relative to active threat activity** (patching in 72h when exploitation started at hour 24 = 48+ exposure hours, a failure to contain).

### OT / Industrial Security Adaptations

- Physical safety and availability drive Plant Manager bonuses; sell **Reliability Engineering / Digital Safety & Resilience**, not "data confidentiality."
- Discard the "air gap" myth; manage legacy unpatchable PLCs/HMIs with microsegmentation and strict ingress/egress controls.
- Run a **90-day Safe Harbor** inventory to surface shared passwords and undocumented vendor remote access.
- Do not scan fragile OT assets blindly; test **human response** via OT tabletops (e.g., lying HMI) and verify **manual fallback** competence.

### Agentic Services & Audit/Vendor Due Diligence

When professional services firms deploy large AI agent fleets, they shift from people businesses to **platform/software dependencies**:

- Audit the "code that audits you": SDLC/change logs vs. End-User Computing.
- Demand kill-switch protocols, rollback timing, and verifiable RAG citation lineage.
- Scrutinize the **Incentive Reversal**: hourly billing rewarded thoroughness; outcome-based pricing rewards margin and shortcutting verification. Demand either fee reduction or expanded sample coverage (e.g., 100% testing).
- Watch cultural shift (skeptical auditors vs. fast-shipping technologists) and contract clauses distinguishing negligence from strict liability for AI hallucinations.
