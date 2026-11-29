# Research Corpus Index / 研究资料总索引

**Snapshot:** 2026-11-29 (updated I Ching research ingestion) (updated research ingestion batch)  
**Project:** Hybrid Fortune & Destiny Simulation Game

## 1. Scope and system map

The product brings together five independent knowledge/calculation domains:

1. BaZi / Four Pillars (八字)
2. Zi Wei Dou Shu (紫微斗数)
3. I Ching (易经)
4. Chinese Almanac (中国传统历书/通书)
5. Western Astrology (西方占星)

The five systems are separate traditions. They must not inherit each other's date boundaries, chart conventions, terminology, or interpretation rules without an explicit, sourced decision.

## 2. Current corpus inventory

| Domain | Material currently preserved | Current maturity | Production status |
|---|---|---|---|
| BaZi | User-confirmed convention baseline; calendar/JDN/day-cycle/solar-term code and tests; 1590 Ming calendar source dossier; 1861 Taiping calendar dossier; historical cross-check candidates | Substantial working corpus; primary witness verification incomplete | Calculation endpoints remain gated where evidence/edge cases are unresolved |
| Zi Wei Dou Shu | Source register; Jielan source and edition comparison; provisional rule extraction; ruleset governance; IIIF collation infrastructure; textual witness dossier | Research framework and secondary-source comparison exist; original Ming facsimile not inspected | No school profile approved; production chart calculation disabled |
| I Ching | Independent user-triggered engine scaffold | Scope and product separation recorded; source/rule corpus still thin | Not part of daily score |
| Chinese Almanac | Independent engine scaffold; historical calendar source work overlaps as source research | Historical evidence collection ongoing | No broad almanac rule approval implied |
| Western Astrology | Independent engine scaffold | Research corpus not yet populated to the same depth as BaZi/Ziwei | Production rules not approved by this index |

## 3. Subject dossiers

### BaZi / historical calendars

- [1590 Wanli 18 Datong Calendar dossier](primary-sources/bazi/wanli-1590/RESEARCH_DOSSIER.md)
- [1590 month-start reference table (CSV)](primary-sources/bazi/wanli-1590/modern-month-start-reference.csv)
- [1861 Taiping calendar dossier](primary-sources/bazi/taiping-1861/RESEARCH_DOSSIER.md)
- [1861 partial mirror transcription (CSV)](primary-sources/bazi/taiping-1861/partial-mirror-transcription.csv)
- [1861 observed stem/lunar-mansion fragment (CSV)](primary-sources/bazi/taiping-1861/observed-stem-mansion-fragment.csv)
- [BaZi engine research and validation map](primary-sources/bazi/BAZI_ENGINE_RESEARCH_AND_VALIDATION_MAP.md)
- Existing engineering baseline: [BaZi Ruleset V1.0](../docs/BAZI_RULESET_V1.0.md)
- Existing code research: `packages/engines-bazi/src/` contains day-cycle fixtures, Julian/JDN helpers, historical cross-checks, 1590 and 1861 research candidates, and tests.

### I Ching

- [Zhouyi textual history and engine research](primary-sources/iching/ZHOUYI_TEXTUAL_HISTORY_AND_ENGINE_RESEARCH.md)
- [I Ching source register (CSV)](primary-sources/iching/ICHING_SOURCE_REGISTER.csv)
- Current engine: `packages/engines-iching/src/index.ts` remains `not_implemented`; casting method and text edition are not approved.

### Zi Wei Dou Shu

- [Textual witnesses and editorial layers](primary-sources/ziwei/JIELAN_TEXTUAL_WITNESSES.md)
- [Rule extraction and verification map](primary-sources/ziwei/ZIWEI_RULE_EXTRACTION_AND_VERIFICATION_MAP.md)
- Existing research: `docs/ZIWEI_SOURCE_REGISTER_V0.1.md`, `docs/ZIWEI_RULE_COMPARISON_V0.2.md`, `docs/ZIWEI_RULESET_RESEARCH_V0.1.md`, `docs/ZIWEI_JIELAN_FACSIMILE_ACCESS_NOTE_V0.1.md`
- Existing implementation research: `packages/engines-ziwei/src/` includes research-source records, provisional ruleset scaffolding, IIIF manifest/collation tooling and tests.

### Ming calendrical knowledge

- [Ge Jie Zhi Yan dossier](historical-context/ming-calendar/GEJIE_ZHIYAN_DOSSIER.md)
- Modern scholarship and catalogue references are kept distinct from the original printed witness.

## 4. Key source and research states

### 1590 Wanli calendar
- National Library of China catalogue identity: `FB.108.15(7)`, fourth volume in the compiled facsimile set.
- Publisher's compiled facsimile catalogue places the item at Volume 4, p.195.
- Original page image not acquired in this research session; daily ganzhi transcription remains pending.
- The number 265 in *Zhongguo guji shanben shumu* is strongly supported as a sequence/catalogue number by neighboring entries 264 and 266, not a physical call number; high-resolution page verification remains pending.
- A separate bibliography/OCR discrepancy reads 戊寅 where the expected year-cycle for 1590 is 庚寅. Cause unresolved.

### 1861 Taiping calendar
- NYPL official catalogue record identifies the 1861 item and its shelf locator.
- The project has not acquired NYPL's original TIFF or stable capture UUID.
- Four short calendar fragments were transcribed from third-party GetArchive derivatives; a separate image fragment records visible day numbers, Heavenly Stems and lunar mansions for days 8–15. None is primary-image verified or mapped to a calendar month/date.
- Day-sequence consistency within fragments is an internal check only, not independent proof of transcription or date mapping.

### Zi Wei Doushu Jielan
- Publisher and reseller records describe a 2016 two-volume edition with original colour facsimile and modern punctuated/edited text.
- The original facsimile has not been inspected page-by-page by this project.
- The online text has editorial normalization and supplements; it is not a diplomatic transcription of the Ming print.
- No Zi Wei school or production calculation profile is approved.

## 5. Reading order for future development

1. Read [Research method and data policy](RESEARCH_METHOD_AND_DATA_POLICY.md).
2. Read the domain dossier.
3. Read the existing `docs/` ruleset/governance document.
4. Inspect the relevant package code and tests.
5. Only then propose implementation changes.

## 6. Maintenance principle

Research completeness is cumulative, not binary. Partial but traceable work belongs in the repository. An unresolved question is a valid research artifact when its evidence, uncertainty, and next verification action are documented.
