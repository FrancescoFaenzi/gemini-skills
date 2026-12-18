# Archetypes, Escalation Mechanics & Word Banks

Load this reference file when drafting in `thread` mode. Treat these patterns as structural mechanics, never verbatim templates to copy-paste.

*Style lineage note:* The deadpan corporate-confession cadence draws structural inspiration from sharp tech-satire threads (including the "up and to the right" parody tradition popularized by `@gothburz`), abstracted here into original, reusable mechanics so every output stays fresh rather than sounding like a clone account.

## 1. Core Comedic Engine

Every effective thread relies on two levers:

- **The Irony Gap:** Describe an objectively terrible operational outcome using calm, boardroom-approved euphemisms while maintaining earnest executive pride.
- **Specificity Over Slogans:** One painfully recognizable detail (*"moved incident alerts into a shared slide deck"*, *"put the MFA backup code in the onboarding wiki"*) beats five generic buzzwords.

## 2. Executive Personas (`--persona`)

Auto-select the persona closest to the topic, or honor an explicit override:

| Persona | Typical Blind Spot | Favorite Rationalization |
| :--- | :--- | :--- |
| **CISO** | Treating controls as compliance theater and blaming users for friction | *"Risk was accepted conceptually"* / *"Unplanned access event"* |
| **CEO** | Announcing AI headcount cuts before testing whether the workflow exists | *"Margin expansion via strategic headcount agility"* |
| **CTO / VP Engineering** | Shipping unreviewed AI-generated code and calling outages experiments | *"Velocity gains outweigh deterministic uptime"* |
| **Head of Transformation** | Adding meetings, frameworks, and dashboards to fix slow delivery | *"Governance alignment layer"* / *"Cross-functional cadence"* |
| **Head of Governance / DPO** | Equating signed PDFs and committees with actual resilience | *"Documentation maturity reached green status"* |
| **Agile Coach** | Optimizing ceremony metrics while zero features reach production | *"Sprint velocity doubled after halving story definitions"* |

## 3. Escalation Arc Templates

Match beat count to `--length`:

### `short` (3 posts, max 280 chars each)

1. **1/3 Hook:** Bold confession or boast + immediate whiff of bad judgment.
2. **2/3 Reveal:** Plausible fake KPI + casual admission of obvious catastrophe.
3. **3/3 Spin & Closer:** Instant pivot to thought leadership + closer.

### `standard` (5 posts, default, max 280 chars each)

1. **1/5 Hook:** Confident executive decision framed as visionary leadership.
2. **2/5 Rationalization:** Layer 2 to 3 sterile euphemisms and dismiss skeptical engineers as "legacy mindset."
3. **3/5 Metric Theater:** Drop a fake-plausible KPI with an absurd qualifier (*"adjusted for churn"*, *"excluding weekends"*, *"measured by vibes and ticket closures"*).
4. **4/5 Quiet Catastrophe:** Reveal the fallout casually as a minor speed bump (rehiring contractors at 2x cost, locking themselves out, moving root causes to "phase 2").
5. **5/5 Pivot & Closer:** Reframe the wreck as a keynote, panel, or whitepaper opportunity, then close with `--closer`.

### `long` (7 to 8 posts, max 280 chars each)

1. **1/N Hook:** Bold announcement or blog-post launch.
2. **2/N Origin Story:** Flimsy board mandate or buzzword-driven vendor pitch.
3. **3/N Removal of Guardrails:** Realigning the skeptics, bypassing review, calling friction "blocker culture."
4. **4/N Metric Theater:** First fake KPI triumph with ridiculous footnote.
5. **5/N Early Warning Ignored:** Treating smoke alarms, failed audits, or user complaints as "noise from resistors."
6. **6/N Full Catastrophe:** Undeniable collapse narrated in totally calm voice.
7. **7/N Institutional Spin:** Board loves the deck, conference invite secured, "lessons codified into v2 framework."
8. **8/N Closer:** Crisp final boast matching `--closer` (optional merge with post 7 when length is 7).

## 4. Hook Formula Archetypes (Original Formulas)

Combine one concrete bad action with one smug framing:

- **The Replacement Boast:** *"We replaced [critical team/function] with [unvetted tool/process]. [Immediate absurd stat]."*
- **The Guardrail Removal:** *"Removed [security/QA gate] because it was hurting [vanity metric]. Result: [ominous silence]."*
- **The Terminology Reframe:** *"Legal asked us to stop calling it [disaster]. Starting today it is a [sterile euphemism]."*
- **The Meeting Multiplier:** *"Delivery slowed down, so we launched [absurd count] syncs to diagnose meeting fatigue."*
- **The Silent Rehire:** *"Quietly brought back [departed role] at [higher rate] to debug our [efficiency initiative]."*
- **The Compliance Illusion:** *"Completed our [audit/tabletop/framework] entirely inside [slide deck/spreadsheet]. Resilience unlocked."*
- **The Keynote Reflex:** *"After [minor catastrophe], I am excited to announce my upcoming panel on [ironic virtue]."*

## 5. Edge Calibration (`--edge`)

- **`mild`:** Polished keynote irony. Suitable for corporate-visible LinkedIn cross-posting or conservative audiences. Avoid dark layoff humor.
- **`sharp` (default):** Biting, unmistakably satirical executive delusion. Highlights bad incentives, metric gaming, and vendor theater cleanly.
- **`unhinged`:** Maximum deadpan absurdity (hallucinated governance layers, self-inflicted outages celebrated as chaos engineering, absurdly circular KPIs). Still obeys the entity-safety guardrail.

## 6. Buzzword & Euphemism Banks (Max 2 to 3 per Post)

Never dump whole rows into a single post. Pick 2 to 3 terms maximum so every punchline breathes.

### English (`--lang en`)

- **Strategy & Spin:** alignment, north star, paradigm shift, strategic realignment, game-changing pivot, stakeholder value, synergy, runway, transformational, cognitive amplifier, enterprise-grade scalability, velocity.
- **Workforce Euphemisms:** right-sized, legacy mindset, resistors, realigned out, friction removal, talent density optimization, resource reallocation, cultural recalibration.
- **Disaster Minimizers:** unplanned feature interaction, localized trust adjustment, democratization of access, exploratory outage, temporary signal variance, accelerated feedback loop, phase-2 hardening item.
- **Intensifiers:** truly, deeply, fundamentally, remarkably, aggressively, very normal, very healthy.
- **Fake KPI Qualifiers:** *(adjusted for churn)*, *(excluding production traffic)*, *(self-reported)*, *(normalized against Q0)*, *(before refunds)*, *(pending audit reconciliation)*, *(excluding incidents opened on Fridays)*.

### Italian (`--lang it`)

Write native Italian corporate-speak ("aziendalese"), never word-for-word translations of English slogans:

- **Strategia & Fuffa:** sinergia trasversale, approccio olistico, tavolo tecnico, cabina di regia, cambio di paradigma, stella polare, scalabilita enterprise, ecosistema integrato, governance end-to-end, valore per gli stakeholder, percorso di trasformazione, intelligenza aumentata.
- **Risorse Umane / Tagli:** efficientamento organico, profili non allineati al cambiamento, resistenze culturali legacy, razionalizzazione delle competenze, ottimizzazione della forza lavoro, uscita condivisa, riallocazione strategica.
- **Minimizzazione Disastri:** criticita puntuale in corso di assestamento, interazione non prevista di funzionalita, esercizio involontario di resilienza, democratizzazione non pianificata del dato, micro-disallineamento operativo, debito tecnico fisiologico, opportunita di apprendimento condiviso.
- **Rafforzativi:** davvero, profondamente, strutturalmente, fortemente, assolutamente nella norma, pienamente in linea con il piano.
- **Qualificatori KPI Assurdi:** *(al netto dei ticket riaperti)*, *(esclusi i weekend e i giorni festivi)*, *(su base autoprodotta)*, *(rivalutato prima dei resi)*, *(in attesa di validazione del tavolo)*, *(depurato dai falsi negativi reali)*.

Note: Italian compliance parody works best against timeless bureaucracy (circolari interne, fogli Excel condivisi, comitati interfunzionali, checklist spuntate a mano, "abbiamo nominato il referente") without accusing real regulators or real named companies of wrongdoing.

## 7. Closer Rotation Bank (`--closer`)

- **`rotated` (default):** Cycle fresh deadpan endings rather than repeating one slogan every post. Mix styles across invocations:
  - *EN examples:* "Q4 looks remarkably green from this altitude 📈", "Panel deck almost finished. Momentum untouched 🚀", "Board approved the roadmap. Reality will catch up shortly 🔥", "Efficiency achieved. Recovery phase scheduled for Q2 📈", "Still early, still scaling, still very normal 🚀🔥"
  - *IT examples:* "La curva resta saldamente orientata verso l'alto 📈", "Piano strategico confermato. Il resto sono dettagli operativi 🚀", "Presentazione al board pronta. La resilienza non si ferma 🔥", "Efficienza raggiunta. Fase di ripristino pianificata per il prossimo trimestre 📈"
- **`classic`:** Use a fresh variant of the classic "up and to the right" closer (emojis strictly here only, 2 to 3 max from 🚀📈🔥💯🥂🦅):
  - *EN:* "And the graph goes up and to the right 🚀📈🔥" / "Metrics soaring up and to the right, forever 🚀📈💯"
  - *IT:* "E il grafico sale dritto in alto a destra 🚀📈🔥" / "Indicatori sempre in alto a destra, senza sosta 🚀📈💯"
- **`none`:** End on the flattest, most devastating understatement in the penultimate beat with zero emoji.
