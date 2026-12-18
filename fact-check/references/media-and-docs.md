# Media, Documents & Source Provenance Reference

Load this reference when verifying uncertain sources, social accounts, images, screenshots, video, audio, leaked/scanned PDFs, or suspected synthetic media.

## 1. SIFT Core Sequence

1. **Stop.** Do not rely on, cite, or circulate unverified material.
2. **Investigate the source.** Establish who created, uploaded, or supplied the item and what incentives, biases, or domain expertise they hold.
3. **Find better coverage.** Seek independent reporting, primary records, subject-matter experts, or direct observations.
4. **Trace the claim.** Locate the earliest available upload, filing, or statement and compare it with later reposts, crops, or captions.

## 2. Five Separated Verification Questions

Evaluate these independently—a "yes" on one does not imply "yes" on the others:

1. **Identity:** Is the source or account genuinely who they claim to be?
2. **Authenticity & Completeness:** Is the artifact unaltered, uncropped, and complete (no missing context, spliced frames, or dropped pages)?
3. **Claim Support:** Even if authentic, does this item actually prove the specific caption or assertion attached to it?
4. **Currency & Representative Scope:** Is it from the claimed date/event, and is it representative rather than an outlier or recycled historical clip?
5. **Conflicting Evidence:** What credible evidence contradicts the item or its interpretation?

## 3. Verification Checks by Evidence Type

### Images & Screenshots
- Confirm earliest known online appearance via reverse-image lookup (across multiple engines where possible) before trusting captions.
- Check shadows, reflections, signage, language, weather, architecture, and visible timestamps against claimed location/date.
- On screenshots of posts, dashboards, or brokerage slips, treat editable DOM/UI captures as weak evidence; confirm against the live canonical post, archive capture, or primary filing.
- Preserve originals and inspect metadata/EXIF on **copies**; note that social platforms commonly strip metadata, so absent EXIF is not proof of manipulation.

### Video & Audio
- Inspect keyframes, cut points, audio-lip sync, ambient noise continuity, and background markers for edits, looping, or re-voiced narration.
- Cross-check date, weather, lighting, and geolocatable landmarks against independent contemporary records.
- Verify exact wording from the full unedited segment rather than clipped highlights.

### Social Accounts & Networks
- Distinguish authentic accounts from lookalike/impostor handles (creation date, handle spelling/homoglyphs, historical posting pattern, cross-links from an official website).
- Look for coordinated reposting or rapid clone amplification pointing back to a single unverified origin.
- Treat social posts as volatile; record canonical URL and archive status (see [verification-trail.md](verification-trail.md)).

### Documents, PDFs & Leaked Records
- Work strictly on copies; do **not** run macros, scripts, or active content inside untrusted files.
- Check PDF/document metadata consistency (creation vs. modification date, authoring software, fonts, embedded layers, mixed OCR vs. rasterized regions).
- Verify internal formatting, headers, reference numbers, signatures, seals, and statutory citations against authentic exemplars from the same issuing body.
- Check sender provenance independently through a known channel (only with explicit user authority before contacting anyone).

### Synthetic Media & Content Credentials
- Check whether embedded provenance manifests / Content Credentials are present when original bytes are available—noting that absence is inconclusive because social platforms and editors frequently strip manifests.
- Remember provenance limits: cryptographic credentials attest to *who signed or captured* a file under specific device/workflow assumptions, not whether the caption or implied event is true.
- **Hard Guardrail:** **Never state that an automated AI/deepfake detector proves synthetic origin.** Treat detector scores strictly as triage hints; conflicting detector outputs or high-stakes claims stay `Unresolved` or escalate for human/primary corroboration.

## 4. Handling Rules & Escalations

- **Keep conflicts visible:** Do not smooth ambiguous artifacts into binary calls; use `Unresolved` or `Inauthentic / Fabricated` (only when concrete evidence demonstrates fabrication/spoofing).
- **Source protection & PII:** Protect confidential sources and minimize stored personal data inside verification notes.
- **Host safety:** Never bypass access controls, create burner accounts, or execute untrusted attachments.
- **Escalation:** Flag legal/defamation risk, physical-safety concerns, source-protection exposure, or high-impact uncertainty immediately to the user or responsible editor.
