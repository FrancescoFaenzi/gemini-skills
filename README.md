# Gemini Custom Skills

A curated library of modular custom skills for **Google Gemini** and **Google Antigravity**, covering adversarial multi-expert reasoning, cybersecurity architecture, incident post-mortems, forensic auditing, game theory, systems thinking, visual workflows, and session control.

## Repository Structure

```text
gemini-skills/
├── .github/workflows/validate-skills.yml # Automated frontmatter, denylist & secret checks
├── LICENSE # MIT License
├── README.md # Auto-maintained skills catalog
└── <skill-name>/
    ├── SKILL.md # YAML frontmatter + execution instructions
    ├── references/ # Optional rubrics, schemas, taxonomies
    └── assets/ # Optional visual guides or templates
```

## Quick Usage

- **Invoke a skill:** Call by slash trigger (e.g., `/super-conclave <topic>`, `/red-team <proposal>`) or natural language.
- **Built-in Man Page (`/help`):** Append `/help` to any supported skill (e.g., `/super-conclave /help`, `/find /help`, `/deep-truth /help`) to print a structured Unix-style reference card without executing the workflow.

## Published Skills Catalog (48)

| Skill Name | Slash Trigger(s) | Category | Summary |
| :--- | :--- | :--- | :--- |
| `btw` | `/btw` | Session Control | Answers quick side questions without derailing the active task. |
| `chat-grep` | `/find` | Session Control | Semantic and exact search across active chat history. |
| `chat-prompts-decisions` | `/transcript`, `/history` | Session Control | Chronological log of session prompts and decisions. |
| `clean-state` | `/new`, `/clear`, `/clean-state` | Session Control | Closes the current task and initializes a clean workspace barrier. |
| `committee` | `/committee` | Strategy & Panels | Convenes a 4-role virtual committee before issuing a verdict. |
| `context-audit-trail` | `/context`, `/status`, `/audit` | Session Control | Audits active assumptions, ingested context, blockers, and scope creep. |
| `corporate-satire-writer` | `/corporate-satire-writer` | Content & Voice | Deadpan satirical corporate confession X threads, isolated-register replies, and visual briefs. |
| `cybersecurity-problem` | `/cybersecurity-problem` | Cybersecurity | Diagnoses IT/OT/regulatory security problems with trade-off roadmaps. |
| `data-to-story` | `/data-to-story` | Analysis & Data | Uncovers ranked anomalies, deep-dive narrative, and charts from tabular data. |
| `debuzz-optimized` | `/debuzz-optimized` | Content & Voice | Strips corporate buzzwords, vendor hype, and euphemisms into flat declarative plain language across colleague, manager, and director tiers. |
| `deep-truth-audit` | `/deep-truth` | Forensic Audit | 8-step epistemic, incentive, steel-man, and Bayesian truth audit. |
| `diff` | `/diff` | Session Control | Semantic delta (`Added`, `Removed`, `Modified`) between artifact versions. |
| `diorama-giant-hand-v2` | `/diorama-giant-hand-v2` | Media Generation | Interactive 4-beat 9:16 miniature diorama video prompt compiler. |
| `doctor` | `/doctor` | Session Control | Diagnoses prompt/code ambiguities, missing variables, and contradictions. |
| `dream-consolidate` | `/dream`, `/flush` | Session Control | Deduplicates session knowledge, design patterns, rules, and open threads. |
| `fact-check` | `/fact-check` | Forensic Audit | Primary-source verification of claims, tickers, filings, documents, and media with SIFT provenance, evidence trails, and opt-in editorial protocols. |
| `focus-my-energy` | `/focus-my-energy` | Productivity | Matches tasks to cognitive energy level and chronotype rhythms. |
| `forced-cot` | `/force-cot`, `/effort` | Session Control | Enforces a visible 4-phase `<thinking>` chain before output. |
| `game-theory-strategist` | `/game-theory-strategist` | Strategy & Panels | Payoff matrices, move trees, equilibria, screening menus, and mechanisms. |
| `generate-fresh-ideas` | `/generate-fresh-ideas` | Content & Voice | Remixes source content through 5 distinct creative lenses. |
| `get-more-perspectives` | `/get-more-perspectives` | Strategy & Panels | 5-advisor panel review with consensus vote and fault lines. |
| `goal` | `/goal` | Productivity | Tracks complex objectives with a Definition of Done progress bar. |
| `humanize-pro` | `/humanize-pro` | Content & Voice | Two-pass Diagnosis/Reconstruction pipeline with 4 numeric quality gates. |
| `image-style-apply` | `/image-style-apply` | Media Generation | Compiles Style DNA JSON + subject into high-fidelity image prompts. |
| `image-style-extract` | `/image-style-extract` | Media Generation | Extracts content-agnostic Style DNA JSON from reference images. |
| `incident-analysis-start` | `/incident-analysis-start` | Cybersecurity | Structured cyber/BCP post-mortem dossier with regulatory clocks. |
| `knowledge-graph` | `/knowledge-graph`, `/kg` | Analysis & Data | 4-layer causal distillation packaged as an interactive Graphviz HTML viewer. |
| `lateral-thinking` | `/lateral-thinking` | Strategy & Panels | Edward de Bono provocations (Po), cross-domain synthesis, and reframing. |
| `match-my-writing-style` | `/match-my-writing-style` | Content & Voice | Builds and applies a persistent Voice Card across writing channels. |
| `minimal` | `/minimal` | Session Control | Switches output to ultra-dense tables, code, and bullets. |
| `minimal-no` | `/minimal-no` | Session Control | Restores natural, conversational, explanatory prose. |
| `multi-audience-summarizer` | `/multi-audience-summarizer` | Content & Voice | Repurposes source material into up to 6 stakeholder deliverables. |
| `nano-visual-studio` | `/nano-visual-studio` | Media Generation | Single-frame diagrams, infographics, 2x2 matrices, and chart restoration. |
| `ooda-loop-start` | `/ooda-loop-start` | Strategy & Panels | Rapid Observe-Orient-Decide-Act cycles for fast-moving environments. |
| `plan-mode` | `/plan` | Session Control | Clarifies scope and outputs a 4-pillar blueprint before execution. |
| `plan-no` | `/plan-no`, `/auto` | Session Control | Zero-shot implementation declaring proactive assumptions upfront. |
| `prep-for-meetings` | `/prep-for-meetings` | Productivity | Builds a meeting TL;DR brief and 30-second glance card from context. |
| `red-team` | `/critic`, `/red-team` | Strategy & Panels | Technical, logical, scalability, and compliance Red Team critique. |
| `rollback-state` | `/rewind`, `/undo`, `/rollback` | Session Control | Reverts conversation state to the last valid checkpoint. |
| `shape-text-sketch` | `/shape-text-sketch` | Media Generation | Calligram sketch generator constructing creatures from letterforms. |
| `soc-playbook` | `/soc-playbook` | Cybersecurity | Live SOC alert triage, NIST SP 800-61 Rev. 3 scenario playbook authoring, and auditing with EU/Italy notification clocks. |
| `state-checkpoint` | `/checkpoint`, `/compact` | Session Control | High-density 4-section context payload for resuming in a new chat. |
| `storyboard-modern-corp` | `/storyboard-modern-corp` | Media Generation | 6-panel flat-vector corporate storyboard illustration generator. |
| `super-analyst` | `/super-analyst` | Analysis & Data | 9-section strategic, financial, contrarian, and multi-horizon analysis. |
| `super-conclave` | `/super-conclave` | Strategy & Panels | Silent adversarial multi-expert conclave with Reasoning Audit Trail. |
| `systems-thinking` | `/systems-thinking` | Analysis & Data | 17-rule stock-and-flow and feedback-loop root-cause diagnosis. |
| `venables-lens` | `/venables-lens` | Strategy & Panels | Risk Capitalist CISO lens for critiques, board briefs, vendor interrogation, and essays. |
| `write-like-francesco` | `/write-like-francesco` | Content & Voice | Authoritative executive cybersecurity, resiliency, and AI risk writing. |

*(Rows are synchronized dynamically to reflect only currently published skills.)*
