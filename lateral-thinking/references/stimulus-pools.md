# Orthogonal Stimulus Pools

Use these pools during Phase 3 to break pseudo-randomness and force genuine structural collisions across non-adjacent domains.

## Deterministic Selection Rule (Default When `--seed` Is Not Given)

Pick the **first meaningful noun or verb** in the user's challenge (lowercased, ignoring articles and stop words such as `the`, `a`, `how`, `make`, `improve`, `il`, `la`, `come`). Use the first letter's position (`A=1` through `Z=26`) to compute the starting pool:

- `start_pool = ((letter_position - 1) mod 12) + 1`
- For **5 ideas** (`--full` / `--po-only`), select pools in stride `+2` wrapping `1..12` (so no two adjacent pools are picked consecutively): `start_pool`, `+2`, `+4`, `+6`, `+8`. If generating a **6th idea**, add `+10`.
- For **3 ideas** (`--quick`), use `start_pool`, `+4`, `+8`.
- **Anti-affinity override:** If a selected pool is literally the same industry as the user's challenge (for example, Pool 08 Insurance for an insurance pricing prompt), shift that slot forward by `+1`.

Within each selected pool, choose **one concrete mechanism** (not the whole domain vibe) and collide its causal logic with the target challenge.

## Banned Over-Trained Clichés

Do NOT draw from these domains or metaphors unless the user explicitly passes them via `--seed`:

- Ant colonies / beehives / swarm intelligence (unless using a specific, obscure biomechanical rule from Pool 09 that goes past generic "self-organization")
- Jazz bands / jam sessions / symphony orchestras
- Mycelial networks / forest wood-wide webs
- Human immune system analogies ("antibodies for X")
- Chess matches / grandmasters looking 10 moves ahead
- Generic "Swiss watch precision" (allowed only if invoking a named mechanical part like a tourbillon or deadbeat escapement)

## The 12 Orthogonal Pools

### Pool 01: Maritime Salvage & Drydocking

- **Bulkhead compartmentalization:** Sacrificing one flooded chamber to save the hull.
- **Refloating with caissons/pontoons:** Lifting weight gradually using displaced volume instead of brute-force cranes.
- **Ballast trimming:** Shifting useless dead weight deliberately to keep an asymmetric load level.
- **Draft & tide windows:** Waiting for environmental cycles to do vertical lifting for free.
- **Triage cutting:** Severing tangled superstructure to free a salvageable core.

### Pool 02: Stage Magic & Misdirection

- **Forced choice (equivocation):** Designing every visible path so the participant drives the movement while hitting the same structural outcome.
- **Pre-show setup:** Doing 90% of the work outside the perceived timeline before the curtain rises.
- **Attention framing:** Guiding focus away from the mechanical transfer using a larger simultaneous gesture.
- **False transfer:** Showing a container holding the object when the transition already occurred invisibly.
- **One-ahead principle:** Staying permanently one step behind real-time perception to absorb errors.

### Pool 03: Municipal Waste & Sanitation Logistics

- **Source separation:** Shifting sorting labor upstream to the creator before streams mix and contaminate.
- **Transfer stations:** Aggregating low-density pickups into compact bulk runs only after threshold mass.
- **Hazardous quarantine streams:** Isolating 1% toxic units so they never spoil 99% recoverable volume.
- **Tipping-fee inversion:** Charging based on what cannot be reused rather than total volume.
- **Route asymmetry:** Designing collection loops where empty-leg friction is minimized via gravity or one-way streets.

### Pool 04: Liturgical Ritual & Monastic Architecture

- **Call-and-response cadence:** Forcing active synchronization at fixed beats rather than passive consumption.
- **Threshold decompression:** Using physical corridors or silence barriers to reset mindset before entering the core space.
- **Immutable liturgy:** Keeping core sequence rigid while swapping seasonal commentary around it.
- **Cloister acoustic isolation:** Blocking outward distraction while leaving vertical light open.
- **Visible vow / public commitment:** Making entry deliberately costly to filter casual tourists out early.

### Pool 05: Evolutionary Parasitology & Symbiosis

- **Host-behavior steering:** Letting a larger system carry transportation and distribution costs without building them.
- **Obligate co-dependence:** Splitting two vital functions across separate organisms so neither can defect alone.
- **Dormant encystment:** Shrinking to near-zero metabolism during hostile windows until trigger conditions return.
- **Chemical camouflage:** Speaking the host's native protocol signature so defense layers stay calm.
- **Hyper-parasitism:** Exploiting the competitor's own feeder layer rather than attacking the apex target directly.

### Pool 06: Acoustic Engineering & Concert Halls

- **Anechoic absorption:** Killing reflections completely so only the direct primary signal remains audible.
- **Bass trapping in corners:** Targeting standing-wave build-up specifically where boundaries amplify energy.
- **Helmholtz resonance tuning:** Using a narrow tuned cavity to cancel one exact destructive frequency without blocking others.
- **Diffuser scattering:** Breaking harsh flat echoes into even micro-reflections instead of absorbing them dead.
- **Phase cancellation:** Injecting an inverted duplicate wave to neutralize noise cleanly.

### Pool 07: Fixed-Interval Railway Timetabling

- **Clock-face scheduling (Taktfahrplan):** Forcing every feeder line to meet at one shared node minute so transfers work without tracking delays individually.
- **Slack buffers at junctions:** Concentrating recovery padding at fragile handoffs rather than spreading it thinly everywhere.
- **Passing loops:** Allowing fast express traffic to leapfrog slow cargo without expanding the full corridor width.
- **Single-track token block:** Enforcing physical mutual exclusion so two actors cannot claim the same scarce resource simultaneously.
- **Coupling / decoupling mid-route:** Running merged capacity on crowded trunks and splitting into nimble units for branches.

### Pool 08: Actuarial Underwriting & Reinsurance

- **Deductible alignment:** Making the counterparty absorb the first painful slice to eliminate reckless behavior and small-claim noise.
- **Parametric payout triggers:** Paying automatically when an external sensor crosses a threshold, skipping subjective claims inspection.
- **Excess-of-loss layering:** Stacking cheap protection only above catastrophic tails while self-funding routine variance.
- **Subrogation recovery:** Paying the victim rapidly upfront while silently reclaiming costs from the true root-cause party afterward.
- **Moral-hazard pricing:** Charging less for transparent telemetry rather than promises or past history.

### Pool 09: Apiculture & Thermal Hive Management

- **Sacrificial drone comb:** Providing an attractive decoy zone to concentrate pests in one removable frame.
- **Propolis sealing:** Automatically walling off foreign debris that is too heavy to drag outside.
- **Ventilation fanning chains:** Lining up tiny actors in series to create directional airflow where no single pump exists.
- **Robbing-screen baffles:** Adding deceptive entry paths that insiders navigate automatically while outsiders collide with the glass.
- **Swarm splitting:** Deliberately dividing an overgrown unit before crowding triggers uncontrolled collapse.

### Pool 10: Theatrical Improvisation & Ensemble Craft

- **Yes-and constraint inheritance:** Accepting every inconvenient prior move as fixed canon and adding one forward shift.
- **Status transactions:** Deliberately playing low status to make the counterparty reveal information or take ownership.
- **Callback economy:** Reusing an earlier forgotten detail later so perceived richness rises at zero new inventory cost.
- **Offer-vs-ask discipline:** Replacing dead-end questions with concrete starter propositions that force faster reaction.
- **Reincorporation under deadline:** Closing loose threads solely by tying unrelated active pieces together.

### Pool 11: Forensic Archaeology & Stratigraphy

- **Matrix excavation:** Removing surrounding low-value context carefully without touching the fragile core artifact.
- **Reverse chronology reading:** Interpreting surface layers first to reconstruct the sequence of events buried beneath.
- **Residue & trace proxy:** Measuring secondary chemical footprints when the primary actor vanished long ago.
- **Context grid locking:** Recording exact coordinates before moving any fragment so downstream meaning stays auditable.
- **Destructive-sampling restraint:** Intentionally leaving half the site untouched for future methods stronger than today's.

### Pool 12: Mechanical Horology & Precision Escapements

- **Deadbeat escapement:** Blocking recoil completely so forward ticks never push backward into stored power.
- **Fusee constant-force taper:** Using variable geometry to flatten declining drive energy into uniform steady output.
- **Bimetallic temperature compensation:** Pairing two opposing drift materials so thermal expansion cancels itself out passively.
- **Jewel-bearing friction isolation:** Limiting hard contact solely to microscopic replaceable wear points.
- **Power-reserve complication:** Surfacing remaining tension continuously long before the mechanism stops dead.
