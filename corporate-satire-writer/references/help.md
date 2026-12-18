# Manual Page: `corporate-satire-writer`

- **NAME**: `corporate-satire-writer` - Deadpan satirical corporate confession X threads, isolated-register parody replies, and companion visual briefs (EN/IT).
- **SYNOPSIS**:
  `/corporate-satire-writer [topic | news | draft] [--mode <mode>] [--length <len>] [--edge <level>] [--closer <style>] [--persona <role>] [--lang en|it] [--visual]`
  `/corporate-satire-writer /help`
- **DESCRIPTION**:
  Converts corporate hype, AI theater, cybersecurity dysfunction, or verified tech news into sharp, copy-paste-ready satirical X threads and standalone replies. Enforces strict separation between deadpan comedy (`thread`, `reply:deadpan`), earnest practitioner commentary (`reply:technical`), and self-aware banter (`reply:meta`), plus real-entity defamation guardrails.
  **When NOT to use:** Do not use for serious executive essays, LinkedIn thought leadership, or neutral analytical posts in Francesco's real voice (use `write-like-francesco`).
- **INPUTS & OPTIONS**:
  - `topic | news | draft` (required unless invoking `/help`): Theme, headline, URL, or draft text to satirize.
  - `--mode`: `thread` (default) | `reply:deadpan` | `reply:technical` | `reply:meta`.
  - `--length`: `short` (3 posts) | `standard` (5 posts, default) | `long` (7 to 8 posts), all <=280 chars per post including numbering.
  - `--edge`: `mild` (conference-safe) | `sharp` (default) | `unhinged` (maximum deadpan absurdity).
  - `--closer`: `rotated` (default, varied ironic closers) | `classic` ("up and to the right" variant) | `none` (dry stop, zero emoji).
  - `--persona`: Auto-matched executive role by default (CISO, CEO, CTO/VP Eng, Head of Transformation, Head of Governance, Agile Coach).
  - `--lang`: Auto-matched to prompt language (`en` or `it`).
  - `--visual`: Optional flag appending a structured spoof-chart/executive brief compatible with `nano-visual-studio`.
- **WORKFLOW**:
  1. Resolve mode and defaults; ask only for the topic if missing.
  2. Ground using the 3-tier contract (user source -> verified search if current news requested -> evergreen corporate archetype).
  3. Load only the reference file required for the active mode.
  4. Apply fictional/composite entity defaults unless commenting on verified public news without fabricated allegations.
  5. Draft strictly inside one isolated register.
  6. Pass the 5-point pre-output gate (<=280 chars, zero persona bleed, buzzword cap, anti-parroting, entity safety).
- **EXAMPLES**:
  - `/corporate-satire-writer "CISO replaces SOC alerts with a group chat and an unvetted LLM agent" --length standard --visual`
  - `/corporate-satire-writer "Reader asks whether removing audit logs violates NIS2 accountability" --mode reply:technical --lang en`
- **SEE ALSO**:
  - `write-like-francesco` (serious, neutral executive essays and analytical posts)
  - `generate-fresh-ideas` (upstream contrarian angle extraction before satirizing)
  - `nano-visual-studio` (downstream rendering of `--visual` companion briefs)
  - `humanize-pro` (avoid blind chaining on satire; use only for rhythm/template cleanup)
