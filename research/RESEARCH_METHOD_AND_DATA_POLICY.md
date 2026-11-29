# Research Method and Data Policy / 研究方法与资料管理规范

**Version:** 1.0  
**Date:** 2026-11-29  
**Applies to:** All five knowledge domains and historical-source investigations.

## 1. Purpose

The repository is both a software project and a long-lived research knowledge base. Research must be accumulated continuously, even when full implementation is years away. A future developer should be able to reconstruct what was read, what was inferred, why a decision was made, and what remains unknown.

## 2. Separate the evidence layers

Never collapse these into one undifferentiated statement:

1. **Physical witness** — a particular surviving manuscript, printed copy, rubbing, or object.
2. **Digital facsimile** — an image of a physical witness, with repository/provider and image identity.
3. **Catalogue description** — metadata supplied by a holding institution or publisher.
4. **Diplomatic transcription** — a faithful transcription preserving original wording, layout cues, variant forms, and uncertainty.
5. **Normalized transcription** — a reading version with explicit normalization rules.
6. **Editorial text** — punctuated, corrected, supplemented, or reconstructed text.
7. **Secondary scholarship** — modern research interpreting primary evidence.
8. **Modern reconstruction/calculation** — computed results or reconstructed historical data.
9. **Project interpretation** — the team's synthesis or hypothesis.

A statement derived from a catalogue is not a transcription. A third-party derivative image is not an institutional master. A modern calculation is not a historical record.

## 3. Required metadata for every source

Record, when available:

- Stable source ID
- Original title (verbatim)
- Normalized title (if useful)
- Creator/author/compiler/printer/publisher (with role distinguished)
- Date of composition, edition, printing, issue, and modern publication separately
- Holding institution and collection
- Call number / shelf locator / accession number, preserving the institution's exact field label
- Physical description
- Digital item URL and image/capture identifier
- Image resolution and file format only after inspecting the actual asset or a stable provider record
- Rights statement and jurisdictional limits
- Access date
- Exact pages/leaves inspected
- Whether the project has the image bytes
- Whether transcription is direct, OCR-assisted, editorial, or secondary-source-derived

## 4. Transcription policy

For every transcribed passage:

- Preserve original script and traditional forms in the diplomatic layer.
- Do not silently modernize characters, punctuation, units, or calendrical notation.
- Mark illegible text as `[illegible]` or a documented glyph placeholder; do not guess.
- Use a separate normalized reading layer.
- Record page/capture identity and line/column location where visible.
- Keep editorial additions in brackets and identify their source.
- Preserve corrections as version history; do not erase prior readings.
- Do not create a complete passage from scattered snippets without marking lacunae.

## 5. Evidence and confidence labels

Use explicit labels from `research/README.md`. Confidence and evidence type are separate dimensions. A high-confidence inference is still an inference.

## 6. Dataset policy

Machine-readable datasets must include:
- field names and units;
- source/provenance columns;
- date/calendar convention;
- transcription or calculation method;
- confidence/evidence status;
- null for unknown values, never invented placeholders;
- test cases for transformations and parsers.

Do not put modern reconstructed calendar values in a file named or described as an original historical transcription.

## 7. Promotion gates into production rules

A research candidate may be promoted only after:
1. Source identity and edition are adequately established.
2. Relevant primary passage or reliable independent evidence is available.
3. Competing readings/traditions are recorded.
4. Boundary conventions and exceptional cases are specified.
5. Independent test fixtures exist.
6. Expected results can be reproduced.
7. The selected school/tradition and limitations are explicitly approved.

The existence of code or a passing unit test does not prove the historical convention is correct.

## 8. Change and correction policy

- Add new findings with a date and source.
- When a prior conclusion is withdrawn, retain the withdrawal reason.
- Never delete a disputed claim merely to make the corpus look cleaner.
- Keep an unresolved-questions section in every substantial dossier.
- Link implementation code to the research record it depends on.

## 9. Minimum output per research session

A session should update at least one durable artifact when new information is obtained:
- source dossier;
- transcription;
- structured dataset;
- comparative analysis;
- research question register;
- decision record;
- test fixture provenance.

A progress log alone is insufficient when substantive source content or analysis has been produced.

## 10. Copyright and access

Store bibliographic metadata, short quotations, original project transcriptions made from accessible sources where lawful, and analytical notes. Do not bulk-copy copyrighted modern editions or third-party books. Prefer links and page-level citations for protected works. Public-domain status in one jurisdiction must not be presented as universal worldwide status.
