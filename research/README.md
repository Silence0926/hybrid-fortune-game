# Research Knowledge Base / 研究知识库

**Repository:** Hybrid Fortune & Destiny Simulation Game  
**Snapshot date:** 2026-11-29  
**Purpose:** Preserve research as reusable project assets before and throughout software implementation.

## How to use this repository

This directory is the human-readable research corpus. The `docs/` directory remains the engineering governance/specification layer, while `packages/` contains executable code and test fixtures. Research notes must not silently become production rules.

### Evidence labels

| Label | Meaning |
|---|---|
| `PRIMARY-IMAGE-VERIFIED` | The project inspected the relevant original/facsimile page image and recorded its identity. |
| `PRIMARY-CATALOGUE-VERIFIED` | An institutional catalogue record was inspected; the physical text itself was not necessarily viewed. |
| `PUBLISHER-DESCRIPTION` | A publisher's description of an edition or item; not independently proven by this label. |
| `SECONDARY-SOURCE` | Modern scholarship, bibliography, or an editorial transcription. |
| `DERIVATIVE-MIRROR` | A third-party image or transcription mirror; not an institutional master. |
| `MODERN-RECONSTRUCTION` | Modern calculation, ephemeris, or reconstructed table. |
| `INFERENCE` | A reasoned interpretation that still needs direct verification. |
| `UNVERIFIED` | A lead or claim not yet adequately checked. |

### Repository map

- [Research index](INDEX.md) — map of the current corpus and its maturity.
- [1590 Wanli calendar dossier](primary-sources/bazi/wanli-1590/RESEARCH_DOSSIER.md) — catalogue identity, edition history, date-table cross-check, unresolved discrepancies.
- [1590 modern month-start reference data](primary-sources/bazi/wanli-1590/modern-month-start-reference.csv) — explicitly modern reconstructed values, not a transcription of the Ming calendar.
- [1861 Taiping calendar dossier](primary-sources/bazi/taiping-1861/RESEARCH_DOSSIER.md) — NYPL witness, mirror fragments, acquisition limitations.
- [1861 partial mirror transcription](primary-sources/bazi/taiping-1861/partial-mirror-transcription.csv) — four partial fragments, with provenance caveats.
- [Zi Wei Doushu textual witnesses](primary-sources/ziwei/JIELAN_TEXTUAL_WITNESSES.md) — Jielan, later editions, editorial online text, and comparison rules.
- [Ge Jie Zhi Yan dossier](historical-context/ming-calendar/GEJIE_ZHIYAN_DOSSIER.md) — Ming calendrical treatise witnesses and catalogue distinction.
- [Research method and data policy](RESEARCH_METHOD_AND_DATA_POLICY.md) — transcription, provenance, versioning, and promotion gates.

## Important boundary

This corpus records everything currently established in the research context that can be responsibly written down. It does **not** contain the complete original books, original page scans, or a complete diplomatic transcription of those books. Those materials cannot be manufactured from catalogue descriptions or search snippets. Where original pages have not been acquired, the dossier says so explicitly.

## Update rule

Every research session should update the relevant subject dossier and, when useful, its machine-readable dataset. The progress log is supplementary. The subject dossier is the durable knowledge artifact.
