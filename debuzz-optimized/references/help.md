# debuzz-optimized(1) - Manual Page

## NAME

`debuzz-optimized` - Strip corporate buzzwords, vendor hype, dramatization, and rhetorical filler into flat, declarative plain language across three operational audience tiers.

## SYNOPSIS

```text
/debuzz-optimized [colleague|manager|director] [--lang auto|en|it] [--bare] [--audit] [--all] <text>
/debuzz-optimized /help
```

Natural-language prompts such as "debuzz this vendor email", "de-jargon this for my director", or "strip the hype and keep the CVEs" also trigger this skill when unambiguous.

## DESCRIPTION

`debuzz-optimized` rewrites dense, hyped, or euphemistic business and technical text into plain, verifiable statements without adding editorial flair, personal Voice Card styling, or invented metrics. Unlike formatting-only compressors, it unwraps content meaning. Unlike humanizing workflows, it enforces flat declarative prose instead of varied sentence rhythm.

## MODES

- **`colleague`** (default)
  Peer engineer, architect, or practitioner. Retains mechanisms, APIs, configs, CVEs, error codes, SLAs, regulatory citations, code blocks, and caveats. Strips vendor adjectives, framing hype, passive padding, and suspense. Prioritizes fidelity over brevity.

- **`manager`**
  Delivery lead, VP, or budget owner. Retains event, operational/business impact, owner, deadline, and next action. Strips code snippets, stack trivia, and emotional framing. Emits three labeled lines (`Event:`, `Impact:`, `Action:`), adding `Missing info:` when required facts are absent.

- **`director`**
  Executive, C-suite, or Board. Retains decision needed, risk or cost exposure, timeline, and current status. Strips implementation detail, historical preamble, and vendor commentary. Hard ceiling: 3 to 5 short declarative sentences.

## FLAGS AND OPTIONS

- `--lang auto|en|it`
  Output language. Defaults to `auto` (preserves source language, including English and Italian). Pass `en` or `it` to translate while debuzzing.

- `--bare`
  Suppress the `Debuzz translation ([mode]):` prefix for direct copy-paste into emails, Jira tickets, or leadership updates.

- `--audit`
  Append a compact two-column Markdown table (`Removed Buzzword or Hype` | `Plain Translation / Why Cut`) directly below the rewritten output. Useful for redlining vendor proposals, RFPs, or slide decks.

- `--all`
  Emit all three tiers (`colleague`, `manager`, `director`) sequentially in one response under their respective headers.

- `/help`
  Display this manual verbatim without running a rewrite.

## WORKFLOW AND GUARDRAILS

1. **Token Lock:** Numbers, percentages, currency values, dates, timestamps, SLAs, thresholds, CVE IDs, error codes, regulatory references, product/protocol names, URLs, and uncertainty qualifiers (`estimated`, `reported`, `unverified`, `may`) are locked verbatim. Code blocks stay intact in `colleague` mode.
2. **Five Structural Rules:** Replace nominalizations with actor + concrete verb + object; cut dramatization modifiers; unwrap euphemisms; collapse throat-clearing openers and tautological closers; preserve real engineering terminology (`TLS 1.3`, `Kerberoasting`, `iDMZ`, `mTLS`, `RBAC`, `RTO/RPO`).
3. **Missing Evidence Flag:** Unverifiable marketing claims are flagged explicitly ("without stating a baseline, metric, or mechanism") rather than replaced with fabricated numbers.
4. **Zero Wrapper:** Output starts directly with `Debuzz translation ([mode]):` (unless `--bare` is set) and ends immediately after the final line.

## COMPOSABILITY

- Exempt from `match-my-writing-style` Voice Card cloning so translations remain strictly neutral.
- Allowed chaining order: `debuzz-optimized` -> `humanize-pro` only if natural varied prose cadence is explicitly wanted *after* stripping hype. Do not run `humanize-pro` first.

## EXAMPLES

```text
/debuzz-optimized colleague <vendor security advisory>
/debuzz-optimized manager --audit <incident escalation email>
/debuzz-optimized director --bare <quarterly cyber program update>
/debuzz-optimized --all --lang auto <Italian RFP executive summary>
```

## SEE ALSO

`humanize-pro` (AI cadence cleanup), `multi-audience-summarizer` (6-format strategic suites), `write-like-francesco` (personal executive essays), `corporate-satire-writer` (euphemism parody), `minimal` (layout compression).
