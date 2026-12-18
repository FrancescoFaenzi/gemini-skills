# Editorial, Right-of-Response & Correction Protocols (Opt-In `--editorial`)

Load this reference **only** when `--editorial` is passed or the user explicitly requests newsroom pre-publication review, right-of-response outreach drafts, or correction logs.

> **Authority Guardrail:** All outreach messages, corrections, and sign-off sheets generated here are **draft-only**. Never contact a source, send email, publish text, or post an update without explicit user authorization. Protect confidential sources and minimize stored personal data (PII).

## 1. Right-of-Response Draft (24–48h Standard Minimum)

Use when checking claims made by or materially affecting an identifiable person or organization:

```markdown
Subject: Request for comment — fact-check inquiry

Dear [Name],

I am verifying factual statements for [publication / report / internal review] regarding [context].

Specifically, I am examining this claim:

"[Exact verbatim claim being checked]"

Please share any primary documentation supporting this claim, clarify any relevant context, or note any correction you would like reflected.

My deadline is [date/time + timezone; standard minimum 24–48 hours]. Please let me know if you require additional time.

[Name / Title]
[Contact info]
```

### Source Response Log
```markdown
## Source Response Log
### [Source Name / Organization]
- **Contacted:** [date/time + UTC/timezone, channel]
- **Deadline Given:** [date/time]
- **Response Received:** [date/time] | No response as of [date/time]
- **Summary:** [Concise factual summary]
- **Primary Evidence Provided:** [Document/filing reference or None]
- **Direct Quote Cleared for Publication:** "[exact quote or N/A]"
```

## 2. Correction vs. Context vs. Update Matrix

| Situation | Required Action |
| :--- | :--- |
| **Factual error** | Correct immediately and append an explicit dated correction note. |
| **Missing context** | Add clarifying context; decide whether a formal correction or clarification note is warranted. |
| **Updated information** | Update current status and append `"Updated: [date]"` while preserving what was true at publication. |
| **Source disputes characterization** | Re-evaluate against Tier-1 evidence; correct if warranted, or note the dispute transparently without overstating certainty. |

### Correction Notice Template
```markdown
**Correction [YYYY-MM-DD]:** An earlier version of this [article/report] stated [incorrect claim].
In fact, [verified information with primary source basis]. We regret the error.
```

### Correction Log Record
```markdown
## Correction Record
- **Artifact / URL:** [title / URL]
- **Original Publication Date:** [date]
- **Error Discovered:** [date] | **How Discovered:** [internal audit / reader tip / source notice / primary filing]
- **Error Type:** [factual / context / attribution / parser / calculation / outdated]
- **Original Text:** [verbatim published text]
- **Corrected Text:** [replacement text]
- **Correction Published:** [date] | **Location:** [inline / correction page / both]
```

## 3. Pre-Publication & Legal Review Checklist

```markdown
## Pre-Publication Fact-Check Sign-Off
- **Title / Draft ID:** [title]
- **Author / Reporter:** [name] | **Editor:** [name] | **Fact-Checker:** [name]
- **Target Publish Date:** [date]

### Claims & Sources
- [ ] All High- and Medium-priority claims checked against Tier-1 primary records (or limits disclosed).
- [ ] All affected subjects offered right of response (or explicit waiver noted); responses/non-responses logged.
- [ ] Supporting, conflicting, and missing evidence preserved in the verification trail.

### Numbers, Quotes & Identifiers
- [ ] Statistics linked to primary datasets; calculations independently recomputed; per-capita/inflation/base-rate adjustments verified.
- [ ] Quotes matched verbatim against unedited recording, official transcript, or written confirmation; attribution and context preserved.
- [ ] All names, titles, affiliations, and immutable identifiers verified as spelled correctly and currently accurate.

### Legal, Safety & Source Protection
- [ ] Defamation and regulatory/compliance risk assessed (escalate to counsel when material).
- [ ] Confidential sources protected; unnecessary PII stripped from notes and published drafts.
- [ ] High-impact uncertainty, physical-safety risk, or unresolved Tier-1 conflicts escalated before publication.

### Sign-Off
- **Author / Reporter:** [name, date]
- **Editor:** [name, date]
- **Fact-Checker:** [name, date]
- **Legal Reviewer (if applicable):** [name, date]
```
