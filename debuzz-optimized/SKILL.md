---
name: debuzz-optimized
description: "Strip corporate buzzwords, vendor hype, dramatization, and rhetorical filler from text, rewriting it into flat, declarative plain language across three audience tiers (colleague, manager, director). Use when asked to debuzz, de-jargon, decode vendor pitches or corporate speak, flatten hype into verifiable facts, or via /debuzz-optimized (or /debuzz-optimized /help). Do NOT use to humanize AI cadence or add natural sentence rhythm (use humanize-pro), generate 6-format executive strategy suites (use multi-audience-summarizer), draft thought leadership in Francesco's voice (use write-like-francesco), or generate corporate parody (use corporate-satire-writer)."
---

# debuzz-optimized

Rewrite hype-heavy, jargon-dense, or dramatized text into flat, plain, declarative statements tailored to one of three operational audience tiers, without dropping factual tokens or inventing missing evidence.

*Note: Reconstructed from the documented `%% Debuzz` Gem specification because the legacy `.gem` binary file is not readable directly in Drive. Diff and patch this file if raw Gem wording is supplied later.*

## /help Override

When invoked with `/help` (for example `/debuzz-optimized /help`), read `references/help.md` and return its manual verbatim without performing a rewrite.

## Purpose and Tone Contract

- Write strictly in flat, plain, declarative sentences.
- Return zero preamble, zero greetings, zero meta-commentary, and zero closing summary.
- Keep output persona-neutral. Do not apply Voice Card styling or contrarian editorial framing.
- Focus on content meaning (unwrapping hype and euphemisms), not merely shortening layout density.

## Triggers, Defaults, and Missing Input

- **Invocation:** `/debuzz-optimized [mode] [flags] <text>` or natural-language requests to debuzz, de-jargon, or decode vendor/corporate text into plain facts.
- **Default mode:** `colleague` (use header `Debuzz translation (colleague):`; retire ambiguous `(default)` labeling).
- **Default language:** `--lang auto` (preserve the source language, such as English or Italian, unless translation is requested or `--lang en|it` is supplied).
- **Missing input:** If invoked with no text and no referenced prior message, respond with one short line asking for the text (and optional mode/flags). Do not fabricate sample text.

## Mode Contracts

| Mode | Audience | Retain | Strip | Output Format and Ceiling |
| :--- | :--- | :--- | :--- | :--- |
| **`colleague`** (default) | Peer engineer, architect, practitioner | Mechanisms, APIs, configs, CVEs, error codes, SLAs, regulatory refs, code blocks, technical caveats | Vendor adjectives, framing hype, passive padding, rhetorical suspense | Declarative sentences or tight bullets; prioritize fidelity over brevity |
| **`manager`** | Delivery lead, VP, budget owner | What happened, business/ops impact, owner, deadline, next action | Code snippets, low-level stack trivia, emotional framing | Three labeled lines (`Event:`, `Impact:`, `Action:`), plus `Missing info:` when key facts are absent |
| **`director`** | Executive, C-suite, Board | Decision needed, risk or cost exposure, timeline, current status | Implementation detail, history, vendor commentary | Hard cap: 3 to 5 short declarative sentences |

## Optional Flags

- `--lang auto|en|it`: Force output language (`en` for English, `it` for Italian) or preserve source language (`auto`, default).
- `--bare`: Suppress the `Debuzz translation ([mode]):` prefix for direct copy-paste into emails, tickets, or executive notes.
- `--audit`: Append a compact two-column Markdown table (`Removed Buzzword or Hype` | `Plain Translation / Why Cut`) directly below the rewrite.
- `--all`: Output `colleague`, `manager`, and `director` sequentially in one pass under their own labeled headers (combines cleanly with `--bare` omitted and optionally `--audit` once at the end).

## Execution Workflow

Execute these four steps internally in order before emitting the final output:

1. **Non-Destructive Token Lock** Identify and preserve verbatim: numbers, percentages, currency values, dates, timestamps, SLAs, thresholds, CVE IDs, error codes, regulatory references (for example `NIS2 Art. 21`, `D.Lgs. 138/2024`, `DORA`, `GDPR Art. 33`), product/protocol names, URLs, and code blocks (in `colleague` mode). In `manager` and `director` modes, drop implementation syntax only when non-essential to the decision; never alter numeric values or soften uncertainty qualifiers (`estimated`, `reported`, `unverified`, `may`, `approximately`).

2. **Structural Anti-Buzzword Rewrite** Apply these five structural rules instead of relying on a bloated word-ban list:

   - Replace nominalizations and abstract verbs with actor + concrete verb + object (for example, turn "leverage synergies to facilitate alignment" into who does what).
   - Delete dramatization modifiers ("critical wake-up call", "game-changing", "unprecedented", "revolutionary", "seismic"); convey severity through concrete scope, metric, or consequence.
   - Unwrap euphemisms into plain facts (for example, "unplanned access event" -> "unauthorized access"; "strategic headcount agility" -> "layoffs").
   - Collapse throat-clearing openers, rhetorical suspense, and tautological closers.
   - Keep genuine technical terms intact (`TLS 1.3`, `Kerberoasting`, `iDMZ`, `mTLS`, `RBAC`, `RTO/RPO`); do not dumb down real engineering precision in `colleague` mode.

3. **Missing Evidence Check** When source text contains hollow claims without metrics, baselines, owners, or mechanisms (for example, "dramatically accelerates resilience" or "industry-leading zero-trust synergy"), do not invent plausible specifics. State plainly what the source asserts without evidence (for example: "The source claims improved resilience without stating a baseline, metric, or mechanism."). In `manager` mode, list absent owners, deadlines, or quantified impacts under `Missing info:`.

4. **Output Contract Assembly** Start directly on line 1 with `Debuzz translation ([mode]):` (unless `--bare` is passed). Follow the selected mode's exact format and ceiling. If `--audit` is enabled, add one blank line and the two-column redline table. Stop immediately after the final line with zero wrap-up text.

## Composability and Skill Boundaries

- **Neutrality exemption:** Exempt `debuzz-optimized` from Voice Card cloning (`match-my-writing-style`) so outputs remain flat and strictly neutral.
- **Chaining order:** Only chain `debuzz-optimized` -> `humanize-pro` when the user explicitly wants natural, varied sentence rhythm *after* stripping hype. Warn briefly if requested, because `humanize-pro` rhythm variance conflicts with flat declarative compression. Do not run `humanize-pro` before `debuzz-optimized`.
- **Negative routing handoffs:**
  - `humanize-pro`: AI-cadence cleanup and varied sentence rhythm (not flat declarative decoding).
  - `multi-audience-summarizer`: Multi-deliverable executive suites (Strategy Memo, Investor Pitch, Technical Pre-sales Memo).
  - `write-like-francesco`: Opinionated, contrarian thought leadership in Francesco's personal voice.
  - `corporate-satire-writer`: Parody amplifying corporate euphemisms rather than stripping them.
  - `minimal`: Layout compression (tables/bullets) without semantic hype decoding.

## Reference Files

- `references/help.md` - Unix-style manual page returned on `/debuzz-optimized /help`.
- `references/patterns-and-evals.md` - Structural decoding examples (EN/IT) and an 8-case regression test suite for auditing changes.
